# DroidSpaces GKI kABI patches

These two patches are adapted from the DroidSpaces-OSS kernel configuration
guide for GKI kernels 5.4 – 6.11. They allow `CONFIG_SYSVIPC`,
`CONFIG_IPC_NS` and `CONFIG_POSIX_MQUEUE` to be enabled without moving fields
inside `struct task_struct` / `struct user_struct` in this kernel tree.

Upstream source (DroidSpaces-OSS repository is licensed GPL-3.0; the adapted
kernel patches remain subject to the upstream project's licensing):

- https://github.com/ravindu644/Droidspaces-OSS
- `Documentation/resources/kernel-patches/GKI/below-kernel-6.12/`
  - `001.GKI-below-6.12-fix_sysvipc_kabi_6_7_8.patch`
  - `002.5.10_or_lower_use_android_abi_padding_for_posix_mqueue.patch`
- Guide: https://github.com/ravindu644/Droidspaces-OSS/blob/main/Documentation/Kernel-Configuration.md

## What is adapted here

- `001.GKI-below-6.12-fix_sysvipc_kabi_6_7_8.patch`: uses the same
  `ANDROID_KABI_USE(6/7/8)` layout, regenerated against this
  `android_kernel_xiaomi_oxygen` tree so it applies without fuzz.
- `002.5.10_or_lower_use_android_abi_padding_for_posix_mqueue.patch`: this
  5.4.302 tree's `struct user_struct` only has `ANDROID_KABI_RESERVE(1..2)`
  and no `ANDROID_OEM_DATA_ARRAY(1, 2)` (the upstream patch expects newer
  branches with the OEM array). The adapted hunk puts `mq_bytes` into
  `ANDROID_KABI_USE(1, ...)` and keeps reserve 2, preserving the layout.

The build script applies both patches before compiling. They are required
because this kernel uses the GKI 5.4 layout where `SYSVIPC`, `IPC_NS` and
`POSIX_MQUEUE` add fields to `task_struct` / `user_struct`; the patches move
those fields into Android's reserved ABI padding instead of shifting offsets.
