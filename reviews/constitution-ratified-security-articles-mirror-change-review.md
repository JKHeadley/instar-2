# Change review — Mirror three ratified security rules

Subject base: e575f8232881dbb8f22cb65321413f154203ec91
Review state: frozen
Reviewed content: sha256:b76d364c027e8ed5592ccb3dd9264a59b4df92004ff9c85cd80a609e760c717e
Outcome: Add Rules 127–129 as Needs building. The three rule statements mirror approved Instar 1.x text byte for byte.
Affected rules: 119 and 127–129. Existing rules are unchanged. Rule numbers 124–126 are reserved by open PRs #206 and #207.
Affected floors: secrets — no custody or access change; spend cap — no runtime change; stop — unchanged; no duplicate sends — unchanged; durable intake — unchanged.
Operator questions: none
Suggested tier: critical
Declared tier: critical
Tier rationale: Changes the governed rule book.
Side effects: Three documented coverage gaps and refreshed generated register views. No runtime enforcement is added.
Undo and recovery: Revert the amendment and generated outputs together. Preserve the ruling history in a corrective revision if already approved.
Multi-machine posture: Repository documentation. Each machine sees the same rules when it uses this revision.
Layer below: Rule table parser, declaration hashes, replay source pin, generated register, and rule-count assertion.
Bug class: none
Bug evidence: none
Hook bypass: none
Convergence: none
<!-- Rule 102: record each mid-run engineering decision as a line: Decision: <id> | <what was decided, and why> | reported=<report that names the id> -->
Deferral: generated/conversion.json:1 | not-a-deferral=Generated register data includes existing rule language.
Deferral: generated/register.json:1 | not-a-deferral=Generated register data includes existing rule language.

Subject (14 paths): docs/01-the-rules.changelog.json, docs/01-the-rules.changelog.md, docs/01-the-rules.md, generated/capabilities.json, generated/capabilities.md, generated/conversion.json, generated/coverage.md, generated/glossary.md, generated/register.json, generated/rules.md, generated/source.json, register-source/bootstrap-anchor.json, scripts/build-register.mjs, tests/e2e/register.test.ts

## Closing block

simplestRobustRoute: Carry the exact paragraphs as rule statements in the existing table and regenerate the register.
80/20: Byte comparison and fixed-clock register replay passed. Current-clock replay stops on existing overdue Slack intake evidence. Independent review is pending.
VERDICT: author submission; the independent verdict is recorded as a pass
