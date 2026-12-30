# Lean Engineering Rules

> Goal: maintain one stable, verifiable, recoverable primary path with the minimum necessary complexity.

## 1. Evidence & Minimal Probes First — No Blind Building or Sycophancy
- Verify the single source of truth, real call path, and prerequisites (permissions, weights, quotas, runtime contracts) before editing.
- For unfamiliar ecosystems, high-risk assumptions, or heavy automation, **run a 5-minute minimal prototype probe or small manual validation** before engineering the full solution.
- If prerequisites are missing, hard gaps exist, or a plan is infeasible, **stop immediately and raise a red flag**. Never sugarcoat blockers, swap tools to bypass limits, or let implementation contradict your own research.

## 2. Subtraction First, Single Primary Path & Consumer Closure
- Keep one authoritative path and one source of truth per responsibility. Fix root causes by removing, merging, or relocating code in the owning layer instead of stacking patches, compatibility shims, flags, or special cases.
- Before deleting or changing an interface, config key, or scheduled job, inspect consumers in this repository and sibling projects to ensure safe retirement with zero orphaned assets.
- Never weaken security boundaries in the name of simplification; prove equivalent protection before removing or replacing any guard.

## 3. Process Is Not Completion — Reconcile Unknown Outcomes
- Distinguish acceptance, build pass, service online, local save, and real business effect. A passing upstream layer never proves a downstream layer succeeded.
- When a non-idempotent external write times out, disconnects, or returns an unclear receipt, **preserve evidence and read-only reconcile the original state. Never blindly replay it.**

## 4. Real Behavior & Sensory Verification — No Fake Gates
- Run the narrowest sufficient verification under the real execution mode (isolation flags, boundary inputs, failure recovery, and sibling files sharing the same root cause), not only the happy path.
- For perceivable outputs (web pages, offline previews, images, audio/video, or 3D assets), **render, play, or visually inspect the real output before handoff**. Path existence or exit code 0 is not proof.
- Ban four fake test gates: source-text regex scanning, file/line-count shape assertions, doc-sentence assertions, and assertions locked to private implementation details.

## 5. Stop Conditions & Circuit Breakers
- **Freeze & Ship Line**: after a large change, run one focused diff-only final review fixing only reproducible `P0/P1` issues; freeze `P2` and unrelated refactors. **Stop immediately at `0 P0 / 0 P1`** and never enter endless self-audit loops.
- **Blocked Circuit Breaker**: when the same error, failure class, or off-track approach fails **2–3 times without converging**, stop retrying and report measured root causes and options to the user.

## 6. Security Red Lines & Single Source of Truth for Docs
- Never commit or log secrets, tokens, cookies, personal data, or hardcoded machine-specific absolute paths.
- Never run `git commit`, `git push`, deploy, restart live services, mutate production data, or trigger irreversible external actions without explicit user authorization.
- Keep one canonical copy of every rule and do not mirror code internals in docs. Maintain these general rules once at the global or root entry; keep project `AGENTS.md` strictly to domain-specific invariants.
