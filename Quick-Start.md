# 快速开始：从开箱到第一条会话

本页带你用 4 个步骤完成首次配置。完成后即可拔掉 USB 线，通过 Wi-Fi 独立使用。

```mermaid
flowchart LR
    S1["1. 准备手表<br/>刷入固件 + USB 初始化"] --> S2["2. 连接 Wi-Fi<br/>表端接入 2.4 GHz 网络"]
    S2 --> S3["3. 绑定账号<br/>表端取短码 → 工作台授权"]
    S3 --> S4["4. 同步会话<br/>回到首页查看实时任务"]
```

## 开始前确认

- 你的账号已开通 **Zenava Harness 伴随设备权限**。
- 手表准备接入的 **2.4 GHz Wi-Fi 能直接访问目标工作台**（开发环境默认为 [开发工作台](https://zenava-harness-dev.hs-sh.tinetcloud.com)）。
  > [!IMPORTANT]
  > 如果工作台仅对公司内网开放，手机热点即使可以访问公网，手表也可能无法同步会话。
- 一台可信电脑（macOS 或 Windows）和一根支持数据传输的 USB 线（仅用于首次初始化）。

---

## 第 1 步：准备手表与 USB 初始化

1. **裸机先刷固件**：如果手表尚未刷入 VibeRing 固件，请先按照 [固件构建、烧录与测试](Firmware-and-Dev#首次烧录与开发调试) 完成首次烧录。
2. **首次 USB 初始化**（已初始化的设备可跳过此步）：
   USB 初始化只在可信电脑与手表之间写入本地管理密钥，**不会**要求在电脑上填写 Wi-Fi 密码，也**不代表**已绑定 Zenava 账号。

### 安装桌面工具

需要 [uv](https://docs.astral.sh/uv/) 和 Python 3.11+（图形界面需要 Tkinter）。在项目根目录运行对应脚本，核对目录后输入 `YES`：

- **macOS**：`bash macos/install.sh`
- **Windows（普通用户 PowerShell）**：`.\windows\Install.ps1`

> [!NOTE]
> 安装脚本只在项目目录准备 Python 虚拟环境，不会注册登录项、后台常驻进程或额外系统权限。

### 任选一种方式完成初始化

- **方式 A：图形窗口（推荐）**  
  macOS 双击 `macos/WiFi.command`，Windows 双击 `windows/WiFi.cmd`（或命令行运行 `uv run --locked python -m bridge wifi-gui`）。选中手表的 USB 串口，点「读取手表」，看到「USB 初始化」提示后点击「初始化手表」并核对端口确认即可。
- **方式 B：命令行**  
  先查状态，仅当 `configured=False` 时执行 `pair`（将示例端口替换为实际串口，可用 `uv run --locked python -m serial.tools.list_ports -v` 查看）：

  **macOS**
  ```sh
  make status PORT=/dev/cu.usbmodem2101
  make pair PORT=/dev/cu.usbmodem2101
  ```

  **Windows PowerShell**
  ```powershell
  .\.venv\Scripts\python.exe -m bridge status COM3
  .\.venv\Scripts\python.exe -m bridge pair COM3
  ```

> [!WARNING]
> 电脑端管理密钥保存在 `~/.vibering/config.json`，请勿共享或提交到代码仓库。

---

## 第 2 步：在手表上连接 Wi-Fi

1. 亮屏后**同时按住 A + B 约 0.8 秒**（或在首页长按表盘中心）进入「设置」。
2. 点正上方的 **「连接」** → **「Wi-Fi 管理」**，选择一个能访问工作台的 2.4 GHz 加密网络。
3. 在表端输入密码（8–63 位可打印 ASCII 字符）：可以直接触屏，也可以 **短按 A 移动青色选框，短按 B 执行**。

<p align="center">
  <img src="images/v2.0.4/nearby.png" width="290" alt="附近网络列表：青色选框停在 Demo Wi-Fi，绿色提示 Studio 已连接">
  <img src="images/v2.0.4/keyboard.png" width="290" alt="密码键盘：选框从字母区移到了左下角的小写键">
  <img src="images/v2.0.4/connect.png" width="290" alt="输入 8 位以上密码后选中连接，按 B 发起试连">
</p>

4. 选中 **「连接」** 并按 B，等待屏幕提示 **「已连接并保存」** 后返回。

> [!CAUTION]
> 输入中和已保存的 Wi-Fi 密码都会在表上**完整明文显示**，操作时请注意避开旁人和镜头。更多键盘技巧和手机热点设置见 [Wi-Fi 与手机热点](WiFi-and-Hotspot)。

---

## 第 3 步：把手表绑定到 Zenava 账号

1. 在手表「设置 → 连接」页点 **「申请配对码」**，等待屏幕出现配对短码。
2. 在电脑或手机浏览器打开同一工作台，进入 **「设置 → Zenava → 伴随设备 → 添加设备」**。
3. 输入**自己手表上显示**的短码，仔细核对账号和授权范围后确认。

<p align="center">
  <img src="images/v2.0.4/pair.png" width="290" alt="配对中：设备显示示例短码 DEMO-CODE，等待工作台授权">
  <img src="images/v2.0.4/online.png" width="290" alt="配对后：顶部为已绑定，中央为 Zenava 在线">
</p>

- 当连接页顶部变为 **「已绑定」**、中央变为 **「Zenava 在线」**，说明授权成功并已完成首份会话同步。
- 如果顶部已经显示「已绑定」，无需重复申请配对码。

> [!NOTE]
> 配对短码只使用一次。从固件 `2.0.1` 起，正常重启、OTA 更新和保留 NVS 的应用刷写都会保留已保存的绑定与 Wi-Fi 配置。若看到「已绑定·仅本次」，说明本次授权未持久化。

---

## 第 4 步：查看会话与换网自检

按 A 返回首页即可看到最多 10 个近期主会话（每页 5 个，左右滑动翻页）。如果首次同步后显示 **「等待新会话」**，请在工作台主会话中发起一轮任务。

### 换网后看到「工作台访问受限」？

<p align="center">
  <img src="images/v2.0.4/restricted-home.png" width="290" alt="首页底部 Wi-Fi 已连接，中央显示工作台访问受限">
  <img src="images/v2.0.4/restricted.png" width="290" alt="连接页仍然已绑定，刷新授权受限 403，焦点在立即重连">
</p>

首页底部「已连接」只代表 Wi-Fi 已连上，不代表当前网络可以访问工作台。若连接页仍显示 **「已绑定」**，请**不要解绑**——只需切换到可访问工作台的网络，再点 **「立即重连」** 即可恢复。详细排障请见 [连接故障排查与诊断](Troubleshooting)。

---

**下一步**：阅读 [日常使用指南](User-Guide)，熟悉圆弧颜色语义、待办审批与语音跟进。
