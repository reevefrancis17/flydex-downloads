# Security Architecture for Remote Code Execution

## Summary

Remote code operations are risky because the operator is influencing a privileged runtime from a different device and often from a different network. A secure system has to protect four boundaries at the same time:

1. User identity
2. Machine identity
3. Relay integrity
4. Action-level approval

FlyDex approaches that problem with a local-first architecture. The Codex runtime stays on the operator's own desktop. The connector binds only to localhost. The browser talks to a control plane that understands account and machine boundaries. The system then uses short-lived pairing claims, authenticated relay traffic, and explicit approval flows for higher-risk actions.

This is intentionally different from both remote desktop tools and raw public API tunnels. Remote desktop tools expose far more of the machine than the operator usually needs when they only want to read a thread, send a follow-up prompt, or approve a blocked action. Raw tunnels can be flexible, but they widen the attack surface quickly because the operator has to decide exactly what local service is now visible to the outside world.

## Threat model

The primary threats are straightforward:

- Session hijacking between the account session, the mobile browser, and the paired machine
- Replay of a stale approval or pairing claim
- Cross-account routing mistakes that connect the wrong browser session to the wrong machine
- Secret leakage through logs, long-term analytics, or cached prompt content

Those threats matter more than cosmetic features because they determine whether a remote-control product is merely convenient or actually safe to use around a local coding runtime.

## WebSocket relay architecture

The secure relay pattern is easier to reason about when the components are separated:

```
Phone / browser
    |
    v
FlyDex control plane
    |
    v
Local connector on 127.0.0.1:48163
    |
    v
Local Codex runtime
```

In FlyDex, the remote browser does not speak directly to the Codex app server. It speaks to the control plane. The control plane routes authenticated traffic to the paired connector session. The connector is the only component allowed to speak locally to Codex. This makes the browser-to-runtime path narrower and easier to secure.

The same pattern also helps with recovery. A browser login is not treated as equivalent to machine readiness. The machine becomes usable only after the connector and runtime are actually healthy. That prevents a common failure mode in remote-control tools where the UI implies the session is available before the local runtime is truly ready.

## Transport security and end-to-end encryption considerations

Transport security and end-to-end encryption are not the same thing, and security documents should not blur the difference.

What FlyDex publicly documents today supports these precise claims:

- The relay uses authenticated transport security
- The local connector is localhost-only
- Pairing claims are short-lived and single-use
- Higher-risk actions still require operator approval

What the public FlyDex docs do **not** currently claim is user-managed end-to-end payload encryption across every message hop. That matters because the right way to talk about security is to describe the control that exists, not the control that sounds best in a landing-page sentence.

If a future version adds end-to-end payload encryption, the design needs to protect more than confidentiality. It also has to preserve:

- machine recovery after a reconnect
- approval UX that still shows enough context to act safely
- auditable state transitions without storing sensitive message bodies at rest

An end-to-end scheme that forces manual key exchange or fragile recovery steps would be a security improvement on paper and an operational regression in practice.

## Mobile agent control

Remote control from a phone is not the same problem as "coding on a phone." The value is operational, not editorial. Operators need to:

- read the current thread state
- understand whether the agent is blocked
- approve or deny a high-risk action
- send a short corrective prompt

That is why FlyDex uses a browser-first remote surface instead of a full remote desktop model. The design assumption is that the operator wants the smallest surface that can keep the run moving.

## Authentication model

The authentication model needs to keep user identity and machine identity distinct:

1. The phone/browser proves who the user is.
2. The connector proves which machine is trying to reconnect.
3. The control plane binds the two using short-lived claims and machine-aware routing.

This avoids a common security mistake where the same credential is treated as both a user proof and a machine proof.

## Data minimization

Remote-control systems are easier to defend when they store less. FlyDex documents a clear line here:

- account metadata, billing state, machine metadata, and privacy-scrubbed audit records can persist
- prompt bodies, Codex output, thread previews, and completed approval payload details should not persist at rest in the control plane

That is a practical design choice, not just a privacy slogan. If the system does not keep the sensitive payload, it cannot leak it later through analytics, backups, or operator exports.

## Infrastructure diagram

```mermaid
flowchart LR
  phone["Phone / Browser"] -->|"QR claim + account auth"| plane["FlyDex Control Plane"]
  plane -->|"Authenticated relay"| connector["Local Connector (127.0.0.1:48163)"]
  connector -->|"Local IPC / runtime orchestration"| codex["Local Codex Runtime"]
```

## Design implications

Three implications fall directly out of this architecture:

1. The product can stay local-first without requiring inbound port forwarding.
2. Security posture improves when the browser never becomes a direct public client of the local Codex service.
3. The product only remains usable if the recovery path is almost as low-friction as the initial setup path.

That last point is easy to miss. Operators will not tolerate a security design that makes every reconnect feel like a reinstallation. A secure remote-control system has to be recoverable, not just locked down.

## References

1. https://flydex.net/docs
2. https://flydex.net/security
3. https://www.rfc-editor.org/rfc/rfc6455
4. https://www.rfc-editor.org/rfc/rfc8446
5. https://mas.owasp.org/MASVS/
