# G2026 — 周期信号测量分析装置

> 面向 10 kHz～500 kHz 周期信号的测量分析装置：**50 Ω 端接 + 8 阶抗混叠 + 2.0 MSPS 采样 +
> 单点 DFT 精化 + LVGL 界面**，在一块底板上完成从模拟前端到屏幕显示的完整链路。

![MCU](https://img.shields.io/badge/MCU-STM32F407VGT6-03234B)
![RTOS](https://img.shields.io/badge/RTOS-FreeRTOS-4479A1)
![GUI](https://img.shields.io/badge/GUI-LVGL%209.5-6C3FC5)
![Lang](https://img.shields.io/badge/Language-C11-00599C)
![Build](https://img.shields.io/badge/Build-CMake%20%2B%20Ninja-064F8C)
![DSP](https://img.shields.io/badge/DSP-CMSIS--DSP-FF6F00)

| 指标 | 要求 | 实测最坏值 | 结论 |
|---|---|---|---|
| 基频误差 | ≤ 1 kHz | **0 Hz** | 满足 |
| 峰峰值误差 | ≤ 5 mV | **1.5 mV** | 满足（余量 3.3×） |
| 有效值误差 | ≤ 5 mV | **0.7 mV** | 满足（余量 7.1×） |
| 频率分辨率 | ≤ 500 Hz | **488.28 Hz** | 满足 |
| 单次测量 | ≤ 2 s | **约 0.25 s** | 满足（余量 8×） |
| 抗干扰 | 1 MHz / 200 mVpp | 带内**仅 2 根谱线** | 满足 |

> 测试口径：官方三组信号 + 11 项边界/组合场景 + 6 点干扰矩阵，共 14+6 项全部 PASS。
> 两项最坏值（ΔVpp 1.5 mV / ΔVrms 0.7 mV）同取自 **T7「u_b 最大档」250.1 mVpp** 那一行。
> 原始记录见 [`test-record/G2026-上板测试单-20261016-v6.xlsx`](test-record/G2026-上板测试单-20261016-v6.xlsx)。

## 技术栈（每条都能点开核对）

| 方向 | 具体技术 | 证据 |
|---|---|---|
| 嵌入式 C / 裸机 | STM32F407VGT6、时钟树 144 MHz（HSE+PLL）、ADC+DMA、TIM8 触发、FSMC、I²C、SPI | [`board_config.h`](firmware/Core/Inc/board_config.h) |
| 实时系统 | FreeRTOS 三任务、优先级设计（UI > Engine）、信号量 / 任务通知 / 1 深 mailbox | [`app_rtos.c`](firmware/Task/Src/app_rtos.c) · [`app_tasks.c`](firmware/Task/Src/app_tasks.c) |
| 数字信号处理 | 4096 点 CFFT（CMSIS-DSP）、BH4 窗、门限找峰、单点 DFT、20 点频标定（顶段加密） | [`op_dsp.c`](firmware/Operation/Src/op_dsp.c) · [`op_peak.c`](firmware/Operation/Src/op_peak.c) |
| 显示与 UI | LVGL 9.5、8080 16 位并口、分块刷新、页面按需建销、触摸中断门控 | [`app_lvgl.c`](firmware/Task/Src/app_lvgl.c) · [`app_ui.c`](firmware/Task/Src/app_ui.c) |
| 模拟电路 | 8 阶无源 LC 巴特沃斯、OPA2197 两级放大、1.65 V 偏置、单点接地 | [`G2026-AFE.png`](hardware/sch/G2026-AFE.png) · [`G2026-INT.png`](hardware/sch/G2026-INT.png) |
| 工程化 | 四层架构、编译期隔离（Operation 禁 HAL/RTOS）、主机侧单测、五道构建门禁 | [`fw.py`](firmware/Tools/fw.py) · [`CMakeLists.txt`](firmware/CMakeLists.txt) |
| 测试与度量 | 官方三式 + 11 项边界 + 6 点干扰矩阵，误差按 RSS 分解 | [`测试单`](test-record/G2026-上板测试单-20261016-v6.xlsx) |

> 这些不是关键词：每行都指向能打开的文件。面试时可从任意一行展开到实现细节与取舍。

## 目录结构

| 位置 | 内容 |
|---|---|
| [`hardware/sch/`](hardware/sch/) | 原理图 PNG：`G2026-AFE.png`（模拟前端，4441×1032）、`G2026-INT.png`（接口/数字，2522×2101） |
| [`firmware/`](firmware/) | 四层固件工程（CubeMX + CMake + FreeRTOS + LVGL）+ 规范手册 `firmware/docs/00~13` |
| [`test-record/`](test-record/) | 上板测试单（官方三式 + T1～T11 + J1～J6 原始记录） |

进门先读：[`firmware/README.md`](firmware/README.md)（分层与构建）→ [`hardware/sch/`](hardware/sch/)（模拟前端与接口原理图）。

## 快速开始（固件）

```bash
python firmware/Tools/fw.py env      # 工具链 / 探针 / 器件体检
python firmware/Tools/fw.py build    # 编译（--clean-first 为零告警口径）
python firmware/Tools/fw.py flash    # J-Link SWD 烧录
python firmware/Tools/fw.py rtt      # RTT 日志
python firmware/Tools/fw.py verify   # 门禁 + 烧录 + 抓标记，退出码即结论
```

不接板也能验证业务逻辑：

```bash
python firmware/Tools/fw.py test     # Operation 层 PC 侧单测
```

## 测试记录与文档说明

- **上板测试单**：[`test-record/G2026-上板测试单-20261016-v6.xlsx`](test-record/G2026-上板测试单-20261016-v6.xlsx)
  —— 两张表：测试矩阵（官方三式 + T1～T11，14 项）、干扰矩阵（J1～J6，6 项），逐项含判据与结论，20/20 PASS。
- **固件规范**：`firmware/docs/00~13` —— 分层规则、构建门禁、日志与测试约定。
- **原理图**：`hardware/sch/` 两张 PNG —— 模拟前端 `G2026-AFE.png`、接口/数字 `G2026-INT.png`。

毕业设计报告、软硬件导读讲义与补测清单不随本仓库公开（`docs/` 已排除，见 `.gitignore`）；
BOM、PCB 审查与结构文档同样未收录。如需报告或复算明细，可通过 Issue 联系。



## 仓库规范

| 文件 | 作用 |
|---|---|
| [`LICENSE`](LICENSE) | 原创代码与文档采用 MIT |
| [`THIRD_PARTY.md`](THIRD_PARTY.md) | ST HAL / CMSIS / FreeRTOS / LVGL / RTT 的许可归属 |
| [`.gitattributes`](.gitattributes) | 行尾统一 LF，PDF/PNG/STL/XLSX 按二进制处理 |

## 许可

原创代码与文档采用 [MIT](LICENSE)。第三方组件（ST HAL、CMSIS、FreeRTOS、LVGL、SEGGER RTT、
字体）版权归各自所有者，详见 [`THIRD_PARTY.md`](THIRD_PARTY.md)。
