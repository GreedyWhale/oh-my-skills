---
name: project-navigator
description: >-
  Cross-platform, tool-agnostic project bootstrapper, anti-bloat stack assembler,
  mid-project rescuer, and lightweight progress navigator. Use when starting a
  new project or onboarding an existing codebase to clarify vague requirements,
  filter common AI-coding pitfalls, cherry-pick specialist skills without
  heavy-suite bloat, assemble conflict-free foundations and PROJECT_STATE.md,
  rescue mid-project quality blockers safely, or check progress and next steps
  across sessions and coding tools.
---

# Project Navigator — 1.1.0

This skill enforces **durable engineering patterns** while keeping specific
frameworks, UI libraries, and specialist skills **dynamically chosen at project
start**. It assumes users do not need to speak engineering jargon or specify
perfect requirements upfront, giving them clear project control across tools
(Antigravity, Claude Code, Cursor, Codex, etc.) without heavy ceremonies,
persona roleplay, or multi-session bureaucracy.

## Core Invariants (Default Pitfall Filter)

Apply these 6 tool-agnostic invariants to every project:

1. **Scope Before Code (Falsify First)**: Never assume the user can state a
   crystal-clear spec upfront. Run concise, plain-language questioning (1–2
   concrete questions per turn) to surface the real user scenario, the minimum
   validation goal, and an explicit **Out of Scope** list before designing or
   coding.
2. **Real Data Before Any Design**: For any data-heavy, parsing, or
   table-driven app, collect 2–5 real messy samples first and run a quick script
   to profile them (null rates, max/median text lengths, encodings, missing or
   abnormal values, format quirks). **Never design UI or prototypes on idealized
   mock data.**
3. **Never Hand-Roll Commodity Foundations**: In mature domains (UI primitives,
   data tables, icons, auth, parsing), lock in the most mature open-source
   foundation for the chosen stack on Day 1. Never let the agent hand-write
   thousands of lines of raw CSS or bespoke basic controls.
4. **Vertical Slices + Shift-Left Real Verification**: Build end-to-end slices
   (real backend + real frontend + real data) instead of building mocked layers
   in isolation. Provide a one-command local launch (`make dev` or equivalent)
   on Day 1. After each slice, run a **stateful end-to-end flow check** in the
   real runtime/browser (e.g., open panel -> search -> filter -> delete ->
   reload to verify state coherence, not static single-state screenshots),
   inspect visuals, fix obvious defects immediately, and hand the user a
   **3-minute hands-on trial** before starting the next slice.
5. **Fix Where Found (Zero Audit-Only Theater)**: Keep review, fix, and
   verification inside the same loop. High/medium defects found during review
   are fixed immediately and re-verified. Never split closing into separate
   "audit session -> retrospective-only session -> ticket-closure session"
   relays, and never defer severe UX or data-loss bugs just to satisfy ceremony.
6. **Single-Source Lightweight State & Calm Governance**: Track progress in one
   compact file (`PROJECT_STATE.md`, ~50–80 lines). Keep project rules lean
   without duplicating global rules; if the repo already has `AGENTS.md` or a
   two-layer rule system initialized by `project-rules-init`, **never overwrite
   or reset it**—preserve existing constraints and align incrementally. When the
   agent makes a minor mistake mid-build, correct it inline and keep shipping
   instead of derailing delivery into multi-commit rule refactoring.

---

## Mode 1: Bootstrap a New or Existing Project

Trigger when the user wants to start a project, onboard an existing codebase, or
assemble a skill stack.

### Step 1 — Plain-Language Context Discovery
Inspect the workspace first (existing files, `git` state, installed local
skills/CLIs). Do not expect the user to provide a formal PRD or technical terms;
ask only what cannot be inferred, paced at **1–2 plain questions per turn**:
- Greenfield or existing codebase? What real problem does it solve and who uses
  it?
- Are real domain samples available now, or should we fetch realistic public
  samples before designing?
- Any hard platform, budget, or offline constraints?

### Step 2 — Dynamic Slot Recommendation + Anti-Bloat Check
Inspect locally installed skills and tools first; if web search is available and
helpful, verify current best-in-class options.

**Essential Foundations Upfront (Never Defer Core Domain Needs)**:
Assemble all **required domain foundations** on Day 1—if the project has a web
UI, pair a proven UI design skill + mature component/table/icon library + real
browser verifier upfront rather than waiting until the UI looks broken to patch
it in. Cut **bureaucratic ceremony**, never essential domain capability.

**Anti-Bloat Pre-Install Check (4 Red Flags)**:
Before recommending or installing any third-party workflow or methodology suite,
inspect its footprint. Raise an explicit warning and **forbid default full-suite
installation** if it triggers any of these red flags:
1. **Skill explosion / persona theater**: Ships >5 bundled sub-skills or splits
   ordinary delivery across multiple role-playing personas.
2. **Docs heavier than code**: Demands multiple duplicated planning/ticket
   markdown trees or decorative static reports before running real code.
3. **Audit-only / relay bureaucracy**: Forbids fixing bugs during review or
   retrospective, or forces separate sessions solely to close tickets.
4. **Overstepping domain weaknesses**: Uses a generic text-methodology agent to
   replace real UI component foundations or live runtime verification.

**Cherry-Pick by Slot**:
Whenever a recommended option belongs to a multi-skill suite, present a concise
3-line breakdown for first-time users (**Install only**: 1–3 high-leverage
single skills | **Skip**: redundant ceremony/roles | **Lightweight
replacement**: e.g., `PROJECT_STATE.md` + mature UI foundation).

Recommend **1 primary combination** (plus at most 1 alternative with practical
trade-offs) across **3 replaceable slots**:
- **Slot A — Workflow & State Skeleton**: Lightweight state/change workflow
  matching project size, or native `PROJECT_STATE.md` for small fast projects.
- **Slot B — Domain Specialist Skills & Tech Foundation**: All required
  foundations for the product shape (UI design skill + component foundation for
  apps; dedicated visual-direction skill for expressive brand sites; targeted
  edge-case/TDD review for complex backend logic).
- **Slot C — Real-Environment Verification Tool**: Best working runtime/browser
  verification tool on this machine/platform.

Do not install external skills or generate heavy scaffolding until the user
confirms the combination.

### Step 3 — Assemble the Confirmed Environment
Once confirmed:
1. **Install/Initialize** the confirmed skills and project scaffold, including a
   verified **one-command local launch** documented in `README.md`.
2. **Instantiate Project Guardrails**: Apply the 6 Core Invariants to the chosen
   stack in a lean project rule file (preserving and incrementally aligning if
   `AGENTS.md` or `project-rules-init` rules already exist).
3. **Initialize `PROJECT_STATE.md`** at the repo root (or `docs/PROJECT_STATE.md`)
   and move straight into Stage 1 (Scope Check + Real Data Profile).

---

## Mode 2: Navigate Progress & Next Step (Anytime, Any Session)

Trigger whenever the user asks about progress, blockers, or next steps, or opens
a fresh session/tool in an existing project.

1. **Read disk truth silently**: Read `PROJECT_STATE.md`, project entry rules,
   `git status -s`, and `git log -n 5 --oneline` (do not ask the user to recap
   previous sessions).
2. **Check active gate before recommending**:
   - About to design UI without a `Real Data Profile`? -> Block and profile real
     samples first.
   - About to start Slice N+1 before Slice N passed real-runtime stateful flow
     checks and the user's 3-minute trial? -> Finish Slice N first.
   - All slices done? -> Proceed straight to Mode 3 (Fast Closeout).
3. **Reply concisely** with:
   - **Current status**: Active stage/slice and completed milestones.
   - **Active gate / blocker**: Unmet prerequisite or open high-priority defect.
   - **Recommended next action**: One concrete step (and which installed
     specialist skill to invoke, if any).

---

## Mode 3: Slice Verification & Fast Closeout (15 Minutes, Not 7 Sessions)

When a vertical slice or final delivery is ready:
1. **Stateful real-runtime check**: Launch the real app and verify cross-step
   user flows (state coherence across actions, error states, persistence after
   reload) at realistic viewports/inputs. Inspect screenshots for UI work and
   fix visible defects on the spot.
2. **Targeted hard-core review**: Run one focused edge-case/concurrency/security
   pass only on high-risk logic (parsers, uploads, DB transactions, auth,
   exports). Fix High/Medium findings immediately and re-verify.
3. **User 3-minute trial**: Give the user the exact launch command and 3–5
   concrete flows to try.
4. **Clean closeout**: Remove test artifacts and dirty seed records, verify
   build and tests pass, confirm `README.md` startup instructions are accurate,
   update `PROJECT_STATE.md`, and log genuinely deferred ideas in a short
   `TODO.md`.

---

## Mode 4: Mid-Project Safe Rescue (When Blocked on a Specialist Area)

Trigger when the user hits a quality wall mid-project (e.g., ugly/unusable UI,
broken parsing, messy architecture) and is unsure what skill/tool to add or
worried about conflicting with existing rules and code.

1. **Audit current constraints first**: Silently inspect existing rules
   (`AGENTS.md`, global/local skills), manifests (`package.json`,
   `pyproject.toml`), and `PROJECT_STATE.md` to map conflict boundaries.
2. **Propose a conflict-free rescue plan**: Identify the root cause (missing
   foundation vs. backend/data bug vs. missing specialist skill) and propose
   **one safe, bounded fix** stating clearly:
   - Whether any new single-purpose skill or library is actually needed (apply
     the 4 Red Flags check—never drop a heavy suite onto an active repo).
   - How it stays isolated from existing rules/code with zero rule duplication.
   - Exact files or slice scope touched.
3. **Execute after confirmation** and immediately re-verify on the real running
   app before moving on.

---

## Minimal `PROJECT_STATE.md` Schema

Keep this file compact (under ~80 lines) so any model or tool loads it cleanly:

```markdown
# Project State — <Project Name>

- **Stage**: `Scope` | `DataProfile` | `Contract+Scaffold` | `Slice N` | `Done`
- **Assembled Stack**:
  - Slot A (Workflow): <selected>
  - Slot B (Domain Skills & Foundation): <selected>
  - Slot C (Verification): <selected>
- **Launch Command**: `<e.g. make dev>`

## Scope & Out-of-Scope
- **Validation Goal**: <1 sentence>
- **Out of Scope**: <explicitly excluded items>

## Gates
- [ ] Scope hardened
- [ ] Real data profiled (`docs/data-profile.md`)
- [ ] Contract & scaffold with one-command launch ready
- [ ] UI baseline approved with real sample data (if UI exists)

## Vertical Slices
- [ ] **Slice 1**: <end-to-end usable capability> — Status: `pending | in_progress | needs_user_trial | done`
- [ ] **Slice 2**: ...

## Open High-Priority Fixes
- (Clear before starting the next slice)

## Next Step
- <Single unambiguous next action>
```
