# 构建与设备验证记录（KernelSU-Next + DroidSpaces）

验证日期：2026-12-29（Asia/Shanghai）；同日 22:32 之后复测并修复了容器启动时的内核 panic，见第 6 节。

## 1. 新目录一键构建

把本目录（`oxygen-ksu-droidspaces`）复制到 WSL 内的全新工作目录
（不含 `.git`、`build/`、`dist/`），使用固定版本下载缓存（内核 tarball +
AOSP clang r596125）执行：

```bash
JOBS=8 CACHE_DIR=<已有缓存> bash build.sh
```

环境：Ubuntu 24.04.5 LTS on WSL2，x86_64，8 核，8GB 内存。

脚本执行结果：

```text
[patch] applying manual hooks to the kernel source...
All patches applied.
[patch] applying DroidSpaces GKI kABI patches...
  - 001.GKI-below-6.12-fix_sysvipc_kabi_6_7_8.patch
  - 002.5.10_or_lower_use_android_abi_padding_for_posix_mqueue.patch
[build] preparing headers/scripts...
[build] generating SELinux policy headers...
[build] compiling KernelSU-Next driver (applies KSU Kbuild backports)...
[build] compiling kernel Image.gz-dtb with 8 job(s)...
...
==================== BUILD SUCCESS ====================
Boot image : .../dist/boot_ksunext_droidspaces_oxygen.img
SHA-256    : b1d7eaf6a46408f54a5992efe99b23510cc1d0492a771624bd401249ef77a9c4
Kernel     : Linux version 5.4.302-qgki (root@DESKTOP-8S07K7R) ... clang version 22.0.2 ...
Features   : KernelSU-Next v3.4.2 (UAPI 7, built-in, manual hooks) + DroidSpaces (GKI 5.4 config + kABI patches)
=======================================================
```

输出 boot 镜像：

- 大小：21,471,232 字节
- SHA-256：`b1d7eaf6a46408f54a5992efe99b23510cc1d0492a771624bd401249ef77a9c4`
- header：v1，page_size 2048，kernel_addr `0x80008000`，ramdisk_addr `0x81000000`
- kernel blob：19,952,221 字节（gzip ARM64 Image 42,418,688 字节 + DTB 325,303 字节）
- ramdisk：1,515,295 字节（与原 ROM boot 一致）

> 内核 banner 含编译时间/hostname，每次重新编译的 boot 镜像 SHA-256 会变化；
> 上面的 hash 是本次验证产物，不是固定期望值。

两枚 DroidSpaces 补丁在 dry-run 和实际构建中均干净应用。配置检查确认以下选项全部为 `=y`：

```text
CONFIG_SYSVIPC=y
CONFIG_POSIX_MQUEUE=y
CONFIG_IPC_NS=y
CONFIG_PID_NS=y
CONFIG_DEVTMPFS=y
CONFIG_USER_NS=y
CONFIG_IP6_NF_NAT=y
CONFIG_IP6_NF_TARGET_MASQUERADE=y
CONFIG_MACVLAN=y
CONFIG_NETFILTER_XT_MATCH_RECENT=y
CONFIG_IP_SET_HASH_IP=y
CONFIG_IP_SET_HASH_NET=y
CONFIG_NETFILTER_XT_SET=y
```

且 KernelSU 符号/版本校验（`kernelsu_init`、`ksu_handle_sys_reboot`、
`ksu_handle_newfstat_ret`、`welcome to KernelSU version 33355`）和
DroidSpaces 必需配置校验均通过。

## 2. 真机启动验证

先用 `fastboot boot` 临时启动新镜像，确认可开机并识别到新增命名空间后，再
`fastboot flash boot` 永久写入 `boot` 分区并重启：

```text
$ fastboot flash boot dist/boot_ksunext_droidspaces_oxygen.img
Sending 'boot' (20968 KB)                          OKAY [  0.582s]
Writing 'boot'                                     OKAY [  0.167s]
Finished. Total time: 0.890s

$ adb shell uname -r
5.4.302-qgki

$ adb shell getprop sys.boot_completed
1

$ adb shell getenforce
Enforcing

$ adb shell su -c id
uid=0(root) gid=0(root) groups=0(root) context=u:r:ksu:s0

$ adb shell su -c 'ls /proc/self/ns/'
cgroup
ipc
mnt
net
pid
pid_for_children
user
uts
```

运行内核 `/proc/config.gz` 与构建配置一致；KernelSU-Next 管理器版本
`v3.4.2-422-g5f62366c (33777-7)`，`BUILT-IN (GKI1)`、`Manual` 模式正常，
`Shell` 与 `Droidspaces` 的超级用户开关均已授权。

## 3. DroidSpaces 官方 App 验证

安装官方 `Droidspaces-universal-v7.6.0.apk`（来源：
<https://github.com/ravindu644/Droidspaces-OSS/releases/tag/v7.6.0>，APK SHA-256
`527aab302928c87622937448c9daebdeb28a558da7ee1422e7b5d0793afcc2a9`）：

- App 通过 KernelSU-Next 获得 root 权限；
- App 自动安装后端到 `/data/local/Droidspaces/bin`（`droidspaces` + `busybox`）；
- 首页显示：**后端：已安装**、**DROIDSPACES v7.6.0**、**内核 5.4.302-qgki**、**SELinux 状态 Enforcing**、**Android 版本 17 (37)**；
- 首页截图见 [droidspaces-working.png](droidspaces-working.png)。

运行 `adb shell su -c '/data/local/Droidspaces/bin/droidspaces check'` 的实际结果：

```text
Droidspaces v7.6.0 - Checking system requirements...

[MUST HAVE]
  [✓] Root privileges
  [✓] Linux version
  [✓] PID namespace
  [✓] Mount namespace
  [✓] UTS namespace
  [✓] IPC namespace
  [✓] pivot_root syscall
  [✓] /proc filesystem
  [✓] /sys filesystem
  [✓] Seccomp support

[RECOMMENDED]
  [✓] epoll support
  [✓] signalfd support
  [✓] PTY support
  [✓] devpts support
  [✓] Loop device
  [✓] ext4 filesystem
  [✓] Cgroup v2 support
  [✓] Cgroup namespace
  [✓] New mount API
  [✗] Owner-mapped bind mounts
      Bind :owner in unprivileged mode, kernel 5.12+ and a filesystem that allows idmapping
  [✓] devtmpfs support

[OPTIONAL]
  [✓] FUSE support
  [✓] TUN/TAP support
  [✓] OverlayFS support
  [✓] Network namespace
  [✗] Bridge device support
      Required for --net=nat (bridge mode); bridgeless fallback used if absent
  [✓] Veth pair support
  [✓] Macvlan support
  [✓] IPv6 NAT support
  [✓] Memory limit support
  [✓] Swap limit support
  [✗] CPU limit support
      CONFIG_CFS_BANDWIDTH, and no cgroup_disable=cpu on the kernel command line; --cpus is skipped if absent
  [✓] CPU usage accounting
  [✗] Process limit support
      CONFIG_CGROUP_PIDS, and no cgroup_disable=pids on the kernel command line; --pids-limit is skipped if absent
  [✓] CPU pinning support
  [✓] Sandboxing (user namespaces)

Summary:

  [✓] All required features found!
```

### 未通过的推荐/可选项目说明

- `Owner-mapped bind mounts`：需要内核 5.12+，5.4 内核本身不具备，属预期。
- `Bridge device support`：`CONFIG_BRIDGE` 未启用；DroidSpaces 会使用无 bridge 的
  直接 veth 回退（NAT 可用，gateway 模式不可用）。
- `CPU limit support` / `Process limit support`：`CONFIG_CFS_BANDWIDTH` 和
  `CONFIG_CGROUP_PIDS` 按 DroidSpaces 官方 GKI 文档保持关闭，因为开启会改变
  调度器/cgroup 结构布局、破坏 kABI（需要重编所有厂商模块）。不影响容器启动和
  上述必需检查，`--cpus` / `--pids-limit` 不可用。

## 4. 自动构建发布

`.github/workflows/build-release.yml` 已复制到新仓库并完成了 YAML/Shell 本地语法校验：

- push 到 `main` 或手动 `workflow_dispatch` 触发；
- runner：`ubuntu-24.04`；
- 执行 `JOBS=4 bash build.sh`；
- 生成 Release tag：`oxygen-ds-build-<run_number>-<short_sha>`；
- 附件：`boot_ksunext_droidspaces_oxygen.img`、
  `KernelSU_Next_v3.4.2-422-g5f62366c_33777-release.apk`、`SHA256SUMS.txt`；
- 同时上传 Actions artifact `boot-ksunext-droidspaces-<run_number>`。

远端运行结果：仓库推送到 GitHub 后，Actions run #1（commit `91382c6`）已成功完成
并发布 Release `oxygen-ds-build-1-91382c6`（boot 镜像 21,465,088 字节）。该 Release
构建于 msm_vidc 修复之前；第 6 节的修复提交推送后会触发新的 run/Release。

## 5. 复现命令

```bash
# 构建（Linux / WSL2 x86_64）
bash build.sh

# 刷入
adb reboot bootloader
fastboot flash boot dist/boot_ksunext_droidspaces_oxygen.img
fastboot reboot

# KernelSU-Next 管理器（UAPI 7）
adb install -r manager/KernelSU_Next_v3.4.2-422-g5f62366c_33777-release.apk

# DroidSpaces App（从官方最新 Release 下载）
adb install -r Droidspaces-universal-v7.6.0.apk

# 检查内核能力
adb shell su -c '/data/local/Droidspaces/bin/droidspaces check'

# 回滚
adb reboot bootloader
fastboot flash boot base/boot_original_20261223.img
fastboot reboot
```

## 6. DroidSpaces 容器启动自动重启问题的定位与修复（2026-12-29 晚）

### 现象与日志

在官方 App 中点击 `debian13` 的“启动”，容器日志显示已开始启动，约数秒后
（内核 uptime 约 93 秒）设备自动重启。

从 `/sys/fs/pstore/console-ramoops-0` 读取到上一次启动的日志（节选）：

```text
[   92.501079] eth0: renamed from ds-p3836
[   92.911119] msm_vidc: info: Opening video instance: 0000000000000000, 1
[   92.911749] msm_vidc: info: Opening video instance: 0000000000000000, 0
[   92.911955] debugfs: Directory 'inst_0000000000000000' with parent 'core0' already present!
[   92.911971] Unable to handle kernel access to user memory outside uaccess routines at virtual address 000000000000001f
[   92.912007] Internal error: Oops: 96000005 [#1] PREEMPT SMP
[   92.912040] CPU: 5 PID: 3836 Comm: [ds-monitor] Not tainted 5.4.302-qgki #1
[   92.912059] pc : msm_vidc_debugfs_init_inst+0xbc/0x1f0
[   92.912147] Call trace:
[   92.912153]  msm_vidc_debugfs_init_inst+0xbc/0x1f0
[   92.912158]  msm_vidc_open+0x4f8/0x500
[   92.912165]  msm_v4l2_open+0x124/0x28c
[   92.912173]  v4l2_open+0xcc/0x13c
[   92.912181]  chrdev_open+0xd4/0x1f8
...
[   92.927423] Kernel panic - not syncing: Fatal exception
[   98.344301] msm_watchdog b017000.qcom,wdt: Causing a QCOM Apps Watchdog bite!
```

### 根因

- DroidSpaces 容器配置 `enable_gpu_mode=1`（App 中的 GPU 选项）。其容器 init 进程
  `ds-monitor` 在 `src/hw/gpu.c` 的 `do_mirror_gpu_dir()` 中扫描 `/dev/video*`，
  逐个 `open()` 并用 `VIDIOC_QUERYCAP` 判断是否为硬件编解码节点，探测期间会同时
  持有多个节点 fd。DroidSpaces 的探测行为是正常的。
- 本机 `/dev/video32`、`/dev/video33` 是 `msm_vidc_3x`。`msm_vidc_debugfs_init_inst()`
  用 `snprintf(..., "inst_%pK", inst)` 创建 debugfs 目录。`%pK` 对没有 `CAP_SYSLOG`
  的容器进程输出全 0，第二个实例得到相同名字，`debugfs_create_dir()` 在 5.4 上返回
  `ERR_PTR(-EEXIST)`（`0xffffffffffffffef`）。
- 驱动只检查 `if (!dir)`，没有识别 `ERR_PTR`，随后 `dir->d_inode`（偏移 0x30）
  解引用得到地址 `0x1f`，触发 Oops。`Fatal exception` 直接导致 kernel panic，
  看门狗随后咬狗重启，表现为“启动到快完成时自动重启”。
- 另：该驱动未设置 `vdev->device_caps`。5.4 的 `determine_valid_ioctls()` 只把
  `device_caps` 含视频能力的节点当作 V4L2 视频设备，且 `VIDIOC_QUERYCAP` 返回的
  capability 来自 `vdev->device_caps`；不修复时 `OMX.qcom` 初始化失败、DroidSpaces
  也无法将 `/dev/video*` 识别为硬件编解码器并镜像进容器。

### 修复

新增 `patches/kernel/`，`build.sh` 自动应用来自上游
[halibw/android_kernel_xiaomi_oxygen PR #2](https://github.com/halibw/android_kernel_xiaomi_oxygen/pull/2)
（作者 Rage911）的两个提交：

- `0001-msm-vidc_3x-Set-device_caps-on-the-video-nodes.patch`（`64ce1774e674`）：
  给解码器/编码器节点设置
  `V4L2_CAP_VIDEO_CAPTURE_MPLANE | V4L2_CAP_VIDEO_OUTPUT_MPLANE | V4L2_CAP_STREAMING`。
- `0002-msm-vidc_3x-Fix-Oops-when-two-sessions-are-open.patch`（`8f783d7aceef`）：
  debugfs 实例名改用原子递增计数器 `inst_%u`，并用 `IS_ERR_OR_NULL()` 检查
  `debugfs_create_dir()` / `debugfs_create_file()` 的返回值。

两枚补丁在 `lineage-24.0`（`9fa2452`）内核树上 `patch --dry-run` 与正式构建均无 fuzz 应用。

### 重新构建

在全新 WSL 目录再次完整执行 `JOBS=8 CACHE_DIR=<已有缓存> bash build.sh`，构建成功：

| 项目 | 值 |
| --- | --- |
| 输出 | `dist/boot_ksunext_droidspaces_oxygen.img` |
| 大小 | 21,463,040 字节 |
| SHA-256 | `ff9b4ced842bd250696f8d6346ad34aa01e3351d153f7dcce93cb109fc9105a7` |
| kernel blob | 19,944,759 字节（Image 42,418,688 + DTB 325,303） |
| ramdisk | 1,515,295 字节（保持原 ROM 不变） |
| banner | `Linux version 5.4.302-qgki ... #1 SMP PREEMPT Tue Dec 29 22:38:11 CST 2026` |

### 设备复测

- 已用 `fastboot flash boot` 永久刷入新镜像，重启 39 秒后 `sys.boot_completed=1`，
  SELinux Enforcing；`uname -r` 为 `5.4.302-qgki`，`su -c id` 仍为
  `uid=0(root) ... context=u:r:ksu:s0`。
- `droidspaces check` 仍为 `[✓] All required features found!`；运行内核 `/proc/config.gz`
  与 `config/oxygen_ksu_droidspaces.config` 对比 0 差异。
- 在 DroidSpaces 官方 App 中点击 `debian13` 的“启动”，日志窗口显示
  `Container 'debian13' is running ...`、`Command executed (exit code: 0)`、`操作成功!`，
  设备不再重启（截图 [droidspaces-start-success.png](droidspaces-start-success.png)）。
- `droidspaces show` 显示 `debian13` 运行中（首轮 PID 3956，复测重启后 PID 5180），
  容器运行时间超过 1 分钟（之前 panic 点在 uptime ≈ 93 秒），
  `droidspaces --name=debian13 run -- uname -a` 返回
  `Linux debian13 5.4.302-qgki #1 SMP PREEMPT Tue Dec 29 22:38:11 CST 2026 aarch64 GNU/Linux`；
  App 容器详情页显示 Debian 13 (trixie)、运行时间、IP `172.28.134.79`、
  RAM `107.64 MB (3.0%)`（截图 [droidspaces-container-running.png](droidspaces-container-running.png)、
  [droidspaces-terminal.png](droidspaces-terminal.png)）。
- 容器内只出现两个视频编解码节点 `/dev/video32`、`/dev/video33`（`root droidspaces-gpu`），
  没有把 `/dev/video0/1/2`（摄像头/ISP）镜像进去，说明 `device_caps` 修复生效：
  DroidSpaces 的 `VIDIOC_QUERYCAP` 探测把它们识别为硬件编解码器。
- 内核日志：启动容器时 `ds-monitor` 探测 `/dev/video*` 期间出现两次并发
  `Opening video instance`（例如 `[63.481] ... 0` 与 `[63.482] ... 1`），随后正常
  `Closed video instance`，无 Oops/panic。宿主 root shell 同时打开 `/dev/video32`、
  `/dev/video33` 的实验（`exec 3<>/dev/video32; exec 4<>/dev/video33`）中，
  `/sys/kernel/debug/msm_vidc/core0/` 下同时存在 `inst_34`、`inst_35` 两个不同目录，
  同样无 Oops。
- 停止再启动 `debian13`（`droidspaces --name=debian13 stop` 后按 `container.config`
  启动）成功，新 PID 5180，`uname -r` 仍为 `5.4.302-qgki`。
- 当前启动的 pstore `console-ramoops-0` 中 `Kernel panic` 计数为 0；pstore 目录里
  只剩旧启动（22:32）的 `dmesg-ramoops-0.enc.z`。
