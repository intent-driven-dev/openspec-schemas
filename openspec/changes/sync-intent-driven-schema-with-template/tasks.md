# Tasks

## 1. ADR workflow

- [ ] 1.1 Update the design and ADR instructions. Verify the rendered instructions invoke the companion skill and require explicit acceptance before manifest creation.
- [ ] 1.2 Update the schema README. Compare its diagram with the schema dependencies and check the documented approval, supersession, and activation guidance, including the link to the template's preset guide.

## 2. Verification

- [ ] 2.1 In a disposable project, verify task readiness and manifest contents for no decision, a new decision, and a superseding decision before and after confirmation. Compare the prior ADR bytes.
- [ ] 2.2 Run `openspec schema validate intent-driven` and `openspec validate sync-intent-driven-schema-with-template --type change --strict`.
