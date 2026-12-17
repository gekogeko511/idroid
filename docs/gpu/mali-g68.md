# Mali-G68: Galaxy A26 5G (SM-A266B)

## Exact driver evidence carried from the experimental 0.9 branch

The supplied on-device `vk_int64_probe 1.0` report identifies:

- GPU: ARM Mali-G68, vendor `0x13b5`, device `0x92041010`.
- Vulkan API: `1.3.219`.
- Driver: `v1.r38p1-01eac0-mbs2v41_0.0b37450fbb12e582df79a7906d0ad856`, reported version `0x09801000`.
- `shaderInt64`: not advertised; `bufferDeviceAddress`: advertised.
- Compute limits: 512 invocations and `[512, 512, 512]` workgroup dimensions.

The archived probe says its INFO and CONTROL checks passed; its INT64 phase compared listed 64-bit
integer operations with CPU results (256 cases per operation) and reported zero mismatches; its BDA
phase reported zero mismatches. This is evidence for that exact driver build and those tested inputs,
not Vulkan conformance. Vulkan does not permit applications to enable a feature the driver does not
advertise, and this compatibility path does not ask the driver to enable it.

## 0.10 integration

- `gpu/host/vulkan_adapt.c` recognizes the Mali-G68 only when the vendor, device name, device ID,
  and driver version match the exact values above, and only while the host is running the explicit
  `--adapt` path. It exposes `shaderInt64` to the guest runtime
  after the underlying query reports it absent, while suppressing that bit in both supported
  `vkCreateDevice` feature declaration forms (`pEnabledFeatures` and a `VkPhysicalDeviceFeatures2`
  chain node). Original caller memory and pNext links are restored unchanged.
- The feature-only shim also runs for this exact Vulkan 1.3 device. It does **not** make the Mali-G68
  pretend to be a Vulkan 1.3 device; it leaves the 1.3 driver path native and only applies the
  narrowly-scoped feature workaround.
- `app/src/dev/idroid/panel/Gpu.java` prioritizes the system-driver `--adapt` attempt with
  `M2V_SMALL_FLOOR=1` only on `SM-A266B` / `s5e8835`, when the adapter library is present. The native
  Vulkan check independently verifies the exact GPU and driver before applying the INT64 shim.
- Driver selection skips an automatic Turnip attempt on positively identified non-Qualcomm SoCs
  (including Samsung Exynos); an explicit Turnip selection in Settings remains honored. This avoids
  probing an Adreno-only driver on the A26 and does not change the system Mali driver path.
- The small floor is the existing 0.10 runtime path: it omits `shaderOutputLayer` from its required
  floor and lowers the compute workgroup requirement to 512. It does not waive `shaderInt64`; the
  exact feature shim above is separate. The path retains the upstream Android frame hints and the
  existing 60 Hz target for small-floor rendering.

## Limits

The feature override remains outside the Vulkan feature contract. The archived compute probe does
not cover arbitrary shaders, all integer edge cases, long-running workloads, future Samsung driver
updates, device loss, thermal stability, or visual correctness of the complete iOS guest. The app
checks the model/SoC only to choose attempt order; the native adapter's exact GPU/driver filter is the
safety gate for the feature workaround. On a driver mismatch, `shaderInt64` is not exposed by this
special path and the regular Vulkan capability check remains in force.

This source integration has host-side regression tests added, but has not been built with the Android
NDK/Xcode toolchains or run on the Galaxy A26 in this environment. Device validation is still needed
for guest boot, rendering, frame pacing, camera, audio, thermals, and repeated host restarts.
