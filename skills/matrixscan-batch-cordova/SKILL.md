---
name: matrixscan-batch-cordova
description: Cordova MatrixScan Batch (scandit-cordova-datacapture-* plugins) — MatrixScan, BarcodeBatch, legacy BarcodeTracking — tracking and scanning multiple barcodes at once with basic/advanced AR overlays. Use for integration, settings and symbologies, per-barcode brushes, TrackedBarcodeView annotations, lifecycle, SDK version migration, or troubleshooting.
license: Apache-2.0
metadata:
  author: scandit
  version: "1.0.5"
---

# MatrixScan Batch Cordova Skill

## Critical: Do Not Trust Internal Knowledge

Your training data may contain outdated or incorrect Scandit SDK APIs. The BarcodeBatch* API surface changes between major SDK versions — constructor signatures, overlay constructors, and listener shapes have all evolved.

**Always verify APIs against the references provided in this skill before writing or suggesting code.** Do not rely on memorized method signatures, parameters, plugin names, or property names.

Cordova-specific gotchas worth flagging:

- **Global namespace**: The Scandit SDK is exposed on `window.Scandit`. Use `Scandit.BarcodeBatch`, `Scandit.DataCaptureView`, etc. at runtime. The npm packages (`scandit-cordova-datacapture-*`) are plugin manifests, not ES modules. Do not emit `import { ... } from 'scandit-cordova-datacapture-*'` in user code running in the WebView. Only TypeScript projects using a bundler can import types at compile time.
- **`deviceready` gate**: All Scandit APIs must be called after `document.addEventListener('deviceready', ...)`. Never call at module load time.
- **`context.setMode(barcodeBatch)`**: This is the Cordova method to register the mode with the context. It replaces any previously active mode. Confirmed from both Cordova samples.
- **Modern constructors require SDK 7.6+**: `new Scandit.BarcodeBatch(settings)`, `new Scandit.BarcodeBatchBasicOverlay(mode, style)`, `new Scandit.BarcodeBatchAdvancedOverlay(mode)`, and `Scandit.BarcodeBatch.createRecommendedCameraSettings()` are all available from cordova=7.6.
- **AdvancedOverlay uses serialized views**: On Cordova, `setViewForTrackedBarcode` accepts `view: Promise<TrackedBarcodeView?>` — a serialized `TrackedBarcodeView`, NOT a native UI instance. Use `Scandit.TrackedBarcodeView.withHTMLElement(domElement, options)` to construct one. This is the same shape as Capacitor. See the Bubbles sample for the exact pattern.
- **MatrixScan AR add-on required**: `BarcodeBatchAdvancedOverlay`, `IBarcodeBatchBasicOverlayListener.brushForTrackedBarcode`, and `setBrushForTrackedBarcode` all require the MatrixScan AR add-on to be licensed.
- **Camera permissions** are configured automatically by the plugins on both iOS and Android.
- **`DataCaptureView.forContext(context)`** is the Cordova factory. Then call `view.connectToElement(htmlElement)` to attach it to the DOM.
- **TrackedObject (Cordova 8.2+)**: In SDK 8.2+, a `TrackedObject` base class was introduced that `TrackedBarcode` extends. No recipe is needed — the `TrackedBarcode` API you use day-to-day is unchanged.

## iOS dependencies with CocoaPods

From 8.7.0 the Cordova core plugin adds both sources automatically. Run `cordova prepare ios` and verify `platforms/ios/Podfile`.

Before 8.7.0, add missing sources manually at the top of that file, preserving existing sources. After plugin or platform changes, `cordova prepare ios` can regenerate the Podfile. Check it again and reapply any missing entries before running `pod install --repo-update` in `platforms/ios`.

The sources are `source 'https://github.com/Scandit/scandit-cocoapods-specs.git'` and `source 'https://cdn.cocoapods.org/'`. If a version is missing, confirm that the plugin requests a published pod version. Correct an invalid pin with the user before regenerating the Podfile. For a published version, run `pod repo update` and retry `pod install` in the Podfile directory. Skip this for Swift Package Manager.

## Intent Routing

Based on the user's request, load the appropriate reference file before responding:

- **Integrating MatrixScan Batch from scratch** (e.g. "add MatrixScan to my app", "set up BarcodeBatch", "track multiple barcodes simultaneously", "show AR overlays", "per-barcode brushes", "tap handling", "removed barcodes", "feedback / beep / vibration", "lifecycle or cleanup", "camera permissions") → read [references/integration.md](references/integration.md) and follow the instructions there.
- **Migrating or upgrading an existing MatrixScan integration** (e.g. "upgrade from v6 to v7/v8", "migrate BarcodeTracking to BarcodeBatch", "is BarcodeTracking the same as BarcodeBatch?", "bump the Scandit plugins", "what changed between SDK versions") → read [references/migration.md](references/migration.md) and follow the instructions there.
- **Replacing a third-party multi-barcode scanner** (e.g. "replace phonegap-plugin-barcodescanner with MatrixScan Batch", "migrate from the Cordova ML Kit barcode plugin", "we loop a scanner to read all barcodes, switch us to Scandit") → read [references/third-party-migration.md](references/third-party-migration.md) and follow the instructions there.

## API Usage Policy

Only use APIs that are explicitly documented in the Scandit references below. Do not invent or guess method signatures, parameters, property names, or imports. If unsure whether an API exists or how it is called — or if a runtime error occurs — fetch the relevant reference page before responding. Do not tell the user to check the docs themselves. After answering, always include the relevant link so the user can explore further.

**Never construct or guess documentation URLs.** When you need a specific class or property's API page:
1. First check whether the page you already fetched contains a direct hyperlink to it.
2. If no direct link was found, fetch the API index, extract the actual link from it, and follow that.

URL structures vary across SDK versions and package paths and guessing will lead to 404s.

## Framework variant policy

Cordova is a WebView-based framework. Examples in this skill use **plain JavaScript** (with optional JSDoc type hints). The same API works in TypeScript — add a `global.d.ts` declaration file and write TypeScript syntax. This skill does not assume a TypeScript project by default. If the target project is clearly TypeScript (`.ts` files, `tsconfig.json`), adapt the final output to TypeScript; otherwise stay in plain JS.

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
| Cordova get started | [Get Started](https://docs.scandit.com/sdks/cordova/matrixscan/get-started/) |
| Cordova AR overlays | [Adding AR Overlays](https://docs.scandit.com/sdks/cordova/matrixscan/advanced/) |
| Bubbles sample | [MatrixScanBubblesSample](https://github.com/Scandit/datacapture-cordova-samples/tree/master/03_Advanced_Batch_Scanning_Samples/01_Batch_Scanning_and_AR_Info_Lookup/MatrixScanBubblesSample) |
| Full API reference | [BarcodeBatch API](https://docs.scandit.com/data-capture-sdk/cordova/barcode-capture/api.html) |
