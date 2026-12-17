# iDroid 0.10 + Mali-G68 integration report

## Result

This package is based on the supplied **iDroid 0.10** tree. It retains the upstream 0.10 files and pinned GPU source/patch series, then adds a narrow Mali-G68-specific compatibility path derived from the supplied 0.9 experimental archive. The integration does **not** replace the 0.10 GPU implementation with the older 0.9 implementation.

The resulting source archive is a source integration, **not a compiled APK/IPA or a device-validated release**. A complete Xcode/Android NDK build and on-device validation could not be run in this environment; see the test table below.

## Archive comparison

Both input ZIP files passed `ZipFile.testzip()` with no corrupt entries.

| Measure | iDroid 0.10 | Experimental 0.9 |
|---|---:|---:|
| ZIP entries | 1,133 | 879 |
| Regular files | 1,047 | 808 |
| Directories, excluding archive wrapper | 85 | 70 |
| Uncompressed file bytes | 14,339,791 | 10,213,066 |
| Compressed archive bytes | 3,989,680 | 2,920,600 |

Across normalized relative file paths: **799** paths occur in both archives; **432** have identical SHA-256 content; **367** have changed contents; **248** occur only in 0.10; and **9** occur only in experimental 0.9. Directory comparison: 70 shared directories, 15 0.10-only directories, and no experimental-only directory. The 15 0.10-only directories are documented in the full archive comparison file.

A hash-based exact-content scan found no same-content rename/move pairs. This only rules out byte-identical moves; it cannot detect files that were renamed and also edited. The full path lists are in `archive-comparison.md`.

## 0.10 code retained

- The complete 0.10 project was used as the merge base: app, guest, kernel, firmware tooling, resources, docs, scripts, tests, workflows, and all non-Mali functionality remain from that tree.
- The 0.10 `metal2vulkan`, `reims-vgpu`, Mesa and related dependency pins were retained. In particular, the checked-in source lock references `reims-vgpu` `35ae0d81e4ed4563c852cbee201f7913cca32817`, `metal2vulkan` `13d88d6e636b3b8052906604d8ec29a11eb212ec`, `libadrenotools` `8fae8ce254dfc1344527e05301e43f37dea2df80`, and Mesa `fe24cbaefe403aad62f8f4705612a68cbf68cc9a`.
- The 0.10 patch manifests were preserved: 70 metal2vulkan patches, 44 reims-vgpu patches, and 1 Mesa patch (115 total). The manifest check found no duplicate entries, absent patch files, or unreferenced `.patch` files.
- Existing 0.10 Vulkan adapter behavior, app GPU host, renderer and resource handling, audio/camera/networking guest components, and update flows were not replaced with the older branch.
- Existing 0.10 shader-cache environment and small-floor implementation were retained; this integration does not claim that cache or buffer tuning has been benchmarked on the target device.

## Mali-G68 changes integrated

### Exact driver feature shim

`gpu/host/vulkan_adapt.c` now includes the experimental Mali-G68 match in addition to the upstream Mali-G78 case. The G68 path requires all of:

- Vulkan vendor ID `0x13B5` (ARM);
- device name exactly `Mali-G68`;
- device ID `0x92041010`;
- driver version exactly `0x09801000`.

The source report in the supplied experimental archive identifies the target build as `v1.r38p1-01eac0-mbs2v41_0.0b37450fbb12e582df79a7906d0ad856`, Vulkan 1.3.219. Its archived `vk_int64_probe` says `shaderInt64` was not advertised but tested integer operations and buffer-device-address loads matched CPU results for the test vectors. That evidence is specific to the stated driver and those inputs; it is not Vulkan conformance or proof for arbitrary shaders.

When `--adapt` is active and the exact device/driver match is found, the wrapper exposes `shaderInt64` to the guest feature query and suppresses that bit in the device-create request sent to the actual driver, both for `pEnabledFeatures` and a `VkPhysicalDeviceFeatures2` node. The Vulkan 1.3 device remains on its native API path: this change does not fake a Vulkan version or force unsupported capabilities. Other Mali devices and other G68 driver builds do not match this exception.

The shim remains gated by `IDROID_VULKAN_ADAPT` (`--adapt`); it is not applied on ordinary system-driver launches.

### Device attempt and driver selection

`app/src/dev/idroid/panel/Gpu.java` includes an exact Android model/SoC check (`SM-A266B` and `s5e8835`) for ordering the system-driver adapted small-floor attempt. The native Vulkan match remains the independent check for applying the shader feature exception. This Android-side check only chooses the attempt order; it cannot establish the live GPU driver version.

The experimental branch's non-Qualcomm SoC filtering for automatic Turnip selection was also brought forward. Turnip remains available when explicitly selected in Settings, but an automatically selected Adreno-only Turnip attempt is skipped when the SoC manufacturer positively identifies Samsung/LSI, MediaTek, Google, Unisoc, Spreadtrum, or HiSilicon. Unknown SoCs are not blocked by this helper.

### Small-floor caveat

The 0.10 `M2V_SMALL_FLOOR` is preserved, not reimplemented. The current patch relaxes the `shaderOutputLayer` requirement and lowers the compute workgroup requirement to 512; it does not add missing blend capabilities. The upstream GPU documentation notes that a small-floor configuration can leave `backboardd` compositing on the CPU. Therefore, the prioritized A26 attempt is a compatibility attempt, not a promise of fully GPU-composited iOS UI, 120 Hz rendering, or higher frame rate. The app's existing small-floor behavior retains its 60 Hz target and frame hints.

## Conflicts and rejected changes

The eight patch files present only in experimental 0.9 were inspected individually. They were not blindly appended to the 0.10 patch queues:

| Experimental-only patch | Integration decision |
|---|---|
| `metal2vulkan/A-kernel-s-volatile-images-take-the-Vulkan-memory-mo.patch` | Not transferred: it addresses a PowerVR C-series driver pipeline fault, not Mali-G68. No A26 evidence ties this path to a target bottleneck. |
| `metal2vulkan/In-place-reads-in-primitive-order-VK_EXT_rasterizati.patch` | Not transferred as an old patch: 0.10 already has a broader, newer rasterization-order/read fallback series (`Without-rasterization-order…`, `With-rasterization-order…`, `Runtime-order-in-place-reads…`, and related lowering paths), plus its current extension handling. Reapplying the older implementation risks conflicting with those updated paths. |
| `metal2vulkan/Runtime-cache-VkFramebuffer-objects-across-passes-wi.patch` | Not transferred: its measured motivation is high framebuffer churn on a Qualcomm Adreno 830/macOS workload. No evidence shows that framebuffer creation is a Galaxy A26 Mali-G68 bottleneck, and the 241-line cache/lifetime change was not benchmarked on this source pin. |
| `metal2vulkan/Test-camera-usage-and-odd-extents-on-two-plane-RGB-r.patch` | Superseded by the 0.10 `Test-camera-usage-and-extent-checks-on-two-plane-RGB.patch`, which retains the `YcbcrPlanesRender420` case and tests the updated 14×10 / odd 15×9 cases and guard bytes. |
| `reims-vgpu/A-buffer-bound-to-a-slot-an-index-buffer-and-a-textu.patch` | Not copied over the newer 0.10 implementation. 0.10 contains the matching writable-slot exposure and read-only copied-buffer merge/scan optimizations (`Runtime-expose-writable-vertex-fragment-buffer-slot…` and `copied-skip-merge_back-on-read-only-shader-buffers…`) in its current patch series. |
| `reims-vgpu/Keep-rt-s-invalid-resource-and-submission-out-of-mem.patch` | Explicitly rejected: the patch itself is marked `Upstream-Status: Inappropriate` for compatibility with the newer metal2vulkan pin. |
| `reims-vgpu/bundle-do-not-wait-for-replaceRegion-blit-completion.patch` | Not transferred: 0.10 already carries a later GPU-timeline ordering implementation, `bundle-order-asynchronous-replaceRegion-uploads-on-t.patch`, which handles cross-queue visibility and keeps synchronous fallback cases. The older wait-removal patch is not substituted for it. |
| `reims-vgpu/rt-YCBCR10_420_2P-505-over-a-surface-s-two-planes.patch` | Not transferred: it expands 10-bit YCbCr (`x420`/`xf20`) IOSurface import, but its context is tied to the older reims-vgpu source and has not been rebased against the 0.10 pin. No 10-bit decode/camera test on the target is supplied. This specific surface-format expansion remains unintegrated and is called out below. |

The other experimental-only file, `docs/gpu/mali-g68.md`, was reviewed and its device/driver evidence was carried into the 0.10 documentation. The 0.10 source lock and complete patch manifests were preserved rather than replacing them with older pin-dependent queues.

- **No global `shaderInt64` override.** The compatibility feature is restricted to the exact device/driver tuple and to `--adapt`; it is not enabled for other Mali models, future Samsung builds, or arbitrary ARM Vulkan devices.
- **No forced Vulkan API version or unsupported feature flags.** The native Vulkan 1.3 path remains native. Only the exact probed feature bit is altered for the guest-facing feature query, and it is not requested from the vendor driver.
- **No Adreno/Qualcomm GPU assumptions.** The Galaxy A26 path uses its system Mali driver; Turnip is not promoted automatically on positively identified Samsung Exynos.
- **No speculative buffer/thread/cache inflation.** Larger allocations, more worker threads, forced synchronization changes, disabled safety checks, or invented shader-cache settings were not introduced without profiling evidence. No performance multiplier is claimed.
- **No guest feature stubs or removals.** Camera, audio, networking, display, touch, firmware and update sources remain in the 0.10 baseline; however, they have not been runtime-tested after this merge.

## Build system findings

- 0.10 already contains a workaround for the historical `CoreAudio/AudioServerPlugIn.h` include failure: `scripts/build-audio.sh` checks the iPhoneOS SDK headers and, when needed, adds only the missing CoreAudio HAL headers from the macOS SDK using `-idirafter`, while keeping the iPhoneOS SDK, framework and linker target. This was retained.
- The 0.10 APK workflow currently pins `XCODE_VERSION: "27.2"`, runs on `xcode-27`, and uses iOS deployment target 27.0 in the audio build script. No evidence in the supplied archives establishes that Xcode 26 can build this target, so the workflow was not downgraded or modified.
- The workflows and GitHub Actions scripts are the 0.10 versions. The ZIP stores the project contents at its root (including `.github/`); GitHub Actions will run after the ZIP contents are committed/extracted into the repository root. Uploading the ZIP as a single binary file to a repository does not itself populate that root.

## Tests performed

| Test | Result |
|---|---|
| `zipfile.testzip()` on both input archives | PASS; no corrupt ZIP entries |
| Shell syntax (`bash -n`) for `.sh` scripts | PASS |
| Parse XML and plist files | PASS; 180 files parsed |
| Parse YAML files | PASS; 13 files parsed |
| GPU patch-manifest integrity | PASS; 115 entries, no duplicates/missing/orphan patches |
| `sh tests/host/triagelogtest.sh` | PASS after restoring executable bits from original archive metadata; all checks passed |
| `python3 tests/android/test_translations.py` | PASS; 7 tests |
| `python3 scripts/check-translations.py` | PASS; exit status 0 |
| `.github/scripts/cache-prune.test.cjs` | PASS; 6 tests |
| `.github/scripts/issue-triage.test.cjs` | PASS; 72 tests |
| `.github/scripts/pr-review.test.cjs` | PASS; 60 tests |
| `scripts/test-host.sh build` | BLOCKED; the runner has no configured Android NDK at `/home/oai/dev/env/android-sdk/ndk/29.0.14206865` |
| `go test ./...` in `tools/fwprep` | BLOCKED; Go requested toolchain 1.26 and download failed because the environment could not resolve/reach `proxy.golang.org` |
| Vulkan adapter C regression executable | NOT BUILT; Vulkan headers and the required NDK/toolchain are unavailable |
| Android APK / ARM64 native build | NOT BUILT; Android NDK is unavailable |
| iOS guest components / Metal bundles | NOT BUILT; `xcodebuild`/Xcode SDKs are unavailable in this Linux environment |
| Galaxy A26 runtime tests | NOT RUN; no physical device connection or device logs available in this task |

The additional regression coverage in `tests/host/vulkanadapttest.c` covers the exact G68 filter, feature query, `pEnabledFeatures` suppression, and the pNext form. `tests/android/GpuDriverTest.java` also now checks the non-Qualcomm SoC classifier used to avoid automatic Turnip probing. Both test additions are source-added but **not executed** here: the native test binary lacks the NDK/Vulkan headers, and Android test classes require the workflow's Android SDK/class output. They must pass in a suitably provisioned CI/build environment before treating the source path as validated.

## Remaining A26-specific limitations

1. The experimental GPU evidence identifies one exact Samsung driver build. A later OTA or Android/One UI update may change the driver version; if it does, the shim intentionally stops matching until a new probe validates that build.
2. The shaderInt64 exception relies on non-conformance behavior because the driver does not advertise the feature. Complex shaders, longer workloads, race/synchronization behavior, rendering output and device-loss paths remain unproven.
3. The 512-thread small floor does not provide missing blend features. The full guest compositor may continue to use CPU composition; the 60 Hz target is retained rather than forcing 120 Hz.
4. The experimental-only `YCBCR10_420_2P` (`x420`/`xf20`) two-plane IOSurface mapping was not ported to the 0.10 source pin. The 0.10 8-bit 4:2:0 camera surface tests are retained, but this 10-bit surface mapping needs a rebase and target video-decoding test before it can be enabled safely.
5. No on-device measurements were produced for FPS/frame pacing, CPU utilization, RAM, shader compilation, thermal throttling, camera, audio, video, networking or repeated host restarts. No quantified performance gain is asserted.
6. The feature shim's pNext handling temporarily redirects the matching `VkPhysicalDeviceFeatures2` link during the synchronous `vkCreateDevice` call and restores it before return. It is covered by an added regression test but that test could not be compiled or run in this environment.

## Final status

**Source integration created; static checks listed above passed. Full compilation and target-device validation remain outstanding.** Do not treat this ZIP as a successfully compiled or device-certified build until the blocked build and runtime tests pass.
