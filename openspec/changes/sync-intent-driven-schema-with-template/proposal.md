# Proposal

## Why

The packaged `intent-driven` schema needs the ADR review and approval workflow introduced in upstream template commit `1d57f2c`. Requiring approval before supersession protects accepted decisions while their replacements are under review.

## What Changes

- Use `architectural-decision-records` for design review and ADR drafting.
- Require explicit confirmation before accepting a new ADR or completing its review manifest.
- Document when supersession takes effect and show the parallel workflow branches.
- Document how OpenSpec 2.4.0 or later can select `intent-driven` through an optional preset. [Template setup guide](https://github.com/intent-driven-dev/intent-driven-template#optional-presets)

## Capabilities

### New Capabilities

### Modified Capabilities

- `intent-driven-schema-workflow` records the approval sequence, supersession rules, and post-apply validation.

## Impact

The `intent-driven` package and its workflow spec.
