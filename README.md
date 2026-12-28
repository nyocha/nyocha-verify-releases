# Nyocha Verify

**On-device biometric liveness and presentation-attack detection. Fully
offline — no frame, landmark or template leaves the device.**

One C++17 engine behind five platform bindings. This repository carries the
licence, the release notes and the issue tracker for integrators. The engine
source is private; nothing here is the SDK.

- **Bugs and questions:** [open an issue](https://github.com/nyocha/nyocha-verify-releases/issues)
- **Licence:** [LICENSE](LICENSE)

## Install

| Platform | Status | |
|---|---|---|
| **iOS** | Published | `.package(url: "https://github.com/nyocha/nyocha-verify-swift", exact: "0.1.0-alpha01")` |
| **Android** | Not yet published | `implementation("io.github.nyocha:nyocha-verify:0.1.0-alpha01")` |
| **Web** | Not yet published | `npm install @nyocha/verify-web` |
| **Flutter** | Does not build | — |
| **React Native** | Does not build | — |

`exact:` on iOS, not `from:` — a `from:` requirement skips prereleases and
resolves nothing while every published version is an `-alpha` tag.

Flutter and React Native are scaffolding. The Dart and TypeScript layers exist;
the native modules do not compile. They are listed so nobody spends an evening
finding that out.

## Status: pre-alpha

Usable for evaluation. Not ready for a production KYC flow, and the reasons are
specific rather than general:

| | |
|---|---|
| **Presentation-attack detection** | Implemented. Print, screen replay and masks, verified on real hardware. This is the part that works. |
| **Deepfake and injection defence** | **Not started.** `deepfakeScore` carries blend-consistency statistics and never ends a session. |
| **Accuracy** | 16.33% cross-domain ACER, and it has scored 0.99 on a genuine face during device testing. Thresholds are calibrated on synthetic data. |
| **Latency** | Never measured on a phone. Any per-frame figure in older documentation was a desktop estimate. |
| **Size** | 6.06 MB on arm64 against a 3 MB target: 2.96 MB native, 2.98 MB models, 0.12 MB classes. iOS adds 2.38 MB; web is 216 KB brotli plus 2.98 MB of models fetched on demand. |
| **Licence enforcement** | Not implemented. Verifying a lease returns `NY_ERR_LICENSE_SIGNATURE`. |

### Per-platform gaps

**iOS has no camera preview.** The binding opens the `AVCaptureSession` and
does not expose it, so there is no layer to attach an
`AVCaptureVideoPreviewLayer` to. You get a result per frame and can draw
guidance, but not the user's own face. Android ships `NyochaVerifyView` for
this; iOS has no equivalent. There is also no SwiftUI wrapper and no CocoaPods
pod.

## Licensing

The SDK runs with **no licence key**, for any bundle id or domain, and does not
expire. That is a free tier, not a trial clock.

Unlicensed builds announce themselves. Every proof receipt is stamped
`sandbox`, and a production verifier refuses those. On Android and web a
**TEST MODE — NOT FOR PRODUCTION** watermark is drawn over the preview; on iOS
it is not, because there is no preview — so on iOS the receipt stamp is the
only signal.

Production use needs a lease bound to your bundle id or domain.

## Verifying receipts

A receipt is signed on the device and verified by your backend. Reference
verifiers in Node, Python, Go and PHP ship with the SDK; they are about forty
lines each and have no dependency on us at runtime.

Receipts stamped `sandbox` must be refused in production. That is the default
in every reference verifier, and overriding it defeats the point of the
signature.
