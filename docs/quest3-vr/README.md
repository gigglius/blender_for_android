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

## Immediate next source audit

Before changing build flags, inspect:
- `intern/ghost/CMakeLists.txt` OpenXR platform definitions under `WITH_GHOST_ANDROID`.
- `intern/ghost/intern/GHOST_XrContext.cc` and `GHOST_XrGraphicsBindingVulkan.cc` for Android loader initialization and Vulkan binding assumptions.
- Android NDK dependency/SDK setup and APK native-library packaging.
- `build_files/android/android_features_common.cmake` and the full/lite feature files to design a Quest-specific OpenXR configuration without silently changing the existing Android builds.

## Acceptance criteria

- Existing non-VR Android full/lite builds remain available.
- Quest-specific Android ARM64 build compiles with OpenXR enabled and packages the correct loader/runtime dependencies.
- Quest 3 starts a real OpenXR session and renders two independently tracked eye views.
- Touch controllers manipulate Blender data through native Blender operations with correct undo behavior.
- App pause/resume and session loss are handled without corrupting Blender state.
- Actual Quest 3 hardware tests are recorded separately from CI compilation results.
