# SmartDeviceLink Swift example for TrollStore

This package starts from upstream `smartdevicelink/sdl_ios` commit `2c3d561468ee67a4b298e4976a1ac2699853c11e`. The build uses `SmartDeviceLink-iOS.xcodeproj`, shared scheme `SmartDeviceLink-Example-Swift`, and its in-project `SmartDeviceLink` and `SmartDeviceLinkSwift` frameworks. The `bson_c_lib` Git submodule is required by the framework target; the Codemagic workflow initializes it. No CocoaPods or Apple Developer signing credentials are used.

## Build in Codemagic

1. Put this source tree in a GitHub repository you control, keeping `codemagic.yaml` at the repository root and preserving `.gitmodules`. Commit the Swift changes and workflow. The workflow initializes the required submodule even if GitHub did not copy its contents.
2. In Codemagic, add that repository as an app and select **Codemagic YAML**. Run `trollstore-ios-example` on the branch containing these files.
3. Download `SmartDeviceLink-Example-Swift-TrollStore.ipa` from the build artifacts. The workflow builds for **generic iOS device**, with Xcode 16.4, Debug configuration and signing disabled, then packages `Payload/SDL Example Swift.app` as an IPA. It does not use the simulator SDK or an Xcode archive export.

The project's Swift example has `IPHONEOS_DEPLOYMENT_TARGET = 13.0`; the target device runs iOS 16.1.2. Its Info.plist retains `UIBackgroundModes = external-accessory`, `UIFileSharingEnabled = true`, `com.ford.sync.prot0`, and `com.smartdevicelink.prot0` through `prot29`. The SDK's existing iAP transport remains active. Installing an IPA does not itself grant Ford AppLink policy permissions or guarantee that SYNC 3 will recognize this test app ID.

## Install and test

1. Transfer the downloaded IPA to the iPhone 12 Pro, open it in TrollStore, and choose **Install**. Keep the existing TrollStore installation and iOS 16.1.2 as they are.
2. Park the vehicle. Connect the iPhone by USB, unlock it, and accept any normal iPhone accessory trust prompt. Launch **SDL Example Swift** on the phone, open the **iAP** tab, and tap **Connect**.
3. In SYNC 3's Mobile Apps/AppLink screen, look for **SDL Example App**. If SYNC asks for vehicle information or driving characteristics permissions, review and grant only the data access you want. The application does not send remote-control commands or modify SYNC settings.
4. Allow a few seconds for the HMI level to leave `NONE`. Inspect logs for connection readiness, HMI transitions, `GetVehicleData` and `SubscribeVehicleData` permission values, overall response result codes, per-field subscription status, the initial snapshot and telemetry updates. The requested fields are `instantFuelConsumption`, `rpm`, `speed`, and `accPedalPosition`. Missing values or `DISALLOWED`/`DATA_NOT_AVAILABLE` results mean the head unit or policy did not provide them; do not infer a zero reading from `nil`.

Logs are written by the SDK's `SDLLogTargetFile` to the app container at `Documents/smartdevicelink/log/` (the latest three files are kept). Use iOS file sharing, TrollStore's container access, or SSH to copy them for review. The verbose SDK logging can include connection data and vehicle telemetry, so keep the files private.

Only the SDK lifecycle handshake, a one-time `GetVehicleData`, and a `SubscribeVehicleData` request run on the active connection path. `SDLOnVehicleData` updates are logged; there is no polling loop, remote-control activation, dialing, or head-unit menu setup in that path. Ford AppLink availability and specific telemetry depend on the vehicle's firmware and permission policy and can only be verified on the actual phone and car.
