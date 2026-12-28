# Change review — Mirror the approved context reduction article

Subject base: e575f8232881dbb8f22cb65321413f154203ec91
Review state: frozen
Reviewed content: sha256:19e76a96612db9f55556593f95890ded66788ad37c91bb30c3bf20df96bd45f6
Outcome: Rule 132 carries the approved article in the existing long-form rule format.
Affected rules: 91, 119 and 132.
Affected floors: secrets — unchanged; spend cap — unchanged; stop — unchanged; no duplicate sends — unchanged; durable intake — unchanged
Operator questions: Approve the final change on GitHub.
Suggested tier: critical
Declared tier: critical
Tier rationale: This changes the governing rule book.
Side effects: The register lists one more rule under Needs building. Runtime behavior stays the same.
Undo and recovery: Revert the table, article, history entry, pins and generated register together.
Multi-machine posture: Every reader of this revision gets the same article.
Layer below: The register generator includes the full article and the lifecycle test counts 124 rules.
Bug class: none
Bug evidence: none
Hook bypass: none
Convergence: none
<!-- Rule 102: record each mid-run engineering decision as a line: Decision: <id> | <what was decided, and why> | reported=<report that names the id> -->
Deferral: generated/conversion.json:1 | not-a-deferral=The generated register includes existing rule language.
Deferral: generated/register.json:1 | not-a-deferral=The generated register includes existing rule language.

Subject (15 paths): docs/01-the-rules.changelog.json, docs/01-the-rules.changelog.md, docs/01-the-rules.md, docs/rules/132-smaller-context-never-costs-coherence.md, generated/capabilities.json, generated/capabilities.md, generated/conversion.json, generated/coverage.md, generated/glossary.md, generated/register.json, generated/rules.md, generated/source.json, register-source/bootstrap-anchor.json, scripts/build-register.mjs, tests/e2e/register.test.ts

## Closing block

simplestRobustRoute: Reuse the rule file format already used for Rule 91.
80/20: The source matches the approved text. Historical replay verified the register shape. Live replay reports overdue Slack intake evidence.
VERDICT: Author submission. Independent review is pending.
