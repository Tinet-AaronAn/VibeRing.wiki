# 固件构建、烧录与本地测试

目标硬件：**M5Stack StopWatch**（ESP32-S3、16 MB Flash、8 MB OPI PSRAM、466 × 466 圆形 AMOLED 屏）。

固件直接连接 Zenava Harness，受信任域名与根证书分别定义在 `firmware/include/zenava_auth_logic.h` 与 `firmware/include/zenava_ca.h`。切换部署环境时，务必核对受信任域名与完整证书链后重新编译，**禁止通过关闭证书验证来排查问题**。

---

## 构建与主机测试

安装 [uv](https://docs.astral.sh/uv/) 后，在项目根目录执行：

```sh
# 仅编译固件（不连接串口），版本号读取自 pyproject.toml
make firmware

# 运行 Python 单元测试 + C++ 固件主机测试
make test
```

- 编译产物为应用镜像 `firmware/.pio/build/m5stack-stopwatch/firmware.bin`（**不是**合并镜像）。PlatformIO 工具链与依赖保存在 `firmware/.pio/`。
- 主机测试要求 C++11：
  - 若 `pkg-config` 检测到 `mbedcrypto`，会额外运行绑定记录加解密与跨版本兼容性测试（`zenava_storage.cpp`）。
  - 若 `pkg-config` 检测到 `sdl2`，会编译运行基于真实 M5GFX 绘制代码的内存像素与键盘交互测试。
  - 未满足条件而被跳过的测试项**不能**计为通过。

---

## 首次烧录与开发调试

先用以下命令确认实际串口（下方以 macOS 示例端口演示）：

```sh
uv run --locked python -m serial.tools.list_ports -v
```

### 1. 首次安装（裸机）
核对板型并备份原固件/数据后，使用 PlatformIO 写入引导程序、分区表与应用：

```sh
uvx --from platformio==6.2.0 pio run -d firmware -t upload --upload-port /dev/cu.usbmodem2101
```

### 2. 仅升级应用（默认 16 MB 分区且当前从 `0x10000` 启动）

```sh
uvx --from esptool==5.7.0 esptool --chip esp32s3 -p /dev/cu.usbmodem2101 \
  write-flash 0x10000 firmware/.pio/build/m5stack-stopwatch/firmware.bin
```

> [!CAUTION]
> **执行过 OTA 更新之后，不要假定活动分区仍在 `0x10000`！**  
> 请先核对分区表、当前启动槽与镜像大小；不确定时，请优先使用表端 OTA 更新。对非默认分区或启用了安全启动/Flash 加密的设备，不要直接照搬上述命令。保留用户配置需保留原 NVS 分区与 USB 管理身份，切勿整片擦除。

> [!NOTE]
> 从旧架构首次迁移时，固件只保留原有 Wi-Fi 列表、首选项与 USB 管理密钥，自动清除旧首页标签与旧服务选路。该迁移为单向过程，刷回旧版应用不会恢复旧配置。

---

## 刷写后验证

1. 运行 `make status PORT=/dev/cu.usbmodem2101`，先核对 `version` 和 `configured`。
2. 等待设备连上已保存 Wi-Fi（`wifi=true`）；已绑定设备应先恢复 `bound=true`，待工作台可达并收到首份快照后变为 `online=true`。
3. 按住 A + B 进入「设置 → 连接」，确认顶部为 **「已绑定」**（而非「已绑定·仅本次」）。验证恢复时切勿误点「解除绑定」。

---

## 原生桌面界面与像素验证

在安装 `sdl2` 与 `pkg-config` 且至少执行过一次 `make firmware` 后，可在主机上直接运行固件原生绘制代码进行验证（使用虚构测试数据，不访问真实设备或工作台，输出位于 `firmware/.build/`）：

```sh
# 检验键盘四套布局焦点、短密码拦截、单次试连、信号图标与圆弧抗锯齿像素
make -C firmware -f tests/face.mk wifi-panel

# 生成五种任务状态的原生动效循环 firmware/.build/track-swim.gif
make -C firmware -f tests/face.mk swim
```

> [!TIP]
> 桌面 M5GFX 渲染用于验证布局、像素与状态逻辑；真机帧率、触控手感与真实网络恢复仍需按 [接入协议与真机验收](Protocol-and-Acceptance#开发环境真机验收清单) 在实体设备上实测。

## 更新静态文案字库

界面 VLW 字库随仓库分发，日常构建无需重建。当新增或修改设备静态中文文案时，请使用现有 Noto Sans SC 归档运行脚本刷新字形（原始归档校验值见脚本内说明）：

```sh
uv run --script firmware/tools/dial_type.py
```
