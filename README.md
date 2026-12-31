# m681-ci — Meizu M3 Note (M681) mainline Linux 6.18 build kit

用 **GitHub Actions 当远程编译机**，给魅蓝 Note3（Meizu M3 Note，**M681**，3 GB + 32 GB）产出：

1. **内核 + DTB + initramfs + boot.img**（`build-kernel` workflow）
2. **Arch Linux ARM（aarch64）rootfs**（`build-arch-rootfs` workflow）

产物都挂在仓库的 **Releases** 里（滚动预发布标签）：`kernel-m681-latest`、`rootfs-arch-m681-latest`。

> 构建时从 [`ReMeizu/linux-remeizu`](https://github.com/ReMeizu/linux-remeizu)（分支 `remeizu-6.18`，Linux 6.18.54）**浅克隆**源码，因此不需要 fork 或推送那个 4.6 GiB 的内核仓库。

---

## 目录

```
.github/workflows/build-kernel.yml       # defconfig + remeizu.config + m681.fragment → Image.gz-dtb + initramfs + boot.img
.github/workflows/build-arch-rootfs.yml  # Arch Linux ARM rootfs → tar.gz / ext4.gz
configs/m681.fragment                    # 首次引导必需配置片段（见 docs/M681-config-dts-gap.md）
configs/optional/m681-extra.fragment     # 可选：PANFROST / 音频 / 热管理 / FocalTech 触摸
initramfs/init                           # 最小 /init：找 m681root 分区 switch_root，否则开调试 shell
scripts/mkbootimg.py                     # AOSP/LineageOS mkbootimg（Apache-2.0），用来打 boot v0 镜像
docs/                                    # 前期调研、缺口核对、bring-up 清单
```

---

## 1. `build-kernel` — 内核 + initramfs + boot.img

触发：`Actions → build-kernel → Run workflow`（或 push 到 `main` 且改动 `configs/`、`initramfs/`、`scripts/`、workflow 文件）。

输入参数：

| 输入 | 默认 | 说明 |
|---|---|---|
| `kernel_ref` | `remeizu-6.18` | `linux-remeizu` 的分支/标签 |
| `extra` | `false` | 是否合并 `configs/optional/m681-extra.fragment`（GPU/音频/热管理/FT 触摸，会增大 boot.img） |
| `publish_release` | `true` | 是否发布/更新 `kernel-m681-latest` 预发布 |
| `cmdline_append` | 空 | 追加到默认 cmdline 末尾 |

构建步骤：`make defconfig` → `make remeizu.config` → `merge_config.sh` 合并 `configs/m681.fragment`（+ 可选 extra）→ `make olddefconfig` → 校验关键符号为 `=y` → `make Image dtbs` → `Image.gz` 追加 DTB 成 `Image.gz-dtb` → 打 Alpine minirootfs + `initramfs/init` 为 `initramfs.cpio.gz` → 用 `mkbootimg.py` 打成 `boot-m681-test.img` → 校验 boot.img ≤ 16 MiB → 上传 artifact 并发布 Release。

### boot.img 参数（来自 `ReMeizu/android_device_meizu_m681` BoardConfig.mk）

```
--base 0x40078000 --kernel_offset 0x00008000 --ramdisk_offset 0x04f88000
--second_offset 0x00e88000 --tags_offset 0x03f88000 --pagesize 2048
--board 1480869018 --header_version 0
```

对应地址：kernel `0x40080000`、ramdisk `0x45000000`、tags `0x44000000`（与 `initrd=0x45000000,0x1000000`、`boot-m681-test.img` 的 16 MiB 上限一致）。

### 默认 cmdline

```
bootopt=64S3,32N2,64N2 maxcpus=2 initrd=0x45000000,0x1000000 clk_ignore_unused
pd_ignore_unused cma=64M console=tty0 console=ttyS0,115200n8
earlycon=mtk8250,mmio32,0x11002000 loglevel=7
```

- `bootopt=64S3,32N2,64N2`：LK 按 64 位内核启动的必要参数；
- `maxcpus=2`：首测只启用 CPU0+CPU1（`enable-method = "mediatek,mt6755-smp"`）；
- `initrd=0x45000000,0x1000000`：initrd 固定窗口（16 MiB，initramfs 必须放得下，workflow 有检查）；
- `clk_ignore_unused`（暂时必需，去掉会看门狗重启）、`pd_ignore_unused`（显示必需）、`cma=64M`（显示缓冲连续内存）；
- `console=tty0 console=ttyS0,...`：内核日志同时打到屏幕（simpledrm fbcon）和 UART0。

### 产物（Release `kernel-m681-latest` / artifact）

| 文件 | 说明 |
|---|---|
| `boot-m681-test.img` | Android boot v0（Image.gz-dtb + initramfs），**第一次只用 `fastboot boot`** |
| `Image.gz-dtb` | 给其他打包方式复用 |
| `initramfs.cpio.gz` | Alpine busybox + `initramfs/init` |
| `SHA256SUMS` | 校验和；artifact 里另有 `System.map`、`m681.config`、`mt6755-meizu-m681.dtb` |

---

## 2. initramfs 行为（`initramfs/init`）

1. 挂载 `proc / sys / devtmpfs / devpts / run / tmp`。
2. 找 rootfs：优先用 cmdline 的 `m681.root=/dev/mmcblk0pN`；否则扫描 `mmcblk0p*`、`mmcblk1p*`、`sd*`，找 **`LABEL="m681root"`** 的分区。
3. 找到则挂载，执行 `switch_root` 进 `/usr/lib/systemd/systemd`（或 `/sbin/init`）。
4. 找不到则启动 **无密码 root 调试 shell**（ttyS0 串口 115200 8N1 + tty0 屏幕），并保持 PID 1 存活。

> 调试 shell 无密码，仅用于 bring-up。屏幕上的 shell 需要 USB 键盘（当前 OTG 未通），实际交互靠 UART0。

---

## 3. `build-arch-rootfs` — Arch Linux ARM rootfs

触发：`Actions → build-arch-rootfs → Run workflow`。输入 `output_format`：

- **`tar.gz`**（默认）：产出 `alarm-rootfs-m681.tar.gz`，解压到任意 ext4 分区（label `m681root`）。
- **`ext4.gz`**：产出 `alarm-rootfs-m681-ext4.img.gz`（默认 6144 MB，可用 `image_size_mb` 调整），`gunzip` 后得到带 `m681root` 标签的 ext4 镜像。

做的事：下载 `ArchLinuxARM-aarch64-latest.tar.gz`（校验 md5）→ 用 `bsdtar` 解压 → 删除 ALARM 自带内核（`/boot/Image*`、`/boot/dtbs`）→ 写 hostname `m681`、fstab（`LABEL=m681root /`）、`ttyS0` 串口 getty 自动登录 root、首次开机 `pacman-key --init && pacman-key --populate archlinuxarm` 的 oneshot 服务、`usb0` DHCP 配置、motd → 打包上传 Release `rootfs-arch-m681-latest`。

默认账号（ALARM 原样）：`root / root`、`alarm / alarm`。首次登录请 `passwd` 改掉。

---

## 4. 本机使用流程（真机验证在本地做）

> M681 分区布局参考（来自 ReMeizu `android_device_meizu_m681` BoardConfig）：`boot` 16 MiB、`recovery` 16 MiB、`system` 2560 MiB、`cache` 432 MiB、`userdata` ≈ 10.87 GiB、`custom` 512 MiB；A-only，无独立 vendor 分区。**刷 rootfs 会清空 `userdata`，先备份。**

### 4.1 先只验证内核（不动任何分区）

```bash
# 手机进 fastboot（关机后 电源 + 音量+ 直到魅族 logo，再插 USB）
fastboot devices
fastboot boot boot-m681-test.img     # 只加载到内存，不写入
```

观察：屏幕是否出现 simpledrm fbcon 的日志（`console=tty0`）、UART0 是否有输出、重启后 `/sys/fs/pstore`（ramoops）是否有记录。若 initramfs 找不到 rootfs，会停在调试 shell（`m681-initramfs: ...`），属正常现象（此时还没做 rootfs）。

### 4.2 准备 Arch rootfs（L5 之后再做）

**方式 A：tar.gz（推荐，先格式化 userdata 为 ext4、label 设为 m681root）**

```bash
# 在能访问 userdata 分区的环境（TWRP 终端 / 已能启动的 Linux）：
mkfs.ext4 -L m681root /dev/block/mmcblk0pN        # N = userdata 分区号，先 cat /proc/partitions 确认
mkdir -p /mnt/m681root && mount /dev/block/mmcblk0pN /mnt/m681root
tar xzpf alarm-rootfs-m681.tar.gz -C /mnt/m681root
sync && umount /mnt/m681root
```

**方式 B：ext4.gz（用 fastboot 直接写 userdata）**

```bash
gunzip alarm-rootfs-m681-ext4.img.gz
fastboot flash userdata alarm-rootfs-m681-ext4.img
```

两种方式都要求分区 label 是 `m681root`（initramfs 靠它找 rootfs；也可在 cmdline 加 `m681.root=/dev/mmcblk0pN` 指定）。

### 4.3 3 GB RAM + 32 GB eMMC 说明

- DTS 的 `memory@40000000` 写死 2 GiB，靠 LK 按真实 DRAM 修正；3 GB 版开机后看 `dmesg | grep -i memory` / `MemTotal` 是否接近 3 GiB，若仍是 2 GiB 需要改 DTS 内存节点（见 `docs/M681-config-dts-gap.md` §3.3）。
- 32 GB eMMC 的 `userdata` 约 10.87 GiB，默认 6 GiB 的 ext4 rootfs 镜像足够；需要更大时用 `image_size_mb` 输入调整（不要超过分区大小）。
- boot 分区只有 16 MiB：内核算上 initramfs 必须放得下，workflow 会硬性拦截；超了就关掉 `extra` 或裁剪配置。

---

## 5. 已知边界

- **Wi-Fi/BT、音频、主摄、modem、充电、RTC、CPU 调频** 在当前主线配置下尚不可用；网络可用 USB gadget（`usb0` 的 DHCP 配置已放进 rootfs，内核需先打通 USB）。
- 面板有 ILI9885 / HX8399 / NT35596 三种、触摸有 Goodix GT911 / FocalTech FT5x46 两种；当前 DTS 按 ILI9885 + GT911，其他批次需要改设备树（`extra=true` 会带上 FocalTech 驱动）。
- 首次引导先用 `fastboot boot`，确认稳定前不要 `fastboot flash boot`；刷机前备好原厂线刷包与全分区备份。
- 这是 bring-up 用的公开仓库：**不要把原厂 `boot.img`、厂商固件、序列号/校准数据提交进来**。

## 6. 许可

- `scripts/mkbootimg.py`：Android Open Source Project / LineageOS，Apache-2.0（文件头保留）。
- 其余配置、脚本与文档：随项目使用；内核源码（构建时拉取）为 GPL-2.0。
