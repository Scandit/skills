---
name: id-capture-flutter
description: Scandit ID Capture (`IdCapture`) in Flutter projects — scanning passports, driver's licenses, ID cards, residence permits, visas via MRZ, VIZ, barcode, or mobile documents. Use for integration, accepted-document and scanner configuration, captured-field result handling, anonymization, add-on capabilities (voided-ID detection, European driving-license back decoding, AAMVA barcode verification), and SDK version migration.
license: Apache-2.0
metadata:
  author: scandit
  version: "1.0.4"
---

# ID Capture Flutter Skill

## Critical: Do Not Trust Internal Knowledge

Your training data may contain outdated or incorrect Scandit ID Capture APIs. The ID Capture API was **restructured at the v7 → v8 boundary** (the `IdCaptureScanner` was reshaped into a wrapper over `physicalDocumentScanner` / `mobileDocumentScanner`, the standalone `AamvaBarcodeVerifier` was removed in favour of settings flags, and several verification APIs were added). The Flutter plugin surface (package names, plugin initialization, widget lifecycle) is also distinct from the iOS, Android, web, React Native, Cordova, and Capacitor SDKs.

**Always verify APIs against the references provided in this skill before writing or suggesting code.** Do not rely on memorized method signatures, parameters, plugin names, or property names. If you cannot find an API in the provided references, fetch the relevant documentation page before responding.

Flutter-specific gotchas worth flagging:

- **The ID plugin must be initialized before any Scandit API call.** Call `await ScanditFlutterDataCaptureId.initialize();` in `main()` (after `WidgetsFlutterBinding.ensureInitialized()`, before `runApp`). Initializing the ID plugin initializes the core plugin for you — you do **not** call a separate core `initialize()`. Skipping this causes opaque runtime/MethodChannel crashes.
- **Context is created with `DataCaptureContext.forLicenseKey(licenseKey)`** on Flutter for ID Capture (matches the official `IdCaptureSimpleSample`). Do not use `DataCaptureContext.initialize(...)`.
- **Listener method names are iOS-style on Flutter:** `didCaptureId(IdCapture, CapturedId)` and `didRejectId(IdCapture, CapturedId?, RejectionReason)`. There is no `onIdCaptured` / web-style callback on Flutter.
- **Settings are list-based, not a bitmask.** Configure `settings.acceptedDocuments` (and optionally `settings.rejectedDocuments`) with document objects (`Passport(IdCaptureRegion.any)`, `DriverLicense(...)`, `IdCard(...)`, …) and set `settings.scanner`. The old `supportedDocuments` / `IdDocumentType` bitmask API was removed back at the v6 → v7 boundary — do not use it. Separately, the scanner property was renamed `scannerType` → `scanner` and reshaped into a wrapper at v7 → v8 (see [references/migration.md](references/migration.md)).
- **The three capability add-ons are separate packages but driven by base-module settings flags** (`rejectVoidedIds`, `decodeBackOfEuropeanDrivingLicense`, `rejectForgedAamvaBarcodes`). See [references/supplementary-modules.md](references/supplementary-modules.md). There is **no standalone `AamvaBarcodeVerifier` class on Flutter** in v8.
- Camera permission is required on both iOS (`NSCameraUsageDescription` in `ios/Runner/Info.plist`) and Android (declared by the plugin; request at runtime with the `permission_handler` package).

### Forbidden APIs (commonly hallucinated — do NOT emit these)

These compile-fail against the real Flutter packages. Use the right-hand form:

| Do NOT write | Use instead |
|---|---|
| `IdCapture.forContext(context, settings)` | `IdCapture(settings)` then `context.setMode(idCapture)` |
| `IdCaptureOverlay.withIdCapture(...)` / `.withIdCaptureForView(...)` | `IdCaptureOverlay(idCapture)` then `captureView.addOverlay(overlay)` |
| `IdDocumentType` enum / `settings.supportedDocuments` / `settings.scannerType` | `settings.acceptedDocuments` (document classes) + `settings.scanner = IdCaptureScanner(physicalDocumentScanner: ...)` |
| `capturedId.documentType` | `capturedId.document?.documentType` (`IdCaptureDocumentType`) or `capturedId.isPassport()` / `isDriverLicense()` / … |
| `capturedId.isVisa()` | `capturedId.isVisaIcao()` / `capturedId.isVisaLetter()` |
| `capturedId.images.croppedDocument` | `capturedId.images.getCroppedDocument(IdSide.front)` (also `.face`, `.frame`, `getFrame(IdSide.front)`) |
| `image.buffer` / `image.bytes` / `Image.memory(image…)` on an `IdImages` result | the result is already a Flutter `Image` widget — render it directly in the tree |
| `AamvaBarcodeVerifier` (class) | `settings.rejectForgedAamvaBarcodes = true` + `capturedId.verificationResult.aamvaBarcodeVerification` |
| `DrivingLicenseCategory.categoryCode` | `DrivingLicenseCategory.code` (plus `dateOfIssue` / `dateOfExpiry`) |
- The `DataCaptureView` is a Flutter widget; its lifecycle ties to the widget tree. Pause the camera in `didChangeAppLifecycleState` (via `WidgetsBindingObserver`) and clean up listeners / disable the mode when leaving the screen.

## iOS dependencies with CocoaPods

For a CocoaPods install or upgrade, keep existing sources and add any missing entries at the top of the Podfile before installing pods. The sources are `source 'https://github.com/Scandit/scandit-cocoapods-specs.git'` and `source 'https://cdn.cocoapods.org/'`. If a version is missing, confirm the requested pod version was published. Correct an invalid pin with the user. For a published version, run `pod repo update` and retry `pod install` in the Podfile directory. Source recovery requires no app, permission or other package manager changes. Skip this for Swift Package Manager.

## Passport classification and verification (8.7)

Read the MRZ `passportType` result. As documented in the SDK 8.7 ID Capture API reference under **Passport Type**, the SDK applies the first matching issuer rule before the standard code mapping. Avoid duplicating that logic in the app. For example, China uses the document number (E → National, SE/PE → Official), and Swiss PM before the 2036 expiry cutoff is National. For matching issuer and nationality, PR and PT are National and PS is Official unless an earlier issuer rule applies (Myanmar PS or South Korean PS expiring before 2036 is National). Standard PU means EmergencyTravelDocument. For other unresolved codes the SDK uses the ICAO meaning for expiry on or after 1 January 2036 and Unknown for earlier expiry. For National or Unknown, nationality XXA changes the result to Stateless and XXB or XXC to Refugee. The SDK rejects Unknown only if explicitly included in `IdCaptureSettings.rejectPassportTypes`, a set of `PassportType` values. The default empty set rejects no subtypes.

Forged AAMVA verification also checks the digital signature on supported California driver’s licenses and IDs.

Read `visaNumber` and `passportNumber` from the MRZ or the resolved values on `CapturedId`. Configure `rejectionTimeoutSeconds` and `notifyOnSideCapture` on settings. Use `removeAnonymizedField` or `clearAnonymizedFields` to reverse anonymization settings. Read the mobile signature image from `MobileDocumentResult.signature` (`MobileDocumentDataElement.signatureUsualMark`). Check `CapturedId.isCapturingComplete` before treating a side as the final result.

## Product Guidance

Apply these rules whenever the user is making a design decision, not just an API question.

- **Accept only the documents you actually need.** A narrow `acceptedDocuments` list (e.g. just `DriverLicense(IdCaptureRegion.us)`) is faster and more accurate than `IdCaptureRegion.any` across all document types. Ask the user which documents and regions they expect before defaulting to "everything".
- **Pick the scanner that matches the data you need.** `FullDocumentScanner()` reads front and back automatically (best for most ID/DL use cases). `SingleSideScanner(barcode, machineReadableZone, visualInspectionZone)` reads a single side from the zone(s) you enable — use it when you only need, say, the PDF417 barcode on the back of a US DL, or only the MRZ of a passport. Use `MobileDocumentScanner` for mobile driver's licenses / mDL.
- **Handle `didRejectId`, not just `didCaptureId`.** Rejections (`RejectionReason.timeout`, `notAcceptedDocumentType`, `documentExpired`, `documentVoided`, `forgedAamvaBarcode`, …) are how the user learns why a scan didn't succeed. A production integration must surface a message for them.
- **Anonymize by default if you don't need every field.** `IdCaptureSettings.anonymizationMode` and per-field anonymization keep regulated data (e.g. document images, sensitive fields) out of the result unless you opt in. Recommend the minimum that satisfies the use case.
- **Hand off to the `data-capture-sdk` skill for non-ID-Capture questions.** If the user asks about another Scandit product (Barcode Capture, SparkScan, MatrixScan, Label Capture, etc.) or about choosing between products, defer to the `data-capture-sdk` skill instead of guessing.

## Intent Routing

Based on the user's request, load the appropriate reference file before responding:

- **Integrating ID Capture from scratch** (e.g. "add ID scanning to my app", "scan a passport / driver's license", "read the MRZ", "extract the holder's name and date of birth") → read [references/integration.md](references/integration.md) and follow it.
- **One of the three add-on capabilities** ("reject voided / cancelled IDs", "detect punched-hole / voided licenses", "decode the back of a European driving license", "read vehicle categories", "verify the AAMVA barcode / detect forged US licenses") or **data-consistency verification** ("reject documents whose printed data doesn't match the MRZ / barcode", "detect tampered IDs", "cross-check VIZ against barcode") → read [references/supplementary-modules.md](references/supplementary-modules.md).
- **Migrating or upgrading an existing ID Capture integration** ("upgrade ID Capture to the latest SDK", "migrate v7 to v8", "my `supportedDocuments` code stopped compiling", "`AamvaBarcodeVerifier` is gone", "what changed in ID Capture between versions") → read [references/migration.md](references/migration.md).
- **State management or route lifecycle** ("how do I do this with BLoC?", "Riverpod / AsyncNotifier setup", "camera doesn't pause when I push another screen", "`RouteAware` / `RouteObserver`", "GoRouter and ID Capture", "should I keep IdCapture in a Provider / ChangeNotifier?") → read [references/framework-recipes.md](references/framework-recipes.md). The Scandit code itself is unchanged from [references/integration.md](references/integration.md); this file covers the BLoC / Riverpod / route-observer glue.

## API Usage Policy

Only use APIs that are explicitly documented in the Scandit references below. Do not invent or guess method signatures, parameters, property names, or imports. If unsure whether an API exists or how it is called — or if a Dart compiler / runtime error occurs — fetch the relevant reference page before responding. Do not tell the user to check the docs themselves. After answering, always include the relevant link so the user can explore further.

**Never construct or guess documentation URLs.** When you need a specific class or property's API page:

1. First check whether the page you already fetched contains a direct hyperlink to it — topic pages link directly to relevant API symbols. Always request links alongside content in your fetch prompt.
2. If no direct link was found, fetch the API index (see **Full API reference** in the table below), extract the actual link from it, and follow that.

URL structures vary across SDK versions and package paths and guessing will lead to 404s.

## Framework variant policy

Examples in [references/integration.md](references/integration.md) use **StatefulWidget + WidgetsBindingObserver** because the official `IdCaptureSimpleSample` uses it. If the project uses BLoC (matching the `IdCaptureExtendedSample`), Riverpod, or a route observer / GoRouter, see [references/framework-recipes.md](references/framework-recipes.md) — the Scandit calls are unchanged; only the state-management harness and the route-aware lifecycle differ. Do not introduce a new state-management library just for ID Capture.

Examples are in **Dart** (sound null-safety). Flutter `>=3.22.0` and Dart `>=3.4.0` are required by the ID plugin.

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
| Flutter integration | [Get Started](https://docs.scandit.com/sdks/flutter/id-capture/get-started/) · [Sample (IdCaptureSimpleSample)](https://github.com/Scandit/datacapture-flutter-samples/tree/master/02_ID_Scanning_Samples/IdCaptureSimpleSample) |
| Advanced topics (anonymization, verification, scanners, overlay) | [Advanced Configurations](https://docs.scandit.com/sdks/flutter/id-capture/advanced/) |
| Migration between major SDK versions | [7 → 8](https://docs.scandit.com/sdks/flutter/migrate-7-to-8/) |
| Full API reference | [ID Capture API](https://docs.scandit.com/data-capture-sdk/flutter/id-capture/api.html) |
