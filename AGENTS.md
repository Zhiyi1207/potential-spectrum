# AGENTS.md — persona-test

You are the implementer. The specs in `docs/` are the design authority. Do not redesign; if a spec is impossible or contradictory, stop and report it instead of improvising.

## Goal
Rebuild `index.html` from a relationship-style "八系" quiz into **十种潜能倾向测试**: a 31-question test grounded in Holland RIASEC, the Big Five, and work values, with an iOS-style frosted-glass UI. The result is a gentle percentage mix of 3–4 archetypes, never a single label or a "potential score".

## Read in this order
1. `docs/SPEC-content.md` — framework, data schema, scoring algorithm, copy rules.
2. `docs/SPEC-ui.md` — screens, glass design tokens, motion, accessibility.
3. `docs/REVIEW.md` — acceptance gates. Your work is judged only against this.

## Hard rules
- Deliverable stays **one file**: `index.html` (+ existing `qr.png`). No frameworks, CDNs, web fonts, or network requests.
- All content lives in one `<script type="application/json" id="data">` block. All scoring lives between `/*LOGIC-START*/` and `/*LOGIC-END*/` as pure functions. `tools/check.mjs` depends on both.
- Implement the scoring algorithm exactly as specified. Do not tune anything except `config.T` and `config.minShare` within their allowed ranges.
- Keep verbatim: the three 小红书 notice lines, the `TIP` object, and `qr.png`.
- Do not edit `docs/` or `tools/check.mjs`. If a check looks wrong, report it.
- Do not delete files. Do not touch the old localStorage key `persona-demo.history.v1`.
- Use `python3.12` if you need Python. Remove any temporary files you create.

## Workflow (stop at each gate)
1. **Phase 1 — Content.** Write the `data` JSON and the logic block only. Leave the current UI working enough to run. Run `node tools/check.mjs` until it prints `PASS`. **Stop and submit for review** with the check output and REVIEW.md Gate 1 self-assessment.
2. **Phase 2 — UI.** After Gate 1 is approved, build the UI per `SPEC-ui.md`. Run the check again. **Stop and submit** with Gate 2 self-assessment and screenshots (375px light, 375px dark, 1280px light; intro with gallery open, a question, a result).
3. Fix review findings in place. Never start Phase 2 work during Phase 1.

## Report format (each submission)
- What changed (files, sections).
- `node tools/check.mjs` output, verbatim.
- Gate checklist with each item marked ✅ / ❌ and a one-line note for every ❌.
- Open questions or spec conflicts, if any.
