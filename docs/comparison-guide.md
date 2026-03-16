# FlyDex vs Remote Codex vs Remodex: Complete Feature Comparison

## Overview

These products all sit in the same category: remote control for a local Codex workflow. They do not, however, make the same trade-offs.

- **FlyDex** is a browser-first remote control plane for local Codex on macOS and Windows.
- **Remote Codex** currently presents a polished waitlist landing page with a phone-centric relay story and a demo video.
- **Remodex** is an open-source bridge plus native iPhone app aimed at operators who are comfortable with self-hosting and iOS signing.

The practical question is not "which brand is best?" It is "which control model matches the operator's environment?"

## Feature matrix

| Product | Runtime locality | Remote client | Setup path | Pricing | Best fit |
| --- | --- | --- | --- | --- | --- |
| FlyDex | Local Codex stays on your own desktop | Browser-first phone or browser control | One-line desktop helper plus QR pairing | 72-hour trial, then $10/month | Teams or solo operators who need low-friction approvals, thread access, and Windows/macOS coverage |
| Remote Codex | Public site describes a desktop-to-phone bridge | Phone-oriented web surface on the landing page | Public site is currently a waitlist flow | Waitlist promo says first month is $3 | Operators watching the hosted relay category and evaluating early entrants |
| Remodex | Local-first bridge and iPhone app | Native iPhone app | Install npm bridge, then build and sign the iOS app from source | Open source; operator-owned costs | Self-hosters and advanced users who prefer inspectable source and a native iPhone client |

## Performance comparison

Performance here is mostly about operator latency, not benchmark charts.

### Setup friction

- FlyDex has the fastest documented public path today because it pairs a one-line desktop install with a QR-first browser flow.
- Remote Codex looks lightweight from the landing page but does not yet publish the install or recovery detail needed for a deeper operational review.
- Remodex has the highest setup friction because operators manage both the bridge install and the signed iOS build path.

### Recovery and continuity

- FlyDex explicitly documents machine continuity and readiness gating through `codex_ready`.
- Remote Codex advertises shared thread continuity but does not yet publish deeper technical docs on public recovery behavior.
- Remodex documents shared thread history and local persistence but shifts more responsibility to the operator.

## Security architecture

### FlyDex

- Browser never talks directly to the local Codex runtime
- Local connector is localhost-only
- Pairing claims are short-lived and single-use
- Higher-risk actions require explicit approval
- Public docs cover architecture, security, privacy, and data minimization

### Remote Codex

- Public landing page says the relay is secure and encrypted
- Public site does not yet publish detailed install, data-handling, or threat-model docs

### Remodex

- Open-source bridge and iOS app
- Self-host-friendly model and README explain relay choices
- Strong operator transparency, but more operational burden

## Pricing comparison

- **FlyDex:** one-time 72-hour trial, then $10/month
- **Remote Codex:** waitlist promo says the first month is $3
- **Remodex:** open source; costs depend on the operator's own deployment and device-signing path

## Best use cases

### Choose FlyDex if:

- you need a public onboarding path that a team can follow today
- you want browser-first phone control without building a native app
- you need Windows support alongside macOS

### Choose Remote Codex if:

- you want to keep an eye on the hosted remote-control category
- you mostly need a benchmark for early market positioning

### Choose Remodex if:

- you prefer open source over a hosted control plane
- you want a native iPhone experience
- you are willing to self-host and manage the install path yourself

## Sources

1. https://flydex.net/docs
2. https://remotecodex.app
3. https://github.com/Emanuele-web04/remodex
