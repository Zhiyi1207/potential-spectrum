# SPEC-content — framework, data, scoring, copy

Language of all user-facing text: Simplified Chinese. Code identifiers: English.

## 1. Framework (fixed)

| Layer | Source | Measured by | Used for |
|---|---|---|---|
| Interests | Holland RIASEC (R 实用型, I 研究型, A 艺术型, S 社会型, E 企业型, C 常规型) | `situ` + `pair` items | Archetype mix, hexagon chart |
| Style | Big Five, modeled on the TIPI structure (Gosling et al., 2003): 2 items per trait, 1 reversed. Neuroticism is reframed as **敏感度 `sens`** and is never described as a flaw. | `likert` items | Archetype mix, style bars |
| Drive | Work values (Super): `autonomy` 自主, `mastery` 精进, `impact` 影响, `security` 安稳, `recognition` 被看见 | `value` items | "驱动你的" line |

Tone principle (Savickas, career construction): potential is grown through experience, not a fixed gift. Copy describes tendencies and conditions, never destiny.

## 2. Archetypes (fixed keys, codes, traits)

`code` = [primary, secondary] Holland letters. `trait` = Big Five key, high pole.

| key | name | en | code | trait |
|---|---|---|---|---|
| lightweaver | 织光者 | Light-weaver | A, E | open |
| puzzler | 解谜者 | Puzzle-solver | I, R | open |
| artisan | 匠心者 | Craftsperson | R, C | consc |
| guide | 引路者 | Guide | S, A | agree |
| igniter | 点火者 | Igniter | E, S | extra |
| orderer | 筑序者 | Order-builder | C, E | consc |
| connector | 连接者 | Connector | S, E | agree |
| storyteller | 叙事者 | Storyteller | A, S | sens |
| strategist | 远见者 | Strategist | E, I | open |
| steward | 守望者 | Steward | S, C | consc |

Names and codes are final. You write all copy.

## 3. Data block

One `<script type="application/json" id="data">` in `index.html`. Display order = array order. Shape:

```jsonc
{
  "version": 2,
  "config": { "T": 0.06, "minShare": 12, "w": { "p": 0.45, "s": 0.30, "t": 0.25 }, "flat": 0.12 },
  "holland": [ { "key": "R", "name": "实用型", "desc": "…" } ],           // exactly R,I,A,S,E,C in this order
  "big5":    [ { "key": "open", "name": "开放性", "low": "…", "high": "…" } ], // open, consc, extra, agree, sens
  "values":  [ { "key": "autonomy", "name": "自主", "desc": "…" } ],       // 5, order as §1
  "archetypes": [ {
    "key": "lightweaver", "name": "织光者", "en": "Light-weaver",
    "code": ["A","E"], "trait": "open", "color": "#RRGGBB",
    "oneLine": "…", "basis": "…", "portrait": "…",
    "strengths": ["…","…","…"], "costs": ["…","…","…"],   // costs[i] is the price of strengths[i]
    "shine": ["领域 · 岗位", "…"],                          // exactly 5
    "nextStep": "…"
  } ],
  "pairs": { "guide|lightweaver": "…" },  // all 45 unordered pairs; key = the two keys sorted by String order, joined by "|"
  "questions": [
    { "id": "s01", "type": "situ",   "q": "…", "o": [ { "t": "…", "h": { "A": 2, "E": 1 } } ] },
    { "id": "p01", "type": "pair",   "q": "…", "o": [ { "t": "…", "h": { "I": 2 } }, { "t": "…", "h": { "E": 2 } } ] },
    { "id": "b01", "type": "likert", "q": "…", "trait": "open", "rev": false },
    { "id": "v01", "type": "value",  "q": "…", "o": [ { "t": "…", "v": "autonomy" } ] }
  ]
}
```

`config` ranges: `T` ∈ [0.03, 0.12], `minShare` ∈ [10, 15]. `w` and `flat` are fixed. Tune `T` only to pass the distribution checks.

## 4. Question rules

Total **34**: 14 `situ`, 6 `pair`, 10 `likert`, 4 `value`. About 7 minutes.

- **situ**: a concrete everyday or work scene, 4 options. Each option's `h` has exactly one key = 2 and at most one other key = 1. The four weight-2 keys in a question are distinct. Across all `situ` options, each Holland letter is the weight-2 key 8–11 times.
- **pair**: a forced choice between two equally attractive options. Each `h` is a single key = 2, the two keys differ. The 6 items cover 6 distinct letter pairs, including all three hexagon opposites R–S, I–E, A–C.
- **likert**: a first-person statement (e.g. "我常常……"). Exactly 2 per trait, one `rev: true`, one `rev: false`. Answers are index 0–4, labelled 完全不像我 / 不太像 / 说不清 / 比较像 / 非常像我.
- **value**: "如果只能选一个……" style, 4 options with distinct `v`. Each value appears 3 or 4 times across the 4 items.
- **Balance**: for each Holland letter, `Hmax` (sum over questions of the largest weight that letter can get in that question) is within ±15% of the mean `Hmax`.
- **Order**: interleave types; never more than 3 consecutive items of the same type. Open with a `situ` item.
- **No obvious right answer.** Every option in an item must be something a capable, likeable person would pick. No option may be lazy, rude, or self-sabotaging.
- Do not use workplace-only scenes for more than half the `situ` items. Students and non-office workers must be able to answer every item.

## 5. Scoring (implement exactly; `tools/check.mjs` compares against a reference)

Expose `function scoreAll(answers, data)` inside `/*LOGIC-START*/ … /*LOGIC-END*/`. It must be pure (no DOM, no globals). `answers[i]` is the chosen option index for `data.questions[i]`; for `likert` it is 0–4. Throw if `answers.length !== questions.length` or any answer is missing or out of range.

1. **Holland**: `raw[d]` = sum of `h[d]` of chosen `situ`/`pair` options. `H[d] = raw[d] / Hmax[d]` (0–1).
2. **Big Five**: item score `x = idx + 1`, or `6 − x` if `rev`. `B[t] = (mean of its two x − 1) / 4` (0–1).
3. **Values**: `V[v] = times chosen / times offered`. `topValue` = argmax; ties go to the earlier key in `data.values`.
4. **Affinity**: `a_k = w.p·H[p] + w.s·H[s] + w.t·B[trait]`.
5. **Shares**: `e_k = exp((a_k − max a) / T)`, `share_k = e_k / Σe`. Rank by share descending; ties go to the earlier archetype in `data.archetypes`.
6. **Selection**: take the top 3. Add the 4th if `100·share4 / (share1+…+share4) ≥ minShare`.
7. **Percent**: `100·share_i / Σselected`, then largest-remainder rounding to integers summing to exactly 100 (remainder ties → higher rank first).
8. **Flat**: `flat = max(H) − mean(H) < config.flat`.

Return `{ holland: {R…C}, big5: {open…sens}, values: {…}, topValue, mix: [{ key, pct }], flat }` with `mix` in rank order. Do not round `holland`/`big5`/`values`.

## 6. Copy rules

Lengths are counted in characters (`[...s].length`) and enforced by the check.

| Field | Length | Rule |
|---|---|---|
| `oneLine` | 12–28 | What this person does, not what they are. |
| `basis` | ≤ 30 | Framework line, e.g. `Holland A·E ｜ 开放性高`. |
| `portrait` | 120–200 | Second person. Contains at least two concrete behaviours in specific situations. |
| `strengths[i]` | 14–40 | An observable ability. |
| `costs[i]` | 14–40 | The real price of `strengths[i]`, with a situation. Must be something the person might genuinely dislike hearing. Disguised boasts ("太认真", "太善良", "要求太高") are rejected. |
| `shine[i]` | ≤ 20 | `领域 · 岗位`. Real job titles that appear in O*NET or 《中华人民共和国职业分类大典》 or are standard Chinese job-board titles. Mix of at least 2 distinct industries. |
| `nextStep` | 20–60 | One action doable within 7 days at little or no cost, starting with a verb. |
| `pairs` values | 50–100 | How the two tendencies work together **and** one tension between them. |
| `holland.desc`, `values.desc` | 15–40 | Neutral description. |
| `big5.low/high` | 4–12 | Both poles positively framed (e.g. 专注熟悉 / 爱尝新鲜). |
| `q` | ≤ 44 | — |
| option `t` | ≤ 32 | — |

Global rules:
- **Banned strings** (any field): 天赋异禀, 天才, 注定, 一定会, 必然, 完美, 万里挑一, 罕见, 极少数, 研究表明, 研究显示, 数据显示, 科学证明, 专家认为, 百分之, %.
- No statistics, no invented studies, and no claims of prediction accuracy.
- Encouragement is conditional: "如果……，你更可能……". Never promise outcomes.
- **Barnum test**: if a portrait still fits after you swap in another archetype's name, rewrite it until it doesn't.
- Every archetype must be equally dignified. None of them is the "best" result.
- Never mention gender, age, appearance, income, or mental-health conditions.

## 7. Fixed strings (use verbatim)

- Title: `潜能光谱`
- Tagline: `Potential Spectrum · 十种发光方式`
- Lede: `每个人身上都不止一种光。34 道题，从兴趣、性格和在意的东西三个角度，看看你身上哪几种潜能倾向更明亮，以及它们可能在哪里发光。`
- Disclaimer (result screen): `这是基于 Holland 职业兴趣理论与大五人格框架设计的自我探索工具，反映的是此刻的倾向，不是能力测评，也不构成心理或职业诊断。潜能会随经历生长，结果只是一个起点。`
- Flat-profile note (shown when `flat`): `你的兴趣分布比较均衡。这通常意味着你还在探索，或者能在不同环境里切换。下面的比例差距不大，可以把它们都当作候选方向。`
- The 小红书 notice lines and the `TIP` object stay exactly as in the current file.
