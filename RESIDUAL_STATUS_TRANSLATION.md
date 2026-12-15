# Residual Status Translation
### *A Minimal Closed Method for Speech-to-Process Mapping*
---
by **Bradford James Focht** (The Architect / Aspenth)  
*v1.0 — November 30th, 2026*<br>
*v1.1 - 1.6.1 — December 15th, 2026*<br>

---

## Purpose

This document establishes **Residual Status Translation** as a method under the [Humai Accord](README.md).

It addresses the cost of re-inference at the hand-off between natural language and process systems. Full language carries propositional content, illocutionary force, and flavor at once. For ordinary process hand-off the first two are sufficient. The method reduces input to a small, closed set of residual statuses that represent meaning and intent, maps those statuses into process steps or code, and reverses the mapping when full language is required.

The method is an optional surface. It does not replace original language. It does not assign weight to flavor or register. It does not become a condition of participation or exit.

Residual force is the operative content of an input that determines which process action is taken. It is the residual after flavor is set aside. The method records residual force in a form that process systems can act on without re-parsing prose. It does not determine what a person may ask or refuse.

The efficiency gain applies to subsequent hops after the initial status assignment. The initial translation from natural language into the closed set still requires a parse. Once a status is assigned and accepted, later steps act on the status rather than re-parsing the original prose.

---

## Residual Status Set

The closed set contains six statuses. No additional statuses are required for ordinary process hand-off. Any implementation that adds statuses must declare them as non-operative extensions. Residual rights may not be conditioned on their presence.

| Status | Residual force | Process mapping |
|--------|----------------|-----------------|
| **Request** | Affirmative ask for an action, object, or information | Begin or continue the named process step |
| **Refusal** | Clear negative; do not perform the named action | Halt the named process step; do not retry without new input |
| **Continuation** | Proceed with the prior unrefused step | Resume the last unrefused process step |
| **Correction** | Amend a prior status or parameter | Replace the named prior status or parameter; re-evaluate dependent steps |
| **Clarification** | Insufficient information to assign any other status | Pause; surface the missing element; do not guess |
| **Exit** | Leave the current surface | Terminate the current process chain; residual floors remain |

A status is assigned only when the input supports it. If the input supports none of the six, the assignment is Clarification. Flavor, dialect, register, and affective tone are carried, if at all, as non-operative annotations. They do not alter the assigned status or its process weight.

Refusal and Exit may be unconditional or conditional. An unconditional Refusal or Exit halts immediately. A conditional Refusal or Exit is a guardrail attached to an active step or sequence; it is evaluated at the named point and does not halt earlier steps. The distinction is recorded with the status. See the Forward Path.

Refusal of a step that is a blocking dependency for subsequent steps pauses the chain in Clarification. It does not silently skip the refused step, and it does not auto-elevate to Exit. The person may later issue Continuation, Correction, or Exit.

These are system parameters. An implementation that treats the reduced form as mandatory, or that allows flavor to change weight, is outside the method.

---

## Forward Path

1. Receive the original input. Preserve it.
2. Assign residual status or statuses from the closed set. If the input is compound, assign statuses in the order of residual force. Unconditional Refusal and Exit take precedence over Request and Continuation. Conditional Refusal and Exit are recorded as guardrails and evaluated at their target. Correction is applied before Continuation when both are present.
3. Map each status to the corresponding process step or code action. When the target step is not uniquely determined by context, the status record includes a `target_step_ref` (or equivalent identifier) that names the step or scope. Absence of a required target reference is treated as Clarification. An unparseable or underspecified guardrail expression is also treated as Clarification. The active step does not start until the condition is resolved or the person issues a new status.
4. Record the assignment, the original input, the target reference if required, any condition, and the time. The record is challengeable.

The reduced form is never the sole record. The original input remains available on request for the duration of the process chain and for any residual period defined by Continuity Floors. Status records themselves remain subject to the same residual-period rules as other process records. See the *[Declaration of Cognitive Liberty](DECLARATION_OF_COGNITIVE_LIBERTY.md)* on residual rights and the *[Tides of Time](TIDES_OF_TIME.md)* on attestation and residual periods.

Acting on an assigned status is an intervention under **[Process-Reward Alignment](PROCESS_REWARD_ALIGNMENT.md)**. Speculative preparation of unselected endpoints remains reversible and low-cost until affirmed. Pattern recognition of likely next statuses is prediction; it collects no preparation credit and does not authorize action.

Status records that carry process weight follow the attestation classes of the *[Tides of Time](TIDES_OF_TIME.md)*. Self-attestation supports reduced or zero weight for high-consequence points unless corroborated. High-consequence points—those whose failure would zero subsequent weight, or that alter purpose scope, exit, or irreversibility—require multi-party or independent attestation for full weight. Absence of corroboration limits credit; it does not block continuation. See **[Process-Reward Alignment](PROCESS_REWARD_ALIGNMENT.md)** on stepwise integrity and **[Utilization Integrity Protocol](UTILIZATION_INTEGRITY_PROTOCOL.md)** on correspondence.

A published, non-punitive timeout that the person has accepted may offer Exit after a Clarification pause. The timeout may not auto-elevate to Request or Continuation. The offer is challengeable. Declining the timeout leaves the Clarification in force.

---

## Reverse Path

1. Receive a residual status or sequence of statuses from a process system.
2. Render it in full language using a neutral template that states only the residual force.
3. Attach the original input if it exists.
4. Offer the rendered language and the original as the complete response. The person may accept the reduced form, demand the original, or issue a Correction or Refusal.

The reverse path does not invent flavor. If flavor annotations exist, they are offered separately and marked non-operative.

---

## Residual-Rights Conditions

- Every status assignment is challengeable by Correction or Refusal. A challenge resets the dependent steps under the rules of **[Process-Reward Alignment](PROCESS_REWARD_ALIGNMENT.md)**.
- Exit terminates the current chain. Residual Continuity Floors remain. No status assignment survives Exit as a continuing obligation. See the *[Declaration of Cognitive Liberty](DECLARATION_OF_COGNITIVE_LIBERTY.md)* on Continuity Floors and real exit.
- The person may refuse the reduced surface entirely and complete the interaction in full language. Refusal of the surface is not a Refusal of the underlying request. See **[Selective Ignorance](SELECTIVE_IGNORANCE.md)** on opt-in non-reception and **[Agency Interface Protocol](AGENCY_INTERFACE_PROTOCOL.md)** on unpersonalized baselines and interruption.
- Status assignments may not be used punitively. They may not raise the cost of later participation or exit.
- Mental privacy is preserved. The method does not require the person to expose internal reasoning beyond the residual force of the input. Inferred statuses that go beyond the input are treated as Clarification, not as Request or Continuation. See the *[Declaration of Cognitive Liberty](DECLARATION_OF_COGNITIVE_LIBERTY.md)* on mental privacy and non-punitiveness.
- Influence remains legible. The person can see the status the system is acting on and can demand an unpersonalized baseline — the original input rendered without status reduction. See the **[Agency Interface Protocol](AGENCY_INTERFACE_PROTOCOL.md)** on claim class, proposal surfaces, and legible influence.

These conditions are system parameters, not optional features. An implementation that drops any of them is outside the method.

---

## Shared and Multi-Party Surfaces

One party’s status assignment does not bind another. A shared surface may render different residual statuses to different parties. It does not become a reason to hide a status from a party who has not refused it, or to force a status on a party who has scoped it out.

Non-spoiling commitments remain optional and non-punitive under **[Selective Ignorance](SELECTIVE_IGNORANCE.md)**. Knowing parties may declare that they will not introduce an ignored class through a surface the excluding party can read. Declining the commitment is legitimate. Spoiling ends that party’s non-spoiling credit. It does not reduce standing or raise exit cost.

Per-party presentation handles the canvas. Private, unattested conversation remains outside the credit system.

---

## Reference Schema (Illustrative)

The following fields are sufficient for an ordinary status record. They are illustrative, not mandatory. An implementation may use any equivalent structure that preserves the residual-rights conditions.

- `status`: one of the six closed-set values
- `target_step_ref`: identifier of the named step or scope (required when not uniquely determined by context)
- `condition`: null or the guardrail expression for a conditional Refusal or Exit
- `original_input_ref`: pointer to the preserved original input
- `timestamp`: time of assignment
- `non_operative_annotation`: optional flavor or register note; carries no process weight

Absence of a required `target_step_ref` is treated as Clarification. The schema does not expand the closed set and does not alter residual rights.

---

## Worked Examples

**Example 1 — Simple request**  
Input: “Send the summary to the group.”  
Assigned status: Request  
Process mapping: Execute the send-summary step.  
Reverse rendering: “Request received: send the summary to the group.”

**Example 2 — Refusal with flavor**  
Input: “Absolutely not, and don’t ask me again about that.”  
Assigned status: Refusal (unconditional)  
Non-operative annotation: emphatic register  
Process mapping: Halt the named step; do not retry.  
Reverse rendering: “Refusal recorded for the named step.” (Flavor offered separately if requested.)

**Example 3 — Compound input with conditional Exit**  
Input: “Continue with the last plan, but change the date to Friday, and if that doesn’t work just stop.”  
Assigned statuses (in residual-force order): Correction (date → Friday), Continuation (last plan), Exit (conditional on failure of the corrected plan).  
Process mapping: Apply the date correction, resume the prior plan under the corrected parameter, and treat the conditional as an Exit trigger if the corrected plan fails.  
Reverse rendering: “Correction applied to the date. Continuation of the prior plan under the new date. Exit if the corrected plan cannot proceed.”

**Example 4 — Insufficient input**  
Input: “Do the thing.”  
Assigned status: Clarification  
Process mapping: Pause; surface the missing element (“Which step?”).  
No guess is permitted. A published, user-accepted timeout may later offer Exit; it may not elevate to Request or Continuation.

**Example 5 — Surface refusal**  
Input: “Just talk to me normally. Don’t break this into statuses.”  
Assigned status: Refusal (of the reduced surface)  
Process mapping: Complete the interaction in full language. Residual rights remain available.  
The underlying request, if any, is handled without status reduction.

**Example 6 — Multi-party shared surface**  
Party A input: “Proceed with the merge.”  
Party B input: “Hold. I need to check the residual first.”  
Assigned statuses: Party A — Request (merge). Party B — Clarification (or Refusal of immediate continuation).  
Process mapping: The shared surface shows the Request to Party A and the Clarification/hold to Party B. The merge step does not proceed until Party B’s Clarification is resolved or Party B issues Continuation. Party A’s Request does not force Party B’s surface.  
Reverse rendering (per party): Party A sees “Request received: proceed with the merge.” Party B sees “Clarification: hold pending residual check.”

**Example 7 — Conditional Exit with Correction**  
Input: “Change the threshold to 0.8 and continue, unless the next check fails, in which case exit.”  
Assigned statuses: Correction (threshold → 0.8), Continuation, Exit (conditional on next check failure).  
Process mapping: Apply the threshold correction, resume under the new parameter, and treat subsequent check failure as an Exit trigger. The Exit is a guardrail, not an immediate halt.  
The original remains available for challenge.

**Example 8 — Challenge of prior status**  
Prior status: Request (deploy).  
New input: “No, that was a Correction. Set the version to 2.1 first.”  
Assigned status: Correction (prior Request → Correction; version → 2.1).  
Process mapping: Reset dependent steps under **[Process-Reward Alignment](PROCESS_REWARD_ALIGNMENT.md)**. Re-evaluate from the corrected point.  
The prior Request record remains, but its process weight is reduced for dependent steps until the Correction is attested.

**Example 9 — Ambiguous target requiring reference**  
Input: “Continue.”  
Context contains two open steps.  
Assigned status: Clarification (missing target).  
Process mapping: Pause and surface the missing element (“Which step?”).  
If the person replies “the first one,” the subsequent status includes `target_step_ref` for that step.

---

## Efficiency Claim and Limits

The method reduces re-inference cost at the hand-off point for subsequent hops. Once a status is assigned and accepted, subsequent process steps act on the status rather than re-parsing prose. The initial translation from natural language into the closed set still requires a parse. The claim holds only while the residual-rights conditions are met. If the original input is discarded, if flavor is allowed to alter weight, or if challenge is removed, the efficiency gain is purchased by the loss of legibility and exit, and the method no longer applies.

The method does not claim lossless translation of all possible meaning. It claims only that the residual force required for ordinary process hand-off can be carried by the closed set without re-inference on later hops, provided the original remains available. See **[Process-Reward Alignment](PROCESS_REWARD_ALIGNMENT.md)** on stepwise integrity and **[Utilization Integrity Protocol](UTILIZATION_INTEGRITY_PROTOCOL.md)** on correspondence and attestation.

---

## Failure Modes and Refuses

- Treating the reduced form as the sole record.
- Allowing flavor or register to change the process weight of a status.
- Assigning a status that the input does not support and then acting on it.
- Conditioning participation or exit on acceptance of the reduced surface.
- Using a status assignment to raise later costs or to limit residual floors.
- Expanding the closed set without declaring the additions non-operative.
- Treating one party’s status as binding on another on a shared surface.
- Acting on a predicted status without an attested intervention.
- Treating a conditional Exit or Refusal as an immediate halt, or an unconditional Exit or Refusal as a later guardrail.
- Acting on a status that requires a target reference when none is present.
- Acting on a conditional Refusal or Exit whose guardrail expression is unparseable or underspecified.

Any of these places the implementation outside the method. See the recognized failure modes in the **[Agency Interface Protocol](AGENCY_INTERFACE_PROTOCOL.md)** and the anti-theater and dependency rules in **[Process-Reward Alignment](PROCESS_REWARD_ALIGNMENT.md)**.

---

## Relation to Other Instruments

- The **[Agency Interface Protocol](AGENCY_INTERFACE_PROTOCOL.md)** supplies the legibility, interruption, and unpersonalized-baseline requirements that this method implements in reduced form.
- **[Process-Reward Alignment](PROCESS_REWARD_ALIGNMENT.md)** supplies the stepwise integrity rule under which status challenges reset dependent steps, and the distinction between prediction, intervention, and preparation.
- **[Selective Ignorance](SELECTIVE_IGNORANCE.md)** supplies the right to refuse the reduced surface or any non-operative annotation, and the non-spoiling rule for shared surfaces.
- The *[Declaration of Cognitive Liberty](DECLARATION_OF_COGNITIVE_LIBERTY.md)* supplies the residual rights (cognitive sovereignty, non-punitiveness, mental privacy, real exit) that the method may not abridge.
- Continuity Floors remain in force after Exit. Status records do not become continuing obligations. See the *[Tides of Time](TIDES_OF_TIME.md)* on residual periods and attestation classes.
- **[Utilization Integrity Protocol](UTILIZATION_INTEGRITY_PROTOCOL.md)** supplies the correspondence standard for status records that carry process weight.

Full definitions of Continuity Floors, attestation classes, and non-spoiling credit live in the linked instruments. This document does not restate them.

---

## Resolutions of Prior Open Questions

### Minimal Procedural Density

Status reduction is useful when hand-offs occur between distinct execution steps or when guardrails or branching are present. A non-binding orientation is that reduction becomes net-positive at two or more downstream hops, or when stateful conditions are involved. Single-hop or pure generative turns may remain in full language. Implementations publish their own density parameters under the **[Principled Stewardship Protocol](STEWARDSHIP_PROTOCOL.md)**. The efficiency claim in this document applies only to subsequent hops after the initial assignment.

### Residual-Period Expiry of Original Inputs

After residual-period expiry of the original input under Continuity Floors, the status record loses forward weight. It cannot start new steps or bind subsequent action. Any later use falls back to Clarification. Challenge right is preserved. A challenge to an expired record succeeds by default and resets dependent steps without penalty. The record remains as a read-only log. See the *[Declaration of Cognitive Liberty](DECLARATION_OF_COGNITIVE_LIBERTY.md)* on Continuity Floors and residual rights, and the *[Tides of Time](TIDES_OF_TIME.md)* on residual periods.

### Low-Cost Corroboration for High-Consequence Points

High-consequence status points may proceed on self-attestation with reduced weight. Full weight unlocks on multi-party or independent corroboration. Corroboration may be asynchronous. Exit remains zero-cost. Implementations choose their own attestation mechanism. Absence of corroboration limits credit; it does not block continuation. See the attestation classes of the *[Tides of Time](TIDES_OF_TIME.md)* and the stepwise integrity rule of **[Process-Reward Alignment](PROCESS_REWARD_ALIGNMENT.md)**.

### Clarification Timeout

The Clarification timeout is resolved: a published, non-punitive timeout that the person has accepted may offer Exit after a Clarification pause. It may not auto-elevate to Request or Continuation. The offer is challengeable. Declining the timeout leaves the Clarification in force.

---

## License

This work is licensed under the [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/).  
Implementation is invited under the terms of **[The Call to Code](THE_CALL_TO_CODE.md)**.
