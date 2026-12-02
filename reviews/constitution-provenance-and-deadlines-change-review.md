# Change review — Mirror two ratified articles

Subject base: e575f8232881dbb8f22cb65321413f154203ec91
Review state: frozen
Reviewed content: sha256:d41659b3e83be7a2f0204b7bf005227003fe18dce307f392602415fe1360203f
Outcome: Add Rules 130 and 131 as Needs building. Both statements match their ratified source.
Affected rules: 119, 130 and 131. Numbers 124 through 129 are reserved by open changes.
Affected floors: secrets — unchanged; spend cap — unchanged; stop — unchanged; no duplicate sends — unchanged; durable intake — unchanged.
Operator questions: none
Suggested tier: critical
Declared tier: critical
Tier rationale: Amends the governed rule book.
Side effects: Adds two documented coverage gaps and refreshes the generated register.
Undo and recovery: Revert the rules and generated artifacts together. Preserve the ratification record.
Multi-machine posture: All machines reading this revision receive the same rule text.
Layer below: Rule table, declaration hashes, generated outputs and rule-count assertion.
Bug class: none
Bug evidence: none
Hook bypass: none
Convergence: none
<!-- Rule 102: record each mid-run engineering decision as a line: Decision: <id> | <what was decided, and why> | reported=<report that names the id> -->
Deferral: generated/conversion.json:1 | not-a-deferral=Generated register data includes existing deferred rule language.
Deferral: generated/register.json:1 | not-a-deferral=Generated register data includes existing deferred rule language.

Subject (14 paths): docs/01-the-rules.changelog.json, docs/01-the-rules.changelog.md, docs/01-the-rules.md, generated/capabilities.json, generated/capabilities.md, generated/conversion.json, generated/coverage.md, generated/glossary.md, generated/register.json, generated/rules.md, generated/source.json, register-source/bootstrap-anchor.json, scripts/build-register.mjs, tests/e2e/register.test.ts

## Closing block

simplestRobustRoute: Use the existing rule table and regenerate the register from the committed source.
80/20: Exact-text comparison and fixed-clock register checks passed. Current-clock replay still depends on live Slack trial evidence.
VERDICT: author submission; the independent verdict is recorded as a pass
