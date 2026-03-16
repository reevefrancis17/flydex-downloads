# FlyDex Public Hub

[![Website](https://img.shields.io/badge/website-flydex.net-0f172a)](https://flydex.net)
[![Docs](https://img.shields.io/badge/docs-live-1d4ed8)](https://flydex.net/docs)
[![Security](https://img.shields.io/badge/security-reference-0f766e)](https://flydex.net/docs/security)
[![Comparison](https://img.shields.io/badge/compare-Remote%20Codex%20vs%20Remodex-7c3aed)](https://flydex.net/compare/remotecodex)

Public docs, screenshots, and install references for FlyDex.

FlyDex is a browser-first remote control plane for local Codex sessions. It keeps the runtime on the operator's own machine while exposing the operational surface that matters away from the desk: QR pairing, thread visibility, follow-up prompts, approvals, and machine continuity.

![FlyDex homepage](assets/homepage-desktop.png)

## Use Cases

- Continue a local Codex session from phone or browser without moving the runtime to a hosted IDE.
- Clear approval queues while away from the machine.
- Monitor long-running agent work without exposing a full remote desktop.
- Give evaluators a public docs surface for architecture, security, and comparison review.

## Install

```bash
npx -y flydex@latest
```

After the helper is running on the desktop, open FlyDex in the browser, scan the QR code from phone, and wait until the machine reaches the ready state.

## Public Links

- Website: https://flydex.net
- Docs: https://flydex.net/docs
- Security reference: https://flydex.net/docs/security
- Architecture reference: https://flydex.net/docs/architecture
- Comparison guide: https://flydex.net/compare/remotecodex

## Documentation Bundle In This Repo

- [Docs index](docs/README.md)
- [Comparison guide](docs/comparison-guide.md)
- [Security architecture whitepaper](docs/whitepaper-security-architecture.md)
- [Guest post drafts](docs/guest-posts/)

## Product Positioning

FlyDex is not a remote desktop and not a browser IDE. It is an operational control surface for teams and solo operators who already prefer local Codex workflows and need those runs to keep moving while they are away from the machine.

### FlyDex vs Remote Codex

- FlyDex publishes deeper public architecture, security, and operational docs.
- FlyDex documents approval handling and connector boundaries explicitly.
- FlyDex publicly supports both macOS and Windows desktop workflows.

### FlyDex vs Remodex

- FlyDex is browser-first and optimized for low-friction onboarding.
- Remodex is stronger for self-hosters who want to inspect and run the full stack themselves.
- FlyDex is optimized for operators who want to keep the runtime local without building and signing an iOS app from source.

## Screenshots

| Surface | Preview |
| --- | --- |
| Homepage | ![Homepage](assets/homepage-desktop.png) |
| Mobile browser placeholder | ![Mobile browser](assets/mobile-browser-placeholder.png) |
| Agent control placeholder | ![Agent control](assets/agent-control-placeholder.png) |
| Security docs | ![Security docs](assets/docs-security.png) |
| Architecture docs | ![Architecture docs](assets/docs-architecture.png) |
| Comparison page | ![Comparison page](assets/comparison-page.png) |

## Architecture Snapshot

![Security architecture diagram](assets/flydex-security-architecture.svg)

Key properties:

1. The local helper binds to `127.0.0.1` only.
2. Pairing claims are short-lived and single-use.
3. The browser talks to FlyDex's control plane, not directly to the local Codex app server.
4. Higher-risk actions remain explicit in the UI.

## Notes

- This repo is intentionally public-facing and docs-heavy.
- The main product repository remains private.
