# Building a Secure WebSocket Relay for Remote Codex Control

## Why this problem exists

The moment a local coding agent becomes useful, operators want two things that seem to be in tension:

1. They want to keep the runtime local on their own machine.
2. They want to control it remotely from a phone or another browser.

That tension is why remote-control products for local coding tools keep appearing. A raw local workflow is operationally strong because the runtime sits next to the developer's files, editor, credentials, and machine-specific state. But the same locality becomes a liability the moment the operator leaves the desk and a long-running task blocks on an approval prompt.

The secure WebSocket relay is the narrow bridge that resolves that tension. It lets a remote client steer the local runtime without directly exposing the runtime itself.

This article walks through the relay design that matters, the mistakes that usually break it, and a practical pattern you can implement for local-first remote control.

## The architecture to optimize for

You do not want this:

```
Phone browser --> public tunnel --> local Codex service
```

It is easy to set up, but it forces the operator to expose a local surface that was never designed to become a public internet endpoint. Even if you wrap it in auth, the trust boundary becomes fuzzy very quickly. Who owns the session? Which machine is actually answering? How do you revoke access if the tunnel changes? How do you stop a browser bug from turning into runtime exposure?

The safer pattern is this:

```mermaid
flowchart LR
  phone["Phone / Browser"] -->|"Account auth + claim"| plane["Relay Control Plane"]
  plane -->|"Authenticated WebSocket session"| connector["Local Connector"]
  connector -->|"Local-only runtime control"| codex["Codex runtime"]
```

The remote browser talks to the relay. The relay talks to a connector that is already trusted on the local machine. The connector is the only component that touches the local runtime.

That separation gives you three important properties:

- the local runtime never becomes a public endpoint
- the remote browser can be treated as an operator surface instead of a privileged peer
- machine identity and user identity can stay separate

## Step 1: separate user identity from machine identity

This is the most common mistake in remote-control products. Teams often create a single auth artifact and use it to prove both the user and the machine. That looks simpler, but it creates ugly failure modes:

- a browser refresh may look like a machine reconnect
- a stale token can be replayed in the wrong context
- audit logs become ambiguous because one credential now stands for two things

The cleaner design is:

- the browser session proves the user
- the connector proves the machine
- the relay binds the two for the duration of the active session

In practice, that means a QR claim or other short-lived handoff artifact is not the same as the connector's longer-lived identity state.

## Step 2: keep the connector localhost-only

If the connector is responsible for touching the local runtime, it should not also become a public server. Bind it to `127.0.0.1`. Give it the smallest possible local API. In FlyDex that means documented localhost surfaces such as:

- `GET /v1/health`
- `POST /v1/connect`

The remote browser never calls those directly. The browser only needs to know whether the control plane considers the machine live. The connector is an implementation detail with a very narrow surface.

This also makes troubleshooting clearer. When a session fails, you can test:

```sh
curl http://127.0.0.1:48163/v1/health
```

That one check tells you whether the connector is alive locally before you chase cloud routing, auth, or UI problems.

## Step 3: use readiness gates, not just login state

A surprisingly common UX bug is opening the remote workspace as soon as the user logs in. That feels responsive, but it lies to the operator. Login proves the account. It does not prove that the connector is healthy, the machine is paired, or the local runtime is ready to accept work.

The relay should track a lifecycle that looks more like this:

```
created
-> awaiting_browser_finalize
-> codex_ready
```

The UI should stay in setup mode until the last state is true. Otherwise the operator thinks the machine is ready when only the browser is ready.

## Step 4: make approvals first-class

The whole point of remote control is not "coding on a phone." It is preserving operational continuity while away from the desk.

That means the relay design should prioritize:

- reading current thread state
- understanding why a run stopped
- approving or denying a blocked action
- sending a short corrective prompt

It should not prioritize:

- pixel-perfect desktop remoting
- high-bandwidth UI streaming
- generic shell exposure

When you design the relay around approvals and thread continuity, you reduce both risk and operator friction. The narrow surface is easier to secure and easier to use.

## Step 5: treat transport security precisely

Security documentation gets sloppy here. TLS is not the same thing as end-to-end encryption. If the system uses authenticated transport, say that. If it uses payload-level end-to-end encryption, say that. Do not blur the terms.

For most local-first relay products, a strong first implementation is:

- TLS on every remote hop
- short-lived session artifacts
- explicit machine scoping
- replay-resistant handoff claims
- minimal at-rest storage

If you later add payload-level end-to-end encryption, it should not break the operational properties that made the relay useful in the first place. Operators will not tolerate a design that requires complex key exchange every time a laptop sleeps and reconnects.

## Step 6: minimize what the control plane stores

A relay control plane is valuable even when it stores less than teams expect. Most remote-control products do not actually need prompt bodies or full runtime output at rest. What they need is:

- account metadata
- machine metadata
- session routing state
- auditable action history

If the system avoids storing prompt bodies, model output, and completed approval payloads at rest, the privacy and breach story improves immediately. Data minimization is not just policy language; it reduces the number of bad things that can happen later.

## Practical example: a machine-aware relay

Imagine an operator starts a long Codex task on a desktop Mac, then leaves for a meeting. The task later requests approval for a file write. A safe relay flow looks like this:

1. The phone browser signs in.
2. The relay confirms which paired machine belongs to that account.
3. The operator reads the active thread.
4. The approval surface shows enough context to act responsibly.
5. The operator approves or denies.
6. The connector sends the decision locally.
7. The runtime continues without public exposure.

That is the exact situation where relay quality matters. The product is not trying to replace the whole desktop. It is trying to prevent dead time.

## Reference implementation sketch

```ts
type MachineSession = {
  machineId: string;
  userId: string;
  status: "created" | "awaiting_browser_finalize" | "codex_ready";
};

function canOpenWorkspace(session: MachineSession): boolean {
  return session.status === "codex_ready";
}

function canRouteApproval(session: MachineSession, actingUserId: string): boolean {
  return session.userId === actingUserId && session.status === "codex_ready";
}
```

The code is simple on purpose. The important part is the model: route by machine, gate by readiness, and keep the acting user bound to the paired account.

## What to measure in production

If you build this relay, measure the right things:

- approval latency
- reconnect success rate
- claim expiration failure rate
- time from browser login to runtime readiness
- percentage of sessions that reach a usable state without manual recovery

These metrics tell you whether the relay is actually operational. They matter more than abstract throughput benchmarks.

## Closing thought

The secure WebSocket relay is not valuable because WebSockets are fashionable. It is valuable because it lets a phone or browser act as an operator surface without turning the local coding runtime into a public internet service.

That is the design bar worth holding:

- local runtime stays local
- machine identity stays clear
- approvals stay explicit
- the operator can intervene from anywhere

When those four conditions hold, remote control becomes an operational improvement instead of a security compromise.
