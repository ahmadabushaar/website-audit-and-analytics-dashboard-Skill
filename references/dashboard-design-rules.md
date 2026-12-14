# Dashboard Design Rules — Analytics & Admin Pages

Extracted and specialized from ui-ux-pro-max for analytics/admin dashboard pages.
Apply these rules when generating any Mode 1 or Mode 2 dashboard.

---

## 1. Chart Type Selection

| Data type | Best chart | Avoid |
|-----------|-----------|-------|
| Time series (sessions over time) | SVG line chart with gradient fill area | Bar chart for continuous data |
| Part-of-whole (traffic sources) | Donut/pie chart, max 5 segments | Pie with 10+ slices |
| Funnel drop-off (wizard steps) | Horizontal bar funnel with step labels + % | Vertical funnel on mobile |
| Ranking (top pages, top clicks) | Horizontal bar list with inline labels | Pie chart for rankings |
| Single KPI | Large number + trend arrow + sparkline | Full chart for single values |
| Score / health | SVG ring gauge (stroke-dashoffset) | Pie chart for single score |
| Comparison (mobile vs desktop) | Grouped bar or toggle view | Stacked bar for 2-item comparison |

**Never use color as the only differentiator** — add labels, patterns, or icons.

---

## 2. KPI Card Structure

Each KPI card must contain exactly:
```
┌──────────────────────────────┐
│  [Icon]  Label               │
│                              │
│  [Large Number]              │
│  [Trend: ↑ +12% vs last wk] │
└──────────────────────────────┘
```

Rules:
- Number font: tabular/monospaced digits (`font-variant-numeric: tabular-nums` or `font-feature-settings: "tnum"`)
- Minimum font size for the big number: 28px (never smaller)
- Trend: green (#22c55e) for positive, red (#ef4444) for negative — but ALSO use ↑/↓ arrows (not color alone)
- Icon: 20×20px, same color as card's accent; never emoji
- Label: 12–13px uppercase or medium-weight, muted color (not pure white)
- Cards in a row: 4 on desktop, 2 on tablet, 1-2 on mobile (use CSS grid, not flex)

---

## 3. Color Semantics for Data

| Meaning | Color | Hex | Usage |
|---------|-------|-----|-------|
| Primary metric | Blue | #2F93E4 | Sessions, main KPI line |
| Success / up | Green | #22c55e | Positive trend, goal met |
| Warning / neutral | Amber | #f59e0b | Bounce rate, partial |
| Danger / drop | Red | #ef4444 | Down trend, exit rate |
| Secondary metric | Purple | #a855f7 | Conversions |
| Tertiary / misc | Teal | #14b8a6 | New visitors, direct |

**Traffic source colors** (consistent across charts and tables):
- Google → #4285F4
- Facebook → #1877F2
- Instagram → #E1306C
- Direct → #6b7280

**Never use red/green as the ONLY distinction** — always pair with text, icon, or shape.

---

## 4. Glassmorphism Rules

Use glassmorphism for admin/analytics dashboards on dark backgrounds. Never on light backgrounds.

**Card specification:**
```css
background: rgba(17, 17, 17, 0.75);
backdrop-filter: blur(16px);
-webkit-backdrop-filter: blur(16px);
border: 1px solid rgba(255, 255, 255, 0.07);
border-radius: 16px; /* or match project's border radius */
```

**When to use glassmorphism:**
- Dark background (bg #000 or near-black) → use glassmorphism cards
- Light background → use flat cards with subtle shadow instead
- Never mix: if the project uses flat cards, keep flat; if glassmorphism, use throughout

**Elevated surfaces (modals, dropdowns):**
```css
background: rgba(30, 30, 30, 0.90);
backdrop-filter: blur(24px);
border: 1px solid rgba(255, 255, 255, 0.12);
```

---

## 5. Typography for Data Dashboards

| Element | Size | Weight | Notes |
|---------|------|--------|-------|
| Page title | 24–28px | 700 | Heading font |
| Section title | 16–18px | 600 | |
| Card label | 12–13px | 500 | Uppercase or muted |
| KPI number | 28–36px | 700 | Tabular nums |
| Table header | 12px | 600 | Uppercase, muted |
| Table cell | 14px | 400 | Regular |
| Tooltip | 12px | 400 | |
| Badge/tag | 11–12px | 600 | Uppercase |

**Arabic/RTL override:** Switch to Cairo font for Arabic text. Use `font-family: 'Cairo', sans-serif` on the root when `isRTL = true`. Never mix Poppins/Inter glyphs with Arabic text on the same line.

**Tabular numbers rule:** Any column with numbers that changes value (counters, percentages, durations) must use tabular figures to prevent layout shift. Apply `font-variant-numeric: tabular-nums` or Tailwind's `tabular-nums` class.

---

## 6. RTL Layout Rules

**Mandatory logical properties** — never directional properties:

| Instead of | Use |
|-----------|-----|
| `ml-*` / `mr-*` | `ms-*` / `me-*` |
| `pl-*` / `pr-*` | `ps-*` / `pe-*` |
| `text-left` / `text-right` | `text-start` / `text-end` |
| `left-*` / `right-*` (absolute) | `start-*` / `end-*` |
| `border-l` / `border-r` | `border-s` / `border-e` |
| `rounded-l-*` / `rounded-r-*` | `rounded-s-*` / `rounded-e-*` |

**Chart rendering in RTL:**
- SVG paths and `stroke-dashoffset` gauges are direction-neutral — no change needed
- CSS `conic-gradient` pie charts are direction-neutral — no change needed
- Bar chart bars grow from `start` edge — use `transform-origin: left` for LTR, `transform-origin: right` for RTL
- Table columns: reverse column order visually in RTL (use `dir="rtl"` on the table, not manual reversal)

**Toggle buttons (DE/AR or LTR/RTL):**
- Always position in the top-right corner in LTR mode
- In RTL mode it moves to top-left automatically if using `end-4` positioning
- Show flag or language code, not just text

---

## 7. Accessibility Requirements (CRITICAL)

These apply to ALL generated dashboards:

**Contrast:**
- Body text on dark bg: minimum 4.5:1 ratio (white on #111 = ~18:1 ✓)
- Muted text / labels: minimum 3:1 (avoid going below `text-gray-400` on dark)
- Chart elements: data bars/lines don't need 4.5:1 but must have labels/tooltips

**ARIA for charts:**
```jsx
<div role="img" aria-label="Sessions over time: 142 sessions this week, up 12% from last week">
  {/* chart SVG */}
</div>
```

**Tables:**
```jsx
<th scope="col">Page</th>
<th scope="col">Sessions</th>
```

**Keyboard navigation:**
- Date range buttons: focusable, `role="radio"` or `role="button"` with `aria-pressed`
- Accordion rows: `role="button"`, `aria-expanded`
- Modal/overlay: trap focus, `Escape` to close

**Focus rings:** Never remove. Use `focus-visible:ring-2 focus-visible:ring-blue-500` minimum.

---

## 8. Animation Rules

**Chart entrance (on mount):**
- Line chart: animate `stroke-dashoffset` from length → 0 over 800ms, ease-out
- Bar chart: animate `scaleY` from 0 → 1 with `transform-origin: bottom`, 400ms ease-out, stagger bars by 30ms
- KPI numbers: count-up animation, 600ms, ease-out
- Gauge ring: animate `stroke-dashoffset` over 1000ms, ease-out

**Micro-interactions:**
- Card hover: `translateY(-2px)`, 150ms ease-out — subtle, not distracting
- Button press: `scale(0.97)`, 100ms
- Tab/filter switch: fade + slide content (150ms)

**CSS only preferred** — no Framer Motion unless the project already uses it.
Use `transform` and `opacity` only — never animate `width`, `height`, `top`, or `left`.

**Respect reduced motion:**
```css
@media (prefers-reduced-motion: reduce) {
  * { animation-duration: 0.01ms !important; transition-duration: 0.01ms !important; }
}
```

---

## 9. Responsive Layout for Dashboards

**Breakpoints:**
| Breakpoint | Width | Layout |
|-----------|-------|--------|
| Mobile | < 768px | 1 column, stacked everything |
| Tablet | 768–1023px | 2 columns for KPIs, charts full width |
| Desktop | 1024px+ | 4-col KPI grid, 2-col chart row |

**KPI strip:**
```
Desktop: grid grid-cols-4 gap-4
Tablet:  grid grid-cols-2 gap-4
Mobile:  grid grid-cols-2 gap-3  (or grid-cols-1 for very narrow)
```

**Chart row (traffic sources + sessions over time):**
```
Desktop: grid grid-cols-2 gap-6
Mobile:  flex flex-col gap-4 (pie first, line chart second)
```

**Tables on mobile:** Use horizontal scroll container (`overflow-x-auto`) — never collapse table to cards.
Apply `min-w-[600px]` on the table itself inside the scroll container.

**Minimum touch target:** 44×44px for all interactive elements (filter buttons, date range tabs, accordion rows, the AI analysis button).

---

## 10. Loading States & Empty States

**Skeleton loading** (not spinners for dashboard sections):
```jsx
<div className="animate-pulse">
  <div className="h-8 w-24 bg-white/10 rounded mb-2" />
  <div className="h-32 bg-white/5 rounded" />
</div>
```

**Empty state** (when no data yet):
```
[Icon: BarChart2 or Activity — 48px, muted]
No data yet
Accept analytics cookies and browse the site to start tracking.
[Button: "Go to site →"]
```

**Error state:**
```
[Icon: AlertCircle — 48px, amber]
Could not load data
[Error message from API]
[Button: "Retry"]
```

**AI analysis loading:** Show animated dots `● ● ●` + "Analysiere Daten..." text — not a full skeleton (AI takes 5–15s so a spinner is fine here).

---

## Pre-Delivery Checklist

Before saving any generated dashboard file, verify:

- [ ] All text has adequate contrast (dark bg → white/light text ≥ 4.5:1)
- [ ] Numbers in tables and KPI cards use tabular-nums
- [ ] Charts have `role="img"` and `aria-label` with the data summary
- [ ] All interactive elements are ≥ 44×44px
- [ ] RTL layout uses logical CSS properties (`ms-`, `me-`, `ps-`, `pe-`, `text-start`, `text-end`)
- [ ] Arabic text uses Cairo font (not Poppins/Inter)
- [ ] Animations use only `transform` and `opacity`
- [ ] `@media (prefers-reduced-motion)` disables animations
- [ ] Tables have `overflow-x-auto` wrapper on mobile
- [ ] Empty state and error state are handled for every data section
- [ ] Login screen (if present) has visible focus rings on inputs
- [ ] No hardcoded `left-`/`right-` values — use `start-`/`end-`
