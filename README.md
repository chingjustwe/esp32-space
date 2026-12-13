# ESP32-S3 工作目录

本目录用于操作微雪 ESP32-S3 Touch AMOLED 2.16 开发板。以下内容于 2026-12-13 通过 USB 串口只读探测得到，未修改固件或 Flash。

## 1. 设备与连接

- 开发板：微雪 ESP32-S3 Touch AMOLED 2.16，固件内标识 SKU `esp32-s3-touch-amoled-2.16`
- 串口：`/dev/cu.usbmodem101`（macOS），USB JTAG/serial debug unit，VID `0x303a` / PID `0x1001`
- 芯片：ESP32-S3 (QFN56) rev0.2，240MHz 双核 + LP 核，Wi-Fi / BT 5 LE，40MHz 晶振
- 内存：8MB 内置 PSRAM（AP_3v3），16MB Flash（JEDEC manufacturer `0x20`, device `0x4018`）
- MAC：`28:84:85:90:7d:94`
- Board UUID：`f4102442-44ea-4cbd-a5eb-ba862d040eb9`

## 2. 当前固件

- 项目名：`xiaozhi`（小智 AI），版本 `2.4.2`
- 形态：ESP-IDF 应用，串口只输出日志，不提供 REPL/命令行（换行、`help`、Ctrl-C 均无响应）
- 启动日志标签示例：`WaveshareEsp32s3TouchAMOLED2inch16`、`LcdDisplay`、`CST9217`、`QMI8658C`、`WifiManager`、`Ota`

## 3. 已确认可用的功能

| 子系统 | 器件/实现 | 状态 |
| --- | --- | --- |
| 显示屏 | CO5300 480×480 AMOLED，LVGL，2MB PSRAM 图像缓存 | 已初始化，背光 50% |
| 触摸 | CST9217，480×480，checkcode `0x204ECACA` | 已初始化 |
| IMU | QMI8658C @ I2C `0x6B`，±2g / 125Hz | 已检测到并配置（读数见下） |
| 电源管理 | AXP2101 | 已初始化 |
| 音频 | ES8311 编解码/功放 + ES7210 四麦 TDM | 双向音频已启动 |
| Wi-Fi | Station 模式，DHCP hostname `Xiaozhi-7D94` | 已连接 |
| OTA | `self.upgrade_firmware` 工具 | 当前版本 2.4.2 |
| MCP 工具 | 音量、亮度、主题、截图、预览图、设备/系统状态、重启、Wi-Fi 重配等 | 已注册 |

启动时扫描到的 I2C 设备：`0x18`、`0x34`、`0x40`、`0x51`、`0x5A`、`0x6B`。

## 4. 探测时的运行状态快照（2026-12-13）

- Wi-Fi：SSID `dingbaobao`，信道 5，RSSI -35，IP `192.168.31.251`，网关 `192.168.31.1`；`ping` 正常。
- 网络链路：WebSocket 已连接 `wss://xiaozhi-ai-esp32.zhen-qin.com/xiaozhi/v1/`（version 1），握手耗时约 3.9s。
- 状态机：`starting -> activating -> idle -> connecting -> listening`，即进入待语音交互状态。
- 资源：Assets 分区 8192KB，空闲 21696KB，`srmodels` 加载成功；SRAM free ≈ 89323 B，minimum ≈ 87067 B。
- 周期性日志：每 5 秒打印一次 `Accel: x=0 y=0 z=0`；约每 20 秒打印一次 `SystemInfo: free sram ...`。
- 异常/待验证：加速度计芯片被正确识别，但读数持续为 0，可能是静止状态算法输出、传感器低功耗或读数处理问题，需进一步验证。

## 5. 后续复现检查

```bash
# 查看实时日志
screen /dev/cu.usbmodem101 115200

# 只读查询芯片与 Flash
python3 -m venv .venv
.venv/bin/pip install esptool
.venv/bin/esptool chip-id --port /dev/cu.usbmodem101
.venv/bin/esptool flash-id --port /dev/cu.usbmodem101
```

本次探测使用的 esptool 装在临时目录 `/tmp/esp32-probe-venv`，未向 Flash 写入任何内容，也未改动仓库代码。
