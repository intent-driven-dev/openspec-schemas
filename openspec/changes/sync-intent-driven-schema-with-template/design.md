# Design

## Context

OpenSpec recognizes ADR review completion by the presence of `adr.md` in
the change directory. Repository-level ADRs carry decisions across changes.

## Goals / Non-Goals

Put the approval sequence in the packaged artifact instructions. Keep the
existing OpenSpec dependency graph and the repository's ADR file format.

## Decisions

- Invoke `architectural-decision-records` in design and ADR review. Follow
  supersession links from accepted records, including historical accepted
  records in a chain, so drafts leave the current commitments in force.
- Draft each qualifying decision in top-level `adr/`. Promote the draft
  after explicit user confirmation and write the change-local manifest
  after all qualifying decisions are accepted. This uses OpenSpec's
  existing file-based completion check.
- Write the manifest immediately for a review with no qualifying decisions.
  In the workflow diagram, show specs feeding tasks directly and design
  feeding tasks through ADR review.
- Add an **Optional presets** subsection under **Activate** in the schema
  README. Keep the direct `schema: intent-driven` example and link to the
  template guide for preset setup on OpenSpec 2.4.0 or later. The template
  repository owns the preset definitions.

## Risks / Trade-offs

- An early manifest would unlock tasks while approval is pending. Keep
  `adr.md` absent throughout the approval step and verify the transition
  using `openspec status`.
