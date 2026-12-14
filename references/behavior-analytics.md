# Behavior Analytics — Implementation Guide

Full implementation reference for Mode 2: live visitor tracking, attribution, Supabase storage, and Claude AI analysis.

---

## 1. Tracker Core (`src/lib/analytics/tracker.ts`)

The tracker runs in the browser. It auto-starts on page load, captures all events, and sends them to the API routes (or directly to Supabase for plain HTML projects).

```typescript
// src/lib/analytics/tracker.ts

import { createClient } from '@supabase/supabase-js'

const supabase = createClient(
  process.env.NEXT_PUBLIC_SUPABASE_URL!,
  process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
)

// ── Attribution: read UTM params + referrer ──────────────────────────────────

function detectSource(): { source: string; medium: string; campaign: string } {
  const params = new URLSearchParams(window.location.search)
  const utmSource   = params.get('utm_source')
  const utmMedium   = params.get('utm_medium')
  const utmCampaign = params.get('utm_campaign')
  const referrer    = document.referrer

  if (utmSource) {
    return { source: utmSource, medium: utmMedium ?? 'unknown', campaign: utmCampaign ?? '' }
  }

  if (!referrer) return { source: 'direct', medium: 'none', campaign: '' }

  const ref = new URL(referrer).hostname.toLowerCase()
  if (ref.includes('google'))    return { source: 'google',    medium: 'organic', campaign: '' }
  if (ref.includes('facebook') ||
      ref.includes('fb.com'))    return { source: 'facebook',  medium: 'social',  campaign: '' }
  if (ref.includes('instagram')) return { source: 'instagram', medium: 'social',  campaign: '' }
  if (ref.includes('linkedin'))  return { source: 'linkedin',  medium: 'social',  campaign: '' }
  if (ref.includes('twitter') ||
      ref.includes('x.com'))     return { source: 'twitter',   medium: 'social',  campaign: '' }
  if (ref.includes('tiktok'))    return { source: 'tiktok',    medium: 'social',  campaign: '' }

  return { source: ref, medium: 'referral', campaign: '' }
}

// ── Visitor fingerprint (localStorage, not cookies) ──────────────────────────

function getVisitorId(): string {
  const key = '_vs_vid'
  let id = localStorage.getItem(key)
  if (!id) {
    id = crypto.randomUUID()
    localStorage.setItem(key, id)
  }
  return id
}

function getSessionId(): string {
  const key = '_vs_sid'
  const timeKey = '_vs_stime'
  const SESSION_TIMEOUT = 30 * 60 * 1000 // 30 min inactivity = new session

  const lastTime = parseInt(localStorage.getItem(timeKey) ?? '0')
  const now = Date.now()

  if (now - lastTime > SESSION_TIMEOUT || !localStorage.getItem(key)) {
    const id = crypto.randomUUID()
    localStorage.setItem(key, id)
    localStorage.setItem(timeKey, String(now))
    return id
  }

  localStorage.setItem(timeKey, String(now))
  return localStorage.getItem(key)!
}

// ── Session persistence (store attribution with session) ─────────────────────

function getStoredAttribution() {
  try { return JSON.parse(localStorage.getItem('_vs_attr') ?? '{}') }
  catch { return {} }
}

// ── Core tracker class ───────────────────────────────────────────────────────

class AnalyticsTracker {
  private sessionId: string
  private visitorId: string
  private attribution: { source: string; medium: string; campaign: string }
  private scrollMarkers = new Set<number>()
  private sessionStarted = false

  constructor() {
    this.visitorId = getVisitorId()
    this.sessionId = getSessionId()

    // Attribution: read fresh on new session, else use stored
    const stored = getStoredAttribution()
    if (stored.sessionId === this.sessionId) {
      this.attribution = stored
    } else {
      this.attribution = detectSource()
      localStorage.setItem('_vs_attr', JSON.stringify({ ...this.attribution, sessionId: this.sessionId }))
    }
  }

  async startSession() {
    if (this.sessionStarted) return
    this.sessionStarted = true

    await fetch('/api/analytics/session', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        session_id:   this.sessionId,
        visitor_id:   this.visitorId,
        source:       this.attribution.source,
        medium:       this.attribution.medium,
        campaign:     this.attribution.campaign,
        landing_page: window.location.pathname,
        device:       /Mobi|Android/i.test(navigator.userAgent) ? 'mobile' : 'desktop',
      }),
    })
  }

  async track(event_type: string, data: Record<string, unknown> = {}) {
    await fetch('/api/analytics/event', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        session_id: this.sessionId,
        visitor_id: this.visitorId,
        event_type,
        page:       window.location.pathname,
        element:    data.element ?? null,
        data,
      }),
    })
  }

  trackPageView() {
    this.track('page_view', { title: document.title })
  }

  trackClick(element: string, data: Record<string, unknown> = {}) {
    this.track('click', { element, ...data })
  }

  trackStep(funnel: string, step: string, stepNumber: number) {
    this.track('form_step', { element: step, funnel, step_number: stepNumber })
  }

  trackConversion(type: string, data: Record<string, unknown> = {}) {
    this.track('conversion', { element: type, ...data })
    fetch('/api/analytics/convert', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        session_id:      this.sessionId,
        visitor_id:      this.visitorId,
        conversion_type: type,
        source:          this.attribution.source,
        medium:          this.attribution.medium,
        campaign:        this.attribution.campaign,
        page:            window.location.pathname,
        data,
      }),
    })
  }

  // Auto-attach click tracking to all buttons/links
  autoTrackClicks() {
    document.addEventListener('click', (e) => {
      const target = (e.target as Element).closest('button, a, [data-track]')
      if (!target) return
      const label = target.getAttribute('data-track')
        ?? target.textContent?.trim().slice(0, 60)
        ?? target.tagName.toLowerCase()
      this.trackClick(label)
    }, { passive: true })
  }

  // Auto-track scroll depth (25/50/75/100%)
  autoTrackScroll() {
    const thresholds = [25, 50, 75, 100]
    window.addEventListener('scroll', () => {
      const pct = Math.round(
        (window.scrollY + window.innerHeight) / document.documentElement.scrollHeight * 100
      )
      thresholds.forEach((t) => {
        if (pct >= t && !this.scrollMarkers.has(t)) {
          this.scrollMarkers.add(t)
          this.track('scroll', { scroll_pct: t })
        }
      })
    }, { passive: true })
  }

  // Track when user is about to leave
  autoTrackExit() {
    window.addEventListener('beforeunload', () => {
      const duration = Math.round((Date.now() - performance.timeOrigin) / 1000)
      navigator.sendBeacon('/api/analytics/session', JSON.stringify({
        method: 'end',
        session_id: this.sessionId,
        exit_page: window.location.pathname,
        duration_sec: duration,
      }))
    })
  }

  init() {
    this.startSession()
    this.trackPageView()
    this.autoTrackClicks()
    this.autoTrackScroll()
    this.autoTrackExit()
  }
}

export const tracker = new AnalyticsTracker()
export default tracker
```

---

## 2. React Hooks (`src/lib/analytics/hooks.ts`)

```typescript
import { useEffect } from 'react'
import { tracker } from './tracker'

// Add to every page component (or to layout)
export function usePageView() {
  useEffect(() => {
    tracker.trackPageView()
  }, [])
}

// Track a specific button/element click
export function useTrackClick(elementName: string) {
  return () => tracker.trackClick(elementName)
}

// Track wizard/funnel steps — call on each step render
export function useTrackStep(funnel: string, step: string, stepNumber: number) {
  useEffect(() => {
    tracker.trackStep(funnel, step, stepNumber)
  }, [step])
}

// Record a conversion (form submit, phone click, booking)
export function useTrackConversion() {
  return (type: string, data?: Record<string, unknown>) => {
    tracker.trackConversion(type, data)
  }
}
```

**Usage examples:**
```tsx
// In a service wizard
useTrackStep('service-wizard', 'contact-info', 2)

// On a form submit button
const trackConversion = useTrackConversion()
<button onClick={() => { submitForm(); trackConversion('contact_form', { service: 'solar' }) }}>

// On a phone number click
<a href="tel:+49..." onClick={() => trackConversion('phone_click')}>

// On WhatsApp button
<a href="https://wa.me/..." onClick={() => trackConversion('whatsapp_click')}>
```

---

## 3. Analytics Provider (`src/components/AnalyticsProvider.tsx`)

```tsx
'use client'
import { useEffect } from 'react'
import tracker from '@/lib/analytics/tracker'

export function AnalyticsProvider({ children }: { children: React.ReactNode }) {
  useEffect(() => {
    tracker.init()
  }, [])
  return <>{children}</>
}
```

Add to `app/layout.tsx`:
```tsx
import { AnalyticsProvider } from '@/components/AnalyticsProvider'

export default function RootLayout({ children }) {
  return (
    <html>
      <body>
        <AnalyticsProvider>
          {children}
        </AnalyticsProvider>
      </body>
    </html>
  )
}
```

---

## 4. API Routes (Next.js App Router)

### `app/api/analytics/event/route.ts`
```typescript
import { createClient } from '@supabase/supabase-js'
import { NextRequest, NextResponse } from 'next/server'

const supabase = createClient(
  process.env.SUPABASE_URL!,
  process.env.SUPABASE_SERVICE_ROLE_KEY!  // server-side: use service role
)

export async function POST(req: NextRequest) {
  const body = await req.json()
  await supabase.from('analytics_events').insert(body)
  return NextResponse.json({ ok: true })
}
```

### `app/api/analytics/session/route.ts`
```typescript
export async function POST(req: NextRequest) {
  const body = await req.json()
  if (body.method === 'end') {
    // Called from sendBeacon on page unload
    await supabase.from('analytics_sessions')
      .update({ exit_page: body.exit_page, duration_sec: body.duration_sec, ended_at: new Date() })
      .eq('session_id', body.session_id)
  } else {
    await supabase.from('analytics_sessions').upsert(body, { onConflict: 'session_id' })
  }
  return NextResponse.json({ ok: true })
}
```

### `app/api/analytics/data/route.ts`
```typescript
// Returns aggregated dashboard data for the given date range
export async function GET(req: NextRequest) {
  const days = parseInt(req.nextUrl.searchParams.get('days') ?? '30')
  const since = new Date(Date.now() - days * 86400000).toISOString()

  const [sessions, events, conversions] = await Promise.all([
    supabase.from('analytics_sessions').select('*').gte('started_at', since),
    supabase.from('analytics_events').select('*').gte('created_at', since),
    supabase.from('analytics_conversions').select('*').gte('created_at', since),
  ])

  // Aggregate
  const totalSessions   = sessions.data?.length ?? 0
  const uniqueVisitors  = new Set(sessions.data?.map(s => s.visitor_id)).size
  const totalConversions = conversions.data?.length ?? 0
  const conversionRate  = totalSessions > 0 ? (totalConversions / totalSessions * 100).toFixed(1) : '0'

  // Traffic sources
  const sourceMap: Record<string, number> = {}
  sessions.data?.forEach(s => {
    sourceMap[s.source ?? 'direct'] = (sourceMap[s.source ?? 'direct'] ?? 0) + 1
  })

  // Funnel: step events grouped by funnel name
  const funnelEvents = events.data?.filter(e => e.event_type === 'form_step') ?? []
  const funnelMap: Record<string, Record<string, Set<string>>> = {}
  funnelEvents.forEach(e => {
    const funnel = e.data?.funnel ?? 'default'
    const step   = e.element ?? 'unknown'
    if (!funnelMap[funnel]) funnelMap[funnel] = {}
    if (!funnelMap[funnel][step]) funnelMap[funnel][step] = new Set()
    funnelMap[funnel][step].add(e.session_id)
  })

  // Top clicks
  const clickMap: Record<string, number> = {}
  events.data?.filter(e => e.event_type === 'click').forEach(e => {
    clickMap[e.element ?? 'unknown'] = (clickMap[e.element ?? 'unknown'] ?? 0) + 1
  })
  const topClicks = Object.entries(clickMap).sort((a, b) => b[1] - a[1]).slice(0, 10)

  // Conversions by source
  const convBySource: Record<string, number> = {}
  conversions.data?.forEach(c => {
    convBySource[c.source ?? 'direct'] = (convBySource[c.source ?? 'direct'] ?? 0) + 1
  })

  return NextResponse.json({
    kpis: { totalSessions, uniqueVisitors, totalConversions, conversionRate },
    sources: sourceMap,
    funnels: funnelMap,
    topClicks,
    conversionsBySource: convBySource,
    rawSessions: sessions.data?.slice(0, 100), // for AI analysis
  })
}
```

---

## 5. AI Analysis Route (`app/api/analytics/ai/route.ts`)

```typescript
import Anthropic from '@anthropic-ai/sdk'

const anthropic = new Anthropic({ apiKey: process.env.ANTHROPIC_API_KEY })

export async function POST(req: NextRequest) {
  const data = await req.json() // aggregated analytics data

  const systemPrompt = `You are an expert UX analyst and conversion rate optimizer.
You will receive website analytics data and provide specific, actionable insights.
Focus on: why users drop off, what to improve, what's working well.
Be specific — reference the actual data (step names, percentages, source names).
Format your response in clear sections: Findings, Drop-off Analysis, Top Recommendations.
Keep recommendations concrete and implementable.`

  const userPrompt = `Analyze this website behavior data from the last 30 days:

OVERVIEW:
- Total sessions: ${data.kpis.totalSessions}
- Unique visitors: ${data.kpis.uniqueVisitors}
- Conversions: ${data.kpis.totalConversions}
- Conversion rate: ${data.kpis.conversionRate}%

TRAFFIC SOURCES:
${JSON.stringify(data.sources, null, 2)}

SERVICE FUNNEL DROP-OFF:
${JSON.stringify(data.funnels, null, 2)}

TOP CLICKED ELEMENTS:
${data.topClicks.map(([el, count]: [string, number]) => `  ${el}: ${count} clicks`).join('\n')}

CONVERSIONS BY SOURCE:
${JSON.stringify(data.conversionsBySource, null, 2)}

Provide your analysis:`

  const response = await anthropic.messages.create({
    model: 'claude-sonnet-4-6',
    max_tokens: 1024,
    messages: [{ role: 'user', content: userPrompt }],
    system: systemPrompt,
  })

  return NextResponse.json({
    analysis: (response.content[0] as { text: string }).text,
    generatedAt: new Date().toISOString(),
  })
}
```

---

## 6. Plain HTML Projects (No Backend)

For plain HTML sites, use Supabase JS client directly in the browser:

```html
<!-- Add before </body> -->
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<script>
const { createClient } = supabase
const db = createClient('YOUR_SUPABASE_URL', 'YOUR_ANON_KEY')

// Detect source
function detectSource() {
  const params = new URLSearchParams(location.search)
  const utmSource = params.get('utm_source')
  if (utmSource) return { source: utmSource, medium: params.get('utm_medium') || 'unknown' }
  const ref = document.referrer
  if (!ref) return { source: 'direct', medium: 'none' }
  if (ref.includes('google')) return { source: 'google', medium: 'organic' }
  if (ref.includes('facebook') || ref.includes('fb.com')) return { source: 'facebook', medium: 'social' }
  if (ref.includes('instagram')) return { source: 'instagram', medium: 'social' }
  return { source: new URL(ref).hostname, medium: 'referral' }
}

// Init session
const sessionId = localStorage.getItem('_sid') || crypto.randomUUID()
localStorage.setItem('_sid', sessionId)
const attr = detectSource()

db.from('analytics_sessions').upsert({
  session_id: sessionId,
  visitor_id: localStorage.getItem('_vid') || (localStorage.setItem('_vid', crypto.randomUUID()), localStorage.getItem('_vid')),
  ...attr,
  landing_page: location.pathname,
  device: /Mobi/.test(navigator.userAgent) ? 'mobile' : 'desktop',
}, { onConflict: 'session_id' })

// Track page view
db.from('analytics_events').insert({
  session_id: sessionId, event_type: 'page_view', page: location.pathname,
})

// Track click — call this on important buttons
window.trackClick = (element) => {
  db.from('analytics_events').insert({ session_id: sessionId, event_type: 'click', page: location.pathname, element })
}

// Track conversion — call on form submit
window.trackConversion = (type, data = {}) => {
  db.from('analytics_conversions').insert({
    session_id: sessionId, conversion_type: type, ...attr, page: location.pathname, data
  })
}
</script>
```

**Important**: Set Supabase Row Level Security (RLS) to allow anonymous inserts only:
```sql
ALTER TABLE analytics_events ENABLE ROW LEVEL SECURITY;
CREATE POLICY "Allow anon insert" ON analytics_events FOR INSERT TO anon WITH CHECK (true);
-- No SELECT for anon — only service role can read
```

---

## 7. Environment Variables

Add to `.env.local` (Next.js) or `.env`:
```env
# Supabase
NEXT_PUBLIC_SUPABASE_URL=https://xxxx.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJ...        # for client-side tracker
SUPABASE_SERVICE_ROLE_KEY=eyJ...             # for API routes only (never expose to browser)

# Claude API (for AI analysis)
ANTHROPIC_API_KEY=sk-ant-...
```

---

## 8. DSGVO / GDPR Note (for German websites)

The tracker uses localStorage (not cookies) for visitor/session IDs — this is a privacy-friendly approach. However, for German websites under DSGVO, you should:

1. Add analytics processing to your **Datenschutzerklärung** (privacy policy)
2. Use a **consent banner** before starting the tracker if you want to be strict
3. The tracker collects: IP address (via Supabase), pages visited, clicks, device type
4. No personal data (names, emails) is collected by the tracker itself

If you need a consent-first approach, wrap `tracker.init()` in a consent callback:
```typescript
// Only init after consent
onConsentGranted(() => tracker.init())
```
