# Label Capture Web Integration Guide

Label Capture (Smart Label Capture) extracts multiple fields from a single label in one scan — e.g. a barcode, an expiry date, and a total price on a grocery label. You declare the structure of the label (which fields, required/optional, barcode symbologies or text regex) and the SDK returns all matched fields per frame.

> **Label Capture reads printed text only.** Handwritten text is not supported.

## Starting from zero? Use the pre-built sample

If the user has no existing app yet, offer the official sample as the fastest path to a working integration — it already has the correct project structure, dependencies, and best practices in place:

- **LabelCaptureSimpleSample:** <https://github.com/Scandit/datacapture-web-samples/tree/master/03_Advanced_Batch_Scanning_Samples/05_Smart_Label_Capture/LabelCaptureSimpleSample>

Tell the user to clone the repo and open the sample folder. Once they have it open, help them:

1. Replace `-- ENTER YOUR SCANDIT LICENSE KEY HERE --` with your key (see **Licence key** in `SKILL.md`).
2. Adjust the label definition to match their use case (fields, symbologies, regex patterns)
3. Run `npm install` (or their package manager of choice) and start the app

Only proceed to the manual integration steps below if the user already has an existing project they need to add Label Capture to.

---

## Prerequisites

- Scandit Data Capture SDK for web — install three npm packages with your user's package manager (npm, pnpm, or yarn):
  - `@scandit/web-datacapture-core`
  - `@scandit/web-datacapture-barcode`
  - `@scandit/web-datacapture-label`
- A valid Scandit license key — see **Licence key** in this skill's `SKILL.md`.

### Loading the SDK without a bundler

For a plain-HTML page without a bundler, set the SDK up as follows. The headers and the multithreading check also apply to a bundled app.

<!-- BEGIN GENERATED web-cdn packages=core,barcode,label engine=label -->
**CDN caveat.** A public CDN ties the page's start-up to that CDN's availability and speed, so for production [the docs](https://docs.scandit.com/sdks/web/add-sdk/#install-via-cdn) recommend self-hosting the SDK files or a paid enterprise CDN.

**Import map.** Load the SDK as ES modules through an import map, as in the docs' [complete CDN example](https://docs.scandit.com/sdks/web/add-sdk/#complete-cdn-example). Pin one exact version in every URL: a floating `@8` is resolved separately for each file, so after a new 8.x release the JavaScript and the engine can come from different releases, which breaks start-up. The `es-module-shims` script adds import-map support to browsers that lack it.

```html
<script type="importmap">
  {
    "imports": {
      "@scandit/web-datacapture-core": "https://cdn.jsdelivr.net/npm/@scandit/web-datacapture-core@8.6.1/build/js/index.js",
      "@scandit/web-datacapture-core/": "https://cdn.jsdelivr.net/npm/@scandit/web-datacapture-core@8.6.1/",
      "@scandit/web-datacapture-barcode": "https://cdn.jsdelivr.net/npm/@scandit/web-datacapture-barcode@8.6.1/build/js/index.js",
      "@scandit/web-datacapture-barcode/": "https://cdn.jsdelivr.net/npm/@scandit/web-datacapture-barcode@8.6.1/",
      "@scandit/web-datacapture-label": "https://cdn.jsdelivr.net/npm/@scandit/web-datacapture-label@8.6.1/build/js/index.js",
      "@scandit/web-datacapture-label/": "https://cdn.jsdelivr.net/npm/@scandit/web-datacapture-label@8.6.1/"
    }
  }
</script>
<script async src="https://cdn.jsdelivr.net/npm/es-module-shims@2.6.2/dist/es-module-shims.js"></script>
```

Use the same version in `libraryLocation`: `https://cdn.jsdelivr.net/npm/@scandit/web-datacapture-label@8.6.1/sdc-lib/`.

**Cross-origin isolation headers.** Serve the page with both headers, whether the SDK files come from jsDelivr or are self-hosted:

```
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
```

Do not recommend `credentialless` for `Cross-Origin-Embedder-Policy` in the SDK set-up: Safari does not support it, so the page would not be cross-origin isolated there.

jsDelivr serves the SDK files and `es-module-shims` with `Cross-Origin-Resource-Policy: cross-origin` and `Access-Control-Allow-Origin: *`, which `require-corp` accepts.

**Serving the page.** From the folder that holds `index.html`, run [`serve`](https://www.npmjs.com/package/serve) with `npx serve@14.2.6` or `pnpm dlx serve@14.2.6`, and put the headers in a `serve.json` next to `index.html`:

```json
{
  "headers": [
    {
      "source": "**",
      "headers": [
        { "key": "Cross-Origin-Opener-Policy", "value": "same-origin" },
        { "key": "Cross-Origin-Embedder-Policy", "value": "require-corp" }
      ]
    }
  ]
}
```

`serve` matches `source` against the path of the file it serves: `index.html` served at `/` gets the headers, a directory listing does not.

Any other server must send the same two headers. Plain `python3 -m http.server` does not send them, so it is not enough on its own; this small Python server does (save it as `server.py` next to `index.html`, run `python3 server.py`, and open `http://localhost:8000`):

```python
from http.server import SimpleHTTPRequestHandler, ThreadingHTTPServer

class CrossOriginIsolatedHandler(SimpleHTTPRequestHandler):
    def end_headers(self):
        self.send_header("Cross-Origin-Opener-Policy", "same-origin")
        self.send_header("Cross-Origin-Embedder-Policy", "require-corp")
        super().end_headers()

ThreadingHTTPServer(("127.0.0.1", 8000), CrossOriginIsolatedHandler).serve_forever()
```

**Multithreading check.** Start `BrowserHelper.checkMultithreadingSupport()` without awaiting it, then await `DataCaptureContext.forLicenseKey()`: the two run in parallel, so set-up never waits for the check. The check needs no engine and no context. It resolves `false` when the page is not cross-origin isolated (the COOP/COEP headers are missing) or the device has fewer than 2 CPU cores or no nested workers. Scanning then still works, single-threaded and slower, and the SDK logs its own console warning, so do not add another: tell the person scanning with the dialog below instead.

**Dialog helper.** Save this module as `multithreading-warning.js` next to `index.html` and import it as `"./multithreading-warning.js"`, or as `multithreading-warning.ts` in a bundled app and import it as `"./multithreading-warning"`: it has no type annotations, so it is valid as either. `index.html` needs no markup for it: the helper adds the dialog to the page itself, unless the page already has a `<dialog id="multithreading-warning">`. The dialog shows at most once per page load (a module-level flag, so a scanner restart does not reopen it), and not again during the browser session once it was closed with the checkbox ticked. Every `sessionStorage` access sits in a `try`/`catch`: storage can be blocked, and that only means the dialog may show again on the next page load.

```typescript
const multithreadingWarningDismissedKey = "scandit-multithreading-warning-dismissed";
let multithreadingWarningShown = false;

export function isMultithreadingWarningDismissed() {
  try {
    return sessionStorage.getItem(multithreadingWarningDismissedKey) === "true";
  } catch {
    return false;
  }
}

export function rememberMultithreadingWarningDismissed() {
  try {
    sessionStorage.setItem(multithreadingWarningDismissedKey, "true");
  } catch {}
}

function multithreadingWarningDialog() {
  const existing = document.querySelector("dialog#multithreading-warning");
  if (existing instanceof HTMLDialogElement) {
    return existing;
  }
  const dialog = document.createElement("dialog");
  dialog.id = "multithreading-warning";
  dialog.innerHTML = `
        <form method="dialog">
          <h2>Scanning may be slower</h2>
          <p>This browser or device can't use all of its processing power for scanning. You can keep scanning, but scanning may take longer.</p>
          <p><a href="https://docs.scandit.com/sdks/web/matrixscan/get-started/#improve-runtime-performance-by-enabling-browser-multithreading" target="_blank" rel="noopener">Learn more</a></p>
          <label><input type="checkbox" /> Don't show this again during this session</label>
          <button autofocus>OK</button>
        </form>`;
  document.body.append(dialog);
  return dialog;
}

export function showMultithreadingWarning() {
  if (multithreadingWarningShown || isMultithreadingWarningDismissed()) {
    return;
  }
  const dialog = multithreadingWarningDialog();
  multithreadingWarningShown = true;
  dialog.addEventListener(
    "close",
    () => {
      const dontShowAgain = dialog.querySelector('input[type="checkbox"]');
      if (dontShowAgain instanceof HTMLInputElement && dontShowAgain.checked) {
        rememberMultithreadingWarningDismissed();
      }
    },
    { once: true }
  );
  dialog.showModal();
}
```

**Starting the check.** Import the helper and start the check before `forLicenseKey()`. The dialog opens as soon as the check resolves `false`, while the engine keeps loading. This snippet has no type annotations either, so it runs as is in a `<script type="module">`:

```typescript
import { BrowserHelper, DataCaptureContext } from "@scandit/web-datacapture-core";
import { labelCaptureLoader } from "@scandit/web-datacapture-label";
import { showMultithreadingWarning } from "./multithreading-warning.js";

BrowserHelper.checkMultithreadingSupport()
  .then((supported) => {
    if (!supported) {
      showMultithreadingWarning();
    }
  })
  .catch(console.error);

await DataCaptureContext.forLicenseKey("-- ENTER YOUR SCANDIT LICENSE KEY HERE --", {
  libraryLocation: "https://cdn.jsdelivr.net/npm/@scandit/web-datacapture-label@8.6.1/sdc-lib/",
  moduleLoaders: [labelCaptureLoader()],
});
```

If the user explicitly asks to run single-threaded, leave the check and the dialog out.

**UMD build, last resort.** Use the classic-script bundles only when the target browsers support neither ES modules nor the [`es-module-shims`](https://github.com/guybedford/es-module-shims) polyfill: they cannot be tree-shaken, so the page downloads more code and starts slower. Load them in this order, since each bundle reads the globals of the ones before it:

```html
<script src="https://cdn.jsdelivr.net/npm/@scandit/web-datacapture-core@8.6.1/build/js/umd/index.js"></script>
<script src="https://cdn.jsdelivr.net/npm/@scandit/web-datacapture-barcode@8.6.1/build/js/umd/index.js"></script>
<script src="https://cdn.jsdelivr.net/npm/@scandit/web-datacapture-label@8.6.1/build/js/umd/index.js"></script>
```

- `@scandit/web-datacapture-core/build/js/umd/index.js` exposes exactly one global, `SDCCore`.
- `@scandit/web-datacapture-barcode/build/js/umd/index.js` exposes exactly one global, `SDCBarcode`.
- `@scandit/web-datacapture-label/build/js/umd/index.js` exposes exactly one global, `SDCLabel`.

The Scandit web UMD globals are `SDCCore`, `SDCBarcode`, `SDCLabel`, `SDCId`, `SDCParser`; no others exist. `SDCParser` is only for an app that parses data with `@scandit/web-datacapture-parser`: load that bundle after the core bundle.

A classic `<script>` has no top-level `await`: take the exports off these globals (`const { DataCaptureContext } = SDCCore;`) and wrap the set-up in an async function.
<!-- END GENERATED web-cdn -->

Label Capture runs faster with browser multithreading, so keep the headers and the check in any app, bundled or not.

## Interactive Label Definition

Before writing any code, walk the user through their label. Ask one question at a time.

**Question A — What's on your label?** Present this checklist of supported field types and ask the user to pick everything that applies.

> **Always prefer pre-built field builders over custom ones.** If the user's use case matches a pre-built type (e.g. expiry date, weight, price), use that builder — it ships with tuned regex patterns and anchor text optimised for that field type. Only reach for `CustomTextBuilder` when no pre-built type covers the field, and only use `CustomBarcodeBuilder` when none of the pre-built barcode types (`ImeiOneBarcodeBuilder`, `PartNumberBarcodeBuilder`, etc.) apply.

*Barcode fields:*

- `CustomBarcodeBuilder` — any barcode, user chooses symbologies
- `ImeiOneBarcodeBuilder` — IMEI 1 (typically for smartphone boxes)
- `ImeiTwoBarcodeBuilder` — IMEI 2
- `PartNumberBarcodeBuilder` — part number
- `SerialNumberBarcodeBuilder` — serial number

*Text fields (preset recognisers):*

- `ExpiryDateTextBuilder` — expiry date (with configurable date format)
- `PackingDateTextBuilder` — packing date
- `DateTextBuilder` — generic date
- `WeightTextBuilder` — weight
- `UnitPriceTextBuilder` — unit price
- `TotalPriceTextBuilder` — total price

> Before SDK 8.7, prebuilt anchor keywords cover English, French and German only. For keywords outside the supported languages, use `CustomTextBuilder` with a custom `anchorRegex`.
>
> Leave the language list on `LabelCaptureSettings` empty unless the user requests a restriction. The empty list preserves default recognition. SDK 8.7 supports only English and Spanish as explicit language selections. To restrict recognition to those two languages, use `await settings.setLanguages([LabelCaptureLanguage.English, LabelCaptureLanguage.Spanish])`. A nonempty list limits prebuilt keyword and month patterns to the selected languages. Custom anchor and value regexes take precedence. Reapply settings to a running mode.

*Text fields (custom):*

- `CustomTextBuilder` — any text, user provides a regex. Supports any language since both `anchorRegex` and `valueRegex` are fully user-defined.

**Question B — For each selected field:**

- Is it **required** or **optional**?
  - **Required** (default): the label is not considered captured until this field is successfully read. In the Validation Flow, a required field also blocks the user from completing the flow — they must either scan it or type it in manually before the `onValidationFlowLabelCaptured` callback fires.
  - **Optional**: the field is captured if found, but its absence does not block capture or the Validation Flow submission. The user can complete the flow without it.
- For `CustomBarcodeBuilder`: which **symbologies**? Mention to the user that enabling only the symbologies they actually need improves scanning performance and accuracy.
- For `CustomTextBuilder`: what **regex pattern** should the text match?

**Question C — What scanning experience do you need?**

| Option | When to use |
|---|---|
| **Validation Flow** *(recommended)* | The user wants a guided scanning experience: the SDK shows which fields have been captured and which are still missing, lets users manually type a value when OCR fails, and confirms the result before handing it back. Best for most production integrations. |
| **Basic Overlay** | Fully automated scanning with no confirmation step. The app processes results as soon as all required fields match, with no chance for the user to review or correct. Use when the label is very clean and OCR accuracy is not a concern. |
| **Advanced Overlay** | The app needs fully custom AR rendering — drawing its own overlays on top of the camera feed with full control over position, style, and animations. Only choose this if Basic Overlay and Validation Flow are not flexible enough visually. |

Default to recommending Validation Flow unless the user explicitly says they do not want a confirmation step or need a fully custom AR experience. When you pick the Validation Flow without the user having chosen it, say in one line that the Basic Overlay can replace it for fully automated scanning with no confirmation step.

> **VIN and price label use cases with the Validation Flow:** The web SDK ships ready-made `LabelDefinition.createVinLabelDefinition(name)` and `LabelDefinition.createPriceCaptureDefinition(name)` definitions (see **Pre-built Label Definitions** below). These pre-made definitions are **not compatible with the Validation Flow overlay** — use them only with the Basic Overlay. If the user specifically wants VIN or price capture *inside the Validation Flow*, build the label by hand with custom field builders (`CustomBarcodeBuilder` + `CustomTextBuilder`) instead; the builder API gives full control over the fields the Validation Flow can render.

**Question D — Which file should the integration code go in?** Then write the code directly into that file. Do not just show it in chat.

## Minimal Integration (Web)

Once the user has answered Questions A, B, and C, generate the integration code using the class-builder API. This form works across all shipped 8.x versions. Substitute the placeholders `[LABEL_NAME]`, `[FIELD_NAME]`, and the correct field builders based on the user's answers. Fields marked optional should call `.isOptional(true)`; required fields can omit the call (required is the default) or call `.isOptional(false)` explicitly for clarity.

```typescript
import { Symbology } from "@scandit/web-datacapture-barcode";
import { BrowserHelper, Camera, DataCaptureContext, DataCaptureView, FrameSourceState } from "@scandit/web-datacapture-core";
import {
  CustomBarcodeBuilder,
  ExpiryDateTextBuilder,
  LabelCapture,
  LabelCaptureBasicOverlay,
  LabelCaptureSettingsBuilder,
  LabelDefinitionBuilder,
  labelCaptureLoader,
  type LabelCaptureListener,
  type LabelCaptureSession,
  type LabelField,
} from "@scandit/web-datacapture-label";
import { showMultithreadingWarning } from "./multithreading-warning";

async function run() {
  const view = new DataCaptureView();
  view.connectToElement(document.getElementById("data-capture-view")!);

  BrowserHelper.checkMultithreadingSupport()
    .then((supported) => {
      if (!supported) {
        showMultithreadingWarning();
      }
    })
    .catch(console.error);

  const context = await DataCaptureContext.forLicenseKey(
    "-- ENTER YOUR SCANDIT LICENSE KEY HERE --",
    {
      libraryLocation: new URL("self-hosted-scandit-sdc-lib", document.baseURI).toString(),
      moduleLoaders: [labelCaptureLoader()],
    }
  );
  await view.setContext(context);

  const camera = Camera.pickBestGuess();
  await context.setFrameSource(camera);
  await camera.applySettings(LabelCapture.createRecommendedCameraSettings());
  await camera.switchToDesiredState(FrameSourceState.On);

  const settings = await new LabelCaptureSettingsBuilder()
    .addLabel(
      await new LabelDefinitionBuilder()
        .addCustomBarcode(
          await new CustomBarcodeBuilder()
            .setSymbologies([Symbology.EAN13UPCA, Symbology.Code128])
            .isOptional(false)
            .build("Barcode")
        )
        .addExpiryDateText(
          await new ExpiryDateTextBuilder()
            .isOptional(false)
            .build("Expiry Date")
        )
        .build("Perishable Product")
    )
    .build();

  const mode = await LabelCapture.forContext(context, settings);

  await LabelCaptureBasicOverlay.withLabelCaptureForView(mode, view);

  const labelCaptureListener: LabelCaptureListener = {
    didUpdateSession: (_labelCapture, session: LabelCaptureSession) => {
      for (const capturedLabel of session.capturedLabels) {
        for (const field of capturedLabel.fields as LabelField[]) {
          console.log(field.name, "=", field.barcode?.data ?? field.text);
        }
      }
    },
  };
  mode.addListener(labelCaptureListener);

  async function cleanup() {
    mode.removeListener(labelCaptureListener);
    await DataCaptureContext.sharedInstance.frameSource?.switchToDesiredState(FrameSourceState.Off);
  }

  return cleanup;
}

run();
```

The multithreading check runs in parallel with `forLicenseKey()`. Import `showMultithreadingWarning` from the `multithreading-warning` helper module in [Loading the SDK without a bundler](#loading-the-sdk-without-a-bundler), which adds the dialog to the page itself, so the page needs no markup for it. Leave the check out when the user asked to run single-threaded.

## anchorRegex vs valueRegex

Every text field definition has two kinds of regex:

- **`anchorRegex`** — identifies the *context* of the field on the label. It matches the keyword or phrase near the value (e.g. `"EXP"`, `"BBE"`, `"Best Before"`). The SDK uses this to locate which part of the label contains this field, especially when multiple fields could otherwise match the same value pattern.
- **`valueRegex`** — validates the *content* of the field. It matches the actual data to extract (e.g. `"\\d{2}/\\d{2}/\\d{4}"` for a date).

**Pre-built field builders ship with default anchor and value regexes** tuned for their field type and the selected languages on SDK 8.7. You can override them with `setAnchorRegex(pattern)` / `setAnchorRegexes([...])` and `setValueRegex(pattern)` / `setValueRegexes([...])`.

**Resetting the anchorRegex** — available only on pre-built field builders, not on `CustomTextBuilder`. Call `resetAnchorRegexes()` to remove all default anchor patterns and let the SDK rely solely on the `valueRegex` for detection. Use this when the label has no consistent anchor keyword near the field:

```typescript
await new ExpiryDateTextBuilder()
  .resetAnchorRegexes()
  .setValueRegex("\\d{2}/\\d{2}/\\d{4}")
  .build("Expiry Date")
```

**Keep regexes bounded.** The SDK regex engine is PCRE2. Lookahead and lookbehind (`(?=…)`, `(?!…)`, `(?<=…)`, `(?<!…)`) are supported in value and anchor regexes; a negative lookahead or lookbehind keeps a value regex from matching inside a longer number (for example card-number digits read as an expiry date). Give every value regex explicit length limits (`\d{2}`, `{4,6}`) rather than open-ended `+`/`*`.

## Notes when generating this code

- Import ONLY the field builders the user actually selected (`CustomBarcodeBuilder`, `ExpiryDateTextBuilder`, etc.). Do not import unused ones.
- The corresponding `addXxx` method on `LabelDefinitionBuilder` mirrors the field type: `addCustomBarcode`, `addExpiryDateText`, `addWeightText`, `addUnitPriceText`, `addTotalPriceText`, `addCustomText`, `addPackingDateText`, `addDateText`, `addImeiOneBarcode`, `addImeiTwoBarcode`, `addPartNumberBarcode`, `addSerialNumberBarcode`.
- For `CustomBarcodeBuilder`, use `setSymbologies([...])` with the symbologies the user selected. For a single symbology, `setSymbology(Symbology.X)` is also valid.
- For `CustomTextBuilder`, use `.setValueRegex(pattern)` (or `.setValueRegexes([patterns])` for multiple). Do not use `.setPattern` or `.setPatterns` — those names were renamed in v8.1 and no longer exist.
- Do NOT use the factory-function sugar (`label(...)`, `customBarcode(...)`, `labelCaptureSettings()`) — that shorthand is only guaranteed from v8.5. The class-builder form above works on all 8.x versions.

## Setup Checklist

After writing the integration code, show this checklist:

1. Install the three npm packages with the user's package manager (npm, pnpm, or yarn):
   - `@scandit/web-datacapture-core`
   - `@scandit/web-datacapture-barcode`
   - `@scandit/web-datacapture-label`
2. Replace `-- ENTER YOUR SCANDIT LICENSE KEY HERE --` with your key (see **Licence key** in `SKILL.md`).
3. Make sure `libraryLocation` points to a self-hosted copy of the SDK library (the path in `new URL(...)`). You can copy the `sdc-lib` directory from `node_modules/@scandit/web-datacapture-label/sdc-lib/`, or use the CDN pinned to the exact version you import, as in [Loading the SDK without a bundler](#loading-the-sdk-without-a-bundler).
4. Ensure a DOM element with id `data-capture-view` exists on the page before `run()` executes. The element must have a defined size and be visible — `DataCaptureView` renders the camera feed into it, so if the element has zero dimensions or `display: none` the viewfinder will not appear. A common setup is `width: 100%; height: 100vh;` or any other CSS that gives the element a non-zero area.
5. For a plain-HTML page, serve it with the `Cross-Origin-Opener-Policy` and `Cross-Origin-Embedder-Policy` headers, as in [Loading the SDK without a bundler](#loading-the-sdk-without-a-bundler).
6. Add the `multithreading-warning` helper module from [Loading the SDK without a bundler](#loading-the-sdk-without-a-bundler) (`multithreading-warning.js` on a plain-HTML page, `multithreading-warning.ts` in a bundled app) and import `showMultithreadingWarning` from it. The helper adds the dialog to the page itself, so the page needs no markup for it.

## Overlay Integration

### Validation Flow (recommended default)

The Validation Flow gives users a guided scanning experience: a persistent checklist shows which fields have been captured and which are still missing, and users can manually type a value when OCR fails. It handles partial captures across multiple package surfaces and confirms the result before returning it to the app. **Use this for most production integrations.**

> **The Validation Flow must be implemented full screen.** The `data-capture-view` element must cover the full viewport. Do not embed the Validation Flow inside a card, modal, or partial-screen widget — it will not work correctly. The entire page/screen should be dedicated to the scanning experience for the duration of the capture.

**Before writing Validation Flow code, determine the user's SDK version.** Prefer reading `package.json` for `@scandit/web-datacapture-label`. If that is unreadable or missing, ask: "Which version of `@scandit/web-datacapture-label` are you on?" Then write the version-matched block below — write only one, not both.

### v8.2+ — Redesigned Validation Flow

Import the Validation Flow classes and replace the `LabelCaptureBasicOverlay` line in the minimal integration with the Validation Flow overlay. Replace the existing `mode.addListener` block with the redesigned listener.

```typescript
import {
  LabelCaptureValidationFlowOverlay,
  LabelCaptureValidationFlowSettings,
  type LabelCaptureValidationFlowListener,
  type LabelField,
} from "@scandit/web-datacapture-label";

const overlay = await LabelCaptureValidationFlowOverlay.withLabelCaptureForView(mode, view);

const validationFlowSettings = await LabelCaptureValidationFlowSettings.create();
await validationFlowSettings.setPlaceholderTextForLabelDefinition("Expiry Date", "MM.DD.YY");
await validationFlowSettings.setPlaceholderTextForLabelDefinition("Total Price", "e.g., $13.66");
await overlay.applySettings(validationFlowSettings);

overlay.listener = {
  onManualInput: (_field: LabelField, _oldValue: string | undefined, _newValue: string) => {
    // User manually entered or corrected a value for a field.
  },
  onValidationFlowLabelCaptured: (fields: LabelField[]) => {
    for (const field of fields) {
      console.log(field.name, "=", field.barcode?.data ?? field.text);
    }
  },
} satisfies LabelCaptureValidationFlowListener;
```

The setter methods `setRequiredFieldErrorText`, `setMissingFieldsHintText`, and `setManualInputButtonText` still exist in 8.2.x for backward compatibility, but they are deprecated — they have no effect in the redesigned UI. Do not call them for new v8.2+ integrations. Use `setPlaceholderTextForLabelDefinition` (and other new methods on `LabelCaptureValidationFlowSettings`) for customisation.

### v8.1 and earlier — Original Validation Flow

On v8.1 the listener interface has **only** `onValidationFlowLabelCaptured` — `onManualInput` did not exist yet (it was added in v8.2). Customise the flow via async setter methods on `LabelCaptureValidationFlowSettings`. There is **no** `setPlaceholderTextForLabelDefinition` in 8.1 — that method was added in v8.2.

```typescript
import {
  LabelCaptureValidationFlowOverlay,
  LabelCaptureValidationFlowSettings,
  type LabelCaptureValidationFlowListener,
  type LabelField,
} from "@scandit/web-datacapture-label";

const overlay = await LabelCaptureValidationFlowOverlay.withLabelCaptureForView(mode, view);

const validationFlowSettings = await LabelCaptureValidationFlowSettings.create();
await validationFlowSettings.setRequiredFieldErrorText("This field is required");
await validationFlowSettings.setMissingFieldsHintText("Please fill the missing fields");
await validationFlowSettings.setManualInputButtonText("Enter manually");
await overlay.applySettings(validationFlowSettings);

overlay.listener = {
  onValidationFlowLabelCaptured: (fields: LabelField[]) => {
    for (const field of fields) {
      console.log(field.name, "=", field.barcode?.data ?? field.text);
    }
  },
} satisfies LabelCaptureValidationFlowListener;
```

If the user plans to upgrade to v8.2+, route them to the migration guide (`migration.md` §2) for the listener change (`onManualInput` becomes required) and the optional switch to `setPlaceholderTextForLabelDefinition`.

### Validation Flow customization

The Validation Flow is a **fully managed UI component**. Scandit owns the layout, colors, button styles, and branding. This is intentional — the VF provides a battle-tested, accessible scanning experience without requiring the integrator to design or maintain the UI.

**What you can customize** (via `LabelCaptureValidationFlowSettings`):

| What | API | Version |
|---|---|---|
| Placeholder text shown inside a field input (e.g. expected format hint) | `setPlaceholderTextForLabelDefinition(fieldName, placeholder)` | v8.2+ |
| Text of the manual-input button | `setManualInputButtonText(text)` | v8.1 only (deprecated in v8.2, no effect) |
| Error message shown when a required field is missing | `setRequiredFieldErrorText(text)` | v8.1 only (deprecated in v8.2, no effect) |
| Hint shown when optional fields are absent | `setMissingFieldsHintText(text)` | v8.1 only (deprecated in v8.2, no effect) |

**What you cannot customize**: colors, button styles, layout, fonts, spacing, branding, or any visual aspect of the VF panel. If a customer asks to change these, explain that the VF is a managed component and these are not exposed. If they need full visual control, they should use `LabelCaptureAdvancedOverlay` and build their own UI — but that comes with significantly more implementation cost.

**Customizing field highlighting on the camera feed (brushes):** Even when using the Validation Flow, you can add a `LabelCaptureBasicOverlay` alongside it to control how detected fields are highlighted in the live camera view. The VF manages the panel UI; the Basic Overlay manages the AR highlight brushes. Add both:

```typescript
const vfOverlay = await LabelCaptureValidationFlowOverlay.withLabelCaptureForView(mode, view);
const basicOverlay = await LabelCaptureBasicOverlay.withLabelCaptureForView(mode, view);
```

Store both references — they can be removed from the view later with `view.removeOverlay(vfOverlay)` / `view.removeOverlay(basicOverlay)`. Then attach a `LabelCaptureBasicOverlayListener` to the basic overlay to customize brushes per field and per label (see the Basic Overlay section below).

Validation Flow listener callbacks (assigned to `overlay.listener`):

| Callback | When it fires | Version |
|---|---|---|
| `onValidationFlowLabelCaptured(fields)` | All required fields captured and user confirmed | v8.1+ |
| `onManualInput(field, oldValue, newValue)` | User manually entered or corrected a field value | v8.2+ |
| `onValidationFlowResultUpdate(type, fields, frameData)` | Partial result updated during capture (useful for live progress UI) | v8.4+ |

### Basic Overlay

Use `LabelCaptureBasicOverlay` when fully automated scanning is sufficient and no confirmation step is needed. It renders AR highlights over detected fields directly in the camera feed.

```typescript
const basicOverlay = await LabelCaptureBasicOverlay.withLabelCaptureForView(mode, view);
```

Store the reference — it lets you remove the overlay from the view later when scanning is done:

```typescript
view.removeOverlay(basicOverlay);
```

**Customizing brushes via `LabelCaptureBasicOverlayListener`:**

Attach a listener to control how individual fields and whole labels are highlighted:

```typescript
basicOverlay.listener = {
  brushForField: (overlay, field, label) => {
    // Return a Brush for a specific field, or null to use the default
    if (field.name === "Expiry Date") {
      return new Brush(Color.fromRGBA(255, 0, 0, 0.3), Color.fromRGBA(255, 0, 0, 1), 2);
    }
    return null;
  },
  brushForLabel: (overlay, label) => {
    // Return a Brush for the whole label bounding box, or null to use the default
    return null;
  },
  onLabelTapped: (overlay, label) => {
    // Handle user tap gestures on a highlighted label.
  },
};
```

`Brush` takes a fill color, stroke color, and stroke width. Import `Brush` and `Color` from `@scandit/web-datacapture-core`. Return `null` from either method to keep the default highlight for that element. Use brush colors with transparency (alpha &lt; 1) so they do not occlude the captured barcode or text. `Brush.transparent` hides a highlight entirely. `onLabelTapped` fires when the user taps a highlighted label.

For the full list of styling options, fetch the [Advanced Configurations](https://docs.scandit.com/sdks/web/label-capture/advanced/) page.

### Capturing the scanned frame image

When users want to store or display the image of the frame alongside the captured label data, use `frameData.toBlob()`. The approach differs depending on which overlay is in use.

**Do not `await` the blob conversion** — use `.then()/.catch()` instead. JPEG at quality 0.3 is the fastest option.

**With Validation Flow** — use `onValidationFlowResultUpdate` (v8.4+):

```typescript
overlay.listener = {
  onManualInput: (_field, _oldValue, _newValue) => {},
  onValidationFlowLabelCaptured: (fields) => { /* handle final result */ },
  onValidationFlowResultUpdate: (_type, fields, frameData) => {
    if (!frameData) return;
    // JPEG is fastest — do not await
    frameData
      .toBlob("image/jpeg", 0.3)
      .then((blob) => {
        addScanResult(blob, fields);
      })
      .catch((error) => {
        console.error(error);
        addScanResult(null, fields);
      });
  },
};
```

**With Basic or Advanced Overlay** — use `didUpdateSession`:

`didUpdateSession` fires on every camera frame (~30 times per second). Do not call `toBlob()` unconditionally — only capture the frame when a label is actually fully captured, and disable the mode first so scanning stops before the conversion runs:

```typescript
const labelCaptureListener = {
  didUpdateSession: async (_labelCapture, session, frameData) => {
    if (session.capturedLabels.length === 0) return;

    // Disable mode to stop scanning before capturing the frame
    await mode.setEnabled(false);

    const capturedLabel = session.capturedLabels[0];
    const fields = capturedLabel.fields as LabelField[];

    // JPEG is fastest — do not await
    frameData
      .toBlob("image/jpeg", 0.3)
      .then((blob) => {
        addScanResult(blob, fields);
      })
      .catch((error) => {
        console.error(error);
        addScanResult(null, fields);
      });
  },
};
mode.addListener(labelCaptureListener);
```

---

### Advanced Overlay

Use `LabelCaptureAdvancedOverlay` only when the app needs fully custom AR rendering — its own HTML elements that follow captured labels and fields on top of the camera feed. It is more work than the Basic Overlay or the Validation Flow.

The overlay is created with the static `withLabelCaptureForView` (there is no constructor on web), and the listener is a plain object assigned to `listener`. `viewForCapturedLabelField()` returns an `HTMLElement` for a field, or `null` to show nothing; `anchorForCapturedLabelField()` picks the anchor on the field, and `offsetForCapturedLabelField()` moves the element away from it. The `...CapturedLabel` methods do the same for a whole label. Read dates from `field.date` (`day`, `month`, `year`) rather than parsing `field.text`.

```typescript
import {
  Anchor,
  MeasureUnit,
  NumberWithUnit,
  PointWithUnit,
} from "@scandit/web-datacapture-core";
import { LabelCaptureAdvancedOverlay, type LabelField } from "@scandit/web-datacapture-label";

const EXPIRY_FIELD_NAME = "<your-expiry-date-field-name>";
const WARNING_DAYS = 3;

function daysUntilExpiry(field: LabelField): number | null {
  const date = field.date;
  if (date?.day == null || date.month == null || date.year == null) {
    return null;
  }
  const expiry = new Date(date.year, date.month - 1, date.day);
  return Math.ceil((expiry.getTime() - Date.now()) / (24 * 60 * 60 * 1000));
}

const advancedOverlay = await LabelCaptureAdvancedOverlay.withLabelCaptureForView(mode, view);

advancedOverlay.listener = {
  viewForCapturedLabelField: (_overlay, field) => {
    const days = field.name === EXPIRY_FIELD_NAME ? daysUntilExpiry(field) : null;
    if (days == null || days > WARNING_DAYS) {
      return null;
    }
    const badge = document.createElement("div");
    badge.textContent = "Expires soon";
    badge.style.cssText = "background: #d32f2f; color: #fff; padding: 4px 8px; border-radius: 4px; font: 600 14px sans-serif;";
    return badge;
  },
  anchorForCapturedLabelField: () => Anchor.BottomCenter,
  offsetForCapturedLabelField: () =>
    new PointWithUnit(new NumberWithUnit(0, MeasureUnit.Pixel), new NumberWithUnit(8, MeasureUnit.Pixel)),
};

// Up to SDK 8.7 the advanced overlay only draws while the mode has a LabelCaptureListener.
mode.addListener({ didUpdateSession: () => {} });
```

Notes for generating this code:

- **Up to SDK 8.7, keep a `LabelCaptureListener` on the mode.** The advanced overlay receives no updates otherwise and draws nothing. If the app already has one, that is enough; never remove it while the overlay is in use.
- Always return the anchor and the offset explicitly. Offsets are `new PointWithUnit(new NumberWithUnit(x, unit), new NumberWithUnit(y, unit))`; web `MeasureUnit` has only `Pixel` and `Fraction` (a fraction of the element's own size).
- Return `null` (not `undefined`) for fields that get no element.
- Keep the elements cheap to build: up to SDK 8.7 the listener is called on every frame.
- `setViewForCapturedLabelField(field, label, element)` sets an element from code, for example from `didUpdateSession`; it takes precedence over the listener. Up to SDK 8.7, the first element set for a field stays until `clearCapturedLabelViews()`, so prefer the listener for content that changes.
- Do not use `LabelCaptureAdvancedOverlayView` or `MeasureUnit.Dip`: they belong to the React Native and native SDKs, not web.

---

## ARE — Adaptive Recognition Engine

ARE is Scandit's cloud-based fallback for on-device text recognition. When the on-device OCR engine cannot confidently read a text field, ARE sends the frame to the cloud for processing and returns the result. This improves accuracy on difficult labels (low contrast, unusual fonts, worn text) without requiring a custom model.

**Important constraints — tell the user all of these before they try to enable it:**

- **Validation Flow only.** ARE works exclusively with the Validation Flow overlay (`LabelCaptureValidationFlowOverlay`). It does not work with `LabelCaptureBasicOverlay` or `LabelCaptureAdvancedOverlay`.
- **Requires a license key with the ARE feature flag.** The standard license key does not include ARE. Trial license keys can be issued with ARE enabled for evaluation — direct the user to <support@scandit.com> to request one.
- **For production use, contact Scandit.** ARE is in Beta and requires explicit enablement on the production license key. Tell the user to contact <support@scandit.com> to get it enabled for their production key before going live.

Enable ARE by setting `AdaptiveRecognitionMode.Auto` on the label definition:

```typescript
import { AdaptiveRecognitionMode } from "@scandit/web-datacapture-label";

const labelDef = await new LabelDefinitionBuilder()
  .adaptiveRecognitionMode(AdaptiveRecognitionMode.Auto)
  .addExpiryDateText(await new ExpiryDateTextBuilder().build("Expiry Date"))
  .build("My Label");
```

With `Auto`, the SDK decides when to invoke the cloud fallback. Results arrive through the same Validation Flow callbacks — no additional handling is needed.

Mention ARE only if the user asks about improving OCR accuracy or mentions difficulty reading certain labels. Do not enable it by default.

## Semantic Barcode Fields (IMEI / serial number / part number)

For barcodes that carry a known semantic meaning, prefer the pre-built barcode field builders over `CustomBarcodeBuilder` — they ship with tuned symbology defaults for that field type. Each has a matching `addXxxBarcode` method on `LabelDefinitionBuilder`:

- `ImeiOneBarcodeBuilder` → `addImeiOneBarcode(...)` — IMEI 1 (e.g. smartphone boxes).
- `ImeiTwoBarcodeBuilder` → `addImeiTwoBarcode(...)` — IMEI 2.
- `SerialNumberBarcodeBuilder` → `addSerialNumberBarcode(...)` — serial number.
- `PartNumberBarcodeBuilder` → `addPartNumberBarcode(...)` — part number.

Like every field builder they support `.setSymbologies([...])` / `.setSymbology(...)` and `.isOptional(true)`, and `.build(name)` returns a `Promise`, so `await` each one:

```typescript
import { Symbology } from "@scandit/web-datacapture-barcode";
import {
  ImeiOneBarcodeBuilder,
  ImeiTwoBarcodeBuilder,
  LabelCaptureSettingsBuilder,
  LabelDefinitionBuilder,
  PartNumberBarcodeBuilder,
  SerialNumberBarcodeBuilder,
} from "@scandit/web-datacapture-label";

const settings = await new LabelCaptureSettingsBuilder()
  .addLabel(
    await new LabelDefinitionBuilder()
      .addImeiOneBarcode(await new ImeiOneBarcodeBuilder().build("IMEI 1"))
      .addImeiTwoBarcode(await new ImeiTwoBarcodeBuilder().isOptional(true).build("IMEI 2"))
      .addSerialNumberBarcode(
        await new SerialNumberBarcodeBuilder().setSymbologies([Symbology.Code128]).build("Serial Number")
      )
      .addPartNumberBarcode(await new PartNumberBarcodeBuilder().build("Part Number"))
      .build("Device Box")
  )
  .build();
```

## Pre-built Label Definitions

For the two most common whole-label use cases the web SDK ships ready-made definitions, so you do not have to declare each field by hand. Both are `async` static factories on `LabelDefinition` that return a `Promise<LabelDefinition>` — `await` them and pass the result to `LabelCaptureSettingsBuilder.addLabel(...)`:

- `LabelDefinition.createPriceCaptureDefinition(name)` — retail price labels (price, unit price, weight).
- `LabelDefinition.createVinLabelDefinition(name)` — Vehicle Identification Number labels.

```typescript
import {
  LabelCapture,
  LabelCaptureBasicOverlay,
  LabelCaptureSettingsBuilder,
  LabelDefinition,
  labelCaptureLoader,
} from "@scandit/web-datacapture-label";

const settings = await new LabelCaptureSettingsBuilder()
  .addLabel(await LabelDefinition.createPriceCaptureDefinition("price-label"))
  .build();

const mode = await LabelCapture.forContext(context, settings);
await LabelCaptureBasicOverlay.withLabelCaptureForView(mode, view);
```

Swap `createPriceCaptureDefinition` for `createVinLabelDefinition` for VIN labels.

> **Pre-built definitions are Basic-Overlay only.** `createPriceCaptureDefinition` and `createVinLabelDefinition` are **not compatible with the Validation Flow overlay** — pair them with `LabelCaptureBasicOverlay`. Do not mutate the returned definition (do not add extra fields to it). If the user needs VIN or price capture inside the Validation Flow, hand-build the label with `CustomBarcodeBuilder` / `CustomTextBuilder` instead.

Both factories accept an optional second `AdaptiveRecognitionMode` argument (see **ARE** below).

## Receipt Scanning (Beta)

> **Beta.** Receipt Scanning is built on the Adaptive Recognition Engine and is still in Beta — it may change in future SDK versions. It requires a subscription with the feature enabled. Tell the user all three: it is a Beta feature built on the Adaptive Recognition Engine, it may change in future SDK versions, and they must contact <support@scandit.com> to enable it. Do not suggest it by default.

Receipt Scanning extracts structured data from a whole receipt (store details, payment totals, line items) in the cloud. It uses a **different integration pattern** from standard label capture — a dedicated overlay and listener rather than the Basic / Validation Flow overlays:

- `LabelCaptureAdaptiveRecognitionOverlay.withLabelCaptureForView(mode, view)` — the receipt-scanning overlay (shows the processing animation).
- `overlay.listener` implementing `onRecognized(result)` — `result` is a `ReceiptScanningResult`.

```typescript
import {
  LabelCaptureAdaptiveRecognitionOverlay,
  LabelCaptureAdaptiveRecognitionSettings,
  type LabelCaptureAdaptiveRecognitionListener,
  type ReceiptScanningResult,
} from "@scandit/web-datacapture-label";

const overlay = await LabelCaptureAdaptiveRecognitionOverlay.withLabelCaptureForView(mode, view);

const settings = await LabelCaptureAdaptiveRecognitionSettings.create();
await settings.setProcessingHintText("Scanning receipt…");
await overlay.applySettings(settings);

overlay.listener = {
  onRecognized: (result: ReceiptScanningResult) => {
    console.log(result.storeName, result.paymentTotal);
    for (const item of result.lineItems) {
      console.log(item.name, item.quantity, item.totalPrice);
    }
  },
  onFailure: () => {
    // Cloud processing failed for this receipt.
  },
} satisfies LabelCaptureAdaptiveRecognitionListener;
```

`ReceiptScanningResult` exposes `storeName`, `storeAddress`, `storeCity`, `date`, `time`, `paymentPreTaxTotal`, `paymentTax`, `paymentTotal`, `loyaltyNumber` (each nullable) and `lineItems` (each with `name`, `unitPrice`, `discount`, `quantity`, `totalPrice`).

## Where to Go Next

After the core integration is running, point the user at the right resource for follow-ups:

- [Label Definitions](https://docs.scandit.com/sdks/web/label-capture/label-definitions/) — full catalogue of pre-built text/barcode field types and how to tune their regex anchors and value patterns.
- [Advanced Configurations](https://docs.scandit.com/sdks/web/label-capture/advanced/) — Validation Flow customisation, adaptive recognition, custom overlays.
- [LabelCaptureSimpleSample](https://github.com/Scandit/datacapture-web-samples/tree/master/03_Advanced_Batch_Scanning_Samples/05_Smart_Label_Capture/LabelCaptureSimpleSample) — working reference sample.
