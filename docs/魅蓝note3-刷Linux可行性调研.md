# 魅蓝 Note3（Meizu M3 Note）刷 Linux 可行性调研

> 调研时间：2026-12-31；信息来源：魅族官方 GitHub（meizuosc）、ReMeizu 社区仓库、postmarketOS Wiki、mtk-mainline（GitLab）、LKML/arm-soc 补丁记录。

## 0. 结论速览

| 路线 | 能否直接刷 | 现状 |
|---|---|---|
| 官方/社区 **Android**（LineageOS 20，Linux 4.9 下游内核） | 可尝试，M681 已有可开机到桌面的报告 | Wi-Fi/BT、主摄、音频、modem、RTC 不可用；L681 未验证；无正式发布包 |
| **主线 Linux（mainline）** | ❌ 不能直接刷 | SoC（MT6755）在主线只有早期基础支持；有第三方 6.18 实验性 DTS，但**从未在真机启动过**，无充电/音频/摄像头/modem/WiFi/蓝牙/RTC，无 CPU 调频 |
| **postmarketOS** | ❌ 不能 | 设备页标记 `booting = no`、`packaged = no`；无可用安装包 |
| **自己 bring-up 主线** | ⚠️ 可行但工作量大 | 有现成起点：`ReMeizu/linux-remeizu` 的 `remeizu-6.18` 分支已含 `mt6755-meizu-m681/l681` 设备树与 MT6755 时钟/串口等驱动，属于“能编译、未上机”的阶段 |

一句话：**“刷入 Linux”在技术上不是零基础**——主线 SoC 支持和机型 DTS 草稿都已经存在，但没有任何一条主线路线达到“可日常使用/可启动”的验证状态；目前唯一在真机上跑通过的非 Flyme 系统是 Android 13（LineageOS 20）配 Linux 4.9 下游内核。

---

## 1. 设备信息

| 项目 | 参数 |
|---|---|
| 发布时间 | 2016-04-06 发布，2016-04-11 上市，2016-11 停产 |
| 型号 / 代号 | M681Q（全网通公开版）、M681C（全网通电信版）、M681M（移动版）、M681H（国际版）；另一硬件版本 L681Q/C/M/H；项目代号 m91 |
| SoC | MediaTek Helio P10（MT6755 / MT6755M），28 nm，8×Cortex-A53（4×1.8 GHz + 4×1.0 GHz） |
| GPU | ARM Mali-T860 MP2 |
| 内存 / 存储 | 2 GB+16 GB / 3 GB+32 GB（LPDDR3 + eMMC）；microSD 最大 128 GB |
| 屏幕 | 5.5" LTPS，1920×1080，GFF 全贴合，450 nit |
| 触摸 / 显示驱动（下游） | Goodix GT9xx 或 FocalTech FT5436；面板 ILI9885 / HX8399 / NT35596（不同批次） |
| 摄像头 | 后 1300 万（PDAF）+ 前 500 万 |
| 电池 / 充电 | 4100 mAh 不可拆；充电芯片 BQ24196、电量计/充电管理 SM5414（M681） |
| 连接 | 双频 Wi-Fi 802.11 a/b/g/n（MT6755 CONSYS）、BT 4.0、GPS/GLONASS、Micro-USB 2.0（OTG）、3.5 mm |
| 传感器 | 重力、光线、距离、陀螺仪、电子罗盘、霍尔、指纹（mTouch 2.1，前置电容） |
| 按键 | 音量±、电源、mBack Home 键（矩阵按键） |
| 出厂系统 | Flyme 5.1（Android 5.1），可升 Flyme 6 |
| 分区/启动 | MediaTek LK（Little Kernel）+ fastboot；SP Flash Tool 线刷；类原生刷机一般靠 mtkclient 解锁并刷 TWRP |

> 注意：**M681 与 L681 是两套硬件版本**，板级文件、设备树、modem 固件不可互换；刷机前必须确认自己机器是 M681 还是 L681（SN 前缀 / `fastboot getvar` / 主板丝印）。社区 LineageOS 20 包仅面向 M681。

---

## 2. 内核源码现状

### 2.1 官方开源（下游 BSP，Linux 3.10.72）

| 仓库 | 适用 | 说明 |
|---|---|---|
| `github.com/meizuosc/m681` | 国内版 M681（Q/C/M） | Makefile：`VERSION=3 PATCHLEVEL=10 SUBLEVEL=72`；2 次提交，最后更新 2016-09-23；`m3note_defconfig`，`ARCH=arm64 CROSS_COMPILE=aarch64-linux-android-` |
| `github.com/meizuosc/m681-intl` | 国际版 M681H | `m3note_intl_defconfig`，同一时间更新 |

- 这是联发科 Android BSP 风格的下游树（LK + Android 5.1/Flyme），**不是 mainline**，但 GPLv2 完整可编译，是提取时钟、PMIC、显示、触摸、充电等寄存器/引脚信息的主要来源。
- 魅族还公开过 FlymeOS 的 manifest（Android 5.1 / 7.1 分支），社区有 `ReMeizu/android_kernel_meizu_l681`（3.10.72，CM-14.1 分支）与 `xiaocheng20/kernel_meizu_m3note` 等镜像仓库。

### 2.2 社区上移（Android 13 用，Linux 4.9）

- `ReMeizu/android_kernel_meizu_mt6755`（`lineage-20.0`）：基于联发科 ALPS 4.9 树并入 MT6755 平台/板级代码，一套内核支持 M681（`wt6755_66_sz_l`）与 L681（`hq6755_66_b1a_l`）。
- 2026-10-16 的 README 状态（M681）：Android 13 可启动到桌面；USB/ADB、CPU 调频、显示、旋转、19 个传感器、振动、充电、前摄探测可用；**Wi-Fi/BT（连接性稳压器未配置）、主摄（I2C2 启动时被跳过）、音频（无 sound card）、modem、RTC 不可用**；L681 未测。
- `ReMeizu/android_device_meizu_m3note` / `android_device_meizu_m681` 状态页同样注明：**“Do not flash builds of this branch yet”**（预编译内核缺 SM5414/BQ24196 充电芯片驱动），OTA 包未在真机验证，SELinux permissive。
- `remeizu-releases` 目前**没有** m3note 的发布 tag。

### 2.3 主线内核（mainline）

**SoC 侧：**
- MT6755 基础支持 2016 年已进入主线（Mars Cheng，`arm64: dts: mediatek: add mt6755 support`，Linux 4.8 周期合入），主线有 `mt6755.dtsi` 和 `mt6755-evb.dts`，此后持续有小修。
- postmarketOS Wiki 的 MT6755 页面：`mainline = yes`，但状态只是 `cpu=P / uart=P / storage=N / usb=N / display=N`；社区主线化仓库 `gitlab.com/mtk-mainline/mt6755/linux` 目前仅支持 **Nokia 3.1** 一款设备。
- 同为 MT6755 的 Sony Xperia XA / XA Ultra 在 pmOS 里也是“下游 3.18 内核”，没有主线化。

**机型侧（关键发现）：**
- 主线（torvalds）**没有**魅蓝 note3 的板级 DTS。
- 但社区仓库 `ReMeizu/linux-remeizu`（`remeizu-6.18` 分支，Linux 6.18.54）已包含：
  - `arch/arm64/boot/dts/mediatek/mt6755-meizu-m681.dts`、`mt6755-meizu-l681.dts`、公共 `mt6755-meizu-m3note.dtsi`（约 29 KB）；
  - 最近的提交（2026-10-29）：“merge m681-r95 display/GPU/PM-domains/USB/MMC/board drivers into Linux 6.18.54”；2026-10-08 的提交加入 MT6755 时钟驱动（topckgen / apmixedsys / infrasys）。
- 该分支 README 明确：**“This is an experimental port. No image built from this branch has been tested on a phone yet.”**（尚无任何镜像在手机测试过）；显示驱动只对 M5c / MX6 有初版且未完成；modem、摄像头、suspend 未做。

**m3note.dtsi 当前描述的内容（据文件内容整理）：**
- 已较完整：`simple-framebuffer`（LK 留下的 1080×1920 logo 帧缓冲，走 simpledrm/fbcon）、DSI0 + ILI9885 面板 + OVL 180° 旋转、pwm-backlight、LED 偏压 TPS65132、Goodix GT911 触摸（I2C0）、按键矩阵、eMMC（`mmc0`，仅 high-speed，8 线）、USB 2.0 设备模式（`ssusb` peripheral）、I2C 1/2/3、ICM20608 传感器、regulator-haptic 振动、MT6311 VDVFS。
- 仅占位/未完成：CPU OPP 表存在但 CPU 节点未引用（ARM PLL PCW 写不生效，频率停在 LK 设的 689/806 MHz）；PMIC 仅修正中断引脚，`vemc_3v3`/`vio18` 仍是固定 regulator 占位；**无充电、无音频、无摄像头、无 modem、无 Wi-Fi/BT（consys）、无 RTC、无 SD 卡**；无 `stdout-path`（UART0 仅 `status=okay`）。

### 2.4 postmarketOS

- 设备页 `Meizu M3 Note (meizu-l681)`：`booting = no`、`packaged = no`，原始系统 Android 5.1，唯一贡献者，2025-05 后无人维护。
- 无 `pmbootstrap` 可用的设备包，主线化重心在 MT6755 SoC 仓库而非魅族板级。

---

## 3. 判断：能不能给魅蓝 Note3 刷入 Linux？

### 3.1 严格意义的“Linux 系统”（原生用户空间，非 Android）

**现阶段不能做成开箱即用，但具备自己动手的完整原料：**

- ✅ 硬件资料齐全：官方 3.10.72 BSP 源码 + 社区 4.9 内核 + 4.9/6.18 两套设备树 + 社区对 M681 的引脚/电源/显示逆向结论。
- ✅ 启动链路可行：MTK LK 支持 fastboot；社区已有 `mtkclient` 解锁 + TWRP 的成熟用法；主线 DTS 用 LK 留下的 framebuffer，理论上 fastboot boot 自定义 Image 即可点亮 fbcon。
- ⚠️ 但主线 6.18 分支**从未上机**，且缺 CPU 调频、充电、电源管理（suspend）、音频、modem、Wi-Fi/BT、摄像头、RTC；即便引导成功，也只是“串口/fbcon + 触摸 + eMMC”的开发板级可用度。
- ❌ postmarketOS 没有可安装的包；mtk-mainline 的 MT6755 主线化只覆盖 Nokia 3.1，存储/USB/显示都未打通。

### 3.2 现实可用的“Linux 手机”路线（Android 用户空间）

- LineageOS 20 / Android 13（Linux 4.9 下游内核）已在 M681 上被报告“能开机到桌面”，但缺 Wi-Fi/BT、音频、主摄、modem、RTC，且官方设备树写着暂勿刷入、无 release 包，属于**开发中、仅适合能自救的折腾党**。
- 若只想要“去 Flyme 的可用系统”，这是当前唯一走得通的路，但离“日常主力机”仍有明显差距。

### 3.3 关键障碍与风险

1. **型号必须匹配**：M681 / L681 硬件不同，设备树、modem、充电 IC、boot 镜像都不同，刷错直接黑屏/砖。
2. **解锁与刷机**：魅族 MTK 机型一般需要 `mtkclient`（BROM 漏洞）或工程方式解锁；解锁清数据；需先备份分区（尤其 `proinfo`、`nvram`、`modem`、指纹校准数据）。
3. **无官方主线 DTS**：`meizu,m681` 兼容字符串未进内核，需要走 `ReMeizu/linux-remeizu` 分支或自行整理补丁；上游化需要把 SoC 驱动（时钟、pinctrl、PMIC、MMC、USB、DSI）都补齐，是数个季度的社区工作量。
4. **调试手段**：无 `stdout-path`，建议先依赖 `ramoops`（DTS 已预留 0xe0000 区域）+ pstore，或改 `bootargs` 加 `earlycon` 走 UART0；并准备 `fastboot boot` 临时引导，避免直接刷 boot 分区。
5. **充电/电源管理缺失**：主线路线下电池与充电未接，长时间开发需用外部供电/留意电量；不解决充电 IC（BQ24196/SM5414）无法作为日常机。
6. **GPU**：Mali-T860 属 Midgard，主线可用 Panfrost；但需要显示子系统（MTK DSI/OVL）先通，`linux-remeizu` 的 Android 分支持续在补 GPU/显示。

---

## 4. 建议的推进顺序（如果要自己干）

1. **确认型号**：`adb shell getprop ro.product.device`、`fastboot getvar all`，或看 SN 前缀（91Q/91C/91H 为 M681，L681 为另一套）。
2. **备份**：用 mtkclient / TWRP 备份 `boot`、`system`、`vendor`、`proinfo`、`nvram`、`modem` 等全分区。
3. **第一步验证（零风险）**：拉 `ReMeizu/linux-remeizu` 的 `remeizu-6.18`，按 README 用 `aarch64-linux-gnu-` 编译 `Image` + `mt6755-meizu-m681.dtb`，整理成 LK 可引导的 Android boot 镜像，用 `fastboot boot` 临时引导，观察 ramoops / fbcon 是否出图；不要先动 boot 分区。
4. **短期可玩**：同步 `ReMeizu/android_kernel_meizu_mt6755` + `android_device_meizu_m3note`，自编译 LineageOS 20（M681），对照 README 补充电驱动（SM5414/BQ24196）与 I2C2。
5. **中期目标（纯 Linux）**：在 6.18 分支上补 CPU OPP/PLL 调频、PMIC 调节器、充电、USB gadget、Wi-Fi/BT；再考虑 postmarketOS 风格 rootfs（busybox + phosh/Phosh 或 Xfce）。
6. **长期**：把 `mt6755-meizu-m3note.dtsi` 与 MT6755 时钟/显示/DSI 驱动整理后向 linux-mediatek 上游投稿。

---

## 5. 参考链接

- 官方源码：https://github.com/meizuosc/m681 （国内版，3.10.72）、https://github.com/meizuosc/m681-intl （国际版）
- 社区内核（4.9，Android 13）：https://github.com/ReMeizu/android_kernel_meizu_mt6755
- 社区内核（3.10，L681）：https://github.com/ReMeizu/android_kernel_meizu_l681
- 社区设备树（Android）：https://github.com/ReMeizu/android_device_meizu_m3note 、https://github.com/ReMeizu/android_device_meizu_m681
- 社区主线内核（6.18）：https://github.com/ReMeizu/linux-remeizu/tree/remeizu-6.18
  - 机型 DTS：`arch/arm64/boot/dts/mediatek/mt6755-meizu-m681.dts`、`mt6755-meizu-m3note.dtsi`
- 发布包（暂无 m3note）：https://github.com/ReMeizu/remeizu-releases
- postmarketOS：https://wiki.postmarketos.org/wiki/Meizu_M3_Note_(meizu-l681) 、https://wiki.postmarketos.org/wiki/MediaTek_Helio_P10_(MT6755)
- MT6755 主线化仓库：https://gitlab.com/mtk-mainline/mt6755/linux
- 主线 MT6755 补丁记录：https://lore.kernel.org/linux-mediatek/5768233B.8080109@gmail.com/
- 参数页：https://detail.zol.com.cn/param_copy_1140876_blue_1_0_750.html 、https://reameizu.com?p=4327/

## 6. 未能确认/待核实

- `linux-remeizu` 6.18 分支的 `m681` DTS 是否曾有任何一次真机引导日志（README 与提交信息均称未上机）。
- 主线 6.18 分支是否包含 `mt6755` 的 pinctrl/PMIC 完整驱动（README 称有引脚控制与时钟；PMIC 仅见 MT6351/MT6311 相关节点）。
- M681 与 L681 的具体外观/SN 区分规则以实机 `getvar` 为准；本报告未取得实机验证。
- 魅蓝 note3 是否所有批次都可用 mtkclient BROM 漏洞解锁（取决于 BootROM 版本），需实机测试。
- postmarketOS 设备页最新编辑时间（最近修订 2025-05），当前状态可能略有出入。
