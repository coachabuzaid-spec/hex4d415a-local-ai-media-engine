# HEX4D415A | Local AI Media Engine

**Private evaluation preview — v0.1.0-preview**

Offline editorial motion and timeline primitives for structured local media workflows.

| Product information | Status |
| --- | --- |
| Availability | Not available for purchase |
| Planned pricing | USD 249 / workstation / specified major version |
| Proprietary integration | Private |
| Preview runtime | Python 3.12; no third-party runtime packages |
| Evidence | Eleven local integration tests; synthetic SVG demonstration |

## Verified preview capabilities

- Timeline segmentation from supplied word timestamps, with overlap and group validation.
- Cubic motion, easing and projected rotating geometry.
- Escaped text and constrained colors in generated SVG frame sources.
- Declared storyboard metadata checks.

## Demonstration

Five distinct SVG frame sources were generated offline using synthetic inputs. No model was called and no video was encoded. The word timestamps are synthetic; they are not an ASR accuracy test. Human visual and alignment review remain required.

![Synthetic midpoint frame](demo/frame-02.svg)

[Frame 1](demo/frame-00.svg) | [Frame 2](demo/frame-01.svg) | [Frame 3](demo/frame-02.svg) | [Frame 4](demo/frame-03.svg) | [Frame 5](demo/frame-04.svg)

[Machine-readable demo results](demo-results.json)

## Open-source foundations

- [Motion Math](https://github.com/coachabuzaid-spec/hex4d415a-motion-math) — Apache-2.0
- [Storyboard Guard](https://github.com/coachabuzaid-spec/hex4d415a-storyboard-guard) — Apache-2.0

## Before commercial availability

Actual raster rendering, video/audio encoding, AI model and GPU integration, model licensing, playback QA, installers, independent security review, final support and commercial terms, and verified payment/delivery remain pending. This is not a full video generator. No proprietary source, private assets, model weights, credentials or customer data are published here.

The displayed price is planned, not a checkout offer. Public issues are for non-confidential product questions only.