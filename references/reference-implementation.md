# Production Implementation Patterns

Proven patterns extracted from a real production dashboard. These are generic — adapt
any project-specific names (routes, table names, brand tokens) to the actual project.
Use as the reference implementation when generating Mode 1 and Mode 2 dashboards.

---

## Mode 1 — Technical Audit Dashboard (AnalyseDashboard)

### Core Components

**GlassCard:**
```jsx
function GlassCard({ children, className = '' }) {
  return (
    <div className={`bg-[#111]/80 backdrop-blur-xl border border-white/10 rounded-[2rem] ${className}`}>
      {children}
    </div>
  )
}
```

**CopyButton:**
```jsx
function CopyButton({ text }) {
  const [copied, setCopied] = useState(false)
  const handleCopy = (e) => {
    e.stopPropagation()  // critical: prevents triggering parent card expansion
    navigator.clipboard.writeText(text)
    setCopied(true)
    setTimeout(() => setCopied(false), 2000)
  }
  return (
    <button onClick={handleCopy} className="text-xs text-white/40 hover:text-white/80">
      {copied ? 'Copied!' : <Copy size={12} />}
    </button>
  )
}
```

**CircularGauge (SVG stroke-dashoffset):**
```jsx
// r=54, circumference = 2 * Math.PI * 54 ≈ 339
// stroke-dasharray={339}
// stroke-dashoffset={339 - (score / 100) * 339}
// animate: transition={{ duration: 2, ease: 'easeOut' }}
```

**RadarChart (SVG 5-point):**
- 5 axes: Performance, SEO, Accessibility, Security, Content
- Concentric circles at 25%, 50%, 75%, 100% of radius
- Polygon built from (score / 100) * radius * sin/cos for each axis
- AnimatePresence to swap with terminal during scan state

---

### Weighted Scoring System

```js
// Each audit item structure:
{
  tag: 'LCP',
  label: { de: 'Time to Interactive: 850ms', ar: 'وقت التفاعل: 850ms' },
  pass: loadTime < 1200,  // real condition — never hardcode true
  weight: 100
}

// Category score calculation:
const score = (earned, total) => Math.round((earned / total) * 100)
// Where earned = sum of weights where item.pass === true

// Category weights (must sum to 100):
const CATEGORY_META = {
  performance:   { weight: 0.20, icon: Gauge,     color: '#3b82f6' },
  seo:           { weight: 0.18, icon: Search,     color: '#8b5cf6' },
  content:       { weight: 0.15, icon: FileText,   color: '#f59e0b' },
  accessibility: { weight: 0.15, icon: Eye,        color: '#22c55e' },
  security:      { weight: 0.12, icon: Shield,     color: '#ef4444' },
  ux:            { weight: 0.10, icon: Layers,     color: '#06b6d4' },
  technical:     { weight: 0.05, icon: Code,       color: '#a855f7' },
  social:        { weight: 0.05, icon: Share2,     color: '#ec4899' },
}

// Overall score:
const overallScore = useMemo(() =>
  Math.round(
    Object.entries(auditData).reduce((sum, [key, cat]) =>
      sum + cat.score * CATEGORY_META[key].weight, 0)
  ), [auditData])
```

**Score color mapping:**
```js
function getScoreColor(score) {
  if (score === 100) return '#22c55e'
  if (score >= 85)  return '#3b82f6'
  if (score >= 60)  return '#eab308'
  return '#ef4444'
}
// Also used for bg: `${color}15` (15 = 8% opacity hex)
```

---

### Terminal Scan Animation

```jsx
const SCAN_LOGS = [
  '[BOOT] Initialisiere Audit-Engine v5.0...',
  '[PERF] Analysiere Ladezeiten und Core Web Vitals...',
  '[SEO] Prüfe Meta-Tags, Schema.org und Canonical-URLs...',
  '[ACC] Barrierefreiheits-Audit läuft...',
  '[SEC] SSL/TLS und Sicherheits-Header werden geprüft...',
  '[UX] Responsive Design und Mobile-First wird bewertet...',
  '[TECH] Code-Qualität und Build-Optimierung...',
  // ... add ~10 total
]

// In component:
const [logIndex, setLogIndex] = useState(0)
useEffect(() => {
  if (!isScanning) return
  const t = setInterval(() => setLogIndex(i => (i + 1) % SCAN_LOGS.length), 300)
  return () => clearInterval(t)
}, [isScanning])

// Render: swap radar ↔ terminal with AnimatePresence
<AnimatePresence mode="wait">
  {isScanning ? (
    <motion.div key="terminal"
      className="font-mono text-xs bg-black rounded-xl p-4 border border-green-500/20"
      style={{ color: '#22c55e' }}
    >
      <div className="mb-1 opacity-50">{'>'} site-audit --deep-scan</div>
      {SCAN_LOGS.slice(0, logIndex + 1).map((log, i) => (
        <div key={i}>{log}</div>
      ))}
      <span className="animate-pulse">█</span>  {/* cursor blink */}
    </motion.div>
  ) : (
    <motion.div key="radar">
      <RadarChart scores={...} />
    </motion.div>
  )}
</AnimatePresence>
```

---

### Dynamic Recommendations Engine

```js
// Extract all failing items across categories:
const dynamicCons = useMemo(() =>
  Object.values(auditData)
    .flatMap(cat => cat.items.filter(item => !item.pass))
    .slice(0, 8)  // max 8 issues shown
, [auditData, lang])

// Map known failure tags to solution templates:
const SOLUTION_MAP = {
  'LCP':  { de: 'Bilder optimieren mit WebP + Lazy Loading', ar: 'تحسين الصور بـ WebP + Lazy Loading' },
  'Meta': { de: 'Meta-Beschreibungen zu allen Seiten hinzufügen', ar: 'إضافة وصف meta لكل الصفحات' },
  'Schema': { de: 'JSON-LD Schema.org Markup implementieren', ar: 'إضافة Schema.org JSON-LD markup' },
  // ... add 10-15 common tags
}

// Recommendations sorted by impact (failing items with highest weight first):
const recommendations = dynamicCons
  .sort((a, b) => b.weight - a.weight)
  .map(item => ({
    tag: item.tag,
    solution: SOLUTION_MAP[item.tag] || { de: `${item.tag} verbessern`, ar: `تحسين ${item.tag}` },
    impact: item.weight >= 80 ? 'High' : item.weight >= 40 ? 'Medium' : 'Low',
    effort: 'Medium'  // default; override in SOLUTION_MAP if known
  }))
```

---

### Real Data Sources (what to check dynamically)

```js
// On component mount (inside useEffect or async function):
const nav = window.performance.getEntriesByType('navigation')[0]
const loadTime = nav ? Math.round(nav.loadEventEnd - nav.startTime) : null

const hasSchema = !!document.querySelector('script[type="application/ld+json"]')
const domNodes = document.querySelectorAll('*').length
const hasTitle = !!document.title

// Supabase: only for connectivity check (not specific content):
const { error } = await supabase.from('YOUR_TABLE').select('id').limit(1)
const dbConnected = !error
// Use dbConnected as a boolean signal — do NOT count specific content like blog posts
```

**Important:** Never check `blog_posts` table — that's project-specific. The connectivity check should use whatever main table the project has.

---

### Category Expansion Pattern

```jsx
const [openCat, setOpenCat] = useState(null)
const detailRef = useRef(null)

const handleCatClick = (key) => {
  if (openCat === key) { setOpenCat(null); return }
  setOpenCat(key)
  setTimeout(() => detailRef.current?.scrollIntoView({ behavior: 'smooth', block: 'start' }), 100)
}

// Detail grid below the category cards:
<AnimatePresence>
  {openCat && (
    <motion.div ref={detailRef}
      initial={{ opacity: 0, height: 0 }}
      animate={{ opacity: 1, height: 'auto' }}
      exit={{ opacity: 0, height: 0 }}
      className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-3"
    >
      {auditData[openCat].items.map(item => (
        <div key={item.tag} className="flex items-start gap-3">
          {item.pass
            ? <CheckCircle2 size={16} className="text-green-500 mt-0.5 shrink-0" />
            : <XCircle size={16} className="text-red-500 mt-0.5 shrink-0" />
          }
          <span className="text-sm">{item.label[lang]}</span>
          <CopyButton text={item.label[lang]} />
        </div>
      ))}
    </motion.div>
  )}
</AnimatePresence>
```

---

### Performance Patterns

```js
// Wrap all derived data in useMemo:
const auditData = useMemo(() => buildAuditData(liveStats, loadTime, hasSchema), [liveStats, loadTime, hasSchema])
const overallScore = useMemo(() => calcOverall(auditData), [auditData])
const dynamicCons = useMemo(() => getFailingItems(auditData, lang), [auditData, lang])

// Framer Motion card stagger:
{Object.entries(auditData).map(([key, cat], i) => (
  <motion.div key={key}
    initial={{ opacity: 0, y: 20 }}
    animate={{ opacity: 1, y: 0 }}
    transition={{ delay: i * 0.05 }}
  >
    <CategoryCard ... />
  </motion.div>
))}
```

---

## Mode 2 — Behavior Analytics Dashboard (AnalyticsDashboard)

### AdminBackground (CSS-only, zero JS loops)

```jsx
function AdminBackground() {
  return (
    <div className="fixed inset-0 pointer-events-none" style={{ zIndex: 0, overflow: 'hidden' }}>
      {/* Animated grid */}
      <div style={{
        position: 'absolute', inset: 0,
        backgroundImage: [
          'linear-gradient(rgba(47,147,228,0.04) 1px, transparent 1px)',
          'linear-gradient(90deg, rgba(47,147,228,0.04) 1px, transparent 1px)',
        ].join(', '),
        backgroundSize: '40px 40px',
        animation: 'an-gridPan 20s linear infinite',
      }} />

      {/* Orb 1 — top left, strongest */}
      <div style={{
        position: 'absolute', top: '10%', left: '15%',
        width: 600, height: 600, borderRadius: '50%',
        background: 'radial-gradient(circle, rgba(47,147,228,0.12) 0%, transparent 70%)',
        animation: 'an-orbFloat 14s ease-in-out infinite',
      }} />
      {/* Orb 2 — bottom right, medium */}
      <div style={{
        position: 'absolute', bottom: '15%', right: '10%',
        width: 500, height: 500, borderRadius: '50%',
        background: 'radial-gradient(circle, rgba(47,147,228,0.09) 0%, transparent 70%)',
        animation: 'an-orbFloat 18s ease-in-out infinite reverse',
      }} />
      {/* Orb 3 — center, subtle */}
      <div style={{
        position: 'absolute', top: '40%', left: '50%',
        width: 400, height: 400, borderRadius: '50%',
        background: 'radial-gradient(circle, rgba(47,147,228,0.06) 0%, transparent 70%)',
        animation: 'an-orbFloat 22s ease-in-out infinite',
      }} />

      <style>{`
        @keyframes an-gridPan {
          0% { transform: translate(0, 0); }
          100% { transform: translate(40px, 40px); }
        }
        @keyframes an-orbFloat {
          0%, 100% { transform: translate(0, 0) scale(1); }
          33% { transform: translate(30px, -20px) scale(1.05); }
          66% { transform: translate(-20px, 15px) scale(0.95); }
        }
      `}</style>
    </div>
  )
}
```

**Important:** Keyframe names MUST be prefixed (`an-`) to avoid collisions when both dashboards are mounted.

---

### GlassCard (Mode 2 version)

```jsx
function GlassCard({ children, className = '', style = {} }) {
  return (
    <div className={`rounded-2xl ${className}`} style={{
      background: 'rgba(17,17,17,0.75)',
      backdropFilter: 'blur(16px)',
      WebkitBackdropFilter: 'blur(16px)',
      border: '1px solid rgba(255,255,255,0.07)',
      ...style,
    }}>
      {children}
    </div>
  )
}
```

---

### SVG Line Chart (no library)

```jsx
function SessionsChart({ data }) {
  const W = 400, H = 180, PAD = 32
  const vals = data.map(d => d.count)
  const min = Math.min(...vals, 0)
  const max = Math.max(...vals, 1)

  const pts = vals.map((v, i) => ({
    x: PAD + (i / Math.max(vals.length - 1, 1)) * (W - PAD * 2),
    y: H - PAD - ((v - min) / (max - min || 1)) * (H - PAD * 2)
  }))

  const lineD = pts.map((p, i) => `${i === 0 ? 'M' : 'L'} ${p.x} ${p.y}`).join(' ')
  const areaD = lineD + ` L ${pts[pts.length-1].x} ${H-PAD} L ${PAD} ${H-PAD} Z`

  return (
    <svg width="100%" viewBox={`0 0 ${W} ${H}`} preserveAspectRatio="none">
      <defs>
        <linearGradient id="an-areaGrad" x1="0" y1="0" x2="0" y2="1">
          <stop offset="0%" stopColor="#2F93E4" stopOpacity="0.3" />
          <stop offset="100%" stopColor="#2F93E4" stopOpacity="0" />
        </linearGradient>
      </defs>
      {/* Grid lines */}
      {[0.25, 0.5, 0.75].map(t => (
        <line key={t} x1={PAD} y1={PAD + t*(H-PAD*2)} x2={W-PAD} y2={PAD + t*(H-PAD*2)}
          stroke="rgba(255,255,255,0.06)" strokeWidth="1" />
      ))}
      {/* Area fill */}
      <path d={areaD} fill="url(#an-areaGrad)" />
      {/* Line */}
      <path d={lineD} fill="none" stroke="#2F93E4" strokeWidth="2" strokeLinecap="round" />
      {/* Data points */}
      {pts.map((p, i) => <circle key={i} cx={p.x} cy={p.y} r="3" fill="#2F93E4" />)}
    </svg>
  )
}
```

---

### CSS Conic-Gradient Pie Chart

```jsx
function SourcePie({ sources }) {
  // sources = [{ label, count, color }, ...]
  // Max 5 segments; merge rest into "Andere"
  const total = sources.reduce((s, x) => s + x.count, 0) || 1
  let cumPct = 0
  const gradient = sources.map(s => {
    const pct = (s.count / total) * 100
    const from = cumPct, to = cumPct + pct
    cumPct = to
    return `${s.color} ${from.toFixed(1)}% ${to.toFixed(1)}%`
  }).join(', ')

  return (
    <div className="flex gap-4 items-center">
      <div style={{
        width: 120, height: 120, borderRadius: '50%',
        background: `conic-gradient(${gradient})`,
        flexShrink: 0,
      }} />
      <div className="flex flex-col gap-1.5">
        {sources.map(s => (
          <div key={s.label} className="flex items-center gap-2 text-sm">
            <div style={{ width: 10, height: 10, borderRadius: 2, background: s.color }} />
            <span className="text-white/70">{s.label}</span>
            <span className="text-white/40 tabular-nums ms-auto">
              {Math.round((s.count / total) * 100)}%
            </span>
          </div>
        ))}
      </div>
    </div>
  )
}
```

---

### Traffic Source Color Palette (use consistently in all charts + tables)

```js
const SOURCE_COLORS = {
  google:    '#4285F4',
  facebook:  '#1877F2',
  instagram: '#E1306C',
  linkedin:  '#0A66C2',
  tiktok:    '#010101',
  youtube:   '#FF0000',
  bing:      '#00809D',
  referral:  '#8b5cf6',
  direct:    '#6b7280',
  other:     '#374151',
}
```

---

### Funnel Chart with Drop-off

```jsx
function FunnelChart({ steps }) {
  // steps = [{ name, count }, ...] in order
  const max = steps[0]?.count || 1
  return (
    <div className="flex flex-col gap-3">
      {steps.map((step, i) => {
        const pct = Math.round((step.count / max) * 100)
        const dropOff = i > 0 ? Math.round(((steps[i-1].count - step.count) / steps[i-1].count) * 100) : 0
        const barColor = pct >= 70 ? '#22c55e' : pct >= 40 ? '#f59e0b' : '#ef4444'
        return (
          <div key={step.name}>
            <div className="flex justify-between text-sm mb-1">
              <span className="text-white/70">{step.name}</span>
              <div className="flex gap-3">
                <span className="tabular-nums">{step.count}</span>
                {i > 0 && <span className="text-red-400 text-xs">-{dropOff}%</span>}
              </div>
            </div>
            <div className="h-2 bg-white/5 rounded-full overflow-hidden">
              <div style={{ width: `${pct}%`, background: barColor }}
                className="h-full rounded-full transition-all duration-700" />
            </div>
          </div>
        )
      })}
    </div>
  )
}
// Data source: analytics_events WHERE event_type='form_step'
// Group by data.step_name, order by data.step_number

// ⚠️ Track steps on ENTRY (not on goNext/exit) — use useEffect in the wizard component:
// useEffect(() => {
//   if (currentStep) tracker.trackStep('service-wizard', currentStep, stepIndex + 1)
// }, [stepIndex]) // eslint-disable-line react-hooks/exhaustive-deps
// Why: exit-based tracking misses step 1 entirely (no "Next" was clicked to get there).
// Entry-based tracking immediately shows top-of-funnel count on first mount.
// Import tracker singleton directly — NOT via hook (avoids useEffect dependency loop).
```

---

### Supabase Queries

```js
// Helper functions (module-level, outside component):
const sinceDate = (days) => new Date(Date.now() - days * 86400000).toISOString()
const fmtDuration = (sec) => `${Math.floor(sec / 60)}m ${sec % 60}s`
const fmtPct = (n, total) => total ? `${Math.round((n / total) * 100)}%` : '0%'
const groupBy = (arr, key) => arr.reduce((acc, item) => {
  const k = item[key] ?? 'other'
  acc[k] = acc[k] || []
  acc[k].push(item)
  return acc
}, {})

// Main data fetch:
async function fetchDashboardData(days) {
  const since = sinceDate(days)

  const [{ data: sessions }, { data: events }, { data: convs }] = await Promise.all([
    supabase.from('analytics_sessions').select('*').gte('started_at', since),
    supabase.from('analytics_events').select('*').gte('created_at', since),
    supabase.from('analytics_conversions').select('*').gte('created_at', since),
  ])

  // KPIs (6 total — filter carefully to avoid misleading zeros):
  const totalSessions = sessions.length
  const uniqueVisitors = new Set(sessions.map(s => s.visitor_id)).size
  const converted = sessions.filter(s => s.converted).length
  const convRate = fmtPct(converted, totalSessions)

  // avgDuration: exclude sessions with null OR 0 (dead sessions from pre-fix tracker)
  const durSessions = sessions.filter(x => x.duration_sec != null && x.duration_sec > 0)
  const avgDuration = durSessions.length
    ? fmtDuration(Math.round(durSessions.reduce((s, x) => s + x.duration_sec, 0) / durSessions.length))
    : null  // null → show "–" in UI, not "0s"

  // Bounce rate: sessions with pages_visited ≤ 1 (or null)
  const bounceSessions = sessions.filter(x => !x.pages_visited || x.pages_visited <= 1)
  const bounceRate = totalSessions ? ((bounceSessions.length / totalSessions) * 100).toFixed(1) : '0.0'

  // Pages/session: filter out sessions with null pages_visited
  const pageSessions = sessions.filter(x => x.pages_visited && x.pages_visited > 0)
  const avgPages = pageSessions.length
    ? (pageSessions.reduce((a, x) => a + x.pages_visited, 0) / pageSessions.length).toFixed(1)
    : '0'

  // Traffic sources (from sessions):
  const sourceGroups = groupBy(sessions, 'source')

  // Pages (from events):
  const pageViews = events.filter(e => e.event_type === 'page_view')
  const pageGroups = groupBy(pageViews, 'page')

  // Funnel (from events):
  const funnelSteps = events
    .filter(e => e.event_type === 'form_step' && e.data?.step_name)
    .reduce((acc, e) => {
      const key = e.data.step_name
      acc[key] = acc[key] || { name: key, count: 0, order: e.data.step_number }
      acc[key].count++
      return acc
    }, {})
  const funnel = Object.values(funnelSteps).sort((a, b) => a.order - b.order)

  // Clicks:
  const clicks = events.filter(e => e.event_type === 'click' && e.element)
  const clickGroups = groupBy(clicks, 'element')

  // Conversions by source:
  const convsBySource = groupBy(convs, 'source')

  return { totalSessions, uniqueVisitors, convRate, avgDuration,
    sourceGroups, pageGroups, funnel, clickGroups, convsBySource }
}
```

---

### AI Analysis Panel (Direct API — React SPA only)

```js
async function runAIAnalysis(data) {
  const prompt = `
Analysiere folgende Website-Nutzungsdaten und gib strukturierte Erkenntnisse auf Deutsch:

Sessions: ${data.totalSessions} | Konversionen: ${data.convRate}
Ø Sitzungsdauer: ${data.avgDuration}

Top Traffic-Quellen:
${Object.entries(data.sourceGroups).slice(0, 5)
  .map(([src, items]) => `- ${src}: ${items.length} Sessions`).join('\n')}

Top Seiten:
${Object.entries(data.pageGroups).slice(0, 5)
  .map(([page, items]) => `- ${page}: ${items.length} Aufrufe`).join('\n')}

Funnel:
${data.funnel.map((s, i) => `${i+1}. ${s.name}: ${s.count}`).join('\n')}

Bitte gib 3 Abschnitte:
1. Wichtigste Erkenntnisse
2. Warum Nutzer abspringen
3. 3 konkrete Empfehlungen
`

  const res = await fetch('https://api.anthropic.com/v1/messages', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'x-api-key': import.meta.env.VITE_ANTHROPIC_API_KEY,
      'anthropic-version': '2023-06-01',
    },
    body: JSON.stringify({
      model: 'claude-sonnet-4-6',
      max_tokens: 1024,
      messages: [{ role: 'user', content: prompt }],
    }),
  })
  const json = await res.json()
  return json.content[0].text  // raw markdown
}

// Custom markdown renderer (no library needed):
function renderMarkdown(text) {
  return text
    .replace(/\*\*(.*?)\*\*/g, '<strong>$1</strong>')
    .replace(/^### (.+)$/gm, '<h4 class="font-semibold mt-3 mb-1">$1</h4>')
    .replace(/^## (.+)$/gm, '<h3 class="font-bold mt-4 mb-2">$1</h3>')
    .replace(/^- (.+)$/gm, '<li style="list-style:disc;margin-left:1rem">$1</li>')
    .replace(/\n\n/g, '<br/><br/>')
}
// Display: <div dangerouslySetInnerHTML={{ __html: renderMarkdown(aiText) }} />
```

**Security note:** `VITE_ANTHROPIC_API_KEY` is visible in the browser bundle. Acceptable for internal admin tools. For public-facing apps, proxy through a Supabase Edge Function.

---

### Framer Motion Stagger

```jsx
// Standard stagger for dashboard cards:
{cards.map((card, i) => (
  <motion.div key={card.id}
    initial={{ opacity: 0, y: 16 }}
    animate={{ opacity: 1, y: 0 }}
    transition={{ delay: i * 0.08, duration: 0.4 }}
  >
    {card.content}
  </motion.div>
))}
```

---

### Header Pattern

```jsx
// Full logo on desktop, symbol only on mobile:
<img src="/logo-main.png" alt="Logo" className="hidden sm:block h-8" />
<img src="/logo-symbol.png" alt="Logo" className="sm:hidden h-8" />

// Pulsing live badge:
<div className="flex items-center gap-2 text-xs text-green-400"
  style={{ background: 'rgba(34,197,94,0.1)', borderRadius: 999, padding: '4px 10px' }}>
  <div className="w-2 h-2 rounded-full bg-green-500 animate-pulse" />
  Live
</div>

// Date range selector:
{[7, 30, 90].map(d => (
  <button key={d}
    onClick={() => setDateRange(d)}
    className={`px-3 py-1 rounded-lg text-sm transition-colors ${
      dateRange === d ? 'bg-blue-500/20 text-blue-400' : 'text-white/40 hover:text-white/60'
    }`}
  >
    {d}d
  </button>
))}
```

---

### Cookie Consent Gate (GDPR — mandatory for any EU site)

The tracker must NEVER run before the user explicitly consents to analytics cookies.
This is a legal requirement under GDPR — not optional.

```js
// Check consent before initializing the tracker:
function isAnalyticsAllowed() {
  try {
    const consent = JSON.parse(localStorage.getItem('cookie-consent') || '{}')
    return consent.analytics === true
  } catch {
    return false
  }
}

// In the tracker init / useEffect:
useEffect(() => {
  if (!isAnalyticsAllowed()) return  // stop here — no tracking without consent
  initSession()
  trackPageView()
}, [])

// Also listen for consent changes (user accepts mid-session):
useEffect(() => {
  const handleConsent = () => {
    if (isAnalyticsAllowed()) {
      initSession()
      trackPageView()
    }
  }
  window.addEventListener('cookie-consent-updated', handleConsent)
  return () => window.removeEventListener('cookie-consent-updated', handleConsent)
}, [])
```

**The cookie banner** (separate from this skill) must dispatch `cookie-consent-updated` when the user accepts:
```js
localStorage.setItem('cookie-consent', JSON.stringify({ analytics: true, maps: true }))
window.dispatchEvent(new Event('cookie-consent-updated'))
```

**Important:** If the project doesn't have a cookie consent system yet, tell the user:
> "الـ tracker يحتاج موافقة المستخدم على cookies قبل يشتغل (GDPR).
> إذا ما عندك cookie banner — لازم تضيف واحد قبل ننشر الـ tracker."
> Do not bypass this or mark it as optional.

---

## Section 3 — Tracker Critical Patterns

Bugs that appeared in production. Always implement these — they are not optional.

### 1. Consent check BEFORE `_initialized` flag

```js
async init() {
  // CRITICAL ORDER: consent check must come BEFORE the _initialized guard.
  // If _initialized is set first, any call without consent permanently blocks
  // future init attempts in the same module instance (singleton pattern).
  try {
    const consent = JSON.parse(localStorage.getItem('cookie-consent') || '{}')
    if (!consent.analytics) return   // exit without setting _initialized
  } catch { return }

  if (this._initialized) return     // guard comes AFTER consent check
  this._initialized = true
  // ... rest of init
}
```

---

### 2. Heartbeat + keepalive for session duration

The `supabase.js` client uses async fetch internally. Browsers cancel async requests
during `beforeunload` — so `_endSession()` via supabase client NEVER persists data.
Two solutions working together:

```js
// Raw fetch with keepalive=true — the ONLY way to survive page close
async _patchSession(data, keepalive = false) {
  if (!this.sessionId) return
  try {
    await fetch(
      `${import.meta.env.VITE_SUPABASE_URL}/rest/v1/analytics_sessions?session_id=eq.${this.sessionId}`,
      {
        method: 'PATCH',
        keepalive,   // ← critical for beforeunload
        headers: {
          apikey:         import.meta.env.VITE_SUPABASE_ANON_KEY,
          Authorization: `Bearer ${import.meta.env.VITE_SUPABASE_ANON_KEY}`,
          'Content-Type': 'application/json',
          Prefer:         'return=minimal',
        },
        body: JSON.stringify(data),
      }
    )
  } catch (err) { console.warn('[Analytics] patch session:', err.message) }
}

// Heartbeat every 30s — data never more than 30s stale even on crash
_heartbeat() {
  const durationSec = Math.round((Date.now() - this.startTime) / 1000)
  this._patchSession({ duration_sec: durationSec, pages_visited: this.pagesVisited })
  // keepalive=false (default) — heartbeat doesn't need it
}

// End session on page close — keepalive=true ensures the request completes
async _endSession() {
  const durationSec = Math.round((Date.now() - this.startTime) / 1000)
  await this._patchSession({
    exit_page:     window.location.pathname,
    duration_sec:  durationSec,
    pages_visited: this.pagesVisited,
    ended_at:      new Date().toISOString(),
  }, true)  // ← keepalive: true
}

// In init(): register heartbeat interval
const heartbeat = setInterval(() => this._heartbeat(), 30_000)
this._cleanupFns.push(() => clearInterval(heartbeat))
```

---

### 3. Same-tab consent event

The `storage` event fires only for OTHER tabs — it does NOT fire in the tab that wrote
the localStorage value. For same-tab consent tracking, dispatch a CustomEvent:

```js
// In CookieBanner — after saving to localStorage:
localStorage.setItem('cookie-consent', JSON.stringify({ analytics, maps, timestamp: ... }))
window.dispatchEvent(new CustomEvent('cookie-consent-updated'))  // ← triggers same tab

// In useAnalyticsInit hook:
useEffect(() => {
  tracker.init()
  const onStorage = (e) => { if (e.key === 'cookie-consent') tracker.init() }  // other tabs
  const onConsentUpdate = () => tracker.init()                                   // same tab
  window.addEventListener('storage', onStorage)
  window.addEventListener('cookie-consent-updated', onConsentUpdate)
  return () => {
    window.removeEventListener('storage', onStorage)
    window.removeEventListener('cookie-consent-updated', onConsentUpdate)
  }
}, [])
```

---

## Section 4 — Advanced Dashboard Sections

### Complete 12-Section Layout

```
1.  Header          — logo + pulsing live badge + date range (7d/30d/90d) + lang toggle
2.  KPI Strip       — 6 cards: sessions, unique visitors, conv rate, avg duration, bounce rate, pages/session
3.  Row 2-col       — Traffic Sources Pie (left) + Sessions Over Time SVG line chart (right)
4.  Audience Panel  — Devices bar | Browsers bar | Hourly Activity SVG | Avg Scroll % (1 GlassCard)
5.  Row 2-col       — Entry Pages table (left) + Exit Pages table (right)
6.  Row 2-col       — Top Pages table (left) + Scroll Depth by Page table (right)
7.  Row 4-col       — Duration Histogram | Service Funnel | Conversions by Source | Top Clicks compact
8.  Full-width      — All Clicks Table (every clicked element, full list)
9.  Full-width      — Recent Sessions Explorer (last 20 sessions, full details)
10. Full-width      — Event Log (last 100 events, filterable by type)
11. Full-width      — AI Analysis Panel (Claude, direct fetch)
12. Footer          — brand + compliance note
```

---

### Hourly Activity Chart (SVG bars)

```jsx
function HourlyChart({ data }) {
  // data = Array(24) of { hour: 0-23, count: number }
  const max = Math.max(...data.map(d => d.count), 1)
  const W = 480, H = 80, barW = Math.floor((W - 32) / 24) - 1

  return (
    <svg width="100%" viewBox={`0 0 ${W} ${H}`} preserveAspectRatio="none">
      {data.map((d, i) => {
        const barH = Math.max((d.count / max) * (H - 20), d.count > 0 ? 3 : 0)
        const x = 16 + i * (barW + 1)
        return (
          <g key={i}>
            <rect x={x} y={H - 20 - barH} width={barW} height={barH}
              fill={d.count > 0 ? '#2F93E4' : 'rgba(255,255,255,0.05)'}
              rx={2} />
            {/* Labels at 00, 06, 12, 18 only */}
            {[0, 6, 12, 18].includes(d.hour) && (
              <text x={x + barW/2} y={H - 2} textAnchor="middle"
                fontSize="8" fill="rgba(255,255,255,0.3)">
                {String(d.hour).padStart(2,'0')}
              </text>
            )}
          </g>
        )
      })}
    </svg>
  )
}

// Data computation:
const byHour = sessions.reduce((acc, s) => {
  const h = new Date(s.started_at).getHours()
  acc[h] = (acc[h] || 0) + 1
  return acc
}, {})
const hourlyActivity = Array.from({ length: 24 }, (_, h) => ({ hour: h, count: byHour[h] || 0 }))
```

---

### Duration Histogram

```js
// 5 buckets — horizontal bars, widths relative to max bucket count
const DURATION_BUCKETS = [
  { label: '<30s',   min: 0,   max: 30   },
  { label: '30s–2m', min: 30,  max: 120  },
  { label: '2–5m',   min: 120, max: 300  },
  { label: '5–15m',  min: 300, max: 900  },
  { label: '15m+',   min: 900, max: Infinity },
]

const durationBuckets = DURATION_BUCKETS.map(b => ({
  label: b.label,
  count: sessions.filter(s =>
    s.duration_sec != null && s.duration_sec >= b.min && s.duration_sec < b.max
  ).length,
}))

// Render: horizontal bars, width = (count / max) * 100 + '%'
const maxBucket = Math.max(...durationBuckets.map(b => b.count), 1)
```

---

### Entry & Exit Pages (from session columns)

```js
// Source: analytics_sessions.landing_page + analytics_sessions.exit_page
// No need to aggregate from events — session columns already hold these values
const entryMap = {}
sessions.filter(s => s.landing_page).forEach(s => {
  entryMap[s.landing_page] = (entryMap[s.landing_page] || 0) + 1
})
const entryPages = Object.entries(entryMap)
  .map(([page, count]) => ({ page, count }))
  .sort((a, b) => b.count - a.count)
  .slice(0, 8)

const exitMap = {}
sessions.filter(s => s.exit_page).forEach(s => {
  exitMap[s.exit_page] = (exitMap[s.exit_page] || 0) + 1
})
const exitPages = Object.entries(exitMap)
  .map(([page, count]) => ({ page, count }))
  .sort((a, b) => b.count - a.count)
  .slice(0, 8)
```

---

### Scroll Depth per Page

```js
// Source: analytics_events WHERE event_type='scroll'
// Each scroll event has data.scroll_pct = 25 | 50 | 75 | 100
const scrollByPage = events
  .filter(e => e.event_type === 'scroll' && e.data?.scroll_pct)
  .reduce((acc, e) => {
    const page = e.data?.page || e.page
    if (!acc[page]) acc[page] = []
    acc[page].push(e.data.scroll_pct)
    return acc
  }, {})

const scrollDepthByPage = Object.entries(scrollByPage)
  .map(([page, arr]) => ({
    page,
    avg: Math.round(arr.reduce((a, v) => a + v, 0) / arr.length),
    hits: arr.length,
  }))
  .sort((a, b) => b.hits - a.hits)
  .slice(0, 10)
```

---

### Event Log (last 100, type-filterable)

```jsx
// Type color map (consistent across all references to event types):
const EVENT_TYPE_COLORS = {
  page_view:   '#2F93E4',
  click:       '#22c55e',
  scroll:      '#f59e0b',
  form_step:   '#a855f7',
  exit_intent: '#ef4444',
}

// Filter state: 'all' | 'page_view' | 'click' | 'scroll' | 'form_step' | 'exit_intent'
const filteredEvents = eventFilter === 'all'
  ? recentEvents
  : recentEvents.filter(e => e.event_type === eventFilter)

// Display per row:
// - Timestamp (timeAgo helper)
// - Colored type badge
// - Element or step_name (from data.step_name or e.element)
// - Page path (truncated to 30 chars)
const detail = ev.data?.scroll_pct
  ? `${ev.data.scroll_pct}%`
  : ev.data?.step_name || ev.element || '—'
```

---

### Session Explorer (last 20)

```jsx
// Query: supabase.from('analytics_sessions').select('*').order('started_at', { ascending: false }).limit(20)

// Columns to display:
// source (colored dot from SOURCE_COLORS) | device (icon) | landing_page | pages_visited | duration_sec | converted | timeAgo

function timeAgo(isoStr) {
  if (!isoStr) return '—'
  const m = Math.floor((Date.now() - new Date(isoStr).getTime()) / 60000)
  if (m < 1) return '<1m'
  if (m < 60) return `${m}m`
  const h = Math.floor(m / 60)
  return h < 24 ? `${h}h` : `${Math.floor(h / 24)}d`
}

// Device icon map:
const DEVICE_ICONS = { desktop: Monitor, mobile: Smartphone, tablet: Tablet }
const DeviceIcon = DEVICE_ICONS[session.device] || Monitor

// Converted: green check or grey dash
{session.converted
  ? <CheckCircle2 size={14} style={{ color: '#22c55e' }} />
  : <span style={{ color: 'rgba(255,255,255,0.25)' }}>—</span>
}
```

---

### What NOT to hard-code (adapt to each project)

- Table names in connectivity checks — use whatever main table the project actually has, not a guess
- Demo login credentials — every project needs its own Supabase auth user
- Infrastructure status cards with hardcoded "Connected" / "100% Perfect" — always use real live checks
- Domain/industry context in AI prompts — replace the example business context with the actual site's purpose

---

## Section 5 — Live Lighthouse (PSI) Integration (Mode 1)

These patterns were proven in production. Always use them in Mode 1 when `VITE_GOOGLE_PAGESPEED_KEY` is available.

### State setup

```js
const [psiData, setPsiData] = useState(null)
// null = not yet fetched or API failed → fall back to code analysis scores
// object = real Lighthouse data
```

### runFullAudit — parallel mobile + desktop

```js
const runFullAudit = useCallback(async () => {
  setIsScanning(true)

  // Step 1: Supabase connectivity check
  try {
    const { count, error } = await supabase.from('analytics_sessions')
      .select('*', { count: 'exact', head: true })
    setLiveStats({ sessionCount: count || 0, hasAnalytics: !error })
  } catch {
    setLiveStats({ sessionCount: 0, hasAnalytics: false })
  }

  // Step 2: PageSpeed Insights (if keys exist)
  const siteUrl = import.meta.env.VITE_SITE_URL
  const psiKey  = import.meta.env.VITE_GOOGLE_PAGESPEED_KEY
  if (siteUrl && psiKey) {
    try {
      const base = 'https://pagespeedonline.googleapis.com/pagespeedonline/v5/runPagespeed'
      const cats = '&category=performance&category=accessibility&category=best-practices&category=seo'
      const [mob, desk] = await Promise.all([
        fetch(`${base}?url=${encodeURIComponent(siteUrl)}&key=${psiKey}&strategy=mobile${cats}`).then(r => r.json()),
        fetch(`${base}?url=${encodeURIComponent(siteUrl)}&key=${psiKey}&strategy=desktop${cats}`).then(r => r.json()),
      ])
      const lhr = mob.lighthouseResult
      const c   = lhr?.categories
      if (c) {
        // Extract failing audits: score < 0.9 means needs improvement
        const extractFailures = (auditKeys) =>
          auditKeys
            .filter(k => lhr.audits?.[k]?.score != null && lhr.audits[k].score < 0.9)
            .map(k => ({
              key: k,
              title: lhr.audits[k].title,
              displayValue: lhr.audits[k].displayValue || '',
              score: lhr.audits[k].score,
            }))

        setPsiData({
          performance:   Math.round((c.performance?.score            ?? 0) * 100),
          seo:           Math.round((c.seo?.score                    ?? 0) * 100),
          accessibility: Math.round((c.accessibility?.score          ?? 0) * 100),
          bestPractices: Math.round((c['best-practices']?.score      ?? 0) * 100),
          lcp: lhr.audits?.['largest-contentful-paint']?.numericValue,
          cls: lhr.audits?.['cumulative-layout-shift']?.numericValue,
          fcp: lhr.audits?.['first-contentful-paint']?.numericValue,
          tbt: lhr.audits?.['total-blocking-time']?.numericValue,
          perfDesktop: Math.round((desk.lighthouseResult?.categories?.performance?.score ?? 0) * 100),
          // Failing performance audits (injected as fail items into the performance category)
          perfFailures: extractFailures([
            'render-blocking-resources','unused-javascript','unused-css-rules',
            'uses-optimized-images','uses-text-compression','uses-responsive-images',
            'efficient-animated-content','uses-long-cache-ttl','total-byte-weight',
            'largest-contentful-paint','total-blocking-time','cumulative-layout-shift',
            'speed-index','interactive','first-contentful-paint',
          ]),
          // Failing accessibility audits
          a11yFailures: extractFailures([
            'color-contrast','document-title','html-has-lang','image-alt','label',
            'link-name','button-name','meta-viewport','aria-required-attr',
            'aria-valid-attr','duplicate-id-active','frame-title','list','listitem',
            'tabindex','td-headers-attr','th-has-data-cells',
          ]),
        })
      }
    } catch (e) {
      console.warn('[PSI] API error:', e.message)
      // psiData stays null → code analysis is used for scores
    }
  }

  setTimeout(() => setIsScanning(false), 3000)
}, [])
```

### Injecting PSI data into auditData (in useMemo)

After computing all category items from code analysis, if `psiData` exists:

```js
if (psiData) {
  // Add real failing Lighthouse audits as new fail items
  const addFailures = (cat, failures) => {
    if (!failures?.length) return
    failures.forEach(f => {
      const label = f.displayValue ? `${f.title} · ${f.displayValue}` : f.title
      data[cat].items.push({ tag: f.key, weight: 60, label: { de: label, ar: label }, pass: false })
    })
    // Recompute category totals after adding new items
    const items = data[cat].items
    data[cat].totalPoints  = items.reduce((a, i) => a + i.weight, 0)
    data[cat].earnedPoints = items.reduce((a, i) => a + (i.pass ? i.weight : 0), 0)
  }

  addFailures('performance', psiData.perfFailures)
  addFailures('accessibility', psiData.a11yFailures)

  // Override 4 category scores with real Lighthouse values
  // (code analysis values are used as fallback if psiData is null)
  data.performance.score   = psiData.performance
  data.seo.score           = psiData.seo
  data.accessibility.score = psiData.accessibility
  data.technical.score     = psiData.bestPractices
}
```

**Key rule:** Override scores AFTER adding failures. The score override makes the gauge show the real Lighthouse number. The fail items feed into the Handlungsplan (recommendations) section.

### "Live Lighthouse" badge

Show this badge in the header when `psiData` is loaded:

```jsx
{psiData && (
  <span className="text-xs px-3 py-1 rounded-full"
    style={{ background: 'rgba(34,197,94,0.12)', color: '#22c55e', border: '1px solid rgba(34,197,94,0.2)' }}>
    ✓ Live Lighthouse · Mobile
  </span>
)}
```

### LCP performance item — real vs estimated

```js
{ tag: 'LCP', weight: 100,
  label: {
    de: psiData?.lcp
      ? `LCP: ${(psiData.lcp/1000).toFixed(1)}s (Lighthouse)`
      : `Time to Interactive: ${loadTime}ms`,
    ar: psiData?.lcp
      ? `LCP: ${(psiData.lcp/1000).toFixed(1)}s (Lighthouse)`
      : `وقت التفاعل: ${loadTime}ms`,
  },
  pass: psiData?.lcp ? psiData.lcp < 2500 : loadTime < 1200
}
```

### Required .env additions for PSI

```
VITE_SITE_URL=https://your-domain.com
VITE_GOOGLE_PAGESPEED_KEY=AIza...
```

---

## Section 6 — SOLUTIONS_DATA (Handlungsplan)

Full production-proven map. Covers all common Lighthouse audit keys + legacy code-analysis tags.
Use this verbatim inside the `dynamicSolutions` useMemo. Deduplicate with `seenTitles` Set.

```js
const dynamicSolutions = useMemo(() => {
  const SOLUTIONS_DATA = {
    // ── Legacy code-analysis tags ──────────────────────────────────────────
    'Blog':  { de: { title: 'Content-Pillar Strategie',       desc: 'Erstellen Sie mindestens 5 hochwertige Blog-Beiträge, um organischen Traffic aufzubauen und thematische Autorität zu gewinnen.' },
               ar: { title: 'استراتيجية محتوى المدونة',       desc: 'قم بإنشاء 5 مقالات احترافية على الأقل لبناء حركة مرور عضوية وكسب الثقة الموضوعية.' } },
    'Meta':  { de: { title: 'Meta-Daten Optimierung',         desc: 'Stellen Sie sicher, dass jede Seite ein eindeutiges <title> (50–60 Zeichen) und eine <meta description> (150–160 Zeichen) hat.' },
               ar: { title: 'تحسين بيانات الميتا',            desc: 'تأكد أن كل صفحة تملك عنوان <title> فريد (50-60 حرف) ووصف <meta description> (150-160 حرف).' } },
    'LCP':   { de: { title: 'Largest Contentful Paint optimieren', desc: 'LCP > 2.5s erkannt. Fügen Sie fetchpriority="high" zum Hero-Bild hinzu, laden Sie kritische Ressourcen via <link rel="preload"> vor und minimieren Sie Server-Antwortzeiten (TTFB < 600ms).' },
               ar: { title: 'تحسين Largest Contentful Paint',  desc: 'تم رصد LCP > 2.5 ثانية. أضف fetchpriority="high" لصورة الهيرو، وحمّل الموارد الحرجة مسبقًا عبر <link rel="preload">، وقلل زمن استجابة الخادم.' } },

    // ── Performance Lighthouse audit keys ────────────────────────────────
    'render-blocking-resources': {
      de: { title: 'Render-blockende Ressourcen entfernen',   desc: 'JavaScript und CSS blockieren die erste Darstellung. Fügen Sie defer oder async zu nicht-kritischen Script-Tags hinzu und laden Sie nicht-kritisches CSS asynchron.' },
      ar: { title: 'إزالة الموارد التي تحجب التصيير',         desc: 'JavaScript وCSS يحجبان التصيير الأول. أضف defer أو async للسكريبتات غير الحرجة وحمّل CSS غير الحرج بشكل غير متزامن.' } },
    'unused-javascript': {
      de: { title: 'Ungenutztes JavaScript reduzieren',       desc: 'Aktivieren Sie Code-Splitting mit React.lazy() für Admin- und Sekundärseiten und entfernen Sie nicht verwendete npm-Pakete.' },
      ar: { title: 'تقليل JavaScript غير المستخدم',           desc: 'فعّل تقسيم الكود الديناميكي مع React.lazy() لصفحات الإدارة والثانوية، وأزل حزم npm غير المستخدمة.' } },
    'unused-css-rules': {
      de: { title: 'Ungenutztes CSS entfernen',               desc: 'Überprüfen Sie, ob Tailwind CSS Purging korrekt konfiguriert ist (content-Pfad in tailwind.config.js muss alle JSX/TSX-Dateien einschließen).' },
      ar: { title: 'إزالة CSS غير المستخدم',                  desc: 'تحقق من أن Tailwind Purging مضبوط. تأكد أن مسار content في tailwind.config.js يشمل جميع ملفات JSX/TSX.' } },
    'largest-contentful-paint': {
      de: { title: 'LCP-Element priorisieren',                desc: 'Identifizieren Sie das LCP-Element via Chrome DevTools und priorisieren Sie es mit fetchpriority="high" und rel="preload".' },
      ar: { title: 'إعطاء الأولوية لعنصر LCP',               desc: 'حدد عنصر LCP عبر Chrome DevTools وامنحه الأولوية بـ fetchpriority="high" و rel="preload".' } },
    'total-blocking-time': {
      de: { title: 'Total Blocking Time (TBT) senken',        desc: 'Lange JS-Tasks blockieren den Main Thread. Teilen Sie schwere Operationen mit setTimeout/requestIdleCallback auf und verschieben Sie Third-Party-Skripte auf nach dem ersten Paint.' },
      ar: { title: 'تقليل Total Blocking Time (TBT)',         desc: 'مهام JS الطويلة تحجب الـ Main Thread. قسّم العمليات الثقيلة باستخدام setTimeout/requestIdleCallback وأخّر تحميل السكريبتات الخارجية.' } },
    'cumulative-layout-shift': {
      de: { title: 'Layout-Verschiebungen verhindern (CLS)',   desc: 'Setzen Sie explizite width und height auf alle Bilder und dynamisch geladene Inhalte, oder verwenden Sie CSS aspect-ratio, um Platz zu reservieren.' },
      ar: { title: 'منع إزاحات التخطيط (CLS)',               desc: 'حدد width و height صريحة لجميع الصور والمحتوى الديناميكي، أو استخدم CSS aspect-ratio لحجز المساحة مسبقًا.' } },
    'speed-index': {
      de: { title: 'Speed Index verbessern',                  desc: 'Optimieren Sie kritisches CSS (inline above-the-fold), komprimieren Sie Hero-Bilder und reduzieren Sie Render-Blocking-Ressourcen.' },
      ar: { title: 'تحسين Speed Index',                       desc: 'حسّن CSS الحرج (inline above-the-fold)، اضغط صور الهيرو وقلل موارد الحجب.' } },
    'interactive': {
      de: { title: 'Time to Interactive (TTI) verkürzen',     desc: 'Reduzieren Sie die JS-Bundle-Größe, laden Sie nicht-kritische Skripte asynchron und verwenden Sie Code-Splitting für selten genutzte Komponenten.' },
      ar: { title: 'تقليل Time to Interactive (TTI)',         desc: 'قلل حجم JS bundle، حمّل السكريبتات غير الحرجة بشكل غير متزامن واستخدم تقسيم الكود للمكونات نادرة الاستخدام.' } },
    'first-contentful-paint': {
      de: { title: 'First Contentful Paint (FCP) beschleunigen', desc: 'Optimieren Sie die Server-Antwortzeit, aktivieren Sie HTTP/2, inlinen Sie kritisches CSS und vermeiden Sie Render-Blocking im <head>.' },
      ar: { title: 'تسريع First Contentful Paint (FCP)',      desc: 'حسّن وقت استجابة الخادم، فعّل HTTP/2، ضمّن CSS الحرج مباشرة، وتجنب موارد الحجب في <head>.' } },
    'uses-optimized-images': {
      de: { title: 'Bilder optimieren',                       desc: 'Konvertieren Sie alle Bilder in WebP oder AVIF (bis zu 30% kleiner als JPEG/PNG). Verwenden Sie Squoosh, Sharp oder einen CDN-Image-Service.' },
      ar: { title: 'تحسين الصور',                            desc: 'حوّل جميع الصور إلى WebP أو AVIF (أصغر بنسبة 30% من JPEG/PNG). استخدم Squoosh أو Sharp أو CDN مع تحسين تلقائي.' } },
    'uses-text-compression': {
      de: { title: 'Text-Komprimierung aktivieren',           desc: 'Der Server überträgt HTML/CSS/JS ohne Brotli/Gzip. Aktivieren Sie es in der Hosting-Konfiguration (Nginx, Vercel, Netlify) für bis zu 70% kleinere Transfergrößen.' },
      ar: { title: 'تفعيل ضغط النص',                        desc: 'الخادم يرسل HTML/CSS/JS بدون Brotli/Gzip. فعّله في إعدادات الاستضافة لتقليل حجم النقل بنسبة 70%.' } },
    'uses-responsive-images': {
      de: { title: 'Responsive Bilder einsetzen',             desc: 'Bilder werden nicht in der optimalen Größe für das aktuelle Gerät geliefert. Verwenden Sie srcset und sizes oder einen Image-CDN für automatisches Resizing.' },
      ar: { title: 'استخدام صور متجاوبة',                    desc: 'الصور لا تُرسَل بالحجم المثالي للجهاز. استخدم srcset وsizes أو CDN صور مع تغيير الحجم التلقائي.' } },
    'efficient-animated-content': {
      de: { title: 'Animierte Inhalte optimieren',            desc: 'Animierte GIFs verbrauchen zu viel Bandbreite. Konvertieren Sie sie in WebM oder MP4 — bis zu 80% kleiner bei gleicher Qualität.' },
      ar: { title: 'تحسين المحتوى المتحرك',                  desc: 'صور GIF المتحركة تستهلك الكثير من النطاق الترددي. حوّلها إلى WebM أو MP4 — أصغر بنسبة 80% بنفس الجودة.' } },
    'uses-long-cache-ttl': {
      de: { title: 'Browser-Cache optimieren',                desc: 'Statische Assets (JS, CSS, Bilder) werden ohne oder mit kurzem Cache-Header geliefert. Setzen Sie Cache-Control: max-age=31536000 für versionierte Assets.' },
      ar: { title: 'تحسين ذاكرة التخزين المؤقت',             desc: 'الأصول الثابتة (JS، CSS، صور) تُرسَل بدون cache header أو بـ TTL قصير. استخدم Cache-Control: max-age=31536000 للأصول ذات الإصدارات.' } },
    'total-byte-weight': {
      de: { title: 'Gesamtgröße der Seite reduzieren',        desc: 'Die Seite ist zu groß (>1.6 MB). Komprimieren Sie Bilder, entfernen Sie ungenutzte Abhängigkeiten und aktivieren Sie Gzip/Brotli für alle Text-Assets.' },
      ar: { title: 'تقليل الحجم الكلي للصفحة',               desc: 'الصفحة كبيرة جدًا (>1.6 MB). اضغط الصور، أزل التبعيات غير المستخدمة وفعّل Gzip/Brotli لجميع أصول النص.' } },

    // ── Accessibility Lighthouse audit keys ──────────────────────────────
    'color-contrast': {
      de: { title: 'Farbkontrast korrigieren (WCAG AA)',       desc: 'Kontrastverhältnis < 4.5:1 für Normaltexte gefunden. Testen Sie alle Farbkombinationen mit WCAG Contrast Checker und ersetzen Sie schwachen Text durch Varianten mit ≥ 4.5:1.' },
      ar: { title: 'تصحيح تباين الألوان (WCAG AA)',           desc: 'نسبة تباين < 4.5:1 للنصوص العادية. اختبر جميع مجموعات الألوان بـ WCAG Contrast Checker واستبدل النص الضعيف بالتباين المطلوب.' } },
    'link-name': {
      de: { title: 'Links mit zugänglichen Namen versehen',    desc: 'Icon-Links ohne sichtbaren Text benötigen aria-label, damit Screenreader-Nutzer verstehen, wohin der Link führt.' },
      ar: { title: 'إضافة أسماء للروابط',                    desc: 'روابط الأيقونات بدون نص مرئي تحتاج aria-label حتى يفهم مستخدمو قارئات الشاشة وجهتها.' } },
    'button-name': {
      de: { title: 'Schaltflächen benennen (ARIA)',            desc: 'Schaltflächen ohne sichtbaren Text brauchen aria-label. Fügen Sie es zu allen Icon-Buttons hinzu (z. B. Menü, Schließen, Suche).' },
      ar: { title: 'تسمية الأزرار (ARIA)',                    desc: 'الأزرار بدون نص مرئي تحتاج aria-label. أضفه لجميع أزرار الأيقونات (القائمة، الإغلاق، البحث).' } },
    'image-alt': {
      de: { title: 'Alt-Texte für Bilder ergänzen',            desc: 'Bilder ohne alt-Attribut sind für Screenreader unsichtbar. Beschreibende Alt-Texte für inhaltliche Bilder; dekorative Bilder erhalten alt="".' },
      ar: { title: 'إضافة نصوص بديلة للصور',                 desc: 'الصور بدون alt غير مرئية لقارئات الشاشة. أضف نصوصًا بديلة وصفية للصور المحتوية والصور الزخرفية تحصل على alt="".' } },
    'label': {
      de: { title: 'Formularfelder beschriften',               desc: 'Eingabefelder ohne <label> sind für assistive Technologien nicht korrekt identifizierbar. Verbinden Sie jedes Input mit einem <label for="id"> oder aria-label.' },
      ar: { title: 'تسمية حقول النماذج',                      desc: 'حقول الإدخال بدون <label> غير قابلة للتعرف عليها. اربط كل حقل بـ <label for="id"> أو استخدم aria-label مباشرة.' } },
    'document-title': {
      de: { title: 'Seitentitel (<title>) hinzufügen',         desc: 'Jede HTML-Seite braucht einen einzigartigen <title>-Tag. Format: "Seitenname – Markenname".' },
      ar: { title: 'إضافة عنوان الصفحة (<title>)',             desc: 'كل صفحة HTML تحتاج وسم <title> فريد. الصيغة: "اسم الصفحة – اسم العلامة".' } },
    'html-has-lang': {
      de: { title: 'Sprach-Attribut zum <html>-Tag hinzufügen', desc: 'Das <html>-Element fehlt das lang-Attribut (z. B. lang="de"). Screenreader nutzen dies, um Text korrekt vorzulesen.' },
      ar: { title: 'إضافة خاصية اللغة لوسم <html>',           desc: 'عنصر <html> يفتقد خاصية lang (مثل lang="ar"). تستخدمها قارئات الشاشة لاختيار اللغة الصحيحة.' } },
    'meta-viewport': {
      de: { title: 'Viewport-Meta korrekt konfigurieren',      desc: 'Das viewport-Meta-Tag fehlt oder deaktiviert Zoom. Setzen Sie <meta name="viewport" content="width=device-width, initial-scale=1"> — niemals user-scalable=no.' },
      ar: { title: 'ضبط Viewport Meta بشكل صحيح',             desc: 'وسم viewport meta مفقود أو يعطّل التكبير. استخدم <meta name="viewport" content="width=device-width, initial-scale=1"> بدون user-scalable=no.' } },
  }

  // Deduplicate solutions that map to the same title (multiple PSI failures → same fix)
  const seenTitles = new Set()
  return dynamicCons.map(con => {
    const solution = SOLUTIONS_DATA[con.tag]
    if (!solution) return null
    const data = solution[lang]
    if (seenTitles.has(data.title)) return null
    seenTitles.add(data.title)
    return { ...data, cat: con.cat, rawText: `${data.title}: ${data.desc}` }
  }).filter(Boolean)
}, [dynamicCons, lang])
```

---

## Section 7 — Auth Gate (both dashboards)

Both Mode 1 and Mode 2 dashboards MUST be protected by Supabase auth.
This prevents public exposure of analytics data and audit results.

### State + subscription

```js
const [session, setSession]       = useState(null)
const [authLoading, setAuthLoading] = useState(true)
const [loginEmail, setLoginEmail] = useState('')
const [loginPass, setLoginPass]   = useState('')
const [loginError, setLoginError] = useState('')
const [loginLoading, setLoginLoading] = useState(false)

useEffect(() => {
  supabase.auth.getSession().then(({ data }) => {
    setSession(data.session)
    setAuthLoading(false)
  })
  const { data: listener } = supabase.auth.onAuthStateChange((_e, s) => setSession(s))
  return () => listener.subscription.unsubscribe()
}, [])
```

### Loading splash

```jsx
if (authLoading) return (
  <div className="min-h-screen flex items-center justify-center bg-[#050507]">
    <div className="w-6 h-6 border-2 rounded-full animate-spin"
      style={{ borderColor: '#3b82f6', borderTopColor: 'transparent' }} />
  </div>
)
```

### Login form (shown when !session)

```jsx
if (!session) {
  const inputCls = 'w-full px-4 py-2.5 rounded-xl text-sm text-white bg-white/5 border border-white/10 focus:outline-none focus:border-blue-500 transition-colors'
  return (
    <div className="min-h-screen flex items-center justify-center bg-[#050507]">
      <motion.div initial={{ opacity: 0, y: 20 }} animate={{ opacity: 1, y: 0 }} className="w-full max-w-sm px-4">
        <div className="bg-[#111]/80 backdrop-blur-xl border border-white/10 rounded-3xl p-8">
          <div className="flex flex-col items-center gap-3 mb-8">
            <img src="/logo-main.png" alt="Logo" className="h-8 object-contain"
              style={{ filter: 'drop-shadow(0 0 10px rgba(59,130,246,0.5))' }} />
            <p className="text-xs text-white/30 uppercase tracking-widest">Admin · Dashboard</p>
          </div>
          <form onSubmit={async (e) => {
            e.preventDefault()
            setLoginLoading(true)
            setLoginError('')
            const { error } = await supabase.auth.signInWithPassword({ email: loginEmail, password: loginPass })
            if (error) setLoginError(error.message)
            setLoginLoading(false)
          }} className="space-y-4">
            <div>
              <label className="block text-xs font-medium text-white/50 mb-1.5">E-Mail</label>
              <input type="email" value={loginEmail} onChange={e => setLoginEmail(e.target.value)}
                required className={inputCls} />
            </div>
            <div>
              <label className="block text-xs font-medium text-white/50 mb-1.5">Passwort</label>
              <input type="password" value={loginPass} onChange={e => setLoginPass(e.target.value)}
                required className={inputCls} />
            </div>
            {loginError && (
              <p className="text-xs text-red-400 bg-red-500/10 border border-red-500/20 rounded-xl px-3 py-2">
                {loginError}
              </p>
            )}
            <button type="submit" disabled={loginLoading}
              className="w-full py-2.5 rounded-xl text-sm font-bold text-white disabled:opacity-60 transition-all"
              style={{ background: 'linear-gradient(135deg,#3b82f6,#1d4ed8)', boxShadow: '0 0 20px rgba(59,130,246,0.3)' }}>
              {loginLoading ? 'Anmelden…' : 'Anmelden'}
            </button>
          </form>
        </div>
      </motion.div>
    </div>
  )
}
```

### LogOut button in header

```jsx
import { LogOut } from 'lucide-react'

<button onClick={() => supabase.auth.signOut()}
  className="bg-white/5 hover:bg-white/10 border border-white/10 p-3 rounded-2xl transition-all"
  title="Abmelden">
  <LogOut className="w-5 h-5 text-white/60" />
</button>
```

---

## Section 8 — KPI Trends (Mode 2)

Show % change vs. previous period (e.g., last 7 days vs. the 7 days before that).

### Fetch both periods in parallel

```js
const rangeMs  = days * 86400000
const since    = new Date(Date.now() - rangeMs).toISOString()
const prevSince = new Date(Date.now() - 2 * rangeMs).toISOString()

const [{ data: sessions }, { data: events }, { data: conversions }, { data: prevSessions }] =
  await Promise.all([
    supabase.from('analytics_sessions').select('*').gte('started_at', since).order('started_at', { ascending: false }),
    supabase.from('analytics_events').select('*').gte('created_at', since).order('created_at', { ascending: false }),
    supabase.from('analytics_conversions').select('*').gte('created_at', since),
    // Previous period: only the fields needed for trend calculation
    supabase.from('analytics_sessions')
      .select('session_id,visitor_id,converted,started_at')
      .gte('started_at', prevSince)
      .lt('started_at', since),
  ])
```

### calcTrend helper

```js
// Returns % change as integer, or null if previous period is 0 (avoid division by zero)
const calcTrend = (curr, prev) =>
  prev === 0 ? null : Math.round(((curr - prev) / prev) * 100)

const prevTotal     = prevSessions?.length ?? 0
const prevVisitors  = new Set(prevSessions?.map(s => s.visitor_id) ?? []).size
const prevConverted = prevSessions?.filter(s => s.converted).length ?? 0

const trendSessions = calcTrend(totalSessions, prevTotal)
const trendVisitors = calcTrend(uniqueVisitors, prevVisitors)
const trendConv     = calcTrend(converted, prevConverted)
```

### KPI card with trend

```jsx
function KpiCard({ label, value, trend, icon: Icon, color }) {
  return (
    <GlassCard className="p-5 flex items-start gap-4">
      <div className="rounded-xl p-2.5" style={{ background: `${color}20` }}>
        <Icon size={18} style={{ color }} />
      </div>
      <div className="flex-1 min-w-0">
        <p className="text-xs text-white/40 uppercase tracking-wider truncate">{label}</p>
        <p className="text-2xl font-black tabular-nums mt-0.5">{value ?? '–'}</p>
        {trend != null && (
          <div className={`flex items-center gap-1 text-xs mt-1 ${trend >= 0 ? 'text-green-400' : 'text-red-400'}`}>
            {trend >= 0
              ? <ArrowUpRight size={12} />
              : <ArrowDownRight size={12} />}
            <span>{Math.abs(trend)}% vs. Vorperiode</span>
          </div>
        )}
      </div>
    </GlassCard>
  )
}
```

### Store trends in dash object

```js
setDash({
  totalSessions, uniqueVisitors, convRate, avgDuration, bounceRate, avgPages,
  trendSessions, trendVisitors, trendConv,
  // ... other dashboard data
})
```

---

## Section 9 — Auto-Refresh & Funnel Labels (Mode 2)

### 5-minute auto-refresh

Only refresh when the tab is visible — no unnecessary background polling.

```js
useEffect(() => {
  if (!session) return
  const id = setInterval(() => {
    if (document.visibilityState === 'visible') loadData()
  }, 5 * 60 * 1000)
  return () => clearInterval(id)
}, [session, loadData])
```

### STEP_LABELS — funnel humanization

Map raw wizard `step_name` values (from `analytics_events.data.step_name`) to human-readable labels.
Adapt these labels to the actual project's wizard steps — the keys come from the step names passed to `tracker.trackStep()`.

```js
// Example for a 6-step service wizard:
const STEP_LABELS = {
  customerType: 'Kundentyp',
  service:      'Leistung',
  questions:    'Details',
  imagesNote:   'Fotos',
  contact:      'Kontakt',
  review:       'Übersicht',
}

// In the funnel data processing, translate step names:
const funnel = Object.values(funnelSteps)
  .sort((a, b) => a.order - b.order)
  .map(step => ({
    ...step,
    name: STEP_LABELS[step.name] || step.name,  // fall back to raw name if not in map
  }))
```

If the project has no multi-step wizard, skip `STEP_LABELS` and show the funnel as top pages with drop-off.

---

## Section 10 — Gemini AI via Supabase Edge Function (Mode 2)

**Preferred pattern** (over direct Anthropic API) — keeps AI keys server-side, not exposed in browser bundle.

### Architecture

```
Browser → Supabase Edge Function `ai-analysis` → Gemini 1.5 Flash API
```

- `GEMINI_KEY` stored as Supabase secret (never in `.env` or client bundle)
- Edge Function deployed to Supabase project
- Dashboard calls `supabase.functions.invoke('ai-analysis', { body: { context } })`

### Edge Function (Deno — `supabase/functions/ai-analysis/index.ts`)

```typescript
import { serve } from 'https://deno.land/std@0.168.0/http/server.ts'

const corsHeaders = {
  'Access-Control-Allow-Origin': '*',
  'Access-Control-Allow-Headers': 'authorization, x-client-info, apikey, content-type',
}

serve(async (req) => {
  if (req.method === 'OPTIONS') return new Response('ok', { headers: corsHeaders })

  try {
    const { context } = await req.json()
    const geminiKey = Deno.env.get('GEMINI_KEY')
    if (!geminiKey) throw new Error('GEMINI_KEY not configured')

    const res = await fetch(
      `https://generativelanguage.googleapis.com/v1beta/models/gemini-1.5-flash:generateContent?key=${geminiKey}`,
      {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          contents: [{ parts: [{ text: context }] }],
          generationConfig: { maxOutputTokens: 1024, temperature: 0.4 },
        }),
      }
    )
    const json = await res.json()
    const text = json.candidates?.[0]?.content?.parts?.[0]?.text ?? ''

    return new Response(JSON.stringify({ text }), {
      headers: { ...corsHeaders, 'Content-Type': 'application/json' },
    })
  } catch (err) {
    return new Response(JSON.stringify({ error: err.message }), {
      status: 500,
      headers: { ...corsHeaders, 'Content-Type': 'application/json' },
    })
  }
})
```

### Dashboard call

```js
async function runAIAnalysis(dashData) {
  const context = `
Analysiere folgende Website-Nutzungsdaten und gib strukturierte Erkenntnisse auf Deutsch:

Sessions: ${dashData.totalSessions} | Conversions: ${dashData.convRate}
Ø Sitzungsdauer: ${dashData.avgDuration}

Top Traffic-Quellen:
${Object.entries(dashData.sourceGroups ?? {}).slice(0, 5)
  .map(([src, items]) => `- ${src}: ${items.length} Sessions`).join('\n')}

Top Seiten:
${Object.entries(dashData.pageGroups ?? {}).slice(0, 5)
  .map(([page, items]) => `- ${page}: ${items.length} Aufrufe`).join('\n')}

Funnel:
${(dashData.funnel ?? []).map((s, i) => `${i+1}. ${s.name}: ${s.count}`).join('\n')}

Bitte gib 3 Abschnitte:
1. Wichtigste Erkenntnisse
2. Warum Nutzer abspringen
3. 3 konkrete Empfehlungen
`
  const { data, error } = await supabase.functions.invoke('ai-analysis', {
    body: { context },
  })
  if (error) throw error
  return data.text
}
```

### Deployment

```bash
# Deploy the Edge Function:
supabase functions deploy ai-analysis

# Set the secret (never commit to git):
supabase secrets set GEMINI_KEY=AIza...
```

### Translations (T object)

```js
// de:
aiPowered: 'Powered by Gemini',
aiAnalyze: 'Jetzt analysieren',
aiAnalyzing: 'Analysiere…',
aiTitle: 'KI-Verhaltensanalyse',

// ar:
aiPowered: 'بواسطة Gemini',
aiAnalyze: 'تحليل الآن',
aiAnalyzing: 'جارٍ التحليل…',
aiTitle: 'تحليل السلوك بالذكاء الاصطناعي',
```

**Security note:** `VITE_ANTHROPIC_API_KEY` exposed in client bundle is only acceptable for truly internal tools. For any tool that could be accessed by customers, always proxy through Supabase Edge Function. The Gemini pattern is the default for all new dashboards.

---

## Section 11 — Tracker Bug Fixes (Critical)

These are production bugs that will appear in any tracker built with this pattern.
Always apply these fixes — they are not optional.

### Bug 1: Double page-view on first render

**Problem:** In `usePageView`, the initial render ran the tracking effect AND the `location.pathname` change check simultaneously, emitting two `page_view` events for the first page.

**Root cause:** `prevPath.current` was set then checked `!== null` in the same logic branch — the null check always passed.

**Fix:**

```js
export function usePageView() {
  const location = useLocation()
  const prevPath = useRef(null)

  useEffect(() => {
    // First render: record path but do NOT track — init() already fires the first page_view
    if (prevPath.current === null) {
      prevPath.current = location.pathname
      return  // ← exit without tracking
    }
    if (location.pathname !== prevPath.current) {
      prevPath.current = location.pathname
      tracker.trackPageView(location.pathname)
    }
  }, [location.pathname])
}
```

### Bug 2: app_landing never written to localStorage

**Problem:** `trackConversion()` reads `localStorage.getItem('app_landing')` to record
which page the user originally landed on. But `_startSession()` never wrote it, so
`conversion.landing_page` was always `null`.

**Fix:** Add the write at the top of `_startSession()`:

```js
async _startSession() {
  const landing = window.location.pathname
  localStorage.setItem('app_landing', landing)  // ← MUST come before the async detectCountry call
  // Note: use any consistent key — 'app_landing', '[project]_landing', etc.
  const country = await detectCountry()
  const { error } = await supabase.from('analytics_sessions').insert({
    session_id:    this.sessionId,
    visitor_id:    this.visitorId,
    source:        this.attribution.source,
    medium:        this.attribution.medium,
    campaign:      this.attribution.campaign,
    landing_page:  landing,
    referrer:      document.referrer || null,
    device:        detectDevice(),
    browser:       detectBrowser(),
    country,
    pages_visited: 1,  // start at 1 — first page_view is fired synchronously in init()
  })
  if (error) console.warn('[Analytics] session start:', error.message)
}
```

**Why `pages_visited: 1` in insert:** `init()` calls `_startSession()` then immediately calls `_trackPageView()` which increments `this.pagesVisited`. The DB insert must start at 1 to match — otherwise the first heartbeat would see 1 in memory but 0 in DB and overwrite the correct count.
