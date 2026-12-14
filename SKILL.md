---
name: website-analysis-dashboard
description: >
  Builds two production-grade admin dashboards for any web project:
  (1) Technical Audit page — live Lighthouse scores, 8-category health scoring, bilingual action plan
  (2) Behavior Analytics page — GDPR-compliant visitor tracking, Supabase, KPI trends, AI insights

  Invoke for ANY of these intents (Arabic or English):
  "ابني صفحة تحليل", "احصائيات الموقع", "تتبع الزوار", "سلوك العملاء", "تحويلات",
  "على شو ضغطوا", "من وين اجو الزوار", "add analytics", "site audit", "SEO dashboard",
  "performance report", "visitor tracking", "conversion tracking", "funnel", "heatmap",
  "where do users drop off", "Lighthouse audit", "site health check", "traffic sources".

  Builds BOTH pages always. Starts with Phase 0 (requirements), then Mode 1, then Mode 2.
  Fully GDPR / DSGVO / TTDSG compliant for EU/German sites. Works on any web project.
---

# Website Analysis Dashboard

Two production-grade admin pages for any web project — a technical audit dashboard and a live
behavior analytics dashboard. Both are auth-gated, brand-matched to the project, and handle
any tech stack (React/Vite, Next.js, Vue, plain HTML).

---

## Phase 0 — Requirements (always first, before any code)

Read these files silently before asking anything:
- `.env` — which keys and Supabase config already exist
- `package.json` — tech stack (React/Vite, Next.js, Vue, plain HTML)
- Scan for `analytics_sessions`, `gtag(`, `clarity(` — existing trackers

Then ask these questions **one at a time**. Skip any question if the answer is already known.

**Q1 — Is the site live?**
> "الموقع منشور على رابط؟ أحتاجه لنتائج Lighthouse الحقيقية.
> قل 'لأ' للمتابعة بتحليل الكود مباشرة."

→ Yes: save URL as `VITE_SITE_URL` in `.env`  
→ No: code-only analysis, show "Live Analysis Unavailable" banner in Mode 1

**Q2 — Google PageSpeed API key?**
> "عندك Google PageSpeed API key؟ (مجاني — 25,000 طلب/يوم)
> اقرأ `references/api-keys-setup.md` للخطوات. أو قل 'تخطّ'."

→ Yes: add as `VITE_GOOGLE_PAGESPEED_KEY` in `.env`  
→ Skip: banner in Mode 1 — "Code Analysis Only"

**Q3 — Supabase project?**
> "عندك Supabase project؟ أحتاج الـ URL والـ Anon Key.
> سجّل مجاناً على supabase.com إذا ما عندك. أو قل 'تخطّ'."

→ Yes: add `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` to `.env`  
→ Skip: build UI shell with "Configure Supabase" banner — no live data

**Q4 — Gemini API key? (for AI analysis panel)**
> "عندك Gemini API key؟ (من console.cloud.google.com — مجاني مع Gemini 1.5 Flash)
> يُخزَّن كـ Supabase Secret فقط — ما يظهر في الـ browser أبداً.
> قل 'تخطّ' لتضيفه لاحقاً."

→ Yes: deploy Edge Function `ai-analysis`, set secret via `supabase secrets set GEMINI_KEY=...`  
→ Skip: AI panel shows "Configure AI" placeholder

**Q5 — What counts as a conversion?**
> "شو اللي تعتبره هدف/conversion على موقعك؟
> مثلاً: إرسال فورم، ضغط على رقم الهاتف، فتح WhatsApp، شراء منتج، حجز موعد..."

→ Use as the conversion event type in tracker + funnel chart labels  
→ Default if skipped: `contact_form_submit`

**Q6 — Multi-step wizard or form?**
> "عندك wizard أو فورم متعدد الخطوات؟
> إذا موجود — شو أسماء الخطوات بالترتيب؟
> إذا ما عندك — قل 'لأ'."

→ Yes: build `STEP_LABELS` map from these names for the funnel chart  
→ No: funnel shows top pages with drop-off instead

**Q7 — Site languages?**
> "الموقع بأي لغة / لغات؟ (مثلاً: عربي وإنجليزي، ألماني فقط، إلخ)
> الـ dashboard سيدعم نفس اللغات."

→ Determines label structure (`.label.en`, `.label.ar`, `.label.de`, etc.)  
→ Arabic included → RTL layout required (`dir="rtl"`)

**Q8 — Cookie consent system?**
> "الموقع فيه cookie consent banner؟ (لازم قانونياً لأي موقع يستهدف أوروبا — GDPR/TTDSG)
> إذا ما عندك — سأضيف تحذير قبل ما تنشر الـ tracker."

→ Yes: note the consent key used (e.g., `localStorage['cookie-consent']`)  
→ No: add legal warning — tracker cannot go live without consent gate

Once all answers are collected, proceed to Mode 1 then Mode 2 with no further questions.

---

## Mode 1 — Technical Audit Dashboard

Builds a single auth-gated page with live Lighthouse scores, 8-category health meter,
strengths/weaknesses breakdown, and a prioritized action plan.

### Step 1 — Read the codebase

Scan routes, components, SEO meta tags, and any existing performance work. Understanding
what the site does shapes which audit items are relevant vs. boilerplate pass items.

### Step 2 — Run the analysis

Run both tracks. API data takes priority over code analysis where they overlap.

**Track A — Live Lighthouse** (requires `VITE_SITE_URL` + `VITE_GOOGLE_PAGESPEED_KEY`):
```
GET https://pagespeedonline.googleapis.com/pagespeedonline/v5/runPagespeed
  ?url=<VITE_SITE_URL>&key=<VITE_GOOGLE_PAGESPEED_KEY>
  &strategy=mobile&category=performance&category=accessibility&category=best-practices&category=seo
```
Run twice: `strategy=mobile` and `strategy=desktop`.
Extracts real LCP, CLS, FCP, TBT, and per-audit pass/fail from Lighthouse.

**Track B — Code analysis** (always run):
Read `references/analysis-dimensions.md` for what to check in each of the 8 categories.
Catches issues Lighthouse can't: brand consistency, missing components, code quality.

### Step 3 — Score and synthesize

Compute a weighted score 0–100 for each of 8 categories (rubric in `references/analysis-dimensions.md`).

For each failing item, use the `SOLUTIONS_DATA` map (§6 in `references/reference-implementation.md`)
to generate a specific, bilingual solution card. Sort by Impact × Effort — quick wins first.

### Step 4 — Extract brand tokens

Before touching any UI, read the site's design tokens:
- Primary color, background, text colors, border radius, shadow
- Font families (heading + body)
- Existing card/surface style (flat, bordered, glassmorphism)

See `references/brand-extraction.md` for how to extract these from any project type.

### Step 5 — Design the dashboard

**First: invoke the `ui-ux-pro-max` skill** to validate design decisions:
- Match the dashboard's visual style to the site (dark/light, glassmorphism/flat, minimal/rich)
- Verify color palette passes accessibility contrast ratios (WCAG AA minimum)
- Confirm spacing scale, typography hierarchy, and card patterns match site conventions
- Check RTL layout correctness if Arabic is one of the site's languages

**Then apply** `references/dashboard-design-rules.md`:
- Circular SVG gauge for overall score, radar SVG for 5-category overview
- Horizontal progress bars for 8-category cards
- Framer Motion card stagger (50ms delay per card), AnimatePresence for terminal↔radar swap
- Tabular-nums on all numeric values

**And use** component patterns from `references/reference-implementation.md` (Mode 1 section + §5, §6, §7):
- `GlassCard`, `CopyButton`, `CircularGauge`, `RadarChart` (Mode 1 section)
- Terminal scan animation with `SCAN_LOGS` and cursor blink (Mode 1 section)
- Weighted scoring via `CATEGORY_META` map (Mode 1 section)
- Live PSI integration: `runFullAudit`, `extractFailures`, `addFailures`, `setPsiData` (§5)
- Bilingual action plan: `SOLUTIONS_DATA`, `seenTitles` deduplication (§6)
- Auth gate: Supabase login form, `authLoading` spinner, `LogOut` button (§7)

### Step 6 — Generate the file

Output one drop-in file matching the project's stack:
- React + Tailwind → `src/pages/admin/AuditDashboard.jsx` (or `.tsx`)
- Plain HTML → `audit-dashboard.html` (self-contained, inline CSS)
- Vue → `src/views/admin/AuditDashboard.vue`

**Every Mode 1 output must include:**
- Auth gate (§7) — this is an admin tool, not a public page
- PSI integration with "Live · Mobile" badge when key exists (§5)
- Bilingual action plan from `SOLUTIONS_DATA` (§6)
- Graceful fallback to code-only analysis when PSI key is missing

Run the Pre-Delivery Checklist in `references/dashboard-design-rules.md` before saving the file.

---

## Mode 2 — Behavior Analytics Dashboard

Builds a GDPR-compliant tracking layer and a 12-section live analytics dashboard.

### Step 1 — Detect what already exists

Scan for `gtag(`, `clarity(`, `analytics_sessions`, `@supabase/supabase-js` — note what's
already in place so nothing is duplicated or overwritten.

### Step 2 — Create Supabase tables

Apply the SQL from `references/supabase-schema.md` (3 tables):
- `analytics_sessions` — one row per visit, stores attribution, device, duration
- `analytics_events` — every click, scroll, page view, and wizard step
- `analytics_conversions` — completed goals with attribution

Use `mcp__supabase__apply_migration` if available; otherwise output the SQL for the user to run.

### Step 3 — Build the tracker

Generate `src/lib/analytics/tracker.js` and `src/lib/analytics/hooks.js`.

Follow the critical patterns from `references/reference-implementation.md` §3:
- Consent check BEFORE `_initialized` flag (legal + functional correctness)
- Keepalive raw fetch for `_endSession()` — the Supabase client is cancelled on page close
- Heartbeat every 30s — ensures data survives browser crashes
- Same-tab consent CustomEvent listener alongside cross-tab `storage` listener

EU legal requirements — read `references/datenschutz-compliance.md` before generating:
- Check `localStorage['cookie-consent'].analytics === true` before any storage write (TTDSG §25)
- Pseudonymized visitor IDs only — never store raw email, name, or IP
- 90-day data retention policy in schema comments

Apply both tracker bug fixes from §11:
- First-render page-view deduplication in `usePageView` hook
- Write `app_landing` to localStorage at session start (used by conversion tracking)

If the project has no cookie consent system → add a clear warning block:
"Tracker cannot go live without a cookie consent UI — this is a legal requirement for EU sites."

### Step 4 — Wire the tracker

- **React SPA**: `useAnalyticsInit()` + `usePageView()` in App root
- **Next.js**: `<AnalyticsProvider>` in `app/layout.tsx`
- **Plain HTML**: `<script src="/analytics-tracker.js">` before `</body>`

### Step 5 — Design the dashboard

**First: invoke the `ui-ux-pro-max` skill** to validate design decisions for this data-dense page:
- Confirm the 12-section layout handles information density without overwhelming the user
- Check KPI card hierarchy, chart color contrast, table row density and readability
- Validate that `SOURCE_COLORS` and chart colors are accessible and visually distinct
- Confirm dark/light theme and RTL behavior

**Then apply** patterns from `references/reference-implementation.md` (Mode 2 section + §4, §8, §9):
- `AdminBackground` — CSS-only animated grid + orbs, keyframes prefixed to avoid collisions
- `GlassCard` — `rgba(17,17,17,0.75)` + `blur(16px)` for dark themes (adapt for light)
- `SessionsChart` — custom SVG line chart (no chart library needed)
- `SourcePie` — CSS `conic-gradient` pie chart
- `FunnelChart` — horizontal bars with per-step drop-off percentages
- `SOURCE_COLORS` — consistent across pie, tables, and all source references
- KPI trend arrows from `calcTrend` — showing % change vs. previous period (§8)
- 5-minute auto-refresh gated on `document.visibilityState === 'visible'` (§9)
- `STEP_LABELS` map — translate raw wizard `step_name` values to human-readable labels (§9)

### Step 6 — Generate the dashboard page

Output: `src/pages/admin/AnalyticsDashboard.jsx` (or stack equivalent).

The 12-section layout:
```
1.  Header         logo + live pulse badge + date range (7d/30d/90d) + logout
2.  KPI strip      Sessions | Visitors | Conv. Rate | Avg. Duration | Bounce | Pages/Session
                   (each KPI includes % trend arrow vs. previous period)
3.  Traffic row    Sources Pie ←→ Sessions Over Time SVG line chart
4.  Audience       Devices | Browsers | Hourly Activity bars | Avg. Scroll depth
5.  Pages row      Entry Pages table ←→ Exit Pages table
6.  Performance    Top Pages with views ←→ Scroll Depth by page
7.  Funnel row     Duration Histogram | Wizard Funnel | Conversions by Source | Top Clicks
8.  Clicks table   All clicked elements — full list
9.  Sessions       Last 20 sessions with source / device / pages / converted
10. Event log      Last 100 events, filterable by type
11. AI panel       Gemini via Edge Function — "Analyze" button
12. Footer         project name + GDPR compliance note
```

**Every Mode 2 output must include:**
- Auth gate on both dashboards — admin tools require login (§7)
- KPI trend arrows vs. previous period (§8)
- 5-minute auto-refresh, visibility-gated (§9)
- `STEP_LABELS` humanization — adapt names from Q6 answers (§9)
- AI panel via Gemini Edge Function — AI key never in client bundle (§10)
- Both tracker bug fixes from §11

### Step 7 — Deploy AI analysis

From `references/reference-implementation.md` §10:
```bash
supabase functions deploy ai-analysis
supabase secrets set GEMINI_KEY=AIza...
```

Adapt the AI prompt language and business context to the actual project — replace the
example domain/industry with the site's real purpose before deploying.

**Output the Datenschutz-Checkliste** from `references/datenschutz-compliance.md`
before declaring Mode 2 complete. This is non-negotiable for any EU-facing project.

---

## Universal Rules

### Brand matching
The dashboard must feel like it belongs to the site, not like an external tool dropped in:
- Use the site's CSS variables (`--primary`, `--background`, etc.) or Tailwind design tokens
- Match dark/light theme, border-radius, shadow style, and card patterns
- Use the site's font stack for all text
- If the site supports RTL (Arabic, Hebrew, etc.) → apply `dir="rtl"` and flip directional spacing

### Scoring reference
| Score | Grade | Color |
|-------|-------|-------|
| 90–100 | A+ | `#22c55e` green |
| 80–89 | A | `#3b82f6` blue |
| 60–79 | B/C | `#eab308` yellow |
| 0–59 | D/F | `#ef4444` red |

### Quality bar
- Scores come from real analysis or real API data — never invented or hardcoded
- Every recommendation names a specific file, element, or pattern to change
- Charts animate on load (CSS transitions or Framer Motion)
- Mobile-responsive layout by default
- No placeholder data, no lorem ipsum

---

## References

| File | When to read |
|------|-------------|
| `references/reference-implementation.md` | Always — core components, PSI, solutions, auth, KPI trends, Gemini, tracker patterns |
| `references/analysis-dimensions.md` | Mode 1 — 8 audit categories, metrics, and scoring rubric |
| `references/dashboard-design-rules.md` | Design rules — chart types, glassmorphism, RTL, animation, pre-delivery checklist |
| `references/dashboard-ui-guide.md` | Full UI component specs for Mode 1 and Mode 2 sections |
| `references/brand-extraction.md` | Reading design tokens from any project type |
| `references/behavior-analytics.md` | Tracker architecture, Supabase direct, API proxy patterns |
| `references/supabase-schema.md` | SQL migrations for the 3 analytics tables |
| `references/datenschutz-compliance.md` | EU legal requirements — GDPR, TTDSG §25, Datenschutz-Checkliste |
| `references/api-keys-setup.md` | Getting PageSpeed + Gemini keys (free accounts, step-by-step) |

### reference-implementation.md Section Index

| Section | Contents |
|---------|----------|
| **Mode 1** (top) | GlassCard, RadarChart, CircularGauge, weighted scoring (CATEGORY_META), terminal scan, dynamic recommendations engine |
| **Mode 2** (middle) | AdminBackground, GlassCard, SessionsChart, SourcePie, FunnelChart, SOURCE_COLORS, helper functions |
| **§3** | Tracker critical patterns — consent check order, keepalive heartbeat, same-tab consent event |
| **§4** | 12-section dashboard layout — all chart types and exact section sequence |
| **§5** | PSI integration — `runFullAudit`, `extractFailures`, `addFailures`, score override, live badge |
| **§6** | `SOLUTIONS_DATA` — 20+ audit keys → bilingual solutions, `seenTitles` deduplication |
| **§7** | Auth gate — login form, `authLoading` spinner, `LogOut` button (for both dashboards) |
| **§8** | KPI trends — previous period query, `calcTrend`, `KpiCard` with trend arrow |
| **§9** | Auto-refresh + `STEP_LABELS` — visibility-gated 5-min refresh, funnel humanization |
| **§10** | Gemini Edge Function — Deno code, deploy commands, `supabase.functions.invoke()` |
| **§11** | Tracker bug fixes — first-render deduplication, `app_landing` localStorage write |
