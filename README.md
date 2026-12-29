# oxygen-ksu-droidspaces

**Xiaomi Mi Max 2 (oxygen) — LineageOS 24.0（Android 17，内核 5.4.302-qgki）内置 KernelSU-Next + DroidSpaces 一键构建仓库**

在 Linux x86_64 或 WSL2（x86_64）里执行 `bash build.sh`，脚本会自动准备依赖、下载固定版本的源码和工具链、给内核打上 KernelSU-Next、DroidSpaces 与 msm_vidc 修复补丁，最终输出可直接 `fastboot flash boot` 的镜像。

- **KernelSU-Next**：v3.4.2 legacy（UAPI 7），内置驱动 + manual hook
- **DroidSpaces**：内核内置 GKI 5.4 配置 + 官方 kABI padding 补丁，**无需也不应安装外置 DroidSpaces LKM**
- **msm_vidc 修复**：修复 5.4 内核 `msm_vidc_3x` 并发打开 `/dev/video*` 时的 debugfs Oops/panic，并为硬件编解码节点补上 `device_caps`

仓库里的 `.cache/`、`build/`、`dist/` 都是构建产物，不提交到 Git。

![DroidSpaces 容器在新内核上正常运行](docs/droidspaces-container-running.png)

## 已验证结果

以下结果来自本目录构建出的镜像在真机上的实际刷入与重启验证（2026-12-29）：

| 项目 | 值 |
| --- | --- |
| 设备 | Xiaomi Mi Max 2 (`oxygen`) |
| ROM | `24.0-20261223-UNOFFICIAL-oxygen`（Android 17） |
| 内核源码 | [`halibw/android_kernel_xiaomi_oxygen`](https://github.com/halibw/android_kernel_xiaomi_oxygen) @ `9fa2452f3b50d643994545f7234b5bf8ab04f78d` |
| 内核版本 | `Linux 5.4.302-qgki`（开启 LTO + CFI） |
| KernelSU-Next | legacy 分支 @ `aff55cb161b41be6668079b32db9b8609c7640fa`，UAPI 7，版本号 `33355` / tag `v3.4.2` |
| Hook 模式 | `Manual`（内置驱动，非 LKM） |
| 管理器 | `KernelSU_Next_v3.4.2-422-g5f62366c_33777-release.apk`（dev CI 构建，UAPI 7） |
| DroidSpaces | 官方 App `v7.6.0`；`droidspaces check` → `[✓] All required features found!` |
| 容器启动 | 官方 App 点击启动 `debian13`（GPU + X11 + VirGL + PulseAudio）成功；容器内 `uname -a` 正常；并发打开 `/dev/video*` 不再 panic |
| 编译器 | AOSP clang `22.0.2` / `r596125` |
| 原 ROM boot 镜像 | `base/boot_original_20261223.img`，SHA-256 `1cb938727546ab1914bc4aef5fc6a6247dd474e9b606b9cdcab9e67b2a02751a` |
| 构建输出 | `dist/boot_ksunext_droidspaces_oxygen.img` |

刷入并重启后：

```text
$ adb shell uname -r
5.4.302-qgki

$ adb shell su -c id
uid=0(root) gid=0(root) groups=0(root) context=u:r:ksu:s0

$ adb shell su -c 'ls /proc/self/ns/'
cgroup  ipc  mnt  net  pid  pid_for_children  user  uts
```

DroidSpaces 官方 App 安装后端后，`droidspaces check` 的实际输出：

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
  ...（Cgroup v2、Cgroup namespace、New mount API、devtmpfs 等全部通过；
       仅 Owner-mapped bind mounts 未通过，该项需要内核 5.12+）

Summary:
  [✓] All required features found!
```

KernelSU-Next 管理器首页显示 **工作中 · BUILT-IN (GKI1)**、**Hook 模式 Manual**、管理器版本 `v3.4.2-422-g5f62366c (33777-7)`，无版本过低警告。完整记录见 [docs/VERIFICATION.md](docs/VERIFICATION.md)。

容器启动成功、运行信息与容器终端截图：[droidspaces-start-success.png](docs/droidspaces-start-success.png)、[droidspaces-container-running.png](docs/droidspaces-container-running.png)、[droidspaces-terminal.png](docs/droidspaces-terminal.png)。

## 一键构建

### 环境要求

- **Linux x86_64** 或 **WSL2 x86_64**（推荐 Ubuntu 24.04；Debian/Ubuntu 会自动用 `apt-get` 安装缺失依赖）
- 约 **8GB 以上内存**（LTO + CFI 链接阶段较吃内存；4GB WSL 容易 OOM）
- 至少 **12GB 可用磁盘**（首次下载约 1.3GB，解压 + 构建后实际占用约 8–12GB）
- 可访问 GitHub 的网络（支持 `HTTPS_PROXY`）
- **仓库路径不要包含空格或 `:`**（Linux 内核 Makefile 的限制）

WSL2 用户建议先在 Windows 的 `C:\Users\<你>\.wslconfig` 中确认：

```ini
[wsl2]
memory=8GB
swap=4GB
processors=8
```

修改后执行 `wsl --shutdown` 再重新进入 WSL。

### 运行

```bash
git clone <你的 GitHub 仓库地址> oxygen-ksu-droidspaces
cd oxygen-ksu-droidspaces

bash build.sh
# 也可以：chmod +x build.sh && ./build.sh
```

构建完成后输出：

```text
dist/boot_ksunext_droidspaces_oxygen.img
```

脚本会打印输出文件的 SHA-256。常用选项：

```bash
./build.sh --clean       # 清理 build/ 和 dist/ 后重新构建（.cache 保留）
JOBS=4 ./build.sh        # 限制并行编译任务数
SKIP_DEPS=1 ./build.sh   # 不自动 apt-get 安装依赖
```

首次运行会下载：内核源码 tarball（约 184MB）和 AOSP clang r596125（约 1.09GB，6 路 Range 并行；断线自动重试续传，服务器不支持 Range 时回退可续传单连接）。两者都会校验 SHA-256 并缓存在 `.cache/`。8 核机器一次完整构建约 10–20 分钟。

### 脚本做了什么

1. 检查/安装构建依赖（`make gcc flex bison patch bc python3 curl xz-utils libssl-dev libelf-dev binutils-aarch64-linux-gnu` 等）。
2. 下载并校验固定 commit 的内核源码 tarball、AOSP clang r596125，解压到 Linux 文件系统（保留内核树中的符号链接）。
3. 把 `third_party/kernelsu-next/kernel` 复制到 `drivers/kernelsu`，应用 `scripts/patch_kernel.py` 的 manual hook 补丁（exec/faccessat/stat/newfstat/read/reboot/input）。
4. 应用 `patches/droidspaces/` 中的两枚官方 GKI kABI 补丁：
   - `001.GKI-below-6.12-fix_sysvipc_kabi_6_7_8.patch`：把 `task_struct` 中的 `sysvsem` / `sysvshm` 放入 `ANDROID_KABI_USE(6/7/8)`
   - `002.5.10_or_lower_use_android_abi_padding_for_posix_mqueue.patch`：把 `user_struct.mq_bytes` 放入 `ANDROID_KABI_USE(1)`（已针对本 5.4.302 内核树的 2 个 reserve 布局适配）
5. 应用 `patches/kernel/` 中的两枚 `msm_vidc_3x` 修复补丁（来自上游 PR #2）：
   - `0001-msm-vidc_3x-Set-device_caps-on-the-video-nodes.patch`：给解码/编码节点设置 `device_caps`，恢复 V4L2 能力查询与硬件编解码；
   - `0002-msm-vidc_3x-Fix-Oops-when-two-sessions-are-open.patch`：用递增计数器命名 debugfs 实例并检查 `IS_ERR_OR_NULL()`，避免并发打开 `/dev/video*` 时 panic。
6. 使用 `config/oxygen_ksu_droidspaces.config` 作为 `.config`：在原机 `config.gz` 的基础上加入 KernelSU 配置，并启用 DroidSpaces 所需选项（`SYSVIPC`、`POSIX_MQUEUE`、`IPC_NS`、`PID_NS`、`USER_NS`、`DEVTMPFS`、`MACVLAN`、`IP6_NF_NAT`、`IP6_NF_TARGET_MASQUERADE`、`NETFILTER_XT_MATCH_RECENT`、`IP_SET_HASH_IP/NET`、`NETFILTER_XT_SET` 等）。
7. 先执行 `make security/selinux/` 生成 `flask.h`/`av_permissions.h`，再执行 `make drivers/kernelsu/` 触发 KernelSU Kbuild 对 `fs/namespace.c`、`fs/internal.h`、`include/linux/seccomp.h`、SELinux hooks/头文件的自动 backport，并编译 KSU 驱动；随后一次性编译 `Image.gz-dtb`。
8. 校验 `System.map` 中存在 `kernelsu_init`、`ksu_handle_sys_reboot`、`ksu_handle_newfstat_ret`，内核字符串包含 `welcome to KernelSU version 33355`，并校验 DroidSpaces 必需配置项全部为 `=y`。
9. 用纯 Python 的 `scripts/repack_boot.py` 把新内核放进 `base/boot_original_20261223.img`：只替换 kernel 区，保留原 ramdisk、cmdline、加载地址、OS 版本/补丁级别、页大小等 boot header 字段，并按 AOSP `mkbootimg` 算法重算 image id。**不需要 magiskboot/mkbootimg 二进制**。

## 刷入设备

前提：设备 Bootloader 已解锁；本流程只写 `boot` 分区，**不会清空用户数据**。

```bash
adb reboot bootloader
fastboot devices
fastboot flash boot dist/boot_ksunext_droidspaces_oxygen.img
fastboot reboot
```

首次启动可能需要 30–120 秒。启动后安装管理器（如果设备上还没装）：

```bash
adb install -r manager/KernelSU_Next_v3.4.2-422-g5f62366c_33777-release.apk
```

> **必须使用仓库附带的 dev 管理器（versionCode 33777，UAPI 7）。**  
> 官方稳定版 `v3.4.2`（versionCode 33355）的管理器 UAPI 只有 5，对这份内核会显示“管理器版本 5 过低，需要 7 或以上”。

### 启用 Root

KernelSU 默认只对白名单应用触发 `su` 兼容处理：

- 编辑器/终端需要 `adb shell su` 时：打开 KernelSU-Next 管理器 → 超级用户 → `Shell` → 打开“超级用户”开关。
- 给 **DroidSpaces** 授权：启动 DroidSpaces 并点击“检查 Root 权限”时，在 KernelSU-Next 管理器里打开 `Droidspaces` 的“超级用户”开关（或接受弹窗提示）。

```bash
adb shell su -c id
# uid=0(root) gid=0(root) groups=0(root) context=u:r:ksu:s0
```

### 安装并启用 DroidSpaces

DroidSpaces App 不随本仓库分发，请从官方下载最新版（本机验证版本为 `v7.6.0`）：

<https://github.com/ravindu644/Droidspaces-OSS/releases/latest>

```bash
adb install -r Droidspaces-universal-v7.6.0.apk
```

步骤：

1. 打开 DroidSpaces，授予 Root 权限（见上）；
2. 按引导点击 **Get Started → Next → Check Root Access**；
3. App 会自动安装用户态后端到 `/data/local/Droidspaces/bin`，并在 `/data/adb/modules/droidspaces` 放置开机启动模块；
4. 重启后进入 App 创建容器；
5. 可用 root shell 检查内核能力：

```bash
adb shell su -c '/data/local/Droidspaces/bin/droidspaces check'
```

应看到 `Summary: [✓] All required features found!`。

> **不需要安装任何 DroidSpaces LKM。** 当前内核已内置 PID/IPC/user namespace、devtmpfs、macvlan、IPv6 NAT 等支持；现有第三方 DroidSpaces LKM 项目面向 GKI 5.10–6.18，不能用于 5.4.302 内核。

## 回滚到原厂 ROM 的 boot

`base/boot_original_20261223.img` 是当前 ROM 包中未修改的 `boot.img`（SHA-256 已在构建脚本中固定）：

```bash
adb reboot bootloader
fastboot flash boot base/boot_original_20261223.img
fastboot reboot
```

刷入同一或更新版 ROM/OTA 会覆盖 `boot` 分区，届时需重新刷本项目的 boot 镜像。

## 自动构建与发布（GitHub Actions）

仓库包含 [`.github/workflows/build-release.yml`](.github/workflows/build-release.yml)：

- 每次向 `main` 分支 push（以及手动 `workflow_dispatch`）都会在 `ubuntu-24.04` runner 上执行 `JOBS=4 bash build.sh`；
- 成功后创建新的 GitHub Release，tag 形如 `oxygen-ds-build-<run_number>-<short_sha>`；
- Release 附件：
  - `boot_ksunext_droidspaces_oxygen.img`
  - `KernelSU_Next_v3.4.2-422-g5f62366c_33777-release.apk`
  - `SHA256SUMS.txt`
- 同时上传 30 天有效的 Actions artifact（`boot-ksunext-droidspaces-<run_number>`）；
- 同一个 workflow run 重跑且 tag 已存在时，会覆盖上传附件。

Workflow 会清理 runner 上未使用的 SDK 以腾出磁盘，并缓存 `.cache/clang-r596125.tar.gz` 与 `.cache/kernel-*.tar.gz`（`build.sh` 仍会校验大小和 SHA-256）。

## 注意事项

- **适用范围**：仅针对 Xiaomi Mi Max 2 (`oxygen`) 的 LineageOS `24.0-20261223-UNOFFICIAL-oxygen`（内核 `5.4.302-qgki`，Android 17）。其他 ROM/内核版本不能直接套用。
- **配置变化**：`config/oxygen_ksu_droidspaces.config` 基于原机 `/proc/config.gz`，新增 KernelSU 配置和 DroidSpaces 必需/可选内核选项，其余保持原厂配置（LTO/CFI、按键、模块签名等）。运行中的 `/proc/config.gz` 与构建配置一致。
- **有意保持关闭的选项**：
  - `CONFIG_CGROUP_PIDS`、`CONFIG_CFS_BANDWIDTH`：按 DroidSpaces 官方 GKI 说明，这两个选项会改变调度器/cgroup 结构布局、破坏 kABI（需要重编所有厂商模块），因此保持关闭；`droidspaces check` 会提示缺少 `CPU limit support` 和 `Process limit support`，但**所有必需项均已通过**，`--cpus`/`--pids-limit` 不可用。
  - `CONFIG_BRIDGE` 未启用：`droidspaces check` 显示 `Bridge device support` 缺失，官方说明 NAT 会使用无 bridge 的直接 veth 回退，gateway 模式不可用。
  - `Owner-mapped bind mounts` 需要内核 5.12+，5.4 内核本身不具备，属预期缺失。
- **kABI 补丁**：两枚补丁来自 Droidspaces-OSS 的 GKI 指南（6_7_8 方案），已针对本内核源码重新生成干净上下文并适配 `user_struct` 的 2 个 reserve 布局，见 `patches/droidspaces/README.md`。如果上游更新补丁集或你换用别的内核分支，请先重新检查补丁上下文。
- **msm_vidc 修复**：`msm_vidc_3x` 的 debugfs 实例目录原先用 `inst_%pK` 命名，对没有 `CAP_SYSLOG` 的进程（如 DroidSpaces 的 `ds-monitor`）会全部变成 `inst_0000000000000000`；第二个并发视频会话创建目录失败返回 `ERR_PTR(-EEXIST)`，驱动只判断 `!dir` 后解引用，导致 `Kernel panic - not syncing: Fatal exception` 并重启。DroidSpaces 在 `--gpu` 模式下启动容器时会探测全部 `/dev/video*`，因此点击启动后约在容器初始化完成时触发。两枚补丁来自 [halibw/android_kernel_xiaomi_oxygen PR #2](https://github.com/halibw/android_kernel_xiaomi_oxygen/pull/2)，见 `patches/kernel/README.md`。
- **内核模块/vermagic**：本内核只内置 KSU 驱动并生成 `Image.gz-dtb`，不编译外部 `.ko`。加载其他版本编译的第三方 `.ko` 可能因 vermagic/CRC 不匹配失败。
- **管理器更新**：不要覆盖安装官方稳定版 v3.4.2（33355）管理器，否则会出现 UAPI 5 < 7 警告。请使用 UAPI 7 的 dev 构建。
- **DroidSpaces App 不包含在仓库中**：它是独立 GPL-3.0 项目，请从官方 Release 获取；仓库只包含 GPL-3.0 内核补丁文本。
- **不要同时刷 Magisk 等其他 root 方案**。
- **`fastboot flash boot` 警告**：旧版 fastboot 尝试读取 `super` 做 AVB footer 校验时会打印 `unknown command` 警告，随后 `Writing 'boot' OKAY` 即成功。

## 目录结构

```text
.
├── build.sh                              # 一键构建入口
├── README.md
├── NOTICE.md                             # 第三方组件与许可说明
├── LICENSE                               # Apache-2.0（仅覆盖原创脚本/工作流/文档）
├── .gitattributes
├── .gitignore
├── base/
│   └── boot_original_20261223.img        # 原 ROM boot 模板
├── config/
│   └── oxygen_ksu_droidspaces.config     # 原机配置 + KSU + DroidSpaces 选项
├── docs/
│   ├── droidspaces-working.png           # DroidSpaces v7.6.0 实机首页
│   ├── ksu-working.png                   # KernelSU-Next 管理器实机截图
│   └── VERIFICATION.md                   # 构建与真机验证记录
├── manager/
│   └── KernelSU_Next_v3.4.2-422-g5f62366c_33777-release.apk
├── patches/
│   └── droidspaces/
│       ├── 001.GKI-below-6.12-fix_sysvipc_kabi_6_7_8.patch
│       ├── 002.5.10_or_lower_use_android_abi_padding_for_posix_mqueue.patch
│       └── README.md
├── patches/kernel/
│   ├── 0001-msm-vidc_3x-Set-device_caps-on-the-video-nodes.patch
│   ├── 0002-msm-vidc_3x-Fix-Oops-when-two-sessions-are-open.patch
│   └── README.md
├── scripts/
│   ├── download_range.py                 # 并行/回退下载 + SHA256 校验
│   ├── patch_kernel.py                   # kernel manual hooks + Kconfig/Makefile
│   └── repack_boot.py                    # 纯 Python boot v1 重打包
├── third_party/
│   └── kernelsu-next/
│       ├── LICENSE                       # GPL-3.0
│       ├── README.md
│       └── kernel/                       # legacy 驱动源码
└── .github/workflows/build-release.yml   # push 自动构建 + Release
```

构建产物（均在 `.gitignore` 中）：

```text
.cache/                                       # 下载的 tarball 与解压后的 clang 工具链
build/kernel/                                 # 临时内核源码树
build/out/                                    # Kbuild 输出（vmlinux/Image/Image.gz-dtb/System.map 等）
build/*.log                                   # 各步骤日志
dist/boot_ksunext_droidspaces_oxygen.img      # 最终 boot 镜像
```

## 许可与致谢

- 本仓库原创的构建脚本（`build.sh`、`scripts/*.py`）、GitHub Actions 工作流和文档采用 **Apache License, Version 2.0**，见 [LICENSE](LICENSE)。
- 第三方组件保持各自许可证，Apache-2.0 不覆盖它们；详见 [NOTICE.md](NOTICE.md)。
- 内核源码：[`halibw/android_kernel_xiaomi_oxygen`](https://github.com/halibw/android_kernel_xiaomi_oxygen)（GPL-2.0，构建时从 GitHub 下载）。
- [KernelSU-Next](https://github.com/KernelSU-Next/KernelSU-Next)（GPL-3.0）：驱动与 dev 管理器 APK。
- [DroidSpaces-OSS](https://github.com/ravindu644/Droidspaces-OSS)（GPL-3.0）：内核配置指南与 kABI 补丁来源；DroidSpaces App 不随仓库分发，请从官方 Release 安装。
- [halibw/android_kernel_xiaomi_oxygen PR #2](https://github.com/halibw/android_kernel_xiaomi_oxygen/pull/2)：msm_vidc_3x `device_caps` 与 debugfs Oops 修复补丁（作者 Rage911）。
- AOSP clang r596125 预编译工具链来自 Android Open Source Project。
- 原始 boot 镜像来自 LineageOS `24.0-20261223-UNOFFICIAL-oxygen` ROM 包（用于保留 ramdisk 与 boot header；也可用同版本 `boot.img` 通过 `ALLOW_ANY_BASE=1 BASE_BOOT=...` 替换）。
