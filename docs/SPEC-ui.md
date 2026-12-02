# SPEC-ui — screens, glass system, behaviour

Target feel: iOS-style frosted glass. Quiet, soft, precise. Light and dark both first-class.

Keep: the four-screen structure (`s-intro`, `s-quiz`, `s-result`, `s-history`), the toast, the tip card logic (`renderTip`), and copying the result. **Remove** the confetti and the 8系 content.

## 1. Design tokens (CSS custom properties on `:root`)

| Token | Light | Dark |
|---|---|---|
| `--bg` | `#eef1f7` | `#0c0e14` |
| `--glass` | `rgba(255,255,255,.58)` | `rgba(32,34,44,.52)` |
| `--glass-strong` | `rgba(255,255,255,.78)` | `rgba(40,42,54,.72)` |
| `--edge` (1px border) | `rgba(255,255,255,.75)` | `rgba(255,255,255,.12)` |
| `--hi` (inset top highlight) | `inset 0 1px 0 rgba(255,255,255,.9)` | `inset 0 1px 0 rgba(255,255,255,.08)` |
| `--shadow` | `0 10px 40px rgba(30,40,80,.12)` | `0 10px 40px rgba(0,0,0,.45)` |
| `--txt` / `--dim` | `#151823` / `#5b6275` | `#eef1f8` / `#9aa3b8` |
| `--blur` | `saturate(180%) blur(28px)` | same |

- Radii: card 28px, control 16px, pill 999px. Spacing: 4px grid.
- Easing `--ease: cubic-bezier(.22,1,.36,1)`. Durations: 180ms (press), 320ms (state), 480ms (screen).
- Font: system stack already in the file. Sizes: 13 / 15 / 17 / 22 / 34 / 48px. Weight 400/600 only. `font-variant-numeric: tabular-nums` on every percentage.
- Theme switches via `prefers-color-scheme`. No manual toggle.
- Background: 3 slowly drifting, blurred colour fields (keep the existing orb mechanism, recolour for each theme). Glass needs colour behind it to read as glass.
- Archetype colours come from `data.archetypes[].color`. Pick 10 hues that are distinguishable from each other and keep ≥ 3:1 contrast against `--glass` in both themes when used as bar fills.

## 2. Glass rules

- Glass surface = `background: var(--glass); backdrop-filter: var(--blur); -webkit-backdrop-filter: var(--blur); border: 1px solid var(--edge); box-shadow: var(--hi), var(--shadow);`.
- `@supports not (backdrop-filter: blur(1px))` → use `--glass-strong` with no blur.
- **Performance**: at most 3 elements with `backdrop-filter` visible at once. Options, chips, and buttons inside a glass card use translucent fills, not their own blur.
- Press feedback: `transform: scale(.97)` for 180ms. Selected option: `--glass-strong` fill, 2px ring in the accent, check mark. Remove the old ripple.

## 3. Screens

**Intro**
- Title, tagline, lede (fixed strings), the notice lines, buttons 开始测试 / 过往结果, local-only fine print.
- Aside card: `34 道题 · 约 7 分钟`, `100% 本地完成`, `3 个维度：兴趣 · 性格 · 在意的东西`.
- **Archetype gallery**: a pill button `看看十种潜能倾向 ▾`, collapsed by default. Expanding reveals a grid (2 columns on mobile, 5 on ≥ 1024px) of 10 cards: colour dot, name, en, `oneLine`. Tapping a card expands it in place to show `basis` and the first 3 `shine` items; tapping again collapses it. Only one card is open at a time. Animate height with `grid-template-rows: 0fr → 1fr`.

**Quiz**
- Header: back button `← 上一题`, progress `12 / 34`, a thin progress bar. No section names.
- `situ`/`value`: 4 stacked options. `pair`: 2 large side-by-side options (stacked under 480px) with a small `二选一` hint. `likert`: 5 pill buttons in one row with the end labels 完全不像我 / 非常像我 under the ends; all 5 labels as `aria-label`.
- Selecting advances after 240ms. Going back shows the previous choice selected. Transition: content slides 16px and fades, direction-aware.

**Result** (in this order)
1. Mix: the 3–4 archetypes as a segmented horizontal bar in their colours plus a legend `name pct%`. Percentages count up once.
2. Headline `top1.name × top2.name`, then `pairs[key]`.
3. Flat note if `flat`.
4. `top1.portrait`.
5. **你可能会发光的地方**: `top1.shine` (5) + the first 2 of `top2.shine`, de-duplicated, as chips.
6. **这股力，和它的代价**: 3 rows, `strengths[i]` → `costs[i]` of top1.
7. **兴趣六边形**: inline SVG hexagon radar, vertices clockwise from top: R I A S E C, Chinese names as labels, polygon from `holland`.
8. **你的风格**: 5 bars from `low` to `high` with a marker at `big5[t]`. No numbers.
9. **驱动你的**: `topValue` name + desc.
10. **可以先试试**: `top1.nextStep`.
11. Disclaimer (fixed string).
- Side column (≥ 1024px) or below (mobile): tip card, buttons 复制结果文字 / 重新测一次 / 过往结果.

**History**: list of past results (time, top 3 names with pcts). Tap to reopen that result. 清空记录 asks for confirmation through a second tap within 3s ("再点一次确认"), then clears.

## 4. Data and storage

- Read content with `JSON.parse(document.getElementById('data').textContent)`.
- History key `potential-spectrum.history.v1`; store `{ ts, answers, version }`, newest first, max 20. Rebuild results by re-running `scoreAll`. Skip entries whose `version` differs. Never read or write `persona-demo.history.v1`.
- Copy text format:
  ```
  潜能光谱｜我的结果
  织光者 46% · 远见者 31% · 叙事者 23%
  <pairs text>
  可能发光的地方：<shine joined by 、>
  ```

## 5. Accessibility and quality

- Body text ≥ 4.5:1 contrast against the glass over the brightest part of the background, in both themes.
- Real `<button>` elements. Visible `:focus-visible` ring (2px accent, 2px offset). Likert is a `role="radiogroup"`.
- Keyboard: `1`–`5` (or `1`–`4`, `1`–`2`) selects the matching option; `Backspace` or `←` goes back.
- Progress has `aria-live="polite"`.
- Tap targets ≥ 44px. No horizontal scroll at 360px width. Respects `env(safe-area-inset-*)`.
- `prefers-reduced-motion`: no drifting background, no slide transitions, no count-up.
- No console errors or warnings. Works by opening the file directly (`file://`) in current Safari, Chrome, and Firefox.
- Escape all data strings before inserting into HTML, or use `textContent`.
