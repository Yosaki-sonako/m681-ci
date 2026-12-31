# 用 GitHub Actions 远程编译 M681 的 Linux：Armbian 与 Arch Linux ARM 可行性评估

> 评估时间：2026-12-31。背景：本地电脑性能不足、无法承担内核编译；希望把编译放到 GitHub Actions，并考虑选 Armbian 或 Arch Linux ARM（ALARM）作为系统。配套文件：`ci/configs/m681.fragment`（首次引导配置片段）、`docs/M681-config-dts-gap.md`、`docs/M681-6.18-bringup-checklist.md`。

## 0. 一句话结论

**可以。** GitHub Actions 完全能当远程编译机（公开仓库标准 runner：4 核 / 16 GB / 14 GB SSD，免费不限量，单 job 最长 6 小时），编 `Image` + DTB 这类精简内核配置通常十几到几十分钟；本地只保留 `fastboot boot` / `fastboot flash` 和取日志，对电脑性能几乎没有要求。

但必须先分清两件事：**Armbian 和 Arch Linux ARM 都没有魅蓝 Note3（M681）的设备支持**，也都不提供这台手机的引导链（手机走 LK + fastboot 的 Android boot 镜像，没有 U-Boot）。在这台机器上它们只能当“aarch64 用户空间 rootfs”用；**内核和 boot 镜像仍要用 `remeizu-6.18` 自己编**。两者相比，**ALARM 更省事（下载现成 rootfs 即可），Armbian 只建议取 rootfs、且步骤更重**。

---

## 1. GitHub Actions 当编译机：能力、限制、费用

### 1.1 托管 runner 规格与费用（截至 2026-12）

| 仓库类型 | 标签 | CPU | 内存 | SSD | 说明 |
|---|---|---|---|---|---|
| 公开仓库 | `ubuntu-latest` / `ubuntu-24.04` | 4 核 | 16 GB | 14 GB | 免费、不限量 |
| 公开仓库 | `ubuntu-24.04-arm`（arm64） | 4 核 | 16 GB | 14 GB | 公开仓库同样免费，可做原生 ARM 构建 |
| 私有仓库 | `ubuntu-24.04` | 2 核 | 8 GB | 14 GB | Free 计划每月 2,000 分钟，超出按分钟计费 |
| 私有仓库 | `ubuntu-24.04-arm` | 2 核 | 8 GB | 14 GB | 同上，arm64 费率略低 |
| 两者 | `ubuntu-slim` | 1 核 | 5 GB | 14 GB | 容器、非特权、单 job 15 分钟，不适合编译内核 |

- 关键限制：单个 job 最长 **6 小时**；workflow run 最长 35 天；矩阵最多 256 个 job；workflow 文件 ≤ 500 KB。
- 存储与产物：Free 计划 Actions 产物存储 **500 MB**、缓存约 10 GB；**GitHub Release 单个文件上传上限 2 GiB**。所以 `.img` / rootfs 这类大文件应传 **Release**，不要塞进 artifact。
- 磁盘 14 GB 是**扣除预装软件之后**才算的，镜像自带 Android SDK、.NET SDK 等，实际可用空间少得多，构建前要先清理并 `df -h` 确认。
- 公开仓库对“标准 runner”免费且不限量；私有仓库 2,000 分钟/月（2 核 8 GB）编这一个内核也够用，只是更慢、要算分钟数。

### 1.2 编我们的内核要多久、要多少空间

- 只编 `Image` + `dtbs`（只构建 `=y` 的内置驱动，不编 `=m` 模块）时，4 核 / 16 GB 下估计 **10–25 分钟**（估算，未实测；比全量 Ubuntu 内核快得多）。**不建议**在 CI 里开 `CONFIG_DEBUG_INFO`、`DEBUG_INFO_BTF`（需 pahole）、LTO 或 `allmodconfig`，会显著推高时间和磁盘。
- 源码浅克隆 `git clone --depth=1 -b remeizu-6.18`：`linux-remeizu` 仓库约 4.6 GiB（GitHub API size ≈ 4,872,076 KB），完整历史会拖慢克隆和占磁盘；浅克隆后源码约 1.5 GB 量级，构建输出数 GB，14 GB 盘需要先腾空间但够用。
- 工具链：`sudo apt-get install gcc-aarch64-linux-gnu bc bison flex libssl-dev libelf-dev cpio kmod ccache`，用 `ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu-` 交叉编译即可，不需要 arm64 runner。`remeizu` 的记录构建用的是 GCC 9.4（commit `9a1fe1954`，2026-09-29），Ubuntu 24.04 自带 GCC 13；若遇到编译错误，退回 `ubuntu-22.04` 或改用 `LLVM=1`。
- 想加速可在 `.github/workflows` 里挂 `actions/cache` 缓存 `ccache`（10 GB 上限），但首次构建没用，命中率一般 60%–70%。

### 1.3 Actions 不能替你做的事

- **不能接真机**：没有 USB 直通，`fastboot boot` / 取 ramoops / 看屏幕都必须在本机做。Actions 负责“产出 `Image.gz-dtb` / `boot.img` / rootfs”，本机负责“刷进去、看结果”。
- 不是“云主机”，不要把 Actions 用于与仓库无关的通用计算（违反 GitHub Actions 使用条款）；把构建脚本放进项目仓库、用来构建本项目产物是正常用法。

---

## 2. Armbian：能做什么、不能做什么

### 2.1 它是什么

Armbian = Debian/Ubuntu 系的 ARM 发行版 + 构建框架（`armbian/build`）。框架按 **board config**（`config/boards/<board>.<status>`）和 **family config**（`config/sources/families/<family>.conf`）组装内核、U-Boot、rootfs 和可启动镜像；官方只面向 SBC / 盒子，**不支持手机**。

### 2.2 对 M681 的结论

- 官方仓库**没有**魅族或 MT6755 手机的 board / family，**没有现成 `BOARD=` 可用**；Armbian 的启动模型依赖 U-Boot + boot script，而 M681 是 LK + fastboot 的 Android boot 镜像，**整条 Armbian 镜像链路走不通**。
- 理论上可以按“新增板卡”自建 `config/boards/m681.wip` + `config/sources/families/mt6755.conf`，但这要求内核、U-Boot、设备树都由框架接管；当前 M681 的主线内核尚在 bring-up（见前几份文档），这样做投入大、收益低，**不建议**。

### 2.3 如果只是想要 Armbian 的 rootfs：可以，但重

- 框架有独立的 `rootfs` 命令，只产出所选 release 与架构的压缩 userspace 缓存、不组装镜像：`./compile.sh rootfs BOARD=<任意 arm64 板> BRANCH=current RELEASE=<trixie|noble|...> BUILD_MINIMAL=yes`。rootfs 按 release × 架构生成，与具体板子无关（所以 `BOARD` 选一个 aarch64 板只是为了让框架走 arm64 路径）。
- 在 Actions 里跑：`armbian/build` 官方带 composite action（`uses: armbian/build@main`，主要输入 `armbian_token`（必填）、`armbian_target`（默认 `kernel`，可选 `build`）、`armbian_board`（默认 `uefi-x86`）、`armbian_release`（默认 `noble`）、`armbian_kernel_branch`（默认 `current`）、`armbian_config_name`，并会自动把 `custom/userpatches/` 合并进 `build/userpatches/`，产物默认发到 Release）。**注意**：action 的 `armbian_target` 只是原样传给 `./compile.sh <target> ...`，但 action 的签名与上传步骤默认扫描 `build/output/images/`；而 `rootfs` 命令的产物不在该目录，所以**不建议直接用官方 action 跑 rootfs**——要只出 rootfs，需在自己的 workflow 里 checkout `armbian/build` 后直接执行 `./compile.sh rootfs ...`。
- 代价与坑：框架依赖 Docker / chroot / qemu-user，x86 runner 上构建 arm64 rootfs 更慢更耗磁盘；产物默认带 Armbian 自己的 `/boot/armbianEnv.txt`、first-login、`armbian-config` 等 U-Boot 时代假设，在 M681 上要绕开；我们不需要它的内核和 U-Boot，等于只用它的 apt 用户空间。
- **结论**：可以把 Armbian rootfs 当备选，但不作为第一选择；如果只是想要 Debian 用户空间，直接用 Debian/Ubuntu 的 arm64 rootfs 或等以后有 U-Boot 再说。

---

## 3. Arch Linux ARM（ALARM）：更简单的 rootfs 路线

### 3.1 它提供什么

- 通用 aarch64 rootfs：`http://os.archlinuxarm.org/os/ArchLinuxARM-aarch64-latest.tar.gz`（镜像站显示 2026-08 时约 **791 MiB**，2026-01 时约 939 MiB；解压后约 2–3 GB）。官方说明：这是给“熟悉自己系统、能自行设置引导”的开发者用的通用根文件系统，**不是设备镜像**。
- 默认配置：base 组 + 内核固件与工具、openssh、haveged；root 密码 `root`；用户 `alarm`/`alarm`；sshd、systemd-networkd（eth0/en*）、systemd-resolved、systemd-timesyncd 已配；首次启动后执行 `pacman-key --init` 与 `pacman-key --populate archlinuxarm`。
- 解压要用 root + `bsdtar -xpf` 以保留 xattr/ACL（`libarchive-tools` 提供）。
- 自带 `linux-aarch64` 内核（EFI stub 的 `Image`、`Image.gz`、`/boot/dtbs`）**对 M681 不适用**，不要用它；将我们编译的 `Image.gz` + `mt6755-meizu-m681.dtb` 打进自己的 boot 镜像。

### 3.2 用 ALARM rootfs 跑在 M681 上需要做的

1. 下载并解压 rootfs（Actions 里 5–10 分钟量级，不需要编译）。
2. 放入我们内核的模块：把 `modules_install` 产物放进 `usr/lib/modules/<内核 release>/`（若只做内置驱动可暂时不需要模块）。
3. 准备 initramfs 或直接由内核挂 rootfs（需要 eMMC 分区、`root=` 与分区布局；这些属于 bring-up 的 L5，不是 rootfs 的事）。
4. rootfs 内小改：`/etc/fstab`、串口 `ttyS0` 的 getty（`systemctl enable serial-getty@ttyS0`，方便没有屏幕时登录）、网络改用 USB gadget（ALARM 默认的 eth0 DHCP 用不上）、首次开机跑 `pacman-key --init && pacman-key --populate archlinuxarm`。
5. 如果需要 `pacman -Syu`，注意别让 `linux-aarch64` 包覆盖 `/boot`；我们的内核在 boot 分区、与 rootfs 分离，保持 `Image.gz-dtb` 独立即可。
6. 前置条件：**先打通 L5（eMMC 可读 + rootfs 可挂）**。在那之前，上机只带 busybox / 最小 initramfs 验证 L1–L4，不要急着装 rootfs。

### 3.3 结论

两个候选里 **ALARM 是更省事的那条**：Actions 里只需要下载、解压、注入模块/配置、重新打包，几乎不占构建时间和磁盘；代价是要手工处理引导、fstab、串口与包管理。适合“先有 rootfs、能进 shell 再慢慢补”。

---

## 4. 推荐架构：小仓库 + 两条 workflow

不要把整个 4.6 GiB 内核仓库推到 GitHub。建一个**公开小仓库**（公开仓库的 Actions 标准 runner 才免费不限量；私有仓库 2,000 分钟/月、2 核 8 GB 会慢一倍以上），构建时再浅克隆内核源码：

```
m681-ci/
├─ .github/workflows/build-kernel.yml      # 编 Image / DTB / System.map
├─ .github/workflows/build-rootfs-alarm.yml# 下载 ALARM + 注入模块/配置，打成 tar 或镜像
├─ configs/m681.fragment                   # 首次引导配置片段（本仓库 ci/configs/ 已备）
└─ README.md
```

- 把原厂 `boot.img`、`proinfo`、分区表等**专有文件留在本地**，不要提交公开仓库；`boot.img` 的 base / offset / pagesize / cmdline 可放仓库 Variables 或在触发时填 `workflow_dispatch` 输入。
- 触发方式用 `workflow_dispatch`（手动），加 `paths` 过滤，避免“改一点推一点”白跑。
- workflow 里设置 `timeout-minutes: 90`、`concurrency`（同组取消旧任务）、`permissions: contents: write`（上传 Release 需要）。

### 4.1 `build-kernel.yml` 骨架

```yaml
name: build-m681-kernel

on:
  workflow_dispatch:
  push:
    paths:
      - "configs/m681.fragment"
      - ".github/workflows/build-kernel.yml"

permissions:
  contents: write

concurrency:
  group: m681-kernel-${{ github.ref }}
  cancel-in-progress: true

jobs:
  kernel:
    runs-on: ubuntu-24.04
    timeout-minutes: 90
    env:
      ARCH: arm64
      CROSS_COMPILE: aarch64-linux-gnu-
      KERNEL_REF: remeizu-6.18
    steps:
      - uses: actions/checkout@v4

      - name: Free disk space
        run: |
          sudo rm -rf /usr/share/dotnet /usr/local/lib/android /opt/ghc \
            /opt/hostedtoolcache/CodeQL /usr/local/share/powershell /usr/share/swift || true
          df -h /

      - name: Install toolchain
        run: |
          sudo apt-get update
          sudo apt-get install -y --no-install-recommends \
            gcc-aarch64-linux-gnu bc bison flex libssl-dev libelf-dev \
            cpio kmod rsync xz-utils ccache git

      - name: Clone kernel (shallow)
        run: git clone --depth=1 -b "$KERNEL_REF" https://github.com/ReMeizu/linux-remeizu.git src

      - name: Configure (defconfig + fragment)
        run: |
          cd src
          make O=../out defconfig
          cp ../configs/m681.fragment ../out/m681.fragment
          scripts/kconfig/merge_config.sh -m -O ../out ../out/.config ../out/m681.fragment
          make O=../out olddefconfig
          echo "=== key symbols ==="
          grep -E 'CONFIG_(DRM_SIMPLEDRM|DRM_FBDEV_EMULATION|FRAMEBUFFER_CONSOLE|VT|PSTORE_CONSOLE|PSTORE_PMSG|USB_MTU3|USB_MTU3_GADGET|DRM_PANFROST|SND_SOC_MT6797_MT6351|TOUCHSCREEN_EDT_FT5X06|MTK_THERMAL)=' ../out/.config

      - name: Build Image + dtbs
        run: |
          cd src
          make O=../out -j"$(nproc)" Image dtbs

      - name: Package Image.gz-dtb
        run: |
          gzip -9 -c out/arch/arm64/boot/Image > out/Image.gz
          cat out/Image.gz out/arch/arm64/boot/dts/mediatek/mt6755-meizu-m681.dtb > out/Image.gz-dtb
          sha256sum out/Image.gz-dtb \
            out/arch/arm64/boot/dts/mediatek/mt6755-meizu-m681.dtb > out/SHA256SUMS

      - uses: actions/upload-artifact@v4
        with:
          name: m681-kernel
          path: |
            out/Image.gz-dtb
            out/arch/arm64/boot/dts/mediatek/mt6755-meizu-m681.dtb
            out/System.map
            out/.config
            out/SHA256SUMS
```

说明：只编 `Image dtbs`，不编模块；`Image.gz-dtb` 供 LK/`mkbootimg` 使用（打包参数仍按 `docs/M681-6.18-bringup-checklist.md` §4 从原厂 `boot.img` 取）。

### 4.2 `build-rootfs-alarm.yml` 骨架

```yaml
name: build-m681-rootfs-alarm

on:
  workflow_dispatch:
    inputs:
      kernel_run_id: { description: "包含内核产物的 workflow run id（可留空只出 rootfs）", required: false }

permissions:
  contents: write

jobs:
  rootfs:
    runs-on: ubuntu-24.04
    timeout-minutes: 60
    steps:
      - uses: actions/checkout@v4

      - name: Free disk space
        run: sudo rm -rf /usr/share/dotnet /usr/local/lib/android /opt/ghc /opt/hostedtoolcache/CodeQL || true

      - name: Install tools
        run: |
          sudo apt-get update
          sudo apt-get install -y --no-install-recommends libarchive-tools curl xz-utils

      - name: Download Arch Linux ARM generic rootfs
        run: curl -fL --retry 3 -o alarm.tar.gz http://os.archlinuxarm.org/os/ArchLinuxARM-aarch64-latest.tar.gz

      - name: Extract rootfs
        run: |
          sudo mkdir -p rootfs
          sudo bsdtar -xpf alarm.tar.gz -C rootfs
          sudo rm -f rootfs/boot/Image rootfs/boot/Image.gz   # 不用 ALARM 自带内核
          sudo du -sh rootfs

      # 若提供 kernel_run_id：从 actions 下载 m681-kernel 产物，把
      # modules_install 产物拷进 rootfs/usr/lib/modules/<kver>/（本步按需补全）

      - name: Basic hardening for M681
        run: |
          sudo mkdir -p rootfs/etc/systemd/system/getty.target.wants
          sudo ln -sf /usr/lib/systemd/system/serial-getty@.service \
            rootfs/etc/systemd/system/getty.target.wants/serial-getty@ttyS0.service

      - name: Pack
        run: sudo tar czpf rootfs-m681-alarm-$(date +%Y%m%d).tar.gz -C rootfs .

      - name: Publish to Release
        uses: softprops/action-gh-release@v2
        with:
          tag_name: rootfs-alarm-${{ github.run_number }}
          files: rootfs-m681-alarm-*.tar.gz
```

说明：这只是骨架，`fstab`、`root=`、串口波特率、USB gadget 网络、pacman keyring、模块注入等按 L5 之后的实际需要再补；在 L1–L4 通过前，不建议先折腾 rootfs。

### 4.3 如果坚持要 Armbian rootfs

在另一个 workflow 里 checkout `armbian/build` 后执行 `./compile.sh rootfs BOARD=<任一 aarch64 板> BRANCH=current RELEASE=<trixie|noble> BUILD_MINIMAL=yes`，把 `output/` 下的 rootfs 缓存取出，再走与 ALARM 相同的“注入模块 + 打包”步骤。相较 ALARM：步骤更重、耗时更长（需 Docker/chroot/qemu），且 Armbian 的启动约定在 M681 上全要绕开，**不推荐优先做**。

---

## 5. 现实边界与风险

1. **Actions 只能产出文件，不能验证能否开机**——首次 `fastboot boot` 必须在本机；`bootopt=64S3,32N2,64N2`、`maxcpus=2`、`initrd=0x45000000,0x1000000`、`clk_ignore_unused`、`pd_ignore_unused`、`cma=64M` 等 cmdline 都在本地打包时传入。
2. **M681 的 eMMC 在主线尚未打通（L5 未过）**：rootfs 再小，也暂时没有地方放；先把 L1–L4 用 initramfs 跑通。
3. **仓库公开与否的取舍**：公开仓库免费不限量，但 workflow 与配置对所有人可见；不要把原厂 `boot.img`、厂商固件、设备序列号等放进去。私有仓库 2,000 分钟/月、2 核 8 GB，按“每次内核 30–60 分钟”估算每月约 30–60 次构建，初期够用但体验差一些。
4. **不要推送整个内核仓库**：4.6 GiB 的 `linux-remeizu` 浅克隆即可；自己的仓库只放 workflow、配置片段和说明。
5. **失败重试成本**：首次用 Actions 构建未知工具链（GCC 13 vs 记录用的 GCC 9.4）可能失败 1–2 次；用 `workflow_dispatch` 手动触发、`timeout-minutes: 90`、失败即看日志改配置，每次成本约十几分钟，远好于本地卡死。
6. **大文件产物**：Release 单文件上限 2 GiB；ALARM tarball 约 0.8–0.9 GiB，注入模块/固件后仍在限内；内核 `Image.gz-dtb` 只有几十 MB，用 artifact 即可（Free 产物存储 500 MB，注意别久留大量产物）。
7. **合规**：GitHub Actions 条款禁止将其用于与仓库无关的通用计算；本项目仓库内构建本项目的内核/rootfs 属正常使用；不要用来跑与本项目无关的任务。

---

## 6. 推荐的落地顺序

1. 建公开小仓库 `m681-ci`，放入 `configs/m681.fragment`（本仓库 `ci/configs/m681.fragment` 可直接复制）与 `build-kernel.yml`。
2. 手动触发构建，下载 `Image.gz-dtb`、`mt6755-meizu-m681.dtb`、`System.map`、`.config`，核对 10 个配置符号。
3. 本地用原厂 `boot.img` 参数打包 `boot-m681-test.img`，`fastboot boot` 验证 L1（详见 bring-up 清单 M2–M3 与 cmdline 表）。
4. L1–L4 通过后，再加 `build-rootfs-alarm.yml`，产出带模块与串口 getty 的 ALARM rootfs，用于 L5 的 eMMC 挂载与首次进 shell。
5. 若之后确实需要 Debian/Ubuntu 风格的用户空间，再评估 Armbian rootfs 或直接用 Debian arm64 rootfs；Armbian 完整镜像在出现 U-Boot 支持前不做。

---

## 7. 主要依据

- GitHub 文档：GitHub-hosted runners（公有/私有仓库 runner 规格、`ubuntu-24.04-arm`）、Actions limits（6 小时/作业、35 天/run、256 矩阵）、Actions billing / runner pricing、存储限制（Free：artifact 500 MB、cache 10 GB）——2026-12 读取。
- Armbian 文档：Adding a new board or board family、Board configuration、Advanced commands（`rootfs` 子命令）、User configurations；`armbian/build` README 的 GitHub Actions 示例与 `action.yml` inputs。
- Arch Linux ARM：Generic AArch64 installation（rootfs tarball 地址、bsdtar 解压、默认账号与配置）；镜像站文件大小（约 791 MiB，2026-08）。
- 项目内文档：`docs/M681-config-dts-gap.md`、`docs/M681-6.18-bringup-checklist.md`、`docs/魅蓝note3-刷Linux可行性调研.md`。
