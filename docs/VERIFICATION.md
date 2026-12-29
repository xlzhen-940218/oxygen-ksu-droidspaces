# 构建与设备验证记录（KernelSU-Next + DroidSpaces）

验证日期：2026-12-29（Asia/Shanghai）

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

说明：本新仓库尚未推送到 GitHub，Actions 远端运行将在你首次推送后触发；同一套
workflow 已在旧仓库实际运行成功过，且本目录的 `build.sh` 已在新 WSL 目录完整
编译并生成上面验证过的 boot 镜像。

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
