# Dashboard UI Guide

This file specifies every section of the analysis dashboard, with design rationale and
HTML/TSX templates you can adapt to any brand.

---

## Design Philosophy

**Reference products to match in quality:** Vercel Analytics, GTmetrix, Linear's status pages,
Semrush's site audit dashboard.

**Key visual principles:**
- Data is the hero — no decorative fluff
- Scores are scannable at a glance (big numbers, color-coded)
- Negative findings (cons, failures) never feel overwhelming — pair every problem with its fix
- Charts are purposeful, not decorative
- The page works at 375px (mobile) and 1440px (desktop)
- RTL-safe: all layout uses logical properties (`start`/`end`) or explicit RTL overrides

---

## Section 1 — Page Header

Shows who this report belongs to and when it was made.

```html
<header class="analysis-header">
  <div class="header-brand">
    <!-- Site favicon or logo if available -->
    <img src="/favicon.ico" alt="" class="site-favicon" onerror="this.style.display='none'" />
    <div>
      <h1 class="site-name">Example Elektro GmbH</h1>
      <p class="site-url">example-elektro.de</p>
    </div>
  </div>
  <div class="header-meta">
    <span class="meta-badge">Analyzed: May 15, 2026</span>
    <span class="meta-badge">React + Tailwind</span>
    <span class="meta-badge">Dark Theme</span>
  </div>
</header>
```

**Design:** Low height, left-aligned brand info, right-aligned meta badges.
Background = card surface color (slightly lighter than page background).

---

## Section 2 — Overall Score

The most important visual on the page. Large, centered, impossible to miss.

### Score Ring (SVG-based, no library needed)

```html
<section class="overall-score-section">
  <div class="score-ring-container">
    <svg viewBox="0 0 120 120" class="score-ring" aria-label="Overall score: 78">
      <!-- Background track -->
      <circle cx="60" cy="60" r="50" fill="none" stroke="var(--border)" stroke-width="10" />
      <!-- Score arc — stroke-dashoffset animates from 314 to (314 - 314 * score/100) -->
      <circle
        cx="60" cy="60" r="50"
        fill="none"
        stroke="var(--primary)"
        stroke-width="10"
        stroke-linecap="round"
        stroke-dasharray="314"
        stroke-dashoffset="69"  <!-- 314 * (1 - 0.78) -->
        transform="rotate(-90 60 60)"
        class="score-arc"
      />
    </svg>
    <div class="score-inner">
      <span class="score-number">78</span>
      <span class="score-grade">B</span>
    </div>
  </div>
  <div class="score-label">
    <h2>Overall Health Score</h2>
    <p>Above average — 3 critical issues found</p>
  </div>
</section>
```

**CSS animation (add to stylesheet):**
```css
.score-arc {
  transition: stroke-dashoffset 1.2s cubic-bezier(0.4, 0, 0.2, 1);
}
/* On page load, set initial dashoffset to 314 via JS, then transition to real value */
```

**Grade + Color mapping:**
```
90–100 → A+, --color-success (green)
80–89  → A,  --color-success (green)
70–79  → B,  --primary (brand blue)
60–69  → C,  --color-warning (yellow/amber)
40–59  → D,  --color-caution (orange)
0–39   → F,  --destructive (red)
```

---

## Section 3 — Category Score Cards (8 cards)

A responsive grid showing all 8 dimension scores at once.

```html
<section class="categories-grid">
  <!-- Repeat for each of 8 categories -->
  <div class="category-card" data-score="91">
    <div class="category-header">
      <span class="category-icon">🔍</span>  <!-- or SVG icon -->
      <span class="category-name">SEO</span>
      <span class="category-score score-high">91</span>
    </div>
    <div class="score-bar">
      <div class="score-bar-fill" style="width: 91%; background: var(--color-success)"></div>
    </div>
    <p class="category-summary">All meta tags present</p>
  </div>
</section>
```

**Grid layout:**
- Desktop (≥ 1024px): 4 columns
- Tablet (≥ 640px): 2 columns
- Mobile: 2 columns (compact)

**Icons per category (use SVG inline or emoji as fallback):**
| Category | Icon | Color when high |
|----------|------|-----------------|
| Performance | ⚡ | Green |
| SEO | 🔍 | Green |
| Accessibility | ♿ | Green |
| Security | 🔒 | Green |
| Content | 📝 | Green |
| UX & Design | 🎨 | Green |
| Technical | ⚙️ | Green |
| Social Media | 📱 | Green |

**Score color classes:**
```css
.score-high   { color: var(--color-success, #22c55e); }   /* ≥ 80 */
.score-medium { color: var(--color-warning, #f59e0b); }   /* 60–79 */
.score-low    { color: var(--destructive,  #ef4444); }    /* < 60 */
```

---

## Section 4 — Pros & Cons

Two columns, icon-prefixed lists. Keep it concise (max 6 items each).

```html
<section class="pros-cons-section">
  <div class="pros-column">
    <h3 class="pros-heading">
      <span class="check-icon">✓</span> Strengths
    </h3>
    <ul class="pros-list">
      <li>HTTPS enabled with valid SSL certificate</li>
      <li>Core Web Vitals: LCP 1.8s — excellent</li>
      <li>All images have descriptive alt text</li>
    </ul>
  </div>
  <div class="cons-column">
    <h3 class="cons-heading">
      <span class="x-icon">✕</span> Issues Found
    </h3>
    <ul class="cons-list">
      <li>Missing Content-Security-Policy header</li>
      <li>3 pages lack meta descriptions</li>
      <li>CLS score 0.18 — exceeds 0.1 threshold</li>
    </ul>
  </div>
</section>
```

**Design:** Pros column has a subtle green left border. Cons column has a subtle red/orange left border.
Never more than 6 items in either list — curate the most impactful ones.

---

## Section 5 — Detailed Breakdown (Accordion)

One accordion item per category. Closed by default, expandable.

```html
<section class="detailed-breakdown">
  <h2 class="section-title">Detailed Analysis</h2>
  
  <!-- Accordion item -->
  <details class="breakdown-item">
    <summary class="breakdown-summary">
      <span class="breakdown-category-name">⚡ Performance</span>
      <span class="breakdown-score score-medium">78</span>
      <span class="breakdown-chevron">▼</span>
    </summary>
    <div class="breakdown-content">
      <!-- Metric rows -->
      <div class="metric-row metric-pass">
        <span class="metric-status">✓</span>
        <span class="metric-name">LCP (Largest Contentful Paint)</span>
        <span class="metric-value">1.8s</span>
        <span class="metric-threshold">Good (< 2.5s)</span>
      </div>
      <div class="metric-row metric-fail">
        <span class="metric-status">✕</span>
        <span class="metric-name">CLS (Cumulative Layout Shift)</span>
        <span class="metric-value">0.18</span>
        <span class="metric-threshold">Poor (> 0.1)</span>
      </div>
      <!-- ... more metrics -->
    </div>
  </details>
</section>
```

**Metric row colors:**
- Pass (`metric-pass`): green icon + normal text
- Fail (`metric-fail`): red icon + text, subtle red background tint
- Warning: yellow icon, no background

---

## Section 6 — Priority Recommendations

The most action-oriented section. Sorted: High Impact + Easy first.

```html
<section class="recommendations-section">
  <h2 class="section-title">
    Priority Recommendations
    <span class="rec-count-badge">7 actions</span>
  </h2>
  
  <!-- Recommendation card -->
  <div class="rec-card">
    <div class="rec-header">
      <span class="rec-number">01</span>
      <div class="rec-badges">
        <span class="impact-badge impact-high">High Impact</span>
        <span class="effort-badge effort-easy">Easy Fix</span>
        <span class="category-badge">SEO</span>
      </div>
    </div>
    <h4 class="rec-title">Add meta descriptions to 3 missing pages</h4>
    <p class="rec-description">
      Pages "About", "Services", and "Contact" are missing <code>meta description</code> tags.
      Google displays these in search results — they directly affect click-through rate.
    </p>
    <div class="rec-code">
      <code>&lt;meta name="description" content="Your 50–160 char description here" /&gt;</code>
    </div>
  </div>
</section>
```

**Badge colors:**
```css
/* Impact */
.impact-high   { background: #dc2626; color: white; }
.impact-medium { background: #d97706; color: white; }
.impact-low    { background: #6b7280; color: white; }

/* Effort */
.effort-easy   { background: #16a34a; color: white; }
.effort-medium { background: #2563eb; color: white; }
.effort-hard   { background: #7c3aed; color: white; }
```

---

## Section 7 — Report Footer

```html
<footer class="report-footer">
  <p>Analyzed by Claude Code • <time datetime="2026-05-15">May 15, 2026</time></p>
  <p class="footer-note">
    Scores based on Google Lighthouse, WCAG 2.2, and static code analysis.
    Re-run after deploying fixes for updated scores.
  </p>
</footer>
```

---

## React/TSX Component Structure

For React projects, structure the file as:

```typescript
// src/pages/AnalysisDashboard.tsx
import { useState } from 'react'

// Define the data shape inline (no external imports needed)
interface AnalysisData {
  siteName: string
  siteUrl: string
  analyzedAt: string
  overallScore: number
  categories: CategoryScore[]
  pros: string[]
  cons: string[]
  recommendations: Recommendation[]
}

// Hardcode the analysis results as a constant (generated at build time by Claude)
const ANALYSIS_DATA: AnalysisData = {
  siteName: "...",
  overallScore: 78,
  categories: [...],
  // ...
}

export default function AnalysisDashboard() {
  return (
    <main className="min-h-screen bg-background text-foreground">
      {/* Each section as a component or inline JSX */}
    </main>
  )
}
```

**For Tailwind projects**, use Tailwind classes matching the project's existing patterns.
**For plain HTML**, use `<style>` block with CSS variables from the brand.
**No external chart libraries required** — use SVG for the ring, CSS for score bars.

---

## Responsive Breakpoints

Match whatever breakpoints the project already uses. For Tailwind:
- Mobile first: default styles
- `sm:` = 640px
- `md:` = 768px
- `lg:` = 1024px
- `xl:` = 1280px

For plain CSS:
```css
@media (min-width: 640px) { .categories-grid { grid-template-columns: repeat(2, 1fr); } }
@media (min-width: 1024px) { .categories-grid { grid-template-columns: repeat(4, 1fr); } }
```

---

## Dark Theme Defaults

Most of the user's projects use dark themes. Default CSS variable names to use:
```css
/* Map to whatever the project actually calls these */
--bg-page:    var(--background,    #000000)
--bg-card:    var(--card,          #111111)
--text-main:  var(--foreground,    #ffffff)
--text-muted: var(--muted-foreground, #aaaaaa)
--border:     var(--border,        #333333)
--primary:    var(--primary,       #3b9ee8)

/* Add these if not in project */
--color-success: #22c55e
--color-warning: #f59e0b
--color-caution: #f97316
```

---

## Animation Guidelines

Keep animations purposeful and subtle:
- Score ring fills on page load: `transition: stroke-dashoffset 1.2s ease`
- Score bars fill on page load: `transition: width 0.8s ease`
- Cards fade in: `animation: fade-in 0.3s ease forwards`
- Accordion opens with height: `transition: height 0.2s ease`

---

---

# Mode 2 — Behavior Analytics Dashboard (Sections 8–12)

These sections are used when building the live behavior tracking dashboard.
They connect to real Supabase data via `/api/analytics/data`.

The full page layout:
```
[DATE RANGE TABS]
[Section 8: KPI Strip]
[Section 9: Traffic Sources | Sessions Over Time]
[Section 10: Top Pages Table]
[Section 11: Service Funnel + Top Clicks + Conversions by Source]
[Section 12: AI Analysis Panel]
```

---

## Section 8 — KPI Strip

Four prominent numbers at the top: the first thing the site owner reads.

```tsx
// fetch from GET /api/analytics/data?range=7d
// response shape: { sessions, unique_visitors, conv_rate, avg_duration_sec, ... }

function KPIStrip({ data }: { data: DashboardData }) {
  const kpis = [
    {
      label: 'Sessions',
      value: data.sessions.toLocaleString(),
      icon: '👤',
      trend: data.sessions_trend,   // +12% vs previous period
    },
    {
      label: 'Unique Visitors',
      value: data.unique_visitors.toLocaleString(),
      icon: '🆔',
      trend: data.visitors_trend,
    },
    {
      label: 'Conversion Rate',
      value: `${data.conv_rate.toFixed(1)}%`,
      icon: '🎯',
      trend: data.conv_rate_trend,
    },
    {
      label: 'Avg. Duration',
      value: formatDuration(data.avg_duration_sec),  // "2m 14s"
      icon: '⏱',
      trend: data.duration_trend,
    },
  ]

  return (
    <div className="grid grid-cols-2 md:grid-cols-4 gap-4 mb-6">
      {kpis.map(kpi => (
        <div key={kpi.label} className="bg-card border border-border rounded-xl p-5">
          <div className="text-2xl mb-1">{kpi.icon}</div>
          <div className="text-3xl font-bold text-foreground">{kpi.value}</div>
          <div className="text-sm text-muted-foreground mt-1">{kpi.label}</div>
          {kpi.trend && (
            <div className={`text-xs mt-2 font-medium ${
              kpi.trend > 0 ? 'text-green-500' : 'text-red-400'
            }`}>
              {kpi.trend > 0 ? '↑' : '↓'} {Math.abs(kpi.trend)}% vs last period
            </div>
          )}
        </div>
      ))}
    </div>
  )
}
```

**Date range tabs** go above the KPI strip:

```tsx
const RANGES = ['7d', '30d', '90d'] as const

function DateRangeTabs({ value, onChange }: { value: string; onChange: (v: string) => void }) {
  return (
    <div className="flex gap-1 bg-card border border-border rounded-lg p-1 w-fit mb-6">
      {RANGES.map(r => (
        <button
          key={r}
          onClick={() => onChange(r)}
          className={`px-4 py-1.5 rounded-md text-sm font-medium transition-colors ${
            value === r
              ? 'bg-primary text-primary-foreground'
              : 'text-muted-foreground hover:text-foreground'
          }`}
        >
          {r === '7d' ? 'Last 7 days' : r === '30d' ? 'Last 30 days' : 'Last 90 days'}
        </button>
      ))}
    </div>
  )
}
```

---

## Section 9 — Traffic Sources + Sessions Over Time

Two charts side by side. On mobile they stack.

### Traffic Sources Pie (left — 40% width)

No charting library needed — CSS-only pie using conic-gradient:

```tsx
const SOURCE_COLORS: Record<string, string> = {
  google:    '#4285F4',
  facebook:  '#1877F2',
  instagram: '#E1306C',
  direct:    '#6B7280',
  linkedin:  '#0077B5',
  twitter:   '#1DA1F2',
  tiktok:    '#69C9D0',
  referral:  '#8B5CF6',
}

function TrafficSourcesPie({ sources }: { sources: SourceData[] }) {
  // sources: [{ source: 'google', sessions: 120, pct: 48 }, ...]
  let cumulative = 0
  const gradient = sources.map(s => {
    const from = cumulative
    cumulative += s.pct
    return `${SOURCE_COLORS[s.source] ?? '#999'} ${from}% ${cumulative}%`
  }).join(', ')

  return (
    <div className="bg-card border border-border rounded-xl p-5">
      <h3 className="font-semibold text-foreground mb-4">Traffic Sources</h3>
      <div className="flex items-center gap-6">
        <div
          className="w-32 h-32 rounded-full flex-shrink-0"
          style={{ background: `conic-gradient(${gradient})` }}
          role="img"
          aria-label="Traffic sources pie chart"
        />
        <ul className="space-y-2 text-sm">
          {sources.map(s => (
            <li key={s.source} className="flex items-center gap-2">
              <span
                className="w-3 h-3 rounded-full flex-shrink-0"
                style={{ background: SOURCE_COLORS[s.source] ?? '#999' }}
              />
              <span className="text-foreground capitalize">{s.source}</span>
              <span className="text-muted-foreground ml-auto">{s.sessions} ({s.pct}%)</span>
            </li>
          ))}
        </ul>
      </div>
    </div>
  )
}
```

### Sessions Over Time Line Chart (right — 60% width)

Use a simple SVG sparkline for zero-dependency charts:

```tsx
function SessionsLineChart({ points }: { points: { date: string; sessions: number }[] }) {
  const max = Math.max(...points.map(p => p.sessions), 1)
  const W = 400, H = 100, PAD = 8

  const coords = points.map((p, i) => {
    const x = PAD + (i / (points.length - 1)) * (W - PAD * 2)
    const y = H - PAD - ((p.sessions / max) * (H - PAD * 2))
    return `${x},${y}`
  }).join(' ')

  return (
    <div className="bg-card border border-border rounded-xl p-5">
      <h3 className="font-semibold text-foreground mb-4">Sessions Over Time</h3>
      <svg viewBox={`0 0 ${W} ${H}`} className="w-full" aria-label="Sessions over time">
        {/* Grid lines */}
        {[0.25, 0.5, 0.75].map(t => (
          <line
            key={t}
            x1={PAD} x2={W - PAD}
            y1={PAD + (1 - t) * (H - PAD * 2)}
            y2={PAD + (1 - t) * (H - PAD * 2)}
            stroke="var(--border)" strokeWidth="1"
          />
        ))}
        {/* Area fill */}
        <polyline
          points={`${PAD},${H - PAD} ${coords} ${W - PAD},${H - PAD}`}
          fill="var(--primary)" fillOpacity="0.15" stroke="none"
        />
        {/* Line */}
        <polyline
          points={coords}
          fill="none"
          stroke="var(--primary)"
          strokeWidth="2"
          strokeLinejoin="round"
        />
        {/* Dots */}
        {coords.split(' ').map((c, i) => {
          const [x, y] = c.split(',')
          return <circle key={i} cx={x} cy={y} r="3" fill="var(--primary)" />
        })}
      </svg>
      {/* X-axis labels: first, middle, last */}
      <div className="flex justify-between text-xs text-muted-foreground mt-1">
        <span>{points[0]?.date}</span>
        <span>{points[Math.floor(points.length / 2)]?.date}</span>
        <span>{points[points.length - 1]?.date}</span>
      </div>
    </div>
  )
}
```

**Layout wrapper:**

```tsx
<div className="grid grid-cols-1 md:grid-cols-5 gap-4 mb-4">
  <div className="md:col-span-2">
    <TrafficSourcesPie sources={data.sources} />
  </div>
  <div className="md:col-span-3">
    <SessionsLineChart points={data.sessions_over_time} />
  </div>
</div>
```

---

## Section 10 — Top Pages Table

Shows which pages get the most attention and where users leave.

```tsx
function TopPagesTable({ pages }: { pages: PageStat[] }) {
  // pages: [{ page, pageviews, avg_scroll_pct, bounce_rate, exits }]
  return (
    <div className="bg-card border border-border rounded-xl p-5 mb-4">
      <h3 className="font-semibold text-foreground mb-4">Top Pages</h3>
      <div className="overflow-x-auto">
        <table className="w-full text-sm">
          <thead>
            <tr className="text-muted-foreground border-b border-border">
              <th className="text-left pb-2 font-medium">Page</th>
              <th className="text-right pb-2 font-medium">Views</th>
              <th className="text-right pb-2 font-medium">Avg Scroll</th>
              <th className="text-right pb-2 font-medium">Bounce</th>
              <th className="text-right pb-2 font-medium">Exits</th>
            </tr>
          </thead>
          <tbody>
            {pages.map(p => (
              <tr key={p.page} className="border-b border-border/50 hover:bg-muted/30">
                <td className="py-2.5 font-mono text-xs text-foreground truncate max-w-[200px]">
                  {p.page}
                </td>
                <td className="py-2.5 text-right text-foreground">{p.pageviews}</td>
                <td className="py-2.5 text-right">
                  <span className={p.avg_scroll_pct >= 50 ? 'text-green-500' : 'text-yellow-500'}>
                    {p.avg_scroll_pct}%
                  </span>
                </td>
                <td className="py-2.5 text-right">
                  <span className={p.bounce_rate <= 40 ? 'text-green-500' : p.bounce_rate <= 65 ? 'text-yellow-500' : 'text-red-400'}>
                    {p.bounce_rate}%
                  </span>
                </td>
                <td className="py-2.5 text-right text-muted-foreground">{p.exits}</td>
              </tr>
            ))}
          </tbody>
        </table>
      </div>
    </div>
  )
}
```

---

## Section 11 — Funnel, Top Clicks, and Conversions

Three subsections in a row (or stacked on mobile).

### 11a — Service Funnel (drop-off visualization)

```tsx
function ServiceFunnel({ steps }: { steps: FunnelStep[] }) {
  // steps: [{ step_name, step_number, sessions, pct_of_first }]
  const first = steps[0]?.sessions ?? 1

  return (
    <div className="bg-card border border-border rounded-xl p-5">
      <h3 className="font-semibold text-foreground mb-4">Service Funnel</h3>
      {steps.length === 0 ? (
        <p className="text-sm text-muted-foreground">No funnel data yet. Add trackStep() to your wizard.</p>
      ) : (
        <div className="space-y-2">
          {steps.map((step, i) => {
            const pct = Math.round((step.sessions / first) * 100)
            const drop = i > 0 ? Math.round(((steps[i-1].sessions - step.sessions) / steps[i-1].sessions) * 100) : 0
            return (
              <div key={step.step_name}>
                <div className="flex justify-between text-sm mb-1">
                  <span className="text-foreground">
                    {step.step_number}. {step.step_name}
                  </span>
                  <span className="text-muted-foreground">
                    {step.sessions} ({pct}%)
                    {drop > 0 && <span className="text-red-400 ml-2">−{drop}%</span>}
                  </span>
                </div>
                <div className="h-6 bg-muted rounded overflow-hidden">
                  <div
                    className="h-full rounded transition-all duration-700"
                    style={{
                      width: `${pct}%`,
                      background: pct >= 70 ? 'var(--primary)' : pct >= 40 ? '#f59e0b' : '#ef4444',
                    }}
                  />
                </div>
              </div>
            )
          })}
        </div>
      )}
    </div>
  )
}
```

### 11b — Top Click Events

```tsx
function TopClickEvents({ clicks }: { clicks: ClickStat[] }) {
  // clicks: [{ element, page, count }]
  return (
    <div className="bg-card border border-border rounded-xl p-5">
      <h3 className="font-semibold text-foreground mb-4">Top Clicks</h3>
      <ul className="space-y-2">
        {clicks.slice(0, 8).map((c, i) => (
          <li key={i} className="flex items-center gap-3 text-sm">
            <span className="w-6 h-6 rounded-full bg-muted text-muted-foreground flex items-center justify-center text-xs font-bold flex-shrink-0">
              {i + 1}
            </span>
            <div className="flex-1 min-w-0">
              <div className="text-foreground truncate">{c.element}</div>
              <div className="text-xs text-muted-foreground truncate">{c.page}</div>
            </div>
            <span className="font-semibold text-foreground">{c.count}</span>
          </li>
        ))}
      </ul>
    </div>
  )
}
```

### 11c — Conversions by Source

```tsx
function ConversionsBySource({ conversions }: { conversions: ConversionStat[] }) {
  // conversions: [{ source, count, pct_of_total }]
  const max = Math.max(...conversions.map(c => c.count), 1)

  return (
    <div className="bg-card border border-border rounded-xl p-5">
      <h3 className="font-semibold text-foreground mb-4">Conversions by Source</h3>
      {conversions.length === 0 ? (
        <p className="text-sm text-muted-foreground">No conversions recorded yet.</p>
      ) : (
        <div className="space-y-3">
          {conversions.map(c => (
            <div key={c.source}>
              <div className="flex justify-between text-sm mb-1">
                <span className="text-foreground capitalize flex items-center gap-2">
                  <span
                    className="w-2.5 h-2.5 rounded-full inline-block"
                    style={{ background: SOURCE_COLORS[c.source] ?? '#999' }}
                  />
                  {c.source}
                </span>
                <span className="font-semibold text-foreground">{c.count}</span>
              </div>
              <div className="h-2 bg-muted rounded overflow-hidden">
                <div
                  className="h-full rounded"
                  style={{
                    width: `${(c.count / max) * 100}%`,
                    background: SOURCE_COLORS[c.source] ?? 'var(--primary)',
                    transition: 'width 0.8s ease',
                  }}
                />
              </div>
            </div>
          ))}
        </div>
      )}
    </div>
  )
}
```

**Section 11 layout wrapper:**

```tsx
<div className="grid grid-cols-1 md:grid-cols-3 gap-4 mb-4">
  <ServiceFunnel steps={data.funnel} />
  <TopClickEvents clicks={data.top_clicks} />
  <ConversionsBySource conversions={data.conversions_by_source} />
</div>
```

---

## Section 12 — AI Analysis Panel

The most valuable section. Shows Claude's interpretation of the behavior data.

```tsx
function AIAnalysisPanel() {
  const [analysis, setAnalysis] = useState<string | null>(null)
  const [loading, setLoading] = useState(false)
  const [error, setError] = useState<string | null>(null)

  async function runAnalysis() {
    setLoading(true)
    setError(null)
    try {
      const res = await fetch('/api/analytics/ai', { method: 'POST' })
      if (!res.ok) throw new Error('Analysis failed')
      const json = await res.json()
      setAnalysis(json.analysis)
    } catch (e) {
      setError('Could not load analysis. Check your API key and try again.')
    } finally {
      setLoading(false)
    }
  }

  return (
    <div className="bg-card border border-border rounded-xl p-6">
      {/* Header */}
      <div className="flex items-center justify-between mb-4">
        <div className="flex items-center gap-3">
          <div className="w-8 h-8 rounded-lg bg-primary/20 flex items-center justify-center text-primary text-lg">
            🤖
          </div>
          <div>
            <h3 className="font-semibold text-foreground">AI Behavior Analysis</h3>
            <p className="text-xs text-muted-foreground">Powered by Claude</p>
          </div>
        </div>
        <button
          onClick={runAnalysis}
          disabled={loading}
          className="px-4 py-2 bg-primary text-primary-foreground rounded-lg text-sm font-medium
                     hover:opacity-90 disabled:opacity-50 disabled:cursor-not-allowed transition-opacity"
        >
          {loading ? (
            <span className="flex items-center gap-2">
              <span className="w-3 h-3 border-2 border-current border-t-transparent rounded-full animate-spin" />
              Analyzing…
            </span>
          ) : (
            '✦ Analyze Behavior'
          )}
        </button>
      </div>

      {/* Empty state */}
      {!analysis && !loading && !error && (
        <div className="text-center py-8 text-muted-foreground">
          <div className="text-3xl mb-2">📊</div>
          <p className="text-sm">Click "Analyze Behavior" to get AI insights about your visitors.</p>
          <p className="text-xs mt-1 opacity-70">Uses last 30 days of session and event data.</p>
        </div>
      )}

      {/* Error state */}
      {error && (
        <div className="rounded-lg bg-red-500/10 border border-red-500/20 p-4 text-sm text-red-400">
          {error}
        </div>
      )}

      {/* Analysis result */}
      {analysis && (
        <div className="prose prose-sm prose-invert max-w-none">
          {/* Render as formatted text — Claude returns markdown */}
          <div
            className="text-sm text-foreground leading-relaxed whitespace-pre-wrap"
            dangerouslySetInnerHTML={{ __html: markdownToHtml(analysis) }}
          />
        </div>
      )}
    </div>
  )
}
```

**Simple `markdownToHtml` helper** (no library needed):

```tsx
function markdownToHtml(md: string): string {
  return md
    .replace(/^### (.+)$/gm, '<h4 class="font-semibold text-foreground mt-4 mb-2">$1</h4>')
    .replace(/^## (.+)$/gm, '<h3 class="font-semibold text-foreground mt-5 mb-2">$1</h3>')
    .replace(/\*\*(.+?)\*\*/g, '<strong>$1</strong>')
    .replace(/^- (.+)$/gm, '<li class="ml-4 list-disc">$1</li>')
    .replace(/\n\n/g, '<br /><br />')
}
```

---

## Full Page Assembly — Mode 2

```tsx
'use client'

import { useState, useEffect } from 'react'

export default function AnalyticsDashboard() {
  const [range, setRange] = useState('30d')
  const [data, setData] = useState<DashboardData | null>(null)
  const [loading, setLoading] = useState(true)

  useEffect(() => {
    setLoading(true)
    fetch(`/api/analytics/data?range=${range}`)
      .then(r => r.json())
      .then(setData)
      .finally(() => setLoading(false))
  }, [range])

  return (
    <div className="min-h-screen bg-background text-foreground p-4 md:p-8">
      <div className="max-w-7xl mx-auto">

        {/* Page title */}
        <div className="mb-6">
          <h1 className="text-2xl font-bold">Visitor Analytics</h1>
          <p className="text-muted-foreground text-sm mt-1">Live behavior data from your website</p>
        </div>

        {/* Date range selector */}
        <DateRangeTabs value={range} onChange={setRange} />

        {loading || !data ? (
          <div className="flex items-center justify-center h-64 text-muted-foreground">
            <span className="w-6 h-6 border-2 border-primary border-t-transparent rounded-full animate-spin mr-3" />
            Loading analytics…
          </div>
        ) : (
          <>
            <KPIStrip data={data} />

            <div className="grid grid-cols-1 md:grid-cols-5 gap-4 mb-4">
              <div className="md:col-span-2">
                <TrafficSourcesPie sources={data.sources} />
              </div>
              <div className="md:col-span-3">
                <SessionsLineChart points={data.sessions_over_time} />
              </div>
            </div>

            <TopPagesTable pages={data.top_pages} />

            <div className="grid grid-cols-1 md:grid-cols-3 gap-4 mb-4">
              <ServiceFunnel steps={data.funnel} />
              <TopClickEvents clicks={data.top_clicks} />
              <ConversionsBySource conversions={data.conversions_by_source} />
            </div>

            <AIAnalysisPanel />
          </>
        )}

      </div>
    </div>
  )
}
```

**TypeScript types for `DashboardData`:**

```ts
interface DashboardData {
  sessions: number
  unique_visitors: number
  conv_rate: number
  avg_duration_sec: number
  sessions_trend: number          // % change vs previous period
  visitors_trend: number
  conv_rate_trend: number
  duration_trend: number
  sources: { source: string; sessions: number; pct: number }[]
  sessions_over_time: { date: string; sessions: number }[]
  top_pages: {
    page: string
    pageviews: number
    avg_scroll_pct: number
    bounce_rate: number
    exits: number
  }[]
  funnel: {
    step_name: string
    step_number: number
    sessions: number
    pct_of_first: number
  }[]
  top_clicks: { element: string; page: string; count: number }[]
  conversions_by_source: { source: string; count: number; pct_of_total: number }[]
}
```

---

## Plain HTML Version (Mode 2 — no framework)

For plain HTML projects, the dashboard is a separate admin page that reads directly from Supabase:

```html
<!DOCTYPE html>
<html lang="en" data-theme="dark">
<head>
  <meta charset="UTF-8" />
  <title>Analytics Dashboard</title>
  <script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
  <style>
    /* same CSS variables as site brand */
    :root {
      --bg: #0d1117; --card: #161b22; --border: #30363d;
      --text: #e6edf3; --muted: #8b949e; --primary: #58a6ff;
    }
    body { background: var(--bg); color: var(--text); font-family: system-ui, sans-serif;
           padding: 32px; margin: 0; }
    .kpi-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 16px; margin: 24px 0; }
    .card { background: var(--card); border: 1px solid var(--border); border-radius: 12px; padding: 20px; }
    .kpi-value { font-size: 32px; font-weight: 700; color: var(--primary); }
    .kpi-label { font-size: 13px; color: var(--muted); margin-top: 4px; }
  </style>
</head>
<body>
  <h1>Visitor Analytics</h1>
  <div class="kpi-grid" id="kpis">Loading…</div>
  <div id="sources" class="card" style="margin-bottom:16px"></div>
  <div id="ai-panel" class="card"></div>

  <script>
    const { createClient } = supabase
    const sb = createClient(
      'https://YOUR_PROJECT.supabase.co',
      'YOUR_ANON_KEY'  // Read-only dashboard — use anon key + RLS select policy for dashboard user
    )

    async function loadDashboard() {
      const since = new Date(Date.now() - 30 * 86400e3).toISOString()

      const { data: sessions } = await sb
        .from('analytics_sessions')
        .select('source, converted, duration_sec')
        .gte('started_at', since)

      const total = sessions.length
      const converted = sessions.filter(s => s.converted).length
      const avgDur = Math.round(sessions.reduce((a, s) => a + (s.duration_sec || 0), 0) / (total || 1))

      document.getElementById('kpis').innerHTML = `
        <div class="card"><div class="kpi-value">${total}</div><div class="kpi-label">Sessions</div></div>
        <div class="card"><div class="kpi-value">${converted}</div><div class="kpi-label">Conversions</div></div>
        <div class="card"><div class="kpi-value">${((converted/total)*100).toFixed(1)}%</div><div class="kpi-label">Conv. Rate</div></div>
        <div class="card"><div class="kpi-value">${Math.floor(avgDur/60)}m ${avgDur%60}s</div><div class="kpi-label">Avg Duration</div></div>
      `

      // source counts
      const sourceCounts = {}
      sessions.forEach(s => sourceCounts[s.source||'direct'] = (sourceCounts[s.source||'direct']||0)+1)
      const sourceHtml = Object.entries(sourceCounts)
        .sort(([,a],[,b]) => b-a)
        .map(([src,count]) => `<div style="display:flex;justify-content:space-between;margin:8px 0">
          <span style="text-transform:capitalize">${src}</span>
          <strong>${count}</strong>
        </div>`).join('')
      document.getElementById('sources').innerHTML = `<h3>Traffic Sources</h3>${sourceHtml}`
    }

    loadDashboard()
  </script>
</body>
</html>
```

> **Note:** For the plain HTML admin dashboard with direct Supabase reads, add a Supabase RLS SELECT policy for an authenticated "admin" user — don't expose all data to public anon reads.

No parallax, no heavy entrance animations. The data should feel instant to access.
