# Autoshot - Android Auto Scrolling Screenshot App (Kotlin)

This project is a minimal working prototype of Autoshot:
- Shows a floating overlay button when enabled.
- When tapped, it requests MediaProjection permission (if not already granted), then starts a foreground capture service.
- The capture service uses MediaProjection + VirtualDisplay + ImageReader to grab the screen repeatedly.
- An AccessibilityService performs swipe gestures to auto-scroll between captures.
- Each captured bitmap is saved into Pictures/Autoshot and should appear in the Gallery.

## How to build
1. Unzip the project and open it in Android Studio (choose the folder containing `settings.gradle`).
2. Let Gradle sync and install required SDKs.
3. Connect an Android device via USB (enable USB debugging) or use a compatible emulator.
4. Run the app.

## Important notes
- You must grant "Draw over other apps" permission for the floating button to appear.
- You must enable the Accessibility service (Autoshot) in system Accessibility settings for auto-scrolling to work.
- When you start capture the first time, you will be asked to allow screen capture (MediaProjection). Grant it.
- This is a prototype. Depending on the target app, timing and overlap detection may need tuning.

\n\nUpdated: Added stitching, progress UI, improved end-of-scroll detection. See CaptureService.kt and Stitcher.kt.\n