# Nightdrive operating contract

## Authority and scope

Read this file first, then `docs/DECISIONS.md`, `docs/SCOPE.md`, and the document governing the task. If documents conflict, stop implementation, reconcile conservatively, and record any architectural resolution in `docs/DECISIONS.md`.

Nightdrive helps producers create original, editable musical material. Determine current coordination state and the next repository-eligible bounded work from `PROJECT_STATE.md` and `docs/ROADMAP.md`; use Git and authoritative decision, domain, review, and evaluation documents for detailed accepted history. MIDI-004 is accepted only for the declared tested FL Studio environment. Aggregate provenance, structured human evaluation, and later Arpeggiator capability gates retain their separate prerequisites. Do not provision Supabase, deploy to Vercel, install models, or implement note spelling, named intervals, extensions, harmony optimization, production parser workflows, later generation, audio, persistence, or AI features until current coordination state and accepted roadmap scope explicitly identify those capabilities as eligible and their prerequisites are satisfied.

## Non-negotiable boundaries

- The producer remains the composer; do not present output as a finished autonomous song.
- Canonical notes, harmony, rhythm, musical time, and MIDI are produced by deterministic, typed logic—not an LLM.
- Validate AI output against a versioned schema before it can become input to deterministic tools. AI never directly mutates canonical persistence.
- Use explicit seeds and versioned inputs for any randomized generation; retain immutable lineage.
- Use 960 PPQ initially and standard MIDI as the first FL Studio interchange format.
- Locked components must remain byte-for-byte/canonical-value unchanged during unrelated regeneration.
- Prefer a modular monolith. Add infrastructure or dependencies only for a documented need.
- Version 1 is the 8-bar section workflow in `docs/SCOPE.md`; its non-goals are binding.

## Engineering rules

- [ADR-043](docs/DECISIONS.md#adr-043--one-independent-review-per-feature) governs activation. Until activation, use the previous rules with the Product Owner’s one-time transition exception recorded there. This change grants no new product or data transmission authority.
- Codex leads one eligible, independently testable feature at a time. A feature may include multiple small commits. Use the [execution workflow](docs/AI_ENGINEERING_WORKFLOW.md) and [delivery loop](docs/DEVELOPMENT_WORKFLOW.md). Verify Git state and preserve unrelated work. Continue routine eligible steps during the active session without ceremonial permission. A completed feature cannot make a future capability eligible.
- Document settled behavior while implementing it. Reserve a separate specification for unresolved contracts and mandatory prerequisites. Use ADRs for consequential architecture or governance decisions. Never write and self-accept a binding requirement. The Product Owner retains product, scope, architecture, roadmap, consequential dependency, policy, subjective acceptance and release decisions.
- For routine work, run required local checks, screen outgoing content, open or update the feature PR, and alongside CI automatically request one independent [contract-first review](docs/ENGINEERING_REVIEW_PLAYBOOK.md#contract-first-exact-head-review) of the complete feature against the verified target. Use the [independent reviewer](docs/AI_ENGINEERING_WORKFLOW.md#independent-review-agent) under the approved access policy. The reviewer inspects and reports only. All changes belong to the engineering agent. A separate authorized assessor handles conflicts involving the reviewer itself. No author approval, partial PASS or automatic fallback to manual chat.
- Correct settled defects within scope and renew review of changed candidates. Stop on unresolved authority, unsafe state, incomplete evidence or material scope expansion. Preserve stricter task gates, findings, exact-tuple acceptance when required, protected PR checks, merge verification, qualification and release requirements.
- Keep [PROJECT_STATE.md](PROJECT_STATE.md) concise. Update only material coordination facts. Keep history in Git. Trace behavior to requirements and acceptance criteria, and update governing documents when needed.
- Use explicit units, UTC timestamps, stable ordering, typed interfaces, structured errors and idempotency where relevant. Preserve user work and generation history. Never weaken tests or evidence.
- Never commit secrets or `.env` contents. Privileged Supabase credentials are server-only.

## Build vs. Buy / Dependency Evaluation Gate

Before implementing any new capability that could reasonably be provided by an established library, framework, protocol implementation, SDK, or standard tool, classify it as Nightdrive-specific domain logic, commodity/standardized functionality, or mixed. Keep Nightdrive-specific semantics owned by Nightdrive; use a mature dependency for commodity mechanisms when it provides meaningful value over a small local implementation. Evaluate candidate dependencies for capability fit, maintenance, license, TypeScript/runtime support, determinism, testability, size/transitives, security, API stability, pinning, canonical-boundary impact, and replaceability. External libraries may implement commodity mechanisms but must not define canonical musical semantics; use adapters where consequential. Do not replace accepted primitives without evidence preserving semantics. Record the classification, alternatives, selected approach, rationale, boundary impact, and dependencies in every implementation report. If no suitable library exists, document why custom code is appropriate. Stop for architecture review if adoption would change accepted architecture, canonical semantics, persisted formats, or public interfaces. Skip broad package research for trivial local logic.

## Delivery report

Use the [short plan](docs/templates/CODEX_TASK.md) and [result](docs/templates/CODEX_RESULT.md) once per feature. Link existing evidence. Report real limitations and the next eligible action. Ask for input only when needed.
