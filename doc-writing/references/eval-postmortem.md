# Evaluation reports & postmortems (评测报告 / 复盘)

## Lead with the verdict and its conditions

Start with the decision the reader needs: **Is it ready to ship / cut over?** If it is conditional, state the exact conditions (e.g. 「日签可直接切流；炒股需先收紧表格与非涨停日约束；端到端发帖需待上游开关就绪后验收」). Do not bury the verdict under test-process narration.

## Grade your evidence before writing it

Separate findings into distinct buckets so the reader knows what matters:
- **Verified regressions / real defects** (reproduced across runs, confirmed by inspecting output or rendering).
- **Improvements over baseline** (backed by same-input A/B data).
- **Pre-existing issues inherited from the old system** (e.g. external font links already present in the legacy prompt) — label them as inherited, not introduced by the migration.
- **Subjective / stylistic shifts** (e.g. tone change from model upgrade) — present side-by-side examples and ask for owner confirmation rather than declaring them bugs.
- **False positives from automated checks** — discard them or cover them in a single sentence (e.g. 「首轮扫描的 3 项格式类告警经人工复核均为误报，已排除」). Never paste raw scanner warnings as defects, and do not spend a chapter discussing how to fix scanner regexes unless the reader owns the scanner.

## Structure the evidence for scanning

Organize the body around **what is being evaluated** (e.g. 场景 A / 场景 B / 端到端链路), not around the internal evidence buckets above. Use the buckets to label severity and confidence *within* each topic:

- **Coverage & baseline table.** What inputs were run, how many rounds (multi-round runs matter for stability defects that single runs miss), and what real production artifacts served as the baseline.
- **Metrics comparison table.** Before vs after (or old vs new): success rate, latency, cost, output size, constraint compliance (e.g. table cell count, external links). Put each number in one authoritative table instead of repeating the full story in the summary, metrics, and findings.
- **Defects ordered by severity.** For each defect: what happened (concrete example with real numbers) → root cause → fix → re-test evidence. If a fix was applied and re-tested, show both the before and after rows.
- **Do not equate "fix applied" with "effect verified".** State the exact level at which a fix was verified. If a layout fix was checked only at the CSS-rule level (e.g. `nowrap` and `%` widths present in HTML), write 「CSS 约束已生效，待窄屏渲染复核」 — do not write 「无溢出」 unless a render/screenshot check actually passed. Keep unverified variants explicit (e.g. 「样式一已复测，样式二/三待确认」).
- **Untested boundaries & blockers.** Be explicit about what was *not* exercised end-to-end and why (e.g. downstream feature flag off, upstream approval pending). Never present node-level or unit-test success as end-to-end production readiness.

## Pitfalls to avoid

- Narrating the tools used to build the report page (Pillow, SVG, upload scripts) unless the report is about those tools.
- Glossing over inconsistent multi-run results; if R1 failed and R3 passed after a prompt change, show both so the reader trusts the multi-round method.
- Listing ten minor observations with the same visual weight as one launch-blocking defect.
