# M681 配置 × DTS 缺口核对（remeizu-6.18）

> 核对对象：`ReMeizu/linux-remeizu` 分支 `remeizu-6.18`（`remeizu.config` 66 行；`mt6755-meizu-m3note.dtsi` / `mt6755-meizu-m681.dts` / `mt6755.dtsi`），以 `0f17ca1`（2026-12-23）为准。
> 本地参考副本：`refs/linux-remeizu/`（已下载的 4 个 DTS/配置 + 相关 Kconfig 片段）。
> 方法：把 DTS 中每个节点的 `compatible` 映射到驱动 Kconfig 符号，再对照 **arm64 `defconfig`（44 KB，大量 =m）× `remeizu.config`（66 行）× Kconfig 默认值** 三者求并集；缺口 = 节点存在但驱动最终不为 `y`，或功能需要但 DTS 没有节点。

---

## 0. 结论摘要

| 类别 | 数量 | 关键项 |
|---|---|---|
| **配置缺口（必须补，影响 L1–L4）** | 4 组 | `PSTORE_CONSOLE`/`PSTORE_PMSG` 未开（ramoops 的 console/pmsg 区域白留）；`DRM_SIMPLEDRM` 未开（`simple-framebuffer` 无绑定）；`DRM_FBDEV_EMULATION`/`FRAMEBUFFER_CONSOLE` 未显式确认；`USB_MUSB_*` 是死配置（实际驱动是 `USB_MTU3`） |
| **配置缺口（功能项，L5+）** | 5 项 | `DRM_PANFROST` 仅 =m；`SND_SOC_MT6797_MT6351` 未开（且 DTS 无 sound 节点）；`TOUCHSCREEN_EDT_FT5X06` 仅 =m（FocalTech 批次）；`MTK_THERMAL` 仅 =m（且无 thermal-zones）；`USB_MTU3_GADGET` 未显式 |
| **DTS 缺口（无节点）** | 12 项 | 充电（BQ24196/SM5414）、音频、Wi-Fi/BT（consys）、modem/ccci、摄像头、SD 卡、热管理、CPU 调频接线、OTG/role-switch、光线/距离/指南针/霍尔、指纹、`stdout-path`/UART pinctrl |
| **DTS/配置不一致与过期注释** | 6 项 | 触摸顶部注释仍写 FocalTech@0x38；`vemc_3v3`/`vio18` 仍是 fixed 占位（PMIC 已有 `mt6351_vemc`/`mt6351_vio18`）；多条 "M5 前无 PMIC" 过期注释；`pwm0` 等 SoC 节点默认 disabled 正常 |
| **已覆盖（核对无误）** | 25+ 项 | 时钟、pinctrl、pwrap/PMIC、regulator、RTC、PMIC keys、keypad、触摸、背光、eMMC、I2C、UART、WDT、MTU3 USB、DRM/DSI/panel、SCPSYS 等见 §1 |

> 一句话：**remeizu.config 覆盖了“能点亮大部分外设”的驱动，但漏掉了让 fbcon 与 ramoops 真正有用的 4 个关键项**；充电/音频/无线在配置和 DTS 两侧都是空白。

---

## 1. 已覆盖核对表（节点 → 驱动 → 最终来源）

| 功能 | DTS 节点 / compatible | 驱动 Kconfig | 由谁打开 |
|---|---|---|---|
| 顶层时钟 | `mediatek,mt6755-topckgen` / `-infrasys` / `-apmixedsys` | `COMMON_CLK_MT6755`、`COMMON_CLK_MT6755_MMSYS` | remeizu.config =y（时钟 Makefile 含 `clk-mt6755-mfg.o`，GPU 用） |
| 引脚/EINT | `mediatek,mt6755-pinctrl` | `PINCTRL_MT6755`、`EINT_MTK` | remeizu.config =y |
| PMIC 总线 | `mediatek,mt6755-pwrap` | `MTK_PMIC_WRAP`（+`MTK_CMDQ` select `MTK_INFRACFG`） | remeizu.config =y |
| PMIC 核心 | `mediatek,mt6351`（`mt6755.dtsi:227`） | `MFD_MT6397` | defconfig =y（fork 复用该符号，无独立 `MFD_MT6351`） |
| PMIC keys | `mediatek,mt6351-keys` | `KEYBOARD_MTK_PMIC` | remeizu.config =y |
| RTC | `mediatek,mt6351-rtc` | `RTC_DRV_MT6397` | remeizu.config =y |
| Regulator | `mediatek,mt6351-regulator` | `REGULATOR_MT6351` | remeizu.config =y |
| 外部 buck | `mediatek,mt6311-regulator` | `REGULATOR_MT6311` | remeizu.config =y |
| LCD 偏压 | `ti,tps65132` | `REGULATOR_TPS65132` | remeizu.config =y |
| 触摸 | `goodix,gt911`（i2c0@0x5d） | `TOUCHSCREEN_GOODIX` | remeizu.config =y（defconfig 原为 =m） |
| 背光 | `pwm-backlight` + `mediatek,mt6755-disp-pwm` | `PWM`、`PWM_MTK_DISP`、`BACKLIGHT_PWM`、`BACKLIGHT_CLASS_DEVICE` | remeizu.config =y |
| 振动 | `regulator-haptic` | `INPUT_REGULATOR_HAPTIC` | remeizu.config =y |
| IMU | `invensense,icm20608d` | `IIO`、`INV_MPU6050_I2C` | remeizu.config =y |
| eMMC | `mediatek,mt6755-mmc` | `MMC`、`MMC_BLOCK`、`MMC_MTK` | remeizu.config =y |
| I2C 控制器 | `mediatek,mt6755-i2c` ×4 | `I2C_MT65XX` | remeizu.config =y |
| 串口 | `mediatek,mt6755-uart` | `SERIAL_8250_MT6577`、`SERIAL_8250_CONSOLE` | remeizu.config =y |
| 看门狗 | `mediatek,mt6755-wdt` | `MEDIATEK_WATCHDOG` | remeizu.config =y |
| 按键矩阵 | `mediatek,mt6779-keypad` | `KEYBOARD_MT6779` | remeizu.config =y |
| 系统定时器 | `mediatek,mt6755-systimer` | `MTK_CPUX_SECURE_TIMER` | remeizu.config =y |
| sysirq | `mediatek,mt6755-sysirq` | `irq-mtk-sysirq.o` 挂在 `ARCH_MEDIATEK` 下，无独立符号 | ARCH_MEDIATEK =y |
| USB 控制器 | `mediatek,mt6755-mtu3`（drivers/usb/mtu3，`mtu3_plat.c` 有 `mt6755` quirk `power_up_ippc_early`） | **`USB_MTU3`** | **defconfig =y**（不是 remeizu.config 里的 `USB_MUSB_*`，见 §2.4） |
| USB PHY | `mediatek,mt6755-tphy` / `mt8173-u3phy`、`usb2port0` | `PHY_MTK_TPHY` | defconfig =y |
| USB gadget | —（configfs） | `USB_GADGET`、`USB_CONFIGFS`、`USB_CONFIGFS_ACM/ECM/NCM/RNDIS/EEM` | USB_GADGET/子功能 defconfig 已有；`USB_CONFIGFS` 由 remeizu.config =y（defconfig 原为 =m） |
| 显示 DRM | `mt6755-disp-mutex/ovl/color/ccorr/aal/gamma/dither/rdma`、`mt6755-dsi` | `DRM`、`DRM_MEDIATEK`、`MTK_MMSYS`、`MTK_CMDQ`、`MTK_CMDQ_MBOX` | remeizu.config =y |
| DSI PHY / 面板 | `mediatek,mt6755-mipi-tx`、`txd,ili9885` | `PHY_MTK_MIPI_DSI`、`DRM_PANEL_ILITEK_ILI9885` | remeizu.config =y（defconfig 无 ILI9885） |
| 电源域 | `mediatek,mt6755-scpsys` / `-power-controller` | `MTK_SCPSYS`、`MTK_SCPSYS_PM_DOMAINS` | **Kconfig 默认 `default ARCH_MEDIATEK`** → 自动 y（未在 remeizu.config，但不是缺口） |
| E-fuse | — | `NVMEM_MTK_EFUSE` | defconfig =y |
| 输入事件 | — | `INPUT_EVDEV` | defconfig =y |
| 调试 | — | `DEBUG_FS` | defconfig =y |
| CPU 调频框架 | （OPP 表未被引用） | `ARM_MEDIATEK_CPUFREQ`、`CPU_FREQ` | defconfig =y（框架在，DTS 没接线，见 §3） |
| CPU idle | — | `ARM_PSCI_CPUIDLE` | defconfig =y |

---

## 2. 配置缺口（需要改 `remeizu.config` 或确认 `.config`）

### 2.1 P0：影响 L1–L4（引导 / 日志 / 屏幕）

| # | 符号 | 现状 | 后果 | 建议 |
|---|---|---|---|---|
| 1 | `CONFIG_PSTORE_CONSOLE` | **未开**。`fs/pstore/Kconfig` 里它只有 `prompt`，**没有 `default y`** | DTS 里的 `console-size = <0x40000>` 不会生效：panic 能存 record，但**看不到普通 console 日志**，ramoops 调试价值大打折扣 | `remeizu.config` 加 `CONFIG_PSTORE_CONSOLE=y` |
| 2 | `CONFIG_PSTORE_PMSG` | **未开**（同样无 `default y`） | `pmsg-size = <0x10000>` 失效，`/dev/pmsg0` 不存在，user space 阶段日志无法留存 | `CONFIG_PSTORE_PMSG=y` |
| 3 | `CONFIG_DRM_SIMPLEDRM` | **未在 defconfig、未在 remeizu.config**；`drivers/gpu/drm/sysfb/Kconfig` 中无 `default` | `framebuffer@9e220000` 的 `simple-framebuffer` 节点**没有驱动绑定**，“靠 LK 留下的帧缓冲直接出 fbcon”这条最稳的显示路径失效（只剩 DRM/DSI 一条未验证的路） | `CONFIG_DRM_SIMPLEDRM=y`（依赖 `DRM && MMU`，arm64 满足） |
| 4 | `CONFIG_DRM_FBDEV_EMULATION`、`CONFIG_FRAMEBUFFER_CONSOLE`、`CONFIG_VT` | 两份配置都**没显式出现**；`FRAMEBUFFER_CONSOLE` 的 `default` 是 `DRM_FBDEV_EMULATION`，`DRM_FBDEV_EMULATION` 在本树 Kconfig 中未见 `default y` | 若 olddefconfig 后落成 `n`，则即使 SIMPLEDRM 绑定了也不会有 fbcon 文字（只能看到 LK logo）；`VT` 为 n 时也没有 tty 控制台 | 显式 `CONFIG_DRM_FBDEV_EMULATION=y`、`CONFIG_FRAMEBUFFER_CONSOLE=y`、`CONFIG_VT=y`，并在 `out/.config` 核对 |
| 5 | `CONFIG_USB_MUSB_HDRC / USB_MUSB_MEDIATEK / USB_MUSB_GADGET` | remeizu.config 里三行 =y | **与硬件不匹配**：M681 节点是 `mediatek,mt6755-mtu3`，驱动在 `drivers/usb/mtu3/`，符号是 `USB_MTU3`（defconfig 已 =y，且 `mtu3_plat.c` 确有 `mt6755` quirk）；`USB_MUSB_MEDIATEK` 还依赖 `NOP_USB_XCEIV`，很可能被 Kconfig 丢弃 | 删掉三行 MUSB 项；显式加 `CONFIG_USB_MTU3=y`（若只做 peripheral 可加 `CONFIG_USB_MTU3_GADGET=y`，需二选一于 choice 内；`USB_MTU3_DUAL_ROLE` 需要 EXTCON） |

### 2.2 P1：影响 L5+ 功能

| # | 符号 | 现状 | 后果 | 建议 |
|---|---|---|---|---|
| 6 | `CONFIG_DRM_PANFROST` | defconfig **=m**，remeizu.config 未改 | `Image` 里没有 Mali-T860 驱动，需要 rootfs 带模块；`GPU 节点`+`MTK_SCPSYS` 都就绪但无消费者 | 需要 GPU 时 `CONFIG_DRM_PANFROST=y`（低优先，先把显示点亮） |
| 7 | `CONFIG_SND_SOC_MT6797_MT6351`（+ `SND_SOC_MT6351`） | remeizu.config 只有 `CONFIG_SND_SOC_MT6797=y`；`SND_SOC_MT6797_MT6351` 未开（它会 `select SND_SOC_MT6351`） | 即使补了 sound 节点也没有可用的卡驱动 | 若做音频：`CONFIG_SND_SOC_MT6797_MT6351=y` 并补 DTS `sound` 节点（先确认 MT6797 机器驱动对 MT6755 是否适用） |
| 8 | `CONFIG_TOUCHSCREEN_EDT_FT5X06` | defconfig **=m**，remeizu.config 未改 | 只覆盖当前 DTS 的 Goodix GT911@0x5d；**dtsi 顶部注释称部分整机是 FocalTech FT5x46@0x38**（`edt-ft5x06` 驱动族） | 遇到 FT 批次时 `CONFIG_TOUCHSCREEN_EDT_FT5X06=y` 并增加对应 DTS 节点（`focaltech,ft5426`） |
| 9 | `CONFIG_MTK_THERMAL` | defconfig **=m**，remeizu.config 未改 | 无热管理；`mt6755.dtsi` 也没有 `thermal-zones` | 后续 `CONFIG_MTK_THERMAL=y` + 补 DTS 热区（过渡源/冷却设备） |
| 10 | `CONFIG_USB_MTU3_GADGET` | 未设置 | 不设置时默认走 `USB_MTU3_DUAL_ROLE`（需 EXTCON），与 DTS 的 `dr_mode = "peripheral"` 不完全一致 | 明确 `USB_MTU3_GADGET=y`（只做设备）或接受 dual-role 默认 |

### 2.3 需要确认但大概率已默认满足

| 符号 | 说明 |
|---|---|
| `CONFIG_MTK_SCPSYS` / `MTK_SCPSYS_PM_DOMAINS` | `drivers/pmdomain/mediatek/Kconfig` 二者均 `default ARCH_MEDIATEK` → y ✓ |
| `CONFIG_MTK_INFRACFG` | 被 `MTK_CMDQ=y`（remeizu.config）和 `MTK_SCPSYS` select ✓ |
| `CONFIG_RESET_CONTROLLER` | 被 `MTK_PMIC_WRAP` 依赖/默认 ✓ |
| `CONFIG_CMA` | cmdline 里要 `cma=64M`，需确认 `out/.config` 里 `CONFIG_CMA=y`（defconfig 有 `CMA_SIZE_MBYTES=32`，说明 CMA 框架在）✓ |
| `CONFIG_FB`、`FB_CORE` | defconfig `CONFIG_FB=y`，`DRM_KMS_HELPER` select `FB_CORE` ✓ |

### 2.4 建议直接追加到 `remeizu.config` 的片段

```ini
# ---- M681 bring-up: L1-L4 required ----
CONFIG_DRM_SIMPLEDRM=y
CONFIG_DRM_FBDEV_EMULATION=y
CONFIG_FRAMEBUFFER_CONSOLE=y
CONFIG_VT=y
CONFIG_PSTORE_CONSOLE=y
CONFIG_PSTORE_PMSG=y
CONFIG_USB_MTU3=y
CONFIG_USB_MTU3_GADGET=y
# USB_MUSB_HDRC / USB_MUSB_MEDIATEK / USB_MUSB_GADGET 删除（与 mtu3 无关）

# ---- L5+ ----
CONFIG_DRM_PANFROST=y
CONFIG_SND_SOC_MT6797_MT6351=y
CONFIG_TOUCHSCREEN_EDT_FT5X06=y
CONFIG_MTK_THERMAL=y
```

> `remeizu.config` 是**片段**不是完整 `.config`：必须 `make defconfig` → `make remeizu.config` → 看 `out/.config`，不要拿这 66 行当全量配置。

### 2.5 冗余/噪声项（不是缺口，但建议清理或注释）

- `CONFIG_ARCH_QCOM`、`PINCTRL_MSM8953`（给 M6 Note 等骁龙机型共用）。
- `REGULATOR_MT6328`、`REGULATOR_MT6353`、`DRM_PANEL_FITIPOWER_FT8716`、`DRM_PANEL_ILITEK_ILI9881C`、`SND_SOC_MT6797`（其他魅族板共用；`MT6797` 是 MT6755 的音频机器驱动依赖，保留）。
- `KEYBOARD_MT6779` 是 **MT6755 keypad 实际使用的驱动**（`keypad@10010000` 的 compatible 就是 `mediatek,mt6779-keypad`），**不要删**。

---

## 3. DTS 缺口（节点/属性）

### 3.1 影响 L1（引导）——必须写进 **boot.img cmdline**，不是 DTS

| 项 | 依据 | 说明 |
|---|---|---|
| `bootopt=64S3,32N2,64N2` | `mt6755.dtsi:93-95` 注释 | 不加 LK 不会按 64 位启动，必须放 boot.img cmdline |
| `maxcpus=2` | `mt6755.dtsi:96-103` 注释 | 首次 SMP bring-up 用 CPU0+CPU1；依赖 `enable-method = "mediatek,mt6755-smp"`（PSCI CPU_ON + 内核侧 SPM MTCMOS 上电） |
| `initrd=0x45000000,0x1000000` | `mt6755.dtsi:102`（dtsi 默认 bootargs） | 用 initrd 时必须给固定地址/大小，否则 initrd 映射不完整 |
| `clk_ignore_unused` | `mt6755.dtsi:103` 注释 | 去掉会 watchdog 重启（暂时必需） |
| `pd_ignore_unused` | `m3note.dtsi:760-765` | 防止 genpd late cleanup 在 scpsys probe 与 mtk-drm bind 之间关掉 DISP MTCMOS |
| `cma=64M` | 同上 | 无 IOMMU，1080×1920×4≈8.3 MiB/缓冲，需连续内存（默认 32M 不够多缓冲） |
| `console=ttyS0,115200n8` / `earlycon=mtk8250,mmio32,0x11002000` | uart0 地址 `0x11002000`（`mt6755.dtsi:586`） | 可选；`stdout-path` 在 DTS 里缺失，串口引脚 pinctrl 也缺失（`uart0` 只有 `status="okay"`，见 `m3note.dtsi:143-145`） |

### 3.2 缺失的外设节点（按 bring-up 优先级）

| 优先级 | 缺失项 | 现状 | 落地要点 |
|---|---|---|---|
| P1 | **充电/电量**（BQ24196 + SM5414） | 无节点、无驱动、无配置 | 参考 3.10 BSP / `ReMeizu/android_kernel_meizu_mt6755`（`wt6755_66_sz_l`）写 IIO/power_supply 驱动 |
| P1 | **真实 PMIC 轨替换 fixed 占位** | `m3note.dtsi:124-140` 仍是 `regulator-fixed`，注释写“No PMIC/regulator driver yet (M5)”；但 `mt6755.dtsi` 已有 `mt6351_vemc`（3.0 V）/`mt6351_vio18`、`mt6351_vldo28`、`mt6351_vibr` 等真实轨 | `vmmc-supply = <&mt6351_vemc>`、`vqmmc-supply = <&mt6351_vio18>`，删掉两个 fixed 占位（或改名避免“3v3 实为 3.0V”的歧义） |
| P2 | **音频** | 无 `sound` 节点、无 codec 链接；只有 `SND_SOC_MT6797=y` | 补 `sound { compatible = "mediatek,mt6797-mt6351"; ... }` 类型节点前，先确认 MT6797 机器驱动对 MT6755 是否适用，再加 `CONFIG_SND_SOC_MT6797_MT6351=y` |
| P2 | **Wi-Fi/BT（CONSYS）** | 仅 `consys-reserved` 保留内存（`m3note.dtsi:72-77`），无节点无驱动 | 主线无 MT6755 consys 驱动，短期用 USB gadget 网络替代 |
| P2 | **SD 卡** | `mmc0` 写死 `no-sd`/`non-removable`；无 `mmc1` 节点、无卡检测 pinctrl | 需要时补 `&mmc1` + CD 引脚 |
| P2 | **热管理** | `mt6755.dtsi` 无 `thermal-zones`、无 `#cooling-cells` | 需补 TS/thermal 节点 + `CONFIG_MTK_THERMAL=y` |
| P2 | **CPU 调频接线** | `cluster0_opp`/`cluster1_opp` 表在（`m3note.dtsi:791-817`），但 CPU 节点未引用 `operating-points-v2` / `clocks` / `clock-names` / `#cooling-cells`；`m3note.dtsi:819-832` r88 注释说明：ARM PLL PCW 写入不锁存，频率停在 LK 的 689/806 MHz，所以主动移除 | 需先解决 PCW 锁存（疑似 secure 保护或 DDS 时序），再重新接线；**不要只加 OPP 引用就测试**（r88 记录会变“comatose phone”） |
| P2 | **OTG / role-switch** | `&ssusb { dr_mode = "peripheral"; maximum-speed = "high-speed"; }`，无 extcon/usb-role-switch | 需要接 U 盘/键盘/Wi-Fi 网卡时再补 |
| P2 | **其余传感器** | 只有 IMU（ICM20608D@i2c1 0x69）；光线/距离/指南针/霍尔无节点 | 从 3.10 DTS/驱动查型号与总线后补 |
| P3 | **摄像头 / 指纹 / modem** | 无 | 明确不做（modem 的 167 MiB 保留内存已回收，见 `m3note.dtsi:56-63`） |
| P3 | **面板/触摸多批次** | 仅 ILI9885 面板 + Goodix GT911；而 dtsi 注释自述：面板有 ILI9885/HX8399/NT35596 多种、触摸有 Goodix GT911 与 FocalTech FT5x46 两种 | 至少准备一份 FocalTech 变体 dts（`focaltech,ft5426`@0x38）或在 bring-up 时按实机改 |
| P3 | `stdout-path` / `uart0` pinctrl | `chosen` 只有空 `bootargs`；`uart0` 无 pinctrl | 可用 cmdline `console`/`earlycon` 绕过；若内核接管串口需补 pinmux |

### 3.3 过期/自相矛盾的 DTS 注释（不阻塞，但会误导）

1. **触摸注释冲突**：`m3note.dtsi:293-328` 顶部仍写 "Touch panel — FocalTech FT5x46 on i2c0 @ 0x38 … live-verified"，而 `m3note.dtsi:336-360` 的 r70 注释明确说 “m681 touch is a GOODIX GT9xx at 0x5d, NOT a FocalTech at 0x38 … 0x38 NAKs even while powered”，实际节点也是 `goodix,gt911`。**顶部整段应删除或改写**。
2. **“No PMIC yet (M5)” 类注释**：`m3note.dtsi:118-123`（eMMC 注释）与 `273-278`、`554-559` 仍称没有 PMIC/i2c 节点，但 `mt6755.dtsi` 里 PMIC、keys、RTC、regulators 都已在且 `&i2c0` 有 tps65132。已过时。
3. **`vemc_3v3` 命名 vs 3.0 V**：`regulator-name = "vemc_3v3"` 但 min/max=3000000；PMIC 侧 `mt6351_vemc` 是 3.0 V。命名误导。
4. **`i2c0` 里 `clock-frequency = <100000>`**：注释说“100 kHz until proven at 400 k”，正常；但 `i2c1/2/3` 没有 `clock-frequency`（默认 100 kHz），与注释一致，不算错。
5. **`memory@40000000` 写死 2 GiB**：靠 LK fixup；3 GB SKU 是否被 LK 更正需实机 `dmesg | grep Memory` 确认。
6. **`mt6755.dtsi` `chosen bootargs` 与实际 cmdline**：dtsi 默认 `maxcpus=2 initrd=... clk_ignore_unused`；`m3note.dtsi:13-20` 注释说 LK 会用 boot.img cmdline 替换——所以真正生效的是 boot.img 的 cmdline，**DTS 里改 bootargs 没用**。

---

## 4. 建议的核对/构建校验流程

```bash
# 1) 生成最终配置并核对关键符号
make O=out ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- defconfig
make O=out ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- remeizu.config
make O=out ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- olddefconfig
grep -E 'CONFIG_(DRM_SIMPLEDRM|DRM_FBDEV_EMULATION|FRAMEBUFFER_CONSOLE|VT|PSTORE_CONSOLE|PSTORE_PMSG|USB_MTU3|USB_MTU3_GADGET|USB_MUSB|DRM_PANFROST|SND_SOC_MT6797_MT6351|TOUCHSCREEN_GOODIX|MTK_SCPSYS|MTK_SCPSYS_PM_DOMAINS|MFD_MT6397|COMMON_CLK_MT6755|PINCTRL_MT6755)=' out/.config

# 2) 编出 Image + DTB 并确认驱动符号进了 vmlinux
make O=out ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- -j"$(nproc)" Image dtbs
grep -E ' (simpledrm|ramoops|goodix|ili9885|mtu3|mtk_scpsys|mt6351)' out/System.map   # 按实际符号名调整

# 3) 反编译 DTB，核对关键节点
out/scripts/dtc/dtc -I dtb -O dts out/arch/arm64/boot/dts/mediatek/mt6755-meizu-m681.dtb | grep -E 'simple-framebuffer|ramoops|goodix|ili9885|mtu3|keypad|mmc@|pmic|rtc'
```

`docs/M681-6.18-bringup-checklist.md` 中的 cmdline 清单已按 §3.1 更新（补 `bootopt`、`maxcpus=2`、`initrd=`，并标注 `clk_ignore_unused`/`pd_ignore_unused`/`cma=64M` 的出处）。

---

## 5. 本次核对的边界与不确定项

- **没有编译**：结论基于源码/Kconfig 文本比对，`defconfig`、`remeizu.config` 与 Kconfig 默认值三者合并后的最终结果必须以 `olddefconfig` 后的 `out/.config` 为准（例如 `DRM_FBDEV_EMULATION`/`FRAMEBUFFER_CONSOLE` 在 Kconfig 文本里未见 `default y`，但不排除被其他符号 select）。
- **fork 自定义 Kconfig 可能漏看**：`MTK_CPUX_SECURE_TIMER`、`MTK_CMDQ_MBOX`、`EINT_MTK`、`MTK_SCPSYS` 的支持范围只看了主 Kconfig；fork 新增的 Kconfig 项未逐目录穷举。
- **README 与 DTS 注释的“时间差”**：README 称该分支“从未上机验证”，但 `m3note.dtsi` 注释大量记录 r59–r95 的实机结论（I2C 上拉/IES、GT911、TPS65132、pcw 不锁存等）。可理解为这些是历史分支的实测、合并进本分支后尚未整体验证；清单按“DTS 描述了实测事实、但本分支仍需自己跑一遍”处理。
- **面板/触摸批次**未实机确认（DTS 同时保留两套说法）。
- **`CONFIG_USB_MTU3_GADGET`** 与 `USB_MTU3_DUAL_ROLE` 是 choice 互斥项；若最终配置里已默认 DUAL_ROLE 且无 EXTCON 报错，再按提示改 GADGET。
