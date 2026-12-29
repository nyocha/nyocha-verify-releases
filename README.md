# Nyocha Verify

**On-device biometric liveness and presentation-attack detection. Fully
offline — no frame, landmark or template leaves the device.**

One C++17 engine behind five platform bindings. This repository carries the
licence, the release notes and the issue tracker for integrators. The engine
source is private; nothing here is the SDK.

- **Working samples:** [nyocha-verify-samples](https://github.com/nyocha/nyocha-verify-samples) — one per platform, each installing the SDK the way you would
- **Bugs and questions:** [open an issue](https://github.com/nyocha/nyocha-verify-releases/issues)
- **Production licensing:** nyochalens@gmail.com
- **Licence:** [LICENSE](LICENSE)

## Install

| Platform | Status | |
|---|---|---|
| **iOS** | Published | `.package(url: "https://github.com/nyocha/nyocha-verify-swift", exact: "0.1.0-alpha04")` |
| **Android** | Published | `implementation("io.github.nyocha:nyocha-verify:0.1.0-alpha09")` |
| **Web** | Published | `npm install @nyocha/verify-web@0.1.0-alpha.5` |
| **React Native** | Published | `npm install @nyocha/verify-react-native@0.1.0-alpha.6` |
| **Flutter** | Not published | Builds and runs on both platforms; not yet on pub.dev |

`exact:` on iOS, not `from:` — a `from:` requirement skips prereleases and
resolves nothing while every published version is an `-alpha` tag.

Android resolves from a static Maven repository rather than Maven Central, so
add it once:

```kotlin
repositories {
    maven { url = uri("https://nyocha.github.io/maven") }
}
```

The React Native package adds that repository for you.

A minimal, building integration for each platform lives in
**[nyocha-verify-samples](https://github.com/nyocha/nyocha-verify-samples)**.
Every one of them was built or type-checked against the versions in the table
above.

### Camera permission is yours to request

The SDK checks camera authorization and refuses without it. It never asks,
because a permission dialog appearing mid-flow from a library is a conversion
problem. **Await your own permission result before starting a session** — on a
first launch the user is still looking at the system dialog when an immediate
start fires.

## Status: pre-alpha

Usable for evaluation. Not ready for a production KYC flow, and the reasons are
specific rather than general:

| | |
|---|---|
| **Presentation-attack detection** | Implemented. Print, screen replay and masks, verified on real hardware. This is the part that works. |
| **Deepfake and injection defence** | **Not started.** `deepfakeScore` carries blend-consistency statistics and never ends a session. |
| **Accuracy** | 16.33% cross-domain ACER, and it has scored 0.99 on a genuine face during device testing. Thresholds are calibrated on synthetic data. **`balanced` strictness currently false-rejects real faces — evaluate on `lenient`.** |
| **Latency** | Never measured on a phone. Any per-frame figure in older documentation was a desktop estimate. |
| **Size** | 6.06 MB on arm64 against a 3 MB target: 2.96 MB native, 2.98 MB models, 0.12 MB classes. iOS adds 2.38 MB; web is 216 KB brotli plus 2.98 MB of models fetched on demand. |
| **Licence enforcement** | Not implemented. The error codes exist in the ABI; nothing raises them. |

### Per-platform gaps

**iOS has a camera preview, but less of one than Android.** It shows the
camera, a framing oval that grows once you are locked, instruction and
challenge text, a progress arc, a direction chevron, a retry button and the
result mark. What it does not have: the challenge progress sector arc, spoken
prompts, fill light, and the sandbox watermark — so on iOS the receipt stamp is
the only signal that a build is unlicensed. There is also no SwiftUI wrapper
and no standalone CocoaPods pod.

**Android needs minSdk 24.** Camera2's per-plane strides and the hardware
`SENSOR_TIMESTAMP` that Stage 1 fingerprints are both unreliable below that.

**The `armeabi-v7a` and `x86_64` ABIs ship in the artifact.** The second is for
the emulator; exclude it from release bundles.

## Reverse engineering

The engine ships only as compiled machine code and model weights; no
engine source is in any package. The iOS static library is partial-linked
so its internal symbols are stripped from the table -- `nm` on a slice
shows the public API and nothing else. The Android `.so` exports only its
JNI entry points. Model weights are inherent to on-device inference and
cannot be withheld; the protection against unlicensed use is the receipt
stamp and watermark, not weight secrecy.

## Licensing

The SDK runs with **no licence key**, for any bundle id or domain, and does not
expire. That is a free tier, not a trial clock.

Unlicensed builds announce themselves. Every proof receipt is stamped
`sandbox`, and a production verifier refuses those. On Android and web a
**TEST MODE — NOT FOR PRODUCTION** watermark is drawn over the preview, which
also names the address below; on iOS there is no watermark yet, so the receipt
stamp is the only signal.

Production use needs a lease bound to your bundle id or domain. That is a
conversation rather than a configuration step:

**nyochalens@gmail.com**

Include your application id and bundle id, the platforms you ship on, and
roughly what monthly volume you expect.

## Verifying receipts

A receipt is signed on the device and verified by your backend. Reference
verifiers in Node, Python, Go and PHP ship with the SDK; they are about forty
lines each and have no dependency on us at runtime.

Receipts stamped `sandbox` must be refused in production. That is the default
in every reference verifier, and overriding it defeats the point of the
signature.

## Release notes

### 0.1.0-alpha09 / alpha03 / alpha.5

**Blink and open-mouth were unpassable on most cameras.** Both are measured as
a vertical landmark distance over a horizontal one, and landmark coordinates
are normalized against frame width and height separately — so on a non-square
frame both ratios came out scaled by the frame aspect, against thresholds that
are floored at absolute values.

On a handset delivering a square 1088×1088 buffer an open mouth measured 0.31
against a 0.22 threshold and passed. On a 16:9 preset, which is what iOS
requests and what most Android devices give, the same mouth measured about 0.17
and never did — subjects had to tilt their chin up to make up the difference.
Fixed in the engine, verified on hardware on both platforms.

Also in this release:

- iOS draws a result mark when a session finishes, as Android does. The
  preview previously froze on its last frame with only a line of text.
- The sandbox watermark names where to get a production lease.
- React Native: the pod no longer collides with the SDK's own module name, the
  package ships the entry points it advertises, and the iOS pod ships the model
  weights it was silently omitting.
- No start button on any platform. A session begins when you start it; your
  flow already decided the user wants to verify.
