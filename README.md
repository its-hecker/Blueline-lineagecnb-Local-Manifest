# LineageOS 24.0 (Android 17) for Google Pixel 3 (blueline)

Unofficial local manifest and build helper for a LineageOS 24.0 / Android 17 port to the Google Pixel 3, with Core GApps and KernelSU Next.

> **Experimental and unofficial.** This is not a LineageOS release and is not supported by the LineageOS project, Google or the KernelSU authors. A successful build does not prove that boot, Google sign-in, root or any particular hardware feature works on your device. Back up your data before flashing.

## At a glance

| | |
|---|---|
| Device | Google Pixel 3 |
| Codename | `blueline` |
| SoC | Qualcomm SDM845 (Snapdragon 845), arm64 |
| Base | LineageOS 24.0 (`lineage-24.0`), Android 17 |
| Product | `lineage_blueline` (built with `lunch lineage_blueline cp2a userdebug`) |
| Build type | `UNOFFICIAL` |
| Kernel | Linux 4.9.337 (`kernel/google/msm-4.9`), `b1c1_defconfig` |
| Root | KernelSU Next built into the kernel (manager v3.4.2, UAPI 5), no SUSFS |
| Google apps | Core GApps from MindTheGapps `cinnamonbun` ([what is included](#what-is-included)) |
| Maintainer | [its-hecker](https://github.com/its-hecker) |
| Manifest branch | `fix/blueline-gapps-ksun-hwcomposer-20261121` |

The Pixel 3 XL (`crosshatch`) and the Pixel 3a are not targeted. The device tree is the shared crosshatch tree, which defines `lineage_blueline`; this manifest pulls Pixel 3 vendor blobs only. Hardware specifications: [LineageOS wiki, Google Pixel 3](https://wiki.lineageos.org/devices/blueline).

## What is included

Core GApps, kept minimal:

- Google Play Store (`Phonesky`)
- Google Play Services: the original signed `PrebuiltGmsCoreVic` APK, repackaged as a privileged `/product` app
- Google Services Framework
- Google Partner Setup
- Google contacts and calendar sync adapters
- Matching Google permissions, sysconfig and initialization metadata

**Not included:** Google Assistant/Search, Pixel Launcher, Gmail, Maps, YouTube, Chrome, Setup Wizard, Android Auto, Wellbeing, TalkBack, Speech Services and the Google Restore app. Install optional apps from the Play Store.

**Why the APK is extracted.** MindTheGapps' Android 17 `cinnamonbun` arm64 source ships Play Services inside `com.google.android.gmssystem.prodvic.apex`, whose payload is EROFS. The Pixel 3's Linux 4.9 kernel cannot mount EROFS, so the stock APEX cannot run. `scripts/prepare-gapps.py` uses `fsck.erofs` on the build host to extract the same signed APK and its XML declarations into the local source tree, and the original APEX is deliberately left out. The extracted files are generated locally, ignored by Git and never committed to any repository. Only selected core modules are used, never the full `arm64-vendor.mk`.

## KernelSU Next

Root support is KernelSU Next inside the kernel, using non-GKI manual hooks (the same layout as the Infinity-X blueline integration). The manager app is **not** part of the ROM.

- `CONFIG_KSU=y` and `CONFIG_KSU_MANUAL_HOOK=y` in `b1c1_defconfig`, with Kconfig/Makefile integration under `drivers/kernelsu`.
- Manual syscall, reboot, file, stat, read, UID and input hooks.
- The driver is a Git submodule at `kernel/google/msm-4.9/KernelSU`, taken from [its-hecker/KernelSU-Next](https://github.com/its-hecker/KernelSU-Next), branch `legacy_blueline_4.9_uapi5`. That branch is upstream KernelSU-Next `legacy` at the v3.4.2 point (UAPI 5) plus later upstream fixes that do not depend on module preinit.
- The submodule revision is pinned in `build.sh` (`KSU_NEXT_PIN`). The build stops if the checked-out revision differs or the driver does not report UAPI 5.
- The KernelSU Next Kbuild compat edits (`path_umount`, SELinux helpers) are committed in the kernel tree. A build never rewrites kernel sources, and `repo sync` never sees a dirty kernel project.
- No SUSFS. SELinux stays enabled, and the existing Android 17 legacy-platform compatibility pins are preserved.

**Manager pairing.** Install the [KernelSU-Next v3.4.2 release](https://github.com/KernelSU-Next/KernelSU-Next/releases/tag/v3.4.2) manager. It and its bundled `ksud` speak UAPI 5 and refuse to run against a kernel that reports a different UAPI version. Dev/CI manager builds speak UAPI 6 and will not work with this kernel.

To move to UAPI 6 later, fast-forward `legacy_blueline_4.9_uapi5` to upstream `legacy`, change the expected UAPI in `build.sh` to 6 and bump `kernel/version.mk` in the driver.

## Source tree

Exact commits are pinned in [`blueline.xml`](blueline.xml) (and `KSU_NEXT_PIN` in [`build.sh`](build.sh)), so a checkout is reproducible. Review a pin before moving it.

| Component | Repository | Branch |
|---|---|---|
| Local manifest (this repo) | [its-hecker/Blueline-lineagecnb-Local-Manifest](https://github.com/its-hecker/Blueline-lineagecnb-Local-Manifest) | `fix/blueline-gapps-ksun-hwcomposer-20261121` |
| LineageOS base manifest | [LineageOS/android](https://github.com/LineageOS/android) | `lineage-24.0` |
| Device tree (crosshatch, defines `lineage_blueline`) | [its-hecker/android_device_google_crosshatch](https://github.com/its-hecker/android_device_google_crosshatch) | `fix/blueline-gapps-hwcomposer-20261121` |
| Kernel | [its-hecker/android_kernel_google_msm-4.9](https://github.com/its-hecker/android_kernel_google_msm-4.9) | `feat/blueline-ksun-next` |
| KernelSU Next (kernel submodule) | [its-hecker/KernelSU-Next](https://github.com/its-hecker/KernelSU-Next) | `legacy_blueline_4.9_uapi5` (upstream: [KernelSU-Next/KernelSU-Next](https://github.com/KernelSU-Next/KernelSU-Next) `legacy`) |
| Pixel 3 vendor blobs | [its-hecker/proprietary_vendor_google_blueline](https://github.com/its-hecker/proprietary_vendor_google_blueline) | `lineage-24.0` |
| Google apps | [MindTheGapps/vendor_gapps](https://github.com/MindTheGapps/vendor_gapps) | `cinnamonbun` |
| Active Edge (Elmyra) service | [LineageOS/android_packages_apps_ElmyraService](https://github.com/LineageOS/android_packages_apps_ElmyraService) | `lineage-24.0` |
| Qualcomm display HAL | [xbill9/android_hardware_qcom_sdm845_display](https://github.com/xbill9/android_hardware_qcom_sdm845_display) | `lineage-24.0` |
| Qualcomm GPS HAL | [LineageOS/android_hardware_qcom_sdm845_gps](https://github.com/LineageOS/android_hardware_qcom_sdm845_gps) | `lineage-23.2` |
| Qualcomm audio HAL | [xbill9/android_hardware_qcom_audio](https://github.com/xbill9/android_hardware_qcom_audio) | `lineage-23.2` |
| Platform compatibility forks (replace the LineageOS projects at the same paths) | [xbill9](https://github.com/xbill9): `android_system_core`, `android_system_vold`, `android_system_bpf`, `android_system_zygote`, `android_packages_modules_Connectivity` | `lineage-24.0` |
| GNU binutils 4.9 (aarch64 and arm, including gold for LTO) | [LineageOS prebuilts](https://github.com/LineageOS): `android_prebuilts_gcc_linux-x86_aarch64_aarch64-linux-android-4.9`, `android_prebuilts_gcc_linux-x86_arm_arm-linux-androideabi-4.9` | `lineage-19.1` |

The forks supply fscrypt keyring, BPF/networking and native app zygote fixes that Android 17 needs on the backported 4.9 kernel. The legacy Qualcomm HALs were removed from the Android 17 manifest. Kernel clang r416183b comes from LineageOS 24.0 itself.

### Other manifest branches

| Branch | Purpose |
|---|---|
| `main` | Vanilla LineageOS 24.0 Pixel 3 manifest (no GApps, no KernelSU Next) |
| `feat/blueline-core-gapps` | Core GApps only, no KernelSU Next |
| `feat/blueline-core-gapps-ksun` | Earlier GApps + KernelSU Next integration. Superseded by this branch: it pins an older kernel and an older KernelSU Next driver. |

## Build

### Requirements

- Ubuntu x86_64 build host set up as described in the [LineageOS build guide for the Pixel 3](https://wiki.lineageos.org/devices/blueline/build/) (packages, Java, `repo`, ccache). Android builds need a lot of disk space and RAM.
- `git-lfs`, `python3` and `erofs-utils` (provides `fsck.erofs`; alternatively point `GAPPS_FSCK_EROFS` at the binary).
- `build.sh` exports `USE_RBE=true` and was written for a host that already has Remote Build Execution (RBE) configured. On a host without RBE, delete or change the `export USE_RBE=true` line before building.

```bash
sudo apt-get install -y git-lfs erofs-utils && git lfs install
```

### Fresh build

Use a separate checkout so an existing vanilla build stays untouched.

```bash
BRANCH=fix/blueline-gapps-ksun-hwcomposer-20261121

mkdir -p ~/lineageos-blueline-ksun
cd ~/lineageos-blueline-ksun

repo init -u https://github.com/LineageOS/android.git \
  -b lineage-24.0 --git-lfs --no-clone-bundle

git clone --branch "$BRANCH" \
  https://github.com/its-hecker/Blueline-lineagecnb-Local-Manifest.git \
  .repo/local_manifests

repo sync -c --fail-fast --no-clone-bundle --no-tags

bash .repo/local_manifests/build.sh --check

LINEAGE_BUILD_VARIANT=userdebug bash .repo/local_manifests/build.sh
```

### Existing checkout

Make sure `.repo/local_manifests` has no uncommitted edits, then switch it to this branch:

```bash
BRANCH=fix/blueline-gapps-ksun-hwcomposer-20261121
cd ~/lineageos-blueline                       # your existing checkout

git -C .repo/local_manifests status --short   # must print nothing
git -C .repo/local_manifests fetch origin "$BRANCH"
git -C .repo/local_manifests checkout -B "$BRANCH" "origin/$BRANCH"
```

A checkout that built an older KernelSU Next pin may have a dirty kernel project, because the old KernelSU Kbuild edited kernel sources while compiling, and `repo` refuses to update a dirty project. Look first, then discard those edits (this drops any local changes of your own in that project):

```bash
git -C kernel/google/msm-4.9 status --short   # expect only fs/, security/selinux/, include/linux/seccomp.h
git -C kernel/google/msm-4.9 checkout -- .
```

Then sync and build as above:

```bash
repo sync -c --fail-fast --no-clone-bundle --no-tags
bash .repo/local_manifests/build.sh --check
LINEAGE_BUILD_VARIANT=userdebug bash .repo/local_manifests/build.sh
```

### Helper modes and options

Run `build.sh` from the root of the source checkout.

| Mode | What it does |
|---|---|
| *(none)* | Full build |
| `--check` | Verifies sources, tools and KernelSU Next wiring. Compiles nothing. |
| `--prepare-only` | Prepares vendor blobs and extracts the core GApps, without compiling |

| Variable | Default | Effect |
|---|---|---|
| `LINEAGE_BUILD_VARIANT` | `eng` | `eng` or `userdebug` |
| `LINEAGE_BUILD_JOBS` | Android's default parallelism | Positive integer, passed to `m bacon` as `-j` |
| `PIXEL3_DEV_USB_ADB` | `true` on `eng`/`userdebug` | With `true`, USB debugging is on by default and any connected computer is accepted without the RSA prompt (`ro.adb.secure=0`). Set `false` for normal authorization. See the device tree's [development notes](https://github.com/its-hecker/android_device_google_crosshatch/blob/fix/blueline-gapps-hwcomposer-20261121/development/README.md). |
| `GAPPS_FSCK_EROFS` | `fsck.erofs` on `PATH` | Path to the host `fsck.erofs` binary |

### What the helper does

1. Checks that every required source path and tool exists, and that `b1c1_defconfig` enables KernelSU Next with manual hooks.
2. Initializes the pinned KernelSU Next submodule, verifies its revision against `KSU_NEXT_PIN` and requires UAPI 5.
3. Runs `scripts/prepare-vendor.py`: applies the device tree's blob fixups to the synced vendor repository and regenerates its makefiles. No phone or factory image is needed.
4. Runs `scripts/prepare-gapps.py`: extracts Play Services from the EROFS APEX (see [What is included](#what-is-included)).
5. Runs `lunch lineage_blueline cp2a <variant>`, `m kernelconfig`, then `scripts/check-kernel-config.py`, which rejects a kernel config without SELinux, SELinux networking and KernelSU Next manual hooks.
6. Runs `m bacon`, then confirms that the Qualcomm hardware composer module exists and `ro.hardware.hwcomposer=qcom` is set in the vendor properties.

Output is in `out/target/product/blueline/` and the log in `out/build-logs/`. Building does not flash the phone.

## Verify a build

Pinned KernelSU Next source, UAPI version and generated kernel config:

```bash
test "$(git -C kernel/google/msm-4.9/KernelSU rev-parse HEAD)" = \
     "$(sed -n 's/^KSU_NEXT_PIN=//p' .repo/local_manifests/build.sh)" && echo "KSU pin OK"
grep KERNEL_SU_UAPI_VERSION kernel/google/msm-4.9/KernelSU/uapi/supercall.h   # must be 5
grep '^CONFIG_KSU' out/target/product/blueline/obj/KERNEL_OBJ/.config         # CONFIG_KSU=y and CONFIG_KSU_MANUAL_HOOK=y
```

ROM packages:

```bash
test -f out/target/product/blueline/product/priv-app/HeckerGmsCoreCompat/HeckerGmsCoreCompat.apk
test -f out/target/product/blueline/product/priv-app/Phonesky/Phonesky.apk
test ! -f out/target/product/blueline/product/apex/com.google.android.gmssystem.prodvic.apex
```

After flashing and booting, check that Android knows all three Google packages and that Google sign-in and the Play Store work:

```bash
adb shell pm path com.google.android.gms
adb shell pm path com.google.android.gsf
adb shell pm path com.android.vending
```

Check the kernel log for KernelSU Next and for lockups. After the manager is installed and opened, the first command should show `Crowning manager: <package>(uid=...)`. The second command should print nothing:

```bash
adb root
adb shell "dmesg | grep -iE 'ksu|kernelsu|crowning'"
adb shell "dmesg | grep -iE 'soft lockup|rcu.*stall|scheduling while atomic'"
```

## Install

Installation follows the usual LineageOS flow for the Pixel 3 (unlocked bootloader, LineageOS Recovery, `adb sideload`). The official [install guide for blueline](https://wiki.lineageos.org/devices/blueline/install/) is a good reference, with two cautions: it is written for official builds, so read its firmware requirements (it expects the stock Android 12 baseline) and do not assume they apply unchanged to this port. Use the package and images from `out/target/product/blueline/`.

- Google apps are built in; no separate GApps package is needed.
- Switching between vanilla and GApps builds can require a clean installation, depending on the previous Google package state.
- After the first boot, install the KernelSU-Next **v3.4.2** manager, then run the on-device checks above.

## Troubleshooting

- **`remove-project element specifies non-existent project`**: the manifest replaces upstream projects by name, and LineageOS renamed or dropped one. Compare the `remove-project` names in `blueline.xml` with `.repo/manifests/default.xml` (for example `grep -n 'system/zygote' .repo/manifests/default.xml`) and correct the name.
- **`Missing source/tool: ...`**: `repo sync` has not finished. Re-run it, then `build.sh --check`.
- **`Unexpected KernelSU Next revision`**: the kernel project is not at the revision pinned in `blueline.xml`, or the submodule is out of date. Fix the kernel checkout, then run `git -C kernel/google/msm-4.9 submodule update --init -- KernelSU`.
- **`fsck.erofs not found`**: install `erofs-utils` or set `GAPPS_FSCK_EROFS`.
- **`repo sync` refuses to update the kernel project**: see [Existing checkout](#existing-checkout).
- **The manager reports "Not supported | Not integrated"**: the kernel did not recognise the manager, or the manager is too old for the driver. Install the v3.4.2 release manager; the older v1.0.x managers talk to the kernel through `prctl` and cannot work with this driver. Then run `adb root` and `adb shell "dmesg | grep -iE 'ksu|crowning'"`. A healthy boot logs `Crowning manager: <package>(uid=...)`.
- **The manager refuses to run or reports a UAPI mismatch**: use the v3.4.2 release manager, not a dev/CI build.
- **Build fails while setting up RBE**: the host has no RBE configuration. See [Requirements](#requirements).
- **`FATAL: Qualcomm hardware composer is missing`** or a missing `ro.hardware.hwcomposer=qcom`: the display-boot fix is not in the build. Check that `device/google/crosshatch` is at the revision pinned in `blueline.xml`.

## Repository layout

| Path | Purpose |
|---|---|
| `blueline.xml` | Repo local manifest: projects, forks and pins |
| `build.sh` | Build helper (`--check`, `--prepare-only`, full build) |
| `scripts/prepare-vendor.py` | Applies the device tree's blob fixups and regenerates vendor makefiles |
| `scripts/prepare-gapps.py` | Extracts Play Services from the EROFS APEX into the source tree |
| `scripts/check-kernel-config.py` | Rejects kernel configs that lack SELinux or KernelSU Next |

## Maintainer and support

- Maintainer: [its-hecker](https://github.com/its-hecker)
- Bugs and questions: [GitHub issues](https://github.com/its-hecker/Blueline-lineagecnb-Local-Manifest/issues)

When reporting a problem, include the manifest commit (`git -C .repo/local_manifests rev-parse HEAD`), the build log from `out/build-logs/`, and for device problems `adb logcat -b all -v threadtime` and the `dmesg` output from the checks above. Hardware status is not tracked in this repository; reports of what works and what does not are welcome.

## Credits

- [LineageOS](https://github.com/LineageOS): base platform, Pixel 3 support work and the `blueline` documentation on the [LineageOS wiki](https://wiki.lineageos.org/devices/blueline).
- [crDroid](https://github.com/crdroidandroid): the Android 17 Pixel 3 device-tree groundwork that the device tree branch starts from (`crdroid-17.0`).
- [xbill9](https://github.com/xbill9): the legacy 4.9 Android 17 compatibility forks (system core, vold, bpf, zygote, Connectivity, Qualcomm display and audio).
- [MindTheGapps](https://github.com/MindTheGapps/vendor_gapps): Google apps packaging for Android 17.
- [KernelSU-Next](https://github.com/KernelSU-Next/KernelSU-Next) and [KernelSU](https://github.com/tiann/KernelSU): the root solution and its upstream.
- Infinity-X: the blueline KernelSU Next manual-hook integration used as the reference layout.
- The Pixel device contributors whose trees and kernels this work builds on.

## License and disclaimer

This repository contains only a repo manifest and build helper scripts. Every project it references keeps its own license (AOSP and LineageOS: Apache-2.0; Linux kernel and KernelSU: GPL-2.0). Google's apps are proprietary and are never stored in these repositories.

This project is not affiliated with or endorsed by Google, the LineageOS project or the KernelSU projects. Pixel and Android are trademarks of Google LLC. Everything is provided as is, without warranty. Flashing can erase data and may void your warranty.

## Changelog

- **2026-12-02**: Fixed KernelSU Next manager detection on Linux 4.9. The driver called the 4.14+ form of `kernel_read()`, which this kernel does not have, so the manager signature check and the `packages.list` parser always failed and the manager reported "Not integrated". All such reads now go through `ksu_kernel_read_compat()`. Kernel and KernelSU Next pins updated.
- **2026-12-01**: KernelSU Next moved to upstream `legacy` at v3.4.2 parity (UAPI 5) on `legacy_blueline_4.9_uapi5`, with later upstream fixes for SELinux policy handling, the package observer, and file-reference and `init.rc` bind-mount handling. The Kbuild compat edits are now committed in the kernel tree. `build.sh` fails fast unless the driver reports UAPI 5. The `remove-project` name for `system/zygote` now matches the current LineageOS manifest. README rewritten.
- **2026-11-24**: Pinned KernelSU Next `d53cccc`; the kernel includes the Linux 4.9 `kernel_read()` fix for manager detection.
- **2026-11-21**: Dedicated KernelSU Next kernel branch with a pinned submodule and generated-config checks. Display-boot (hardware composer) fix integrated into the GApps + KernelSU Next build. Isolated GApps + KernelSU Next variant documented.
