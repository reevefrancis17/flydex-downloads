# Best Practices for Secure Remote Code Execution

## Remote code execution is not one problem

"Secure remote code execution" sounds like a single design problem, but in practice it is a stack of related problems:

- how the operator authenticates
- how the machine authenticates
- how the runtime is exposed
- how risky actions are approved
- how logs and state are stored

If you solve only one layer, you usually create a false sense of safety.

The right design question is not "How do I let someone run code remotely?" It is "How do I let the right operator influence the right runtime, from the right machine context, with the smallest practical attack surface?"

## Principle 1: keep the runtime local whenever you can

If the runtime already belongs on a local machine because it needs local files, local apps, or local credentials, moving it into a cloud box just to make it remotely reachable can create more problems than it solves.

A better pattern is local runtime plus a narrow relay. That lets you preserve locality while still giving the operator a remote control loop.

This matters because locality is often the product's strongest property:

- the code is already there
- the project state is already there
- the developer trusts the machine

You do not want to throw those advantages away just to get remote reachability.

## Principle 2: never expose the local runtime directly if a narrower surface will do

Direct tunnels are tempting because they are fast to prototype. The operator points a browser or client at the local runtime and puts auth in front of it. But the runtime is often broader than the operator actually needs.

For secure remote execution, a narrower surface is safer:

```mermaid
flowchart LR
  operator["Remote operator"] --> relay["Authenticated relay"]
  relay --> connector["Local connector"]
  connector --> runtime["Local runtime"]
```

The connector becomes the policy boundary. It decides what the relay may ask the runtime to do. That is much easier to reason about than exposing the runtime wholesale.

## Principle 3: separate observation, control, and approval

Many systems treat all remote actions as morally equivalent. They are not.

Observation is low risk:

- read a thread
- inspect current state
- view logs

Control is medium risk:

- send a follow-up prompt
- resume a run
- cancel a task

Approval is high risk:

- permit a file write
- allow a destructive command
- approve a system change

A secure system should treat those differently in both UI and policy.

## Principle 4: short-lived claims beat permanent setup codes

One-time pairing claims are easier to defend than long-lived setup codes. A secure remote execution system should prefer claims that are:

- short-lived
- single-use
- bound to a user session
- bound to a machine context

This sharply reduces replay risk. It also makes the operator flow easier to explain because the handoff is specific to the moment of pairing instead of becoming another secret that has to be stored forever.

## Principle 5: readiness is a security property

Teams often treat readiness as a UX concern. It is also a security concern.

If the UI shows the runtime as available before the connector is healthy or before the local process is truly ready, the operator is encouraged to make decisions against a false model of the system. That creates bad outcomes:

- approvals aimed at the wrong machine
- stale control surfaces acting on dead sessions
- confusing race conditions during reconnect

The safer pattern is to gate use on a real readiness state such as `codex_ready` or its equivalent.

## Principle 6: make the high-risk path explicit

High-risk remote actions should never feel like ambient background behavior. They should look different in the UI and flow through a stronger policy boundary.

That means:

- strong copy around the action
- enough context to understand what is being approved
- a clear audit trail
- limited persistence of the payload after the action is resolved

You do not want a security review to depend on whether a user can remember what a button meant three screens ago.

## Principle 7: minimize what the control plane remembers

A control plane does not need to remember everything it routes.

For secure remote execution, the system usually needs only:

- account state
- machine state
- session routing state
- auditable action metadata

It usually does not need:

- prompt bodies at rest
- thread previews at rest
- completed approval payloads at rest
- full model output at rest

This is one of the most leverage-heavy design decisions you can make. If the platform does not store the sensitive payload, later breaches and analytics mistakes have far less to expose.

## Principle 8: logs must support operations without becoming a second data leak

Operators need logs. Security teams also want logs. But logs become dangerous when they quietly turn into a second storage system for secrets and prompt bodies.

The safer logging strategy is:

- keep enough event metadata for audit and debugging
- scrub secrets by default
- store action summaries, not full content
- export privacy-scrubbed long-term analytics separately if needed

This gives the team operational visibility without turning the logging layer into an accidental archive.

## Principle 9: recovery must be low-friction

Secure systems fail in the real world when reconnect becomes too painful.

A remote execution product that is secure only during the first pairing is not secure enough. It also has to be secure during:

- laptop sleep and wake
- app restart
- network drops
- browser logout and login
- runtime restarts

This is where machine continuity matters. The operator should be able to reconnect the same machine identity after common failures instead of re-pairing every time.

## Example implementation sketch

```ts
type ActionKind = "read" | "control" | "approval";

function requiresExplicitApproval(kind: ActionKind, payloadRisk: "low" | "high"): boolean {
  if (kind === "approval") return true;
  return payloadRisk === "high";
}

function canRouteAction(sessionReady: boolean, accountMatchesMachine: boolean): boolean {
  return sessionReady && accountMatchesMachine;
}
```

This is intentionally simple. The important thing is the model:

- classify actions
- gate by readiness
- bind user identity to machine context

## Common mistakes to avoid

### Mistake 1: using a single token for everything

This blurs user identity, machine identity, and session scope.

### Mistake 2: equating TLS with full end-to-end guarantees

TLS is good and necessary. It is not the same as end-to-end payload encryption.

### Mistake 3: building the UI around convenience instead of action risk

High-risk actions should be harder to trigger and easier to understand.

### Mistake 4: storing too much by default

The more you store, the more you have to defend later.

### Mistake 5: making recovery a manual ritual

Operators will work around systems that break under normal reconnect patterns.

## Where FlyDex fits in this design space

FlyDex is a practical example of these rules in action:

- runtime stays on the operator's local desktop
- connector is localhost-only
- pairing is QR-first and short-lived
- approvals remain explicit
- at-rest data is intentionally minimized

That is one valid answer to secure remote code execution. Remodex is another, with more open-source operator control. Remote Codex is an emerging hosted entrant with a lighter public trust surface so far.

The point is not that one pattern wins forever. The point is that secure remote execution requires clear trade-offs instead of hand-wavy "secure relay" language.

## Closing thought

Secure remote code execution is not a single feature you add at the end. It is the result of a coherent model:

- the runtime stays where it belongs
- the relay is narrow
- the connector is local-only
- risky actions are explicit
- storage is minimized
- recovery is designed, not improvised

If those conditions hold, remote execution can be both usable and defensible. If they do not, the product usually becomes either insecure or too painful to operate. In practice, both outcomes are failures.
