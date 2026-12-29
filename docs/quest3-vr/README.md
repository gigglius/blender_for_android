# Quest 3 VR port — Android fork integration plan

Target repository: `gigglius/blender_for_android`
Working branch: `quest3-vr`
Target device: Meta Quest 3 (Android ARM64, Vulkan, OpenXR)

This work continues from this Android fork, not the upstream desktop fork. Preserve its existing Android build, APK packaging, feature configurations, input behavior, and Vulkan path.

## Source-backed baseline

The repository is an existing Blender Android port, documented as ARM64 and Vulkan-tested on a Galaxy S24 Ultra. It includes:
- A NativeActivity entry point in `intern/ghost/intern/GHOST_AndroidMain.cc`.
- Android GHOST system, window, and system-path implementations.
- Android Vulkan window/context setup in `GHOST_WindowAndroid.cc`.
- A dependency cross-build and APK packaging pipeline under `build_files/android/`.
- Full and lite feature configurations and a Python build driver.

The current shared Android feature file explicitly sets `WITH_XR_OPENXR OFF`. The GHOST CMake file already has an Android platform branch, but the OpenXR platform-definition logic must be audited separately. Therefore the Android foundation exists; the next work is to re-enable and correctly integrate OpenXR for Android rather than create a second Android window backend.

## Quest 3 implementation sequence

1. **OpenXR build enablement**
   - Trace how `WITH_XR_OPENXR` is forced off in Android feature presets and how OpenXR SDK headers/loader are provided to the Android target.
   - Add a Quest-specific option/configuration so ordinary Android builds can remain non-XR and desktop builds remain unchanged.
   - Ensure the Android OpenXR platform macros and loader linkage are correct; do not inherit Linux desktop OpenXR macros just because Android is UNIX-like.

2. **Android runtime bootstrap**
   - Pass the NativeActivity/JavaVM context required by the Android OpenXR loader.
   - Initialize instance and HMD system, enumerate required extensions, and handle Android pause/resume plus OpenXR READY/STOPPING/LOSS_PENDING lifecycle.
   - Keep the standard Blender Android launch path working when VR is unavailable or disabled.

3. **OpenXR + Vulkan**
   - Query OpenXR's Vulkan requirements and select the runtime-compatible Vulkan physical device.
   - Create or adopt the Vulkan instance/device/queue in a way consistent with Blender's GPU backend and the runtime.
   - Establish queue synchronization and runtime-owned swapchain image ownership correctly.

4. **Independent stereo viewport**
   - Create per-eye OpenXR swapchains.
   - Use predicted display time, locate both views, and feed each eye's pose and FOV into Blender's viewport camera path.
   - Render the Blender scene separately for each eye and submit both images. A duplicated mono frame is not stereo VR.

5. **Quest Touch interaction and VR workspace**
   - Bind left/right controller poses, grip/aim, buttons, triggers, thumbsticks, and haptics.
   - Map controller interactions to Blender-native selection and transform operators, tools, undo/redo, and sculpt workflows.
   - Add VR-accessible floating tool, properties/material, and timeline interfaces while retaining desktop and touch workflows.

6. **Quest build and validation**
   - Add a reproducible Quest ARM64 build variant and CI path using the existing Android build scripts.
   - Validate install/launch, OpenXR session, both eyes, controller input, suspend/resume, and performance on actual Quest 3 hardware.
   - Keep build success separate from hardware-validation claims.

## Implemented Android OpenXR bootstrap

The `quest3-vr` branch now has an opt-in Android OpenXR build path:

- `WITH_XR_OPENXR_ANDROID` defaults to OFF for Android targets; the normal full/lite APK configurations remain non-XR by default.
- GHOST selects `XR_USE_PLATFORM_ANDROID` rather than the Linux X11/Wayland platform definitions.
- Android OpenXR headers include the NativeActivity/JNI platform declarations.
- Before enumerating OpenXR extensions, GHOST initializes the loader with the NativeActivity JavaVM and Activity context using `xrInitializeLoaderKHR`.
- `xrCreateInstance` now chains `XrInstanceCreateInfoAndroidKHR` and requires `XR_KHR_android_create_instance`.
- The Android dependency builder can cross-compile Khronos `libopenxr_loader.so`; the existing APK dependency scanner will package it when `libblender.so` links against it.
- `build.py --openxr` enables the feature and automatically reconfigures/repackages the selected Android build.

Build steps:

```bash
build_files/android/deps/build.sh openxr
python3 build_files/android/build.py full --openxr
```

The OpenXR SDK/loader must be built for the same Android ABI and dependency prefix as the Blender APK. This bootstrap does not yet claim a successful build or Quest runtime launch.

## Remaining integration work

1. **Vulkan device ownership and synchronization**
   - Confirm the Android Vulkan context and OpenXR runtime use the same physical device.
   - Query OpenXR Vulkan requirements before device creation.
   - Integrate the runtime-compatible Vulkan instance/device/queue with Blender's GPU backend, and synchronize shared queue use.

2. **Android lifecycle and stereo session**
   - Drive OpenXR READY/STOPPING/LOSS_PENDING and Android pause/resume transitions.
   - Connect the existing per-view swapchain renderer to the Android session loop.
   - Verify independent left/right viewport rendering using each `XrView` pose and FOV.

3. **Quest Touch interaction and VR workspace**
   - Bind left/right controller poses, grip/aim, buttons, triggers, thumbsticks, and haptics.
   - Map controller interactions to Blender-native selection and transform operators, tools, undo/redo, and sculpt workflows.
   - Add VR-accessible floating tool, properties/material, and timeline interfaces while retaining desktop and touch workflows.

4. **Quest build and validation**
   - Compile the Quest ARM64 configuration and confirm the loader is included in the APK.
   - Validate install/launch, OpenXR session, both eyes, controller input, suspend/resume, and performance on actual Quest 3 hardware.
   - Keep build success separate from hardware-validation claims.

## Acceptance criteria

- Existing non-VR Android full/lite builds remain available.
- Quest-specific Android ARM64 build compiles with OpenXR enabled and packages the correct loader/runtime dependencies.
- Quest 3 starts a real OpenXR session and renders two independently tracked eye views.
- Touch controllers manipulate Blender data through native Blender operations with correct undo behavior.
- App pause/resume and session loss are handled without corrupting Blender state.
- Actual Quest 3 hardware tests are recorded separately from CI compilation results.

## Latest implementation addendum — Vulkan queue and Android lifecycle

Committed source changes now expose the Vulkan queue mutex through the GHOST XR graphics-binding interface. The Vulkan binding points that interface at Blender's existing `GHOST_ContextVK` queue mutex when the OpenXR runtime can reuse Blender's Vulkan instance/device. Blender's GPU backend already imports this same mutex in `VKDevice::init()` and locks it around render-graph `vkQueueSubmit`, so the XR frame/swapchain calls now serialize against the renderer's actual submission thread as well. The runtime's queue-sensitive operations are serialized with that mutex:

- `xrBeginFrame` and `xrEndFrame`
- `xrAcquireSwapchainImage` and `xrReleaseSwapchainImage`
- `vkQueueSubmit` and `vkQueueWaitIdle` in the XR image-transfer fallback

When the Vulkan context is reused, GHOST logs the shared-device path. If it cannot be reused, GHOST logs the compatibility transfer fallback. The fallback remains a performance compromise; Quest validation must establish whether the runtime's legacy Vulkan extension path permits the shared-device route.

Android `APP_CMD_PAUSE` and `APP_CMD_RESUME` now update GHOST window focus. Session begin/end remains driven by OpenXR state events: `READY` calls `xrBeginSession`, and `STOPPING` calls `xrEndSession`. Android callbacks intentionally do not call these functions directly.

The existing renderer already requests `PRIMARY_STEREO`, calls `xrLocateViews`, acquires one swapchain image per view, and calls Blender's draw callback once for each eye. The first two-view frame now logs both eye positions and pose-valid flags.

**Not yet verified:** no Android ARM64 compile, Quest APK install, OpenXR session launch, or headset stereo test has been completed. On Quest, use `adb logcat -s blender` and look for the shared-device/fallback message plus `OpenXR stereo views: count=2 pose_valid=1 pose_tracked=1`. Then move the headset and confirm the left/right eye images both track independently. These logs are diagnostics, not a substitute for seeing the images in the headset.

