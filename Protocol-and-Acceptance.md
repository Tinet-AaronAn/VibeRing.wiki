# Companion v1 接入协议与真机验收

本页汇总 VibeRing 固件（`v2.0.4`）对 **Zenava Harness Companion Protocol v1** 的实现范围、异常边界、OTA 契约、昨日统计扩展提案以及真机验收清单。完整网关契约以 [部署方伴随设备接入协议 v1](https://zenava-harness-dev.hs-sh.tinetcloud.com/doc/contributing/companion-protocol.html) 为准。设备类型为 `vibering`。

---

## 1. OAuth 设备码授权与异常边界

```mermaid
sequenceDiagram
    participant W as VibeRing 手表
    participant H as Zenava Harness
    participant U as 用户（浏览器工作台）

    W->>H: POST /api/companions/oauth/device<br/>scope: status preview prompt pcm approval answer
    H-->>W: user_code, device_code, interval
    Note over W: 屏幕仅展示 user_code
    U->>H: 在工作台输入短码并确认授权
    loop 按 interval 轮询（slow_down 则 +5s）
        W->>H: POST /api/companions/oauth/token
    end
    H-->>W: access_token（内存）+ refresh_token（AES-256-GCM 落盘）
    Note over W: 访问令牌默认到期前 60 秒自动轮换
```

| 异常场景 | 固件处理策略 |
| :--- | :--- |
| 申请或轮询收到普通 HTTP 401/403 | 提示对应阶段受限（`authStage=device/poll`）；仅当轮询明确返回 `access_denied` 时才提示「工作台已拒绝配对」。 |
| 刷新令牌收到普通 HTTP 401/403 或 `access_denied` | 暂停会话并**保留本地绑定**；重新拿到 IP 或用户点「立即重连」后再尝试刷新。 |
| 刷新返回 `invalid_grant` / `expired_token` | 判定原授权明确失效，清除本地旧凭据并提示重新配对。 |
| 刷新请求已发出但响应丢失（结果未知） | 服务端可能已轮换刷新令牌，**不重放旧凭据**，提示重新配对。 |
| 主动解绑 | 调用 `POST /api/companions/revoke`（以 HTTP 204 为准），成功后清除本地凭据。 |

---

## 2. WSS 会话、消息能力与幂等回执

- **建连约束**：仅接受预置 HTTPS 主机同源的 `wss://…/v1/device`，拒绝重定向、查询参数、子协议与压缩扩展。握手后发送 `hello`，业务能力严格以 `welcome.caps` 为准，每 **25 秒**发送应用层心跳。
- **重连与关闭码**：断线按 `1, 2, 4, 8, 16, 30 秒` 上限加抖动退避重试；`4401` 尝试刷新一次令牌，`4406` 停止自动协商，`4410` 重新握手并清空旧投影。
- **会话与预览**：整表替换最多 10 个主会话；`rev` 仅在当前连接内比较；无 `preview` 能力时不展示标题、回复或活动摘要；未知状态只读。
- **审批与答题**：
  - 工具审批（`approval`）仅允许 `allowed-once` 或 `rejected`。
  - 普通问题（`answer`）提交题目 ID 与原始选项标签，小屏仅处理单题 2–3 项且完整可读的单选。
- **语音流与草稿**：`audio.start` → 收到 `ready` 后发送 **640 B、16 kHz、16-bit LE 单声道 PCM** 二进制帧（上限 1500 帧 ≈ 30 秒）→ `audio.end` 返回 `draft`（不是指令）→ 用户核对后用**新命令 ID** 向原 `task` / `turn` 发送 `prompt`。
- **幂等回执**：写入未获明确回执时，4 秒后用**原命令 ID** 发送 `result` 查询，不换 ID 重发；遇到 `stale` 时重新拉取快照。

---

## 3. 固件 OTA 清单接口

- **请求**：`GET /api/companions/firmware/latest`，请求头带 `X-VibeRing-Version: <当前版本>`，**不携带账号凭据**。
- **响应（`200 OK` JSON）**：
  - `version`：1–4 段点分无符号十进制数（如 `2.1.0`，不带 `v` 或预发布后缀）。
  - `url`：仅接受同源 `https://<host>/...` 或 `/` 开头相对路径，拒绝跨源、重定向与控制字符。
  - `sha256`：64 位十六进制摘要。
  - `size`：正整数字节数，上限 `6 MiB`。

---

## 4. 可选扩展：昨日统计协议（待后端联调确认）

仅当 `welcome.dailyStats` 显式为 `true` 且首份快照完成后，表端才发送只读查询（按北京时间自然日统计昨日全天）：

```json
{"type":"stats.daily","id":"daily_fab01234ab002233","date":"2026-12-18","tz":"Asia/Shanghai"}
```

响应使用独立 `ack` ID（不干扰审批/语音回执）：

```json
{
  "type": "ack",
  "id": "daily_fab01234ab002233",
  "code": "ok",
  "date": "2026-12-18",
  "tz": "Asia/Shanghai",
  "activeTasks": 24,
  "interactions": 186,
  "completedTasks": 18,
  "interventions": 7,
  "totalTokens": 12840000
}
```

- **口径要点**：覆盖当前账号在当前部署授权范围内的全部主会话（不按 10 条快照截断）；前四项为非负 32 位整数，`totalTokens` 为非负 64 位未缩放整数（表端换算 M 并计算完成率）；整日无活动返回五个 `0`，数据未就绪返回 `code: "not_ready"`，无权返回 `forbidden`，不支持返回 `unsupported`。错误不关闭主连接。

---

## 5. 开发环境真机验收清单

以下验证涉及真实账号与任务，请**仅使用获准的测试账号**执行（主机模拟测试不能替代真机验收）：

1. **多端绑定与状态机**：用浏览器模拟表与真表分别绑定，确认设备独立显示；覆盖拒绝、过期、重复领取、刷新与解绑。
2. **权限隔离与首份快照门控**：受限授权（仅 `status`）下确认无正文泄露；断网重连至首份快照到达前无可操作按钮。
3. **轮次切换作废**：新轮次产生时核对分页与回复；切换轮次或撤回请求时，原长按与选项必须失效。
4. **待办与幂等查询**：在无副作用测试任务上验证批准、拒绝、答题、排队、陈旧目标（`stale`）与同 ID `result` 查询。
5. **语音全链路**：覆盖 1 秒与 30 秒录音、取消、拥塞与录音中断线；核对草稿页无标题/ID/轮次、未滚到底长按不发送、到底后长按只发一次到原会话与轮次。
6. **保活、换网与云端解绑**：验证熄屏保活与热点切换；在工作台解绑后原会话立即断开且旧授权不可恢复。
7. **跨重启/刷写/OTA 凭据持久化**：在 `2.0.1+` 绑定后分别经断电重启、保 NVS 刷写、OTA 升级验证 `bound=true` → `online=true` 且同一设备记录，再二次重启验证轮换凭据；解绑后确认 `bound=false`。
8. **开机自动 OTA**：发布更高版本清单，确认自动下载校验重启且保留 Wi-Fi / USB 密钥 / 偏好；验证 SHA-256 错误或 404 不切分区且不阻塞使用。
9. **手动 OTA 交互**：分别用触屏与按键触发检查，未长按 B 前不写分区、退出恢复会话；确认安装后核对进度、版本与绑定，并测无更新/未授权/断网重试。
10. **403 分阶段归因**：分别模拟申请、轮询、刷新、WSS 握手返回普通 403，确认 `authStage` 准确且刷新/握手受限时保留原绑定，不与用户拒绝混淆。
11. **五态圆弧与空快照**：验证进行中/待办/完成/出错/空闲五态渲染、关动效可读性、绿/灰流光可见性，以及切换空快照后无残留可点击旧任务。
12. **纯双键键盘输入**：仅用 A/B 完成大小写、两页符号、空格、退格、返回、连接；7 位按 B 不提交，8 位提交一次，试连失败不破坏原已保存网络。
