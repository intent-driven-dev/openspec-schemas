# Intent-Driven OpenSpec Schema

`intent-driven` is a proposal-to-tasks workflow for changes where contributor
intent, observable behaviour, technical design, and durable architectural
decisions should all be captured before implementation.

It keeps specs mergeable by default OpenSpec archive by generating
`specs/<capability>/spec.md` files. The Markdown headings are the OpenSpec
wrapper; the content inside each requirement and scenario should be written in
Gherkin style with `GIVEN`, `WHEN`, and `THEN` steps.

- Good fit: product or platform changes with meaningful behaviour and
  long-lived design decisions, cross-module work, or architecture choices that
  future changes should honor.
- Not a good fit: small tactical fixes, docs-only changes, dependency bumps, or
  behaviour-only work where `behaviour-driven` — the same workflow without the
  ADR step — is enough.

## Activate

Set this in `openspec/config.yaml`:

```yaml
schema: intent-driven
```

Direct selection requires only the `schema` key.

### Optional presets

With OpenSpec 2.4.0 or later, you can also select `intent-driven` through an
optional preset. Follow the [template's Optional presets guide](https://github.com/intent-driven-dev/intent-driven-template#optional-presets)
to link a preset and select it under `use`.

## Stage Gates

Artifact order:

```text
proposal ─┬─> specs ─────────┐
          └─> design -> adr ─┴─> tasks
```

`specs` and `design` each require only the proposal and can proceed in
parallel; `adr` requires `design`; `tasks` requires `specs` and `adr`.

Gate expectations:

- `proposal` states why the change matters and lists the capabilities that need
  behaviour specs.
- `specs` creates one OpenSpec Markdown delta file per capability at
  `specs/<capability>/spec.md`.
- `design` explains the implementation approach and accounts for currently
  in-force ADRs.
- `adr` writes the per-change ADR review manifest at
  `openspec/changes/<change>/adr.md` after design and before task planning.
  Durable repository-level ADR files are created only when the change
  introduces a major architectural decision that should persist beyond the
  change.
- `tasks` are planned only after proposal, specs, design, and ADR artifacts are
  complete.

## Spec Format

Use OpenSpec Markdown delta headers so archive can merge the change:

```md
## ADDED Requirements

### Requirement: User data export
The system SHALL let a user export their own saved data.

#### Scenario: Successful CSV export
- **GIVEN** a user has saved data
- **WHEN** the user exports their data as CSV
- **THEN** the system provides a CSV file containing the user's data
```

Requirements use `### Requirement:` with a SHALL/MUST description; scenarios use
exactly four hashtags (`#### Scenario:`) with `GIVEN`/`WHEN`/`THEN` steps. Every
requirement needs at least one scenario. `MODIFIED` entries copy the entire
existing requirement block from `openspec/specs/<capability>/spec.md` before
editing, so no detail is lost at archive time.

The schema package deliberately ships no Gherkin lint configuration, no
extraction tooling, and no acceptance-test runner — see below.

## Executable Specs Are Skill-Provided

This schema describes the artifact workflow only. It does not define a
fenced-Gherkin format, extract `.feature` files, run an acceptance suite, or
enforce specs/code zone isolation. All of that is provided by the opt-in
[`spec-as-source`](https://github.com/intent-driven-dev/skills/tree/main/.agents/skills/spec-as-source)
skill, which treats `spec.md` as the executable source of truth and overrides
this schema's `spec.md` and `tasks.md` templates with its own references when
active. `spec-as-source` in turn requires the `gherkin-authoring` and
[`acceptance-test-authoring`](https://github.com/intent-driven-dev/skills/tree/main/.agents/skills/acceptance-test-authoring)
skills, the latter of which owns runner setup, extraction, linting, reports, and
the `stack:` key those need.

Adopt the skill when you want specs executed as acceptance tests; use the schema
alone when you want the artifact discipline without the test harness.

## ADR Persistence

Use `architectural-decision-records` to identify the in-force ADRs during
design and draft qualifying decisions during ADR review. Existing files in
the repository-level `adr/` folder provide context for each change. OpenSpec
checks for the change-local manifest at `openspec/changes/<change>/adr.md` to
determine whether that change's review is complete.

Draft an ADR under the target repository's top-level `adr/` folder only for
a major architectural decision that should persist across changes. Each
draft starts as `proposed` and requires explicit user confirmation before
acceptance. A replacement supersedes the prior decision only on acceptance.
The prior ADR file remains byte-identical.

Write the review manifest after all qualifying ADRs are accepted. If review
finds no qualifying decisions, write it immediately without asking for
approval.

## Validate

```bash
openspec schema validate intent-driven
```

## Associated Skills

This schema declares its companion skills in `skills.txt`; they are installed automatically by Step 6 of `AGENT_INSTALL.md` into `.agents/skills/`, sourced from [intent-driven-dev/skills](https://github.com/intent-driven-dev/skills).

- `acceptance-test-authoring` — acceptance-suite setup: Gherkin extraction, effective-spec composition, runners for both stacks, linting, and reports.
- `architectural-decision-records` — drafting/reviewing ADRs; includes MADR, Nygard, and Y-statement templates.
- `c4-diagrams` — C4-style architecture diagrams in ASCII or Mermaid.
- `gherkin-authoring` — writing and reviewing Gherkin/BDD scenarios.
- `glossary` — keeping domain/technical terms consistent across artifacts.
- `grill-me` — relentless interviewing to stress-test a plan or design.
- `openspec-git-discipline` — git hygiene for OpenSpec propose/apply/archive workflows.
- `spec-as-source` — opt-in workflow making `spec.md` the executable source of truth: fenced-Gherkin authoring, acceptance-first task ordering, and specs/code zone isolation.

For more schemas, refer to https://github.com/intent-driven-dev/openspec-schemas.
