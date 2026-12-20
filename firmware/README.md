# G2026 固件 —— STM32F407VGT6 四层工程

CubeMX 直生成 + GCC/Ninja + J-Link SWD + SEGGER RTT。四层分层把业务逻辑从硬件里切出来，
纯计算部分能在 PC 上编译单测，不用烧板。

## 1. 上手

```bash
python Tools/fw.py env       # 体检：工具链 / 探针 / 器件
python Tools/fw.py build     # 编译（--clean-first 才是"零告警"口径）
python Tools/fw.py flash     # J-Link SWD 烧录
python Tools/fw.py rtt       # 看日志
python Tools/fw.py verify    # 门禁 → 烧录 → 抓标记，退出码即结论
python Tools/fw.py test      # PC 侧单测，不接板
```

`verify` 的退出码：`0` = 看到 `[BOOT_OK]`；`1` = 固件报 `[BOOT_FAIL]`；
`2` = 超时（探针没插也会这样，先跑 `env`）。

## 2. 四层

```
Task/        调度：只管"什么时候做"          ← FreeRTOS API 只在这层
  ↓  只能向下调
Operation/   业务：吃数字吐数字               ← 禁 HAL、禁 FreeRTOS ⇒ 电脑上可编译可单测
  ↓
Device/      设备：怎么操作一个硬件           ← 唯一直接调 HAL 的层
  ↓
Core/ + Drivers/   CubeMX 生成物 + ST HAL / CMSIS

Common/      横切：日志接口（谁都能用，但它自己零依赖）
```

分层靠编译器保证，不靠自觉：

| 规矩 | 违规时你会看到 |
|---|---|
| `Operation/` 不碰硬件 | `fatal error: stm32f4xx_hal.h: No such file or directory` |
| 同上（防绕过） | `undefined reference to 'vTaskDelay'` |
| 只上层调下层 | 靠 review（CMake 管不到目标级） |

## 3. 目录

| 路径 | 内容 |
|---|---|
| `Task/` | 调度 + 组合根 `app.c`（全工程唯一允许跨层的地方） |
| `Operation/` | 业务纯逻辑 —— 放这里才有 PC 单测 |
| `Device/` | 板级驱动 + 中断回调 + 故障取证 |
| `Common/` | 横切零依赖：日志接口 |
| `Test/` | PC 侧单测（host 编译，不参与固件） |
| `Tools/` | 工具链与门禁脚本 |
| `docs/` | 工程规范 `00`~`13` |
| `Core/Inc/board_config.h` | 板级事实唯一来源（引脚 / 时钟 / 器件名） |
| `project_config.h` | 应用参数（周期 / 阈值 / 开关） |
| `Core/` 其余 · `Drivers/` · `Middlewares/Third_Party/` | CubeMX 生成物，只在 USER CODE 区内改 |

加外设 / 加模块的清单见 [`docs/10`](docs/10_新增模块Checklist.md)。

## 4. 工具链

| 环节 | 用什么 | 入口 |
|---|---|---|
| 编译 | `arm-none-eabi-gcc` 15.2.1 | `fw.py build` |
| 构建 | CMake 4.3.1 + Ninja 1.13.2 | `CMakePresets.json` |
| 烧录 | J-Link SWD 4 MHz（`STM32F407VG`） | `fw.py flash` |
| 日志 | SEGGER RTT 通道 0 | `fw.py rtt` |
| 调试 | `JLinkGDBServerCL` + `arm-none-eabi-gdb` | `fw.py gdb` |

预设：`Debug`（-Og -g3）/ `Release`（-Os -g0）/ `RelWithDebInfo`（-O2 -g3）。
操作细节与踩坑见 [`docs/11`](docs/11_构建烧录调试.md)。

## 5. 门禁

| 门禁 | 命令 | 拦什么 |
|---|---|---|
| 零告警 | `fw.py build --clean-first` | warning + error 必须为 0 |
| 体积预算 | `fw.py sizecheck` | Flash / RAM 超上限 |
| 配置对账 | `fw.py lint` | `.ioc` 与 `board_config.h` 的矛盾 |
| 文档死链 | `fw.py doccheck` | 短引用 `docs/01` 指向不存在的文件 |

⚠️ 回答"固件多大"要跑 `fw.py size` —— `arm-none-eabi-size` 的三列不是占用。

## 6. 已验证

| 项 | 状态 |
|---|---|
| 四预设 `--clean-first` 零告警 · 产出 elf/bin/hex | ✅ |
| 四条门禁 + 12 条负向用例自检 | ✅ |
| PC 侧单测 5 个用例（blink / cal / flash / meas / render） | ✅ |
| 分层违规 → 编译 / 链接期失败 | ✅ 实测 |
| 烧录 + RTT + `[BOOT_OK]` 标记 | ✅ 上板 |
| SPI1 + W25Q128 JEDEC ID `0xEF18` | ✅ 上板 |
| 系统时钟 144 MHz（2 MSPS 要求 ADCCLK=36 MHz） | ✅ 上板 |
| RTC 设置 + 走时 | ✅ 上板 |
| TF 卡 / USB / 按键 | 已移除（SDIO、USB_OTG_FS 已摘除，PA0 无消费者） |

⚠️ **"符号入库"不等于"能跑"** —— `nm` 只能证明代码编进去了，Flash 能不能读 ID 必须上板。

## 7. 文档

规范分两层：骨架（≤110 行）+ 细则，细则在 `docs/`：

| 我想… | 看 |
|---|---|
| 代码该放哪层 | [`docs/01`](docs/01_工程分层架构.md) |
| 新增模块 / 外设 | [`docs/10`](docs/10_新增模块Checklist.md) |
| 构建 / 烧录 / 崩溃定位 | [`docs/11`](docs/11_构建烧录调试.md) |
| 某个操作能不能做 | [`docs/12`](docs/12_安全边界.md) |

代码注释里的 `docs/01`、`hardware/68` 是**本地设计文档编号**（未随仓库公开），在 GitHub
上点不开；本仓库公开的只有 `firmware/docs/00`~`13` 这套工程规范。
