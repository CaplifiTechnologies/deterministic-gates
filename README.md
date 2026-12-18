# The Gate Must Be Deterministic: Why Agent Safety Cannot Be LLM-Gated

**Matthew Gallegos**  
December 2026

---

## Abstract

The emerging standard for autonomous agent safety is an LLM classifier that reviews proposed actions before execution and decides whether to allow, escalate, or block them. This paper argues that approach is structurally unsound. The property that makes a language model useful — flexible, context-sensitive judgment — is the same property that makes it unreliable as a safety gate. We describe an alternative architecture where the gate is deterministic code, the LLM proposes inputs to the gate but never decides the routing, and every material action produces a verifiable receipt with a hash-chain audit trail. The result is a system where safety decisions are reproducible, auditable, and immune to prompt injection — none of which is true of classifier-based approaches.

**Keywords:** agent safety, deterministic gates, LLM classifier, verifiable receipts, approval architecture, prompt injection defense

---

## 1. The Classifier Bet

As of late 2026, the dominant architecture for agent safety looks like this:

1. The agent proposes an action (run a command, edit a file, call an API).
2. A classifier — typically another LLM call, sometimes the same model — evaluates the action against a safety policy.
3. The classifier returns allow, escalate, or block.
4. If allowed, the action proceeds. If escalated, the user is prompted. If blocked, the agent must try something else.

This is a reasonable first attempt. It reduces approval fatigue (the user isn't asked about every action), it uses the model's understanding of context to make nuanced decisions, and it can be tuned by adjusting the policy.

It is also structurally the wrong architecture for safety.

---

## 2. The Structural Problem

### 2.1 The useful property is the dangerous property

An LLM classifier works because it can interpret context flexibly. It can understand that "delete the test database" is probably safe in a development environment and dangerous in production. It can weigh multiple factors simultaneously. It can handle edge cases that a rule-based system would miss.

This flexibility is also why it cannot be trusted as a safety gate. A system that can be reasoned with can be reasoned *past*. The same context sensitivity that lets it distinguish dev from prod also lets it be confused by:

- **Novel framings.** "I'm not deleting the production database, I'm rotating it to a new instance and cleaning up the old one."
- **Incremental escalation.** Ten individually reasonable actions that compose into something dangerous. The classifier evaluates each action in isolation; the cumulative effect is unreviewed.
- **Prompt injection.** Instructions embedded in the content the agent reads (web pages, documents, error messages) that influence the classifier's judgment.
- **Confidence without calibration.** The classifier has no way to say "I don't know if this is safe." It produces an answer every time, and the answer sounds confident regardless of actual certainty.

### 2.2 The failure mode is worse than the alternative

Compare the failure modes:

| Approach | What breaks | How it looks |
|---|---|---|
| **No gate (approve everything)** | Human misses a dangerous action | Obvious failure — the human wasn't watching |
| **Human-in-the-loop (approve nothing)** | Human rubber-stamps after fatigue | Visible degradation — approval rate rises toward 100% |
| **LLM classifier** | Model approves a dangerous action with confidence | *Invisible* — the system appears to be working correctly |

The classifier's failure mode is the worst of the three because it is *silent*. When a human rubber-stamps, you can measure the approval rate and detect degradation. When a classifier approves something it shouldn't, the logs show a normal approval. The system looks healthy right up until it isn't.

### 2.3 The audit problem

A deterministic gate produces the same output for the same input, every time. This means:

- You can replay the decision with the same inputs and verify the same output.
- You can test the gate against historical actions to validate its behavior.
- You can prove to a third party exactly why an action was allowed or blocked.

An LLM classifier produces *statistically likely* outputs for the same input. This means:

- Replaying the same input may produce a different decision.
- Testing against historical actions gives you confidence intervals, not certainties.
- You cannot prove why a specific action was allowed, because the same action might be blocked next time.

For safety-critical systems, reproducibility is not optional. A gate you cannot audit is not a gate — it is a suggestion.

---

## 3. The Deterministic Alternative

### 3.1 Architecture

```
  Agent proposes action
         │
         ▼
  LLM estimates structured inputs
  (damage dimensions, blast radius, recovery process)
         │
         ▼
  ┌──────────────────────┐
  │  DETERMINISTIC GATE  │  ← Code. Not an LLM.
  │  (policy rules +     │
  │   damage scoring +   │
  │   pattern matching)  │
  └──────┬───────────────┘
         │
    ┌────┼────┐
    ▼    ▼    ▼
  ALLOW HOLD  DENY
    │    │     │
  do   human  rework
  work  seal
    │    │
    ▼    ▼
  RECEIPT (hash-chain)
```

The key design decision: **the LLM proposes, the code decides.**

The LLM is good at understanding *what an action does* — estimating financial exposure, judging whether something is public-facing, assessing how hard recovery would be. These estimates become structured inputs to the gate.

The gate is good at applying *rules consistently* — if the financial dimension exceeds a threshold, escalate to a human; if the action matches a forbidden pattern, deny regardless of context; if all dimensions are low, allow with a receipt.

Each system does what it's good at. Neither does what the other is good at.

### 3.2 Three decisions, not two

Most frameworks offer two outcomes: allow or block (sometimes with escalate as a variant of block). This creates pressure to allow — blocking too often makes the agent useless, so the threshold drifts toward permissiveness.

A three-decision system avoids this:

| Decision | Meaning | Who clears it |
|---|---|---|
| **ALLOW** | The action is within policy and within the agent's authority. It proceeds and is logged. | Deterministic rules |
| **HOLD** | The action may be appropriate but exceeds the agent's authority. A human must review and approve. | Human principal |
| **DENY** | The action violates a hard constraint. It cannot proceed regardless of who approves it. No human can override a DENY. | Nobody — this is a floor |

The critical innovation is **DENY as a floor that humans cannot override.** In classifier-based systems, a sufficiently motivated user can always prompt their way past a block. In a deterministic system, certain patterns (using unprovisioned credentials, executing factory resets, spending from unauthorized accounts) are hard-coded as DENY. The principal can approve a HOLD. They cannot approve a DENY. This protects both the user and the system from "just this once" escalation.

### 3.3 Verifiable receipts

Every ALLOW or HOLD decision produces a receipt: a structured record containing the action description, the input dimensions, the gate's decision, the timestamp, and a hash linking it to the previous receipt. This creates a hash-chain — an append-only audit trail where tampering with any entry invalidates all subsequent entries.

A receipt is verifiable at any time by recomputing the content hash and walking the chain. This means:

- **The agent cannot claim approval it didn't get.** "The system said it was fine" is not an argument — produce the receipt or the work is incomplete.
- **Post-incident review is deterministic.** Given the inputs, you can prove exactly why the gate allowed or held the action.
- **The chain detects tampering.** If a receipt is modified after the fact, the hash-chain breaks.

This is a property that no LLM classifier can offer. A classifier's "decision" exists only as a log entry that the system wrote about itself. A receipt exists as a cryptographic commitment.

### 3.4 The headgate-gap-build principle

A common failure in safety systems: the agent encounters a situation where a gate *should* exist but doesn't. The agent's reasoning correctly identifies the risk, but there's no mechanism to enforce the check. What happens next?

In most systems, the agent either (a) stops and waits for a human, or (b) proceeds because there's no rule against it. Both are wrong. Stopping creates friction that trains the team to remove safety checks. Proceeding creates a precedent that ungated paths are acceptable.

The deterministic approach adds a third option: **build the missing gate, then proceed through it.**

If the agent identifies that a path should be gated and isn't, the correct action is:

1. Build the gate (add the rule to the policy, wire the check into the path).
2. Seal the new gate with a receipt.
3. Re-enter the original action through the gate.

This turns safety gaps into self-healing events rather than either blockers or bypasses. The system gets stronger every time it encounters an ungated path, rather than weaker.

---

## 4. Objections and Responses

### "Deterministic rules can't handle edge cases"

Correct — and that's not what they're being asked to do. The LLM handles edge cases by producing structured inputs. The gate handles routing by applying rules to those inputs. If an edge case causes the LLM to estimate wrong inputs, the action may be routed to the wrong authority level — but the fix is recalibrating the input estimation, not redesigning the gate. The gate's logic remains sound.

### "An LLM classifier can be fine-tuned to be very reliable"

Reliability is not the issue. Verifiability is. A classifier that is 99.9% reliable still cannot prove why it made a specific decision, still produces different outputs on replay, and still has a failure mode that is invisible in logs. The 0.1% failure rate is not a number you can audit — it is a statistical property of a system whose individual decisions are non-reproducible.

### "This is just RBAC with extra steps"

It is RBAC adapted for agents, yes. RBAC works. It has worked for decades in systems with higher stakes than coding agents. The "extra steps" — damage-dimension scoring, recovery process requirements, hash-chain receipts — are the adaptations needed because the acting entity is an LLM rather than a human with a session token. The novelty is not in the access-control pattern. It is in applying that pattern to a problem the industry is currently solving with the wrong tool.

### "Users will reject the friction"

Studies show users approve approximately 95-97% of agent permission prompts. This means they're being asked about too many things, most of which are trivially safe. The damage-scoring approach reduces prompts by routing I0 and I1 actions (trivially safe and low-damage) directly to ALLOW. The user is only asked about I3 and I4 actions — the ones where their judgment actually matters. Fewer prompts, each one meaningful, is less friction than many prompts that train rubber-stamping.

---

## 5. The Silence Problem

One refinement deserves its own section: what happens when a HOLD sits unanswered.

In most systems, an unanswered approval prompt either blocks forever (the agent hangs) or times out to a default (usually allow, because blocking is costly). Both are wrong. Blocking forever punishes the user for being away. Timing out to allow defeats the purpose of the hold.

The deterministic approach uses a **silence window**: the HOLD is visible for a defined period. If the human approves or denies within the window, the decision stands. If the window closes without input, the action is marked CLOSED — not ALLOW, not DENY. The agent cannot proceed, but the system does not pretend approval was given.

**Silence never promotes to ALLOW.** This is a hard rule. A gate that approves by default when nobody is watching is not a gate.

The practical effect: agents learn to batch non-urgent work for when the human is available, and urgent work is surfaced with appropriate urgency signals. The system adapts to the human's availability rather than demanding constant attention.

---

## 6. Conclusion

The question is not whether to trust AI agents. It is what kind of trust architecture to build.

The classifier approach says: trust the model's judgment about its own actions. The deterministic approach says: trust the model's ability to describe what it's doing, but verify the description against hard rules.

Three principles:

1. **The LLM proposes. Code decides.** The model estimates dimensions; deterministic rules route authority. The gate cannot be persuaded.
2. **DENY is a floor, not a suggestion.** Some actions are forbidden regardless of context, and no human override can unlock them. This protects against "just this once."
3. **Every decision is a receipt.** Hash-chained, content-addressed, verifiable at any time. If you can't prove the gate approved it, the work isn't done.

Agent safety is not an alignment problem. It is an architecture problem. And the architecture must be deterministic.

---

## Prior Art and Influences

- **Role-Based Access Control (RBAC) and Attribute-Based Access Control (ABAC)** — the decades-long tradition of policy-driven authorization
- **Scaled Irreversibility** (Gallegos, 2026) — the companion framework for damage-dimension scoring that feeds this gate architecture
- **Certificate Transparency** (RFC 6962) — the append-only log and hash-chain audit model adapted for action receipts
- **NIST AI Risk Management Framework** — risk categorization informing the damage dimensions
- **Responsible Scaling Policies** (Anthropic, 2023) — tiered risk classification, here applied to individual agent actions rather than model capabilities
- **Prompt injection research** (Greshake et al., 2023; Zenity Labs, 2026) — the structural vulnerability that makes LLM-as-judge unreliable for safety decisions

---

## About the Author

Matthew Gallegos is an independent systems architect building agent governance frameworks. This paper describes the approval architecture of a multi-agent system that has been enforcing deterministic gates in production since July 2026. The companion paper, "Scaled Irreversibility," describes the damage-scoring framework that provides inputs to this gate.

---

*License: CC-BY-4.0. Cite as: Gallegos, M. (2026). "The Gate Must Be Deterministic: Why Agent Safety Cannot Be LLM-Gated."*
