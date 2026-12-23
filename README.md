# Prodcraft

Prodcraft is a lifecycle-aware skills system for production-grade software development. It turns engineering discipline into repository-owned skills, workflows, artifact contracts, validators, and evidence records that can survive across agent runtimes.

All user-visible Prodcraft skill IDs use the canonical `pc-` prefix. The beta
migration from unprefixed flat packages is intentionally breaking; follow the
[provenance-safe upgrade guidance](docs/distribution/npx-skills-compat.md#breaking-upgrade-from-unprefixed-beta-packages)
instead of deleting old package directories by basename.

This English README is the canonical project overview. A non-authoritative Chinese reader guide is available at [README.zh-CN.md](README.zh-CN.md).

## Current State

As of 2026-10-02, the current source tree contains:

- 46 lifecycle skill packages in `skills/00-discovery/` through `skills/cross-cutting/`
- authored-skill maturity in `manifest.yml`: 0 `production`, 12 `tested`, 34 `review`, 0 `draft`; revised contracts retain their recorded behavioral revalidation boundaries
- 6 workflow files: 3 primary methodology workflows and 3 overlays
- 7 advisory personas
- A dedicated [debug expert Skill](skills/04-implementation/pc-debug-expert/SKILL.md) for causal diagnosis and correction
- 8 registered protocol artifact schemas
- 40 generated public skills in `skills/.curated/`

The current canonical architecture state is [Architecture State Bundle](docs/architecture/2026-04-18-prodcraft-architecture-state-bundle.md). Its core position is that Prodcraft is not just a skill library. It is a host-agnostic governance system for production engineering, with repository-owned contracts as the authority and host bindings as adapters.

The current architecture model uses four content layers:

| Layer | Role |
|---|---|
| Knowledge | Teaches judgment, patterns, and trade-offs. It does not prove compliance by itself. |
| Protocol | Preserves state and contract shape through artifacts such as `intake-brief`, `course-correction-note`, and `verification-record`. |
| Enforcement | Blocks, validates, warns, or checks repository-owned contracts. |
| Evidence | Proves or challenges real execution behavior, including verification results, findings, benchmarks, and audit traces. |

Those layers are evaluated across three consumer surfaces: `repo_internal`, `host_runtime`, and `public_export`.

## Guarantees And Limits

Prodcraft can enforce and validate structural contracts such as workflow entry gates, artifact schema shape, curated-surface parity, portability metadata, and security-minimal checks. Projects may also opt into the Direction 2 strict execution loop: repository-owned route and execution artifacts, operator-pinned route and terminal-completion digests, a replayed lifecycle/phase automaton, closed content-bound evidence, and live Git-worktree freshness can produce machine-distinct gate or terminal authority.

Prodcraft does not claim that structural checks prove semantic engineering quality. A valid schema does not prove a good requirement, a passing review template does not prove high-quality review, and `verification-record.v1` does not by itself prove route-level completion. Judgment-heavy work still needs bounded evidence, review, and route-specific acceptance.

Strict execution state remains additive rather than mandatory. It does not authenticate approvers, provide trusted time, prove semantic engineering quality, or supply a scheduler, service, database, or multi-writer event authority. Legacy workflows remain guidance-led unless they explicitly adopt the strict artifacts and authority command.

## How It Works

Every piece of engineering work starts with `pc-intake`, the mandatory triage skill. Intake classifies the request, chooses the lifecycle entry point, records the route decision, captures the quality target context, and hands off to the next skill or workflow.

If the route is clear but the problem statement or solution direction is still fuzzy, `pc-problem-framing` runs before deeper discovery, specification, or architecture work begins.

```text
User request
  -> pc-intake
  -> gateway
  -> workflow
  -> routed skills
  -> artifact contracts
  -> validation and evidence
```

The gateway in `skills/_gateway.md` connects the route decision to one of the workflows in `workflows/`. Workflows compose existing skills; they do not duplicate skill content.

## Why Prodcraft

Most development skill systems are flat collections. Prodcraft adds the control plane around those skills:

1. **Intake-first routing** -- new work records an explicit route before execution begins.
2. **Phase-aware skills** -- every skill declares where it sits in the lifecycle, what it consumes, and what it produces.
3. **Methodology adapters** -- the same skills can run through agile, spec-driven, or iterative-waterfall workflows.
4. **Protocol artifacts** -- route, correction, requirement, review, and verification state can be externalized instead of living only in chat history.
5. **Repo-native validation** -- the repository validates the contract shape that should not depend on model self-discipline.
6. **Evidence-led hardening** -- new controls should be promoted only when evidence supports the friction and signal quality.

## Intake Hard Gate

Prodcraft treats `pc-intake` as a system rule, not just a trigger hint:

- New work should route through `skills/00-discovery/pc-intake/SKILL.md`.
- Continuing an unchanged approved route reuses its authority and current accepted artifacts. Choose the next unmet obligation, not the whole lifecycle again.
- Every workflow declares `entry_skill: pc-intake`.
- Every workflow requires an `intake-brief`.
- Entry-layer decisions should stay observable through `intake-brief` and, when needed, `problem-frame`.
- CI and local validators check workflow entry rules so the gate cannot silently drift.

The [September skill design revision](docs/architecture/2026-09-08-skill-execution-design.md) defines bounded routing, reference loading, review composition, and the [behavioral evaluation handoff](eval/meta/2026-09-08-skill-design-handoff.md). These are candidate design changes, not a claim of measured model improvement.

A [non-authoritative Chinese companion](docs/architecture/2026-09-08-skill-execution-design.zh-CN.md) explains the same design and its self-review. This revision primarily improves skill instructions and composition guidance. The September 9 follow-up repairs package binding and intake recovery, separates review-report completion from integration approval, and trims the static entry stack from 37,978 to 35,721 characters. Reference loading and artifact reuse remain agent-executed guidance; runtime context savings and better engineering outcomes have not been established. The next five design tasks refine author-side review, feature implementation, refactoring, testing strategy, and estimation/sprint planning across six additional skills; their changed behavior remains under review. The [whole-library design acceptance](docs/reviews/2026-09-09-skill-design-acceptance.md) now records all 46 dispositions, fourteen further repaired packages, and [three complete repository-grounded walkthroughs](examples/README.md). These walkthroughs explain actual changes and evidence; they are not fresh model runs.

Use the validator locally:

```bash
python scripts/validate_prodcraft.py \
  --check skill-frontmatter \
  --check workflow-frontmatter \
  --check workflow-entry-gate
```

For full local QA on this repository, prefer Python 3.11 through `uv` because some tests use modern Python syntax:

```bash
UV_CACHE_DIR=/tmp/uv-cache-prodcraft uv run --python 3.11 --with pyyaml --with jsonschema python -m unittest discover tests
UV_CACHE_DIR=/tmp/uv-cache-prodcraft uv run --python 3.11 --with pyyaml --with jsonschema python scripts/validate_prodcraft.py
```

For local QA, test, and eval execution, prefer the installed `gemini` CLI. Do not use Claude CLI for routine reruns here. The exception is Anthropic-specific trigger-discoverability evaluation, which should run only through the vendored harness in `tools/anthropic_trigger_eval/`.

## Artifact Contracts

Protocol artifacts are registered in `schemas/artifacts/registry.yml` and backed by schemas and templates. Current registered artifacts include:

- `intake-brief`
- `problem-frame`
- `requirements-doc`
- `course-correction-note`
- `review-report`
- `verification-record`
- `route-decision`
- `execution-state`

`verification-record.v1` is the first repo-native foothold for completion-claim proof shape. It requires evidence references, checks run, pass/fail lists, remaining unverified scope, and `claim_may_be_made` alignment. A completion claim may be made only when the record is accepted, checks are passed, and no failed or unverified items remain.

`route-decision.v1` keeps approved workflow focus and reviewer-declared obligations outside mutable execution bindings. `execution-state.v1` records one globally ordered lifecycle/phase/binding history, append-only completion attempts, and content-addressed evidence/work snapshots. These v1 artifacts are opt-in and do not change `verification-record.v1.claim_scope` semantics.

Generic artifact inspection emits no authority:

```bash
python scripts/validate_prodcraft.py --artifact-instance <artifact.json>
```

Strict gate authorization requires the canonical state path plus an operator-held route digest. Terminal authorization additionally requires an operator-held completion digest over the final attempt, evidence commitment, and terminal transition records:

```bash
python scripts/validate_prodcraft.py \
  --authorize-execution-state .prodcraft/artifacts/<work_id>/execution-state.json \
  --approved-route-digest sha256:<operator-pinned-route-digest> \
  --approved-completion-digest sha256:<operator-pinned-completion-digest>
```

For a valid terminal bundle without a completion pin, the command exits non-zero and reports the candidate completion digest for out-of-band review. Supplying that digest is an explicit operator approval step, not an in-bundle self-attestation.

Machine consumers can request one stable JSON object without changing authority semantics or exit codes:

```bash
python scripts/validate_prodcraft.py \
  --authorize-execution-state .prodcraft/artifacts/<work_id>/execution-state.json \
  --approved-route-digest sha256:<operator-pinned-route-digest> \
  --output-format json
```

The current object contains exactly `status`, `authority`, `candidate_completion_digest`, and `errors`. A candidate-only result has `status: "invalid"`, `authority: null`, and a nonzero exit code. JSON rendering starts after successful argument parsing; invalid option combinations retain standard `argparse` stderr and exit code 2. This local CLI projection is not a versioned Direction 3 host-adapter protocol.

Only `gate-authorized` or `terminal-authorized` exits zero. Historical/non-canonical state, a missing or mismatched pin, stale work/evidence, an invalid state projection, and structural-only results fail closed. See [Minimal Execution Loop Architecture](docs/architecture/2026-07-10-minimal-execution-loop.md), [ADR-003](docs/adr/ADR-003-repository-owned-execution-state.md), the [Threat Model](docs/architecture/2026-07-10-minimal-execution-loop-threat-model.md), and the [Acceptance Record](docs/architecture/2026-07-10-minimal-execution-loop-acceptance.md).

`intake-brief.v1` also carries `quality_target_context`: runtime context, exposure profile, production target, non-targets, and evidence references. This prevents downstream quality skills from treating an agent-internal skill or local harness as a public service just because the implementation contains HTTP-shaped code, while preserving full service review when the target is actually internet-exposed or multi-user.

## Routed vs Discoverability

Prodcraft does **not** assume every skill should be found from metadata alone.

- **discoverability-first** skills are the small control-plane set whose value depends on being surfaced directly from a user request.
- **routed** skills are the majority of the lifecycle spine and are usually invoked by `pc-intake`, workflow selection, or explicit handoff from an upstream skill.

This means:

- the public install surface in `skills/.curated/` is an install and upgrade contract, not a promise that every skill should auto-trigger in a crowded environment
- review or benchmark evidence for routed skills matters more than raw trigger recall
- if a deeper lifecycle skill adds value mainly after handoff, Prodcraft treats routed invocation as the primary contract
- repository maturity and public installability are separate signals; a skill can be `tested` in `manifest.yml` without being part of the public install surface
- moving a skill to `tested` does **not** automatically publish it to `npx`; public export still happens through `schemas/distribution/public-skill-registry.json`
- public registry entries separate **packaging stability** from **capability readiness**

## Public Install Surface

Prodcraft supports the public Agent Skills install flow:

```bash
npx skills add <repo-url>/skills/.curated
npx skills add <repo-url>/skills/.curated --skill pc-intake
npx skills update
```

The canonical public beta install surface is `skills/.curated/`. It is generated from repository registries and should not be edited by hand.
Repository-root discovery is not the public contract unless the installer has
explicit registry-aware filtering; root discovery includes repository-local
authoring packages that are not part of the curated public surface.

Public export is governed by two registries:

- `schemas/distribution/public-skill-registry.json` answers which skills are packaged.
- `schemas/distribution/public-skill-portability.json` answers what value survives outside the full repository control plane.

Portability classifications are:

- `portable_as_is`: the exported skill does not depend on hidden repository protocol, validation, or evidence context.
- `portable_with_caveat`: the skill remains useful as portable guidance, but full governance guarantees require named repository context.
- `blocked`: the skill must not be exported in its current form.

Current public skills are conservatively classified as `portable_with_caveat`. The generated `skills/.curated/index.json` exposes only public-safe portability fields: `portability` and, when needed, `public_caveat_text`. Hidden dependency notes stay in the repository registry.

The generated `pc-prodcraft` package is a gateway package. A single `pc-prodcraft/SKILL.md` in a global or public install is expected and is not evidence that downstream skills are missing. Agents must resolve downstream context from a trusted source repository, a global runtime locator, or sibling public skill packages; if those cannot be resolved, they should stay in entry-level guidance instead of claiming repository-grade workflow, validator, QA, or completion gates have run. For a global install, the current workspace is trusted only when it matches the locator's canonical repository root or has been explicitly identified by the user or host runtime as the Prodcraft source repository.

Regenerate and validate the curated surface:

```bash
python scripts/export_curated_skills.py
python scripts/validate_prodcraft.py --check curated-surface
```

## External Skill Integration Boundary

Prodcraft can absorb ideas from other skill systems and can extend itself through plugin-like or delegation-style boundaries.

- absorb methods, guardrails, and workflow patterns from external skills or skills projects when they improve Prodcraft
- integrate external capability through explicit plugin, wrapper, adapter, or delegation boundaries
- do not directly reference external skills at the source-code level
- do not make external skills an implicit runtime dependency of this repository
- when importing an idea, restate it as a local Prodcraft contract, artifact, workflow rule, or skill so validation and QA remain owned here

## Architecture Governance

Current architecture governance is split deliberately:

- Canonical current state: [Architecture State Bundle](docs/architecture/2026-04-18-prodcraft-architecture-state-bundle.md)
- Historical synthesis source: [Architecture Evolution Basis](docs/architecture/2026-04-17-prodcraft-architecture-evolution-basis.md)
- Execution support register: [Architecture Review Action Register](docs/architecture/2026-04-17-architecture-review-action-register.md)
- AR-01 measurement protocol: [Enforcement Promotion Measurement Protocol](docs/architecture/ar-01-enforcement-promotion-measurement-protocol.md)
- Provisional AR-03 host policy: [Host Adapter Policy](docs/architecture/ar-03-host-adapter-policy.md)
- Implemented Direction 2 control plane: [Minimal Execution Loop Architecture](docs/architecture/2026-07-10-minimal-execution-loop.md)
- Direction 2 decision and Direction 3 migration boundary: [ADR-003](docs/adr/ADR-003-repository-owned-execution-state.md)

The current action sequence is:

1. Treat the AR-01 provisional enforcement promotion matrix as the current planning input, not as canonical architecture policy.
2. Use the opt-in Direction 2 route/execution authority on bounded work before considering mandatory adoption.
3. Formalize or implement AR-03 host adapters only as adapters over repository-owned authority.
4. Extend AR-04 `.curated/` portability review from the initial static review to live full-repo versus curated-only task runs.
5. Audit AR-05 protocol artifacts for essential versus accidental complexity.

Do not treat conceptual contracts in the architecture bundle as executable API definitions until they are represented in schemas, validators, workflow contracts, manifest artifact flow, or generated public artifacts.

## Project Structure

```text
prodcraft/
  skills/
    00-discovery/            # Intake, research, framing, feasibility
    01-specification/        # Requirements, specs, domain modeling, acceptance criteria
    02-architecture/         # System design, API design, data modeling, security
    03-planning/             # Task breakdown, estimation, risk, sprint planning
    04-implementation/       # TDD, feature development, refactoring
    05-quality/              # Review, testing, audit, E2E scenario design
    06-delivery/             # CI/CD, deployment, release, verification
    07-operations/           # Monitoring, incidents, runbooks
    08-evolution/            # Tech debt, retrospectives
    cross-cutting/           # Documentation, observability, accessibility, compliance
    .curated/                # Generated public install surface
  workflows/                 # Primary methodology workflows and overlays
  personas/                  # Advisory agent roles
  schemas/
    artifacts/               # Protocol artifact schemas and registry
    distribution/            # Public export and portability registries
  templates/                 # Artifact templates
  rules/                     # Structural quality and governance rules
  docs/                      # Architecture, ADR, distribution, observability, and plans
  eval/                      # Per-skill QA evidence
  tests/                     # Structural and contract tests
  scripts/                   # Validators, exporters, benchmark runners, cutover tools
  manifest.yml               # Skill maturity and evidence index
```

## Skill Format

Every skill follows Anthropic's `SKILL.md` package shape. Runtime-discoverable fields stay at the top level, and Prodcraft lifecycle data lives under `metadata`:

```yaml
---
name: pc-system-design
description: "Use when requirements are clear enough to choose components, interfaces, and quality-attribute trade-offs before planning or implementation."
metadata:
  phase: "02-architecture"
  inputs: ["requirements-doc", "domain-model"]
  outputs: ["system-architecture-doc", "component-diagram"]
  prerequisites: ["pc-spec-writing", "pc-domain-modeling"]
  quality_gate: "Architecture review approved by tech lead"
  roles: ["architect", "tech-lead"]
  methodologies: ["all"]
  effort: "medium"
---
```

Important fields:

- `name` and `description`: runtime discovery fields; keep them focused and distinctive
- `metadata.inputs` and `metadata.outputs`: artifact contracts that form the dependency graph
- `metadata.prerequisites`: skills that should complete first
- `metadata.quality_gate`: exit criteria before downstream work proceeds
- `metadata.roles`: advisory personas suited to the skill
- `metadata.methodologies`: workflow families or explicit workflows that include the skill
- `metadata.effort`: relative execution effort

## Workflows

Three primary workflows compose the same skills differently:

| Workflow | Cadence | Planning depth | Documentation | Best for |
|---|---|---|---|---|
| Spec-driven | Milestone-based | Deep upfront | Comprehensive | Regulated, safety-critical, contractual work |
| Agile sprint | 1-2 week sprints | Just enough | Living docs | Product teams, SaaS, rapid iteration |
| Iterative waterfall | Phase-gated | Phase-complete | Phase deliverables | Enterprise, large-team, compliance-heavy work |

Three overlays adapt the primary workflows:

- `hotfix`: emergency path
- `greenfield`: new project bootstrap
- `brownfield`: legacy modernization and coexistence

## Personas

Personas are advisory collaboration lenses, not autonomous authorities.

| Persona | Primary phases | Core responsibility |
|---|---|---|
| Product Manager | Discovery, Specification | Requirements, prioritization, stakeholder alignment |
| Architect | Architecture, Planning | System design, technical decisions, quality attributes |
| Developer | Implementation | Code, tests, incremental delivery |
| Reviewer | Quality | Code review, design review, knowledge sharing |
| QA Engineer | Quality, Delivery | Test strategy, automation, regression |
| DevOps Engineer | Delivery, Operations | CI/CD, infrastructure, reliability |
| Tech Lead | All phases | Coordination, mentoring, technical decisions |

## Quality Gates

Phase transitions are guarded by explicit criteria:

```text
Discovery      -> Specification  [feasibility approved]
Specification  -> Architecture   [spec reviewed and signed off]
Architecture   -> Planning       [design review passed]
Planning       -> Implementation [tasks estimated and assigned]
Implementation -> Quality        [tests pass and code reviewed]
Quality        -> Delivery       [QA and security cleared]
Delivery       -> Operations     [deployment verified]
Operations     -> Evolution      [SLOs and runbooks validated]
Evolution      -> Discovery      [retrospective informs next cycle]
```

Quality gates are not magic. They are useful only when the required state, artifact, or evidence is explicit enough to be reviewed or validated. Phase-05 quality work must use `quality_target_context` before assigning service-style blockers; agent-internal skills, host runtime tools, local harnesses, internal services, and public services have different exposure and test layers.

## Quick Start

### Work from the repository

1. Read `CLAUDE.md` for mandatory project rules.
2. Start through `skills/00-discovery/pc-intake/SKILL.md`.
3. Use `skills/_gateway.md` and the selected file in `workflows/` to route the next skills.
4. Produce the required protocol artifacts from `templates/`.
5. Run validators before claiming completion.

### Use the public skill surface

```bash
npx skills add <repo-url>/skills/.curated --skill pc-prodcraft
```

The public surface is useful for portable guidance and entry routing. Full governance guarantees require the source repository contracts, schemas, validators, and evidence paths.

### Standalone usage

Each skill package can still be read directly:

```bash
cat skills/04-implementation/pc-tdd/SKILL.md
```

Prodcraft does **not** ship a standalone `/orchestrator` command. The orchestration layer is defined by checked-in skill packages, gateway rules, workflow files, validators, and artifact registries.

## Operator Notes

For gray-rollout or production cutovers where Prodcraft should become the default software-development entry system, use `scripts/install_prodcraft_global_skill.py` to manage the global `~/.agents/skills/pc-prodcraft` gateway and `scripts/archive_superpowers_skills.py` to archive or restore conflicting global superpowers skills. Both scripts write reversible state and event logs under `build/`, which is gitignored.

The global `pc-prodcraft` install is also a singleton gateway directory. Its installer writes `prodcraft-runtime.json` beside `SKILL.md` so agent runtimes can find the canonical repository, gateway file, source skill root, and workflows without mistaking the gateway directory for a complete skill inventory.

For routine local QA, prefer the installed `gemini` CLI where this repository asks for model-backed evals. Use the vendored Anthropic trigger harness only when official Claude trigger behavior is the object under test.

## Design Principles

1. **Repository-owned contracts are sovereign** -- host integrations adapt the repo contract; they do not replace it.
2. **Skills are atomic** -- each skill should do one thing well and compose through workflows.
3. **Workflows are compositions** -- methodologies differ in sequencing and gates, not by duplicating skill content.
4. **State must survive handoff** -- route decisions, assumptions, blockers, corrections, and verification boundaries need artifacts.
5. **Cheap checks do not prove semantic quality** -- validation can enforce shape, but judgment-heavy work still needs review and evidence.
6. **Public export must not overclaim** -- the curated surface must say what survives outside repository context.
7. **Evolution is evidence-led** -- repeated friction can justify simplification or hardening; instinct alone should not.

## Contributing

1. Start with `pc-intake`, even for small work. Use `micro` for reversible trivia and `fast-track` when the route is clear but the change still warrants blocking approval.
2. Keep canonical instructions, code, schemas, and workflow definitions in English.
3. Write task records and user-facing reports/plans in the requested language. Use descriptive titles; preserve machine fields and stable references. Localized companion reader guides remain non-authoritative.
4. Follow `skills/_schema.md` and the relevant artifact schemas.
5. Update tests or validators when a claim becomes a repository contract.
6. Run `scripts/validate_prodcraft.py` and the focused unit tests for the touched surface.
7. Do not manually edit `skills/.curated/`; regenerate it from the export script.

## License

MITNC-1.0 — see [LICENSE](LICENSE).
