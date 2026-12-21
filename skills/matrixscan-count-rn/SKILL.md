---
name: matrixscan-count-rn
description: MatrixScan Count (BarcodeCount) in React Native projects — scandit-react-native-datacapture-barcode package. Multi-barcode counting workflows (scan-and-count, counting against an expected capture list, status overlays) with BarcodeCountView. For Capacitor use matrixscan-count-capacitor. Use for integration, settings and symbology configuration, result handling, UI customization, or troubleshooting counting workflows.
license: Apache-2.0
metadata:
  author: scandit
  version: "1.0.4"
---

# MatrixScan Count React Native Skill

## Critical: Do Not Trust Internal Knowledge

Your training data may contain outdated or incorrect Scandit SDK APIs. The BarcodeCount* API surface changes significantly between major SDK versions — constructor signatures change, new properties are added, and the React Native plugin surface (imports, native linking, pod install, package names) has also evolved.

**Always verify APIs against the references provided in this skill before writing or suggesting code.** Do not rely on memorized method signatures, parameters, plugin names, or property names. If you cannot find an API in the provided references, fetch the relevant documentation page before responding.

React Native-specific gotchas worth flagging:

- `DataCaptureContext.initialize(licenseKey)` **must** be called exactly once before any other Scandit API. It sets up `DataCaptureContext.sharedInstance`, which is the singleton everything else reads from. Do not construct multiple contexts.
- On iOS, `npx pod-install@1.2.1` (or `cd ios && pod install`) must be run after every Scandit package install or upgrade. Android auto-links via Gradle — no manual step there.
- Metro's bundler cache frequently masks Scandit package upgrades. If a rebuild shows stale behavior after a plugin version bump, start Metro with `--reset-cache`.
- `BarcodeCountView` is a React component (rendered as JSX). Pass `barcodeCount` and `context` as props. Do NOT manually attach the view to the context — the props handle that. The view does not require an explicit `start()` call (unlike BarcodeArView).
- `listener` and `uiListener` on `BarcodeCountView` are set imperatively via the `ref` callback: `view.listener = ...` and `view.uiListener = ...`.
- Camera permission is required on both iOS (`NSCameraUsageDescription` in `ios/<App>/Info.plist`) and Android (runtime request via `PermissionsAndroid` — the plugin declares the manifest permission automatically).
- The `new BarcodeCount(settings)` constructor (without a context argument) is available from react-native=7.6. Older integrations used `BarcodeCount.forDataCaptureContext(context, settings)`. If the target project is on an older plugin, use the factory. Use `dataCaptureContext.addMode(barcodeCount)` to attach the mode when using the ≥7.6 constructor.
- `BarcodeCountStatusProvider`, `setStatusProvider`, `shouldShowStatusModeButton`, `shouldShowStatusIconsOnScan`, `TextForBarcodesNotInListDetectedHint`, `TextForScreenCleanedUpHint`, `TextForClusteringGestureHint`, `StatusModeButtonAccessibilityLabel/Hint`, `StatusModeButtonContentDescription`: all require react-native=8.3+.
- `BarcodeCountNotInListActionSettings` and `barcodeNotInListActionSettings` on `BarcodeCountView`: require react-native=7.1+.
- `tapToUncountEnabled`: requires react-native=7.0+.
- `enableHardwareTrigger(keyCode)` on Android: requires react-native=7.1+, device API level ≥28.
- `hardwareTriggerEnabled` (iOS volume button trigger): requires react-native=7.1+.
- `BarcodeCountStatusProvider.onStatusRequested(barcodes, callback)` is **callback-based** — do NOT await it. Call `callback.onStatusReady(result)` to deliver the result. The callback pattern is async from the platform's perspective.
- `BarcodeCountSettings.clusteringMode` requires react-native=8.3+.
- `BarcodeCountSettings.disableModeWhenCaptureListCompleted` requires react-native=8.3+.
- `BarcodeCountSession.recognizedBarcodes` (array API) requires react-native=7.0+. The `didScan` callback in `BarcodeCountListener` provides the session.
- `BarcodeCount.createRecommendedCameraSettings()` requires react-native=7.6+.

## iOS dependencies with CocoaPods

For a CocoaPods install or upgrade, keep existing sources and add any missing entries at the top of the Podfile before installing pods. The sources are `source 'https://github.com/Scandit/scandit-cocoapods-specs.git'` and `source 'https://cdn.cocoapods.org/'`. If a version is missing, confirm the requested pod version was published. Correct an invalid pin with the user. For a published version, run `pod repo update` and retry `pod install` in the Podfile directory. Source recovery requires no app, permission or other package manager changes. Skip this for Swift Package Manager.

## MatrixScan Count updates (8.7)

Attach an `AdaptiveRecognitionServiceListener` to `BarcodeCount` with `addAdaptiveRecognitionServiceListener`. Detach the same instance with `removeAdaptiveRecognitionServiceListener`. Keep the regular scanning listener for results. Await registration and removal.

Use `BarcodeCountStatusItem.create(barcode, status)` for built-in status icons. For a custom `ScanditIcon`, call `BarcodeCountStatusItem.createWithIcon(barcode, icon)` and read `item.icon`. The custom icon replaces the status icon and the status is `BarcodeCountStatus.None`.

On an attached `BarcodeCountAioView`, await `viewRef.current?.reset()` to reset the mode. Calls before attachment are ignored. By default `uiListener.didTapListButton` and `uiListener.didTapSingleScanButton` make their respective buttons visible. Explicit `shouldShowListButton` and `shouldShowSingleScanButton` props override those defaults.

## Intent Routing

Based on the user's request, load the appropriate reference file before responding:

- **Setting up a counting screen**, enabling symbologies, customizing brushes, translating hints, adding status overlays, or managing the camera lifecycle → read [references/integration.md](references/integration.md).
- **Changing view controls on an existing screen**, including hiding the exit button or toolbar, changing toolbar labels, or configuring toolbar accessibility → read [references/toolbar.md](references/toolbar.md).
- **Scanning against an expected list**, picklist, or packing slip → read [references/capture-list.md](references/capture-list.md). For an empty screen, also read [references/integration.md](references/integration.md) for setup.
- **Migrating from the old `forDataCaptureContext` factory to the new constructor, or adopting Status/MappingFlow/NotInList APIs** (e.g. "migrate from forDataCaptureContext", "upgrade BarcodeCount constructor", "add status mode", "adopt mapping flow", "enable not-in-list action") → read [references/migration.md](references/migration.md) and follow the instructions there.

## API Usage Policy

Only use APIs that are explicitly documented in the Scandit references below. Do not invent or guess method signatures, parameters, property names, or imports. If unsure whether an API exists or how it is called — or if a TypeScript / runtime error occurs — fetch the relevant reference page before responding. Do not tell the user to check the docs themselves. After answering, always include the relevant link so the user can explore further.

**Never construct or guess documentation URLs.** When you need a specific class or property's API page:
1. First check whether the page you already fetched contains a direct hyperlink to it — topic pages link directly to relevant API symbols.
2. If no direct link was found, fetch the API index (see **Full API reference** in the table below), extract the actual link from it, and follow that.

URL structures vary across SDK versions and package paths and guessing will lead to 404s.

## Framework variant policy

React Native apps can be written with class components or function components. Examples in this skill use **function components with hooks** because they match the current React Native convention. Even if the target project still contains legacy class components elsewhere, write new MatrixScan Count code as function components — do not rewrite the rest of the app's component style, but keep the BarcodeCount* integration itself on the current idiom (`useRef`, `useEffect`, `useCallback`).

Examples are in **TypeScript** (`.tsx`). If the target project is plain JavaScript (`.js` / `.jsx`), drop the type annotations and keep the same imports and structure.

## Licence key

Scanning needs a Scandit licence key. For this skill the licence product is `native` and the licence platforms are `ios` and `android`.

Work through these in order — never block the user on MCP:

1. **The Scandit MCP server is connected** — call `ensure_scanner_setup` with product `native` and platforms `ios` and `android`, `app_identifier` (the app's bundle or application id; for web, its production domain, never `localhost`) and `env_var` `SCANDIT_LICENSE_KEY`. Do not run the command it returns. Then call `get_license_key` with the key's id, from that result or from `list_license_keys`; if `list_license_keys` shows the key is not a trial, ask the user before fetching it. Show at most a masked preview in chat; never print a full key.
2. **It is not connected** — tell the user once that they can connect the remote Scandit MCP server, `https://ssl.scandit.com/mcp`, in their MCP client, then continue from step 1. Do not edit MCP client configuration yourself.

   Authentication is browser-based, so it is **not supported headless or in CI**. The server provisions **trial** keys only; it never creates, revokes, or modifies production licences.
3. **The user declines, or has no MCP client** — they generate a key themselves at <https://ssl.scandit.com> (no account yet: <https://ssl.scandit.com/dashboard/sign-up?p=test>) and paste it in.

**Then put the key into the code**: write it into the licence-key call in place of the placeholder — the key `get_license_key` returned, or the one the user pastes or gives you — still showing only a masked preview in chat. Do not search the project, its files or the environment for a key.

## References

Direct users to the right resource based on their question:

| Topic | Resource |
|---|---|
| React Native integration | [Get Started](https://docs.scandit.com/sdks/react-native/matrixscan-count/get-started/) |
| Full API reference | [BarcodeCount API](https://docs.scandit.com/data-capture-sdk/react-native/barcode-capture/api.html) |
