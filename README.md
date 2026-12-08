# SukiSU Nova kernel builder for Xiaomi 10 Ultra (cas)

This repository hosts a GitHub Actions workflow that builds a flashable AnyKernel3 kernel for Xiaomi 10 Ultra (codename `cas`, SM8250) with **SukiSU Nova v3.0.0**, SUSFS and **native KPM** enabled.

## How it works

1. Clones `liyafe1997/kernel_xiaomi_sm8250_mod` branch `android15-lineage22-mod`.
2. Replaces the pinned SukiSU Ultra integration in `build.sh` with `SukiSU-Nova/SukiSU-Nova` tag `v3.0.0` (source cloned from the project's self-hosted Gitea by `kernel/setup.sh`).
3. Enables KPM the SukiSU Nova way: `CONFIG_KPM=y` plus explicit `CONFIG_KALLSYMS=y` / `CONFIG_KALLSYMS_ALL=y` (required for this Non-GKI 4.19 kernel). The old SukiSU-Ultra `patch_linux` binary-injection step is removed, since Nova compiles KPM into the kernel and the Ultra patch would conflict.
4. Runs `bash build.sh cas ksu`, which builds both AOSP and MIUI/HyperOS variants.
5. Uploads the resulting zips as a workflow artifact and publishes a GitHub Release.

## Trigger

- Push to `main`, or
- Run the workflow manually from the Actions tab.

## Flashing notes

- MIUI/HyperOS users must flash the `Kernel_MIUI_cas_*` variant.
- AOSP ROM users must flash the `Kernel_AOSP_cas_*` variant.
- The zip does not replace `dtbo`. Keep the stock or ROM-provided `dtbo`.

## Build target

- Device: Xiaomi 10 Ultra (`cas`)
- Kernel branch: `android15-lineage22-mod`
- SukiSU: `v3.0.0`
- KPM: built-in (`CONFIG_KPM=y` + `CONFIG_KALLSYMS=y` + `CONFIG_KALLSYMS_ALL=y`), no `patch_linux`
