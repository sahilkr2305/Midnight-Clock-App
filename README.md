# Midnight Clock (Android)

A small, offline Android Daydream/screensaver app for tablets. It shows a white digital time and date on a pure black background and includes five minimal typography themes.

## Behaviour and Android limitation

- Uses Android's native `DreamService`; it does not run a permanent background service.
- Android controls when the screensaver starts. In Settings > Display > Screen saver, choose Midnight Clock and select the available activation condition (commonly While charging or While docked).
- The native screensaver normally requires the device to be plugged in or docked. Android does not provide a universal third-party screensaver trigger for ordinary idle time on battery.
- When the tablet display turns off, the dream is stopped. A supported magnetic cover that puts the tablet to sleep should therefore stop the clock rather than leave it running in the background.
- The exact cover behaviour depends on the tablet/cover's sleep-wake support and Samsung firmware.

## Build

Open this folder in Android Studio (recent version with Android Gradle Plugin 8.7.3 support), allow Gradle sync, then choose **Build > Build Bundle(s) / APK(s) > Build APK(s)**.

The APK will be created under `app/build/outputs/apk/debug/`.

## Enable on Samsung Galaxy Tab A9

1. Install the debug APK.
2. Open Midnight Clock and choose one of the five themes.
3. Tap **Set as Screen Saver**.
4. In Android's Screen saver settings, select **Midnight Clock**.
5. Set **When to start** to **While charging** (or the closest available option).
6. Use Preview to test it.

No internet permission, analytics, ads, account, or third-party libraries are included.
