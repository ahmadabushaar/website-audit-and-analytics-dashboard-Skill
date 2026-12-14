# Supabase Schema — Behavior Analytics

SQL migrations for the 3 analytics tables. Run these in Supabase SQL Editor or via MCP.

---

## Migration: Create Analytics Tables

```sql
-- ============================================================
-- analytics_sessions
-- One row per visit. Created when user lands, updated on exit.
-- ============================================================
CREATE TABLE IF NOT EXISTS analytics_sessions (
  id               UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  session_id       TEXT NOT NULL UNIQUE,
  visitor_id       TEXT NOT NULL,
  source           TEXT,           -- google | facebook | instagram | linkedin | twitter | tiktok | direct | referral
  medium           TEXT,           -- organic | cpc | social | email | referral
  campaign         TEXT,           -- UTM campaign value
  landing_page     TEXT,
  exit_page        TEXT,
  referrer         TEXT,           -- raw document.referrer value
  device           TEXT,           -- desktop | mobile | tablet
  browser          TEXT,
  country          TEXT,
  duration_sec     INTEGER,
  pages_visited    INTEGER DEFAULT 0,
  converted        BOOLEAN DEFAULT false,
  conversion_type  TEXT,           -- contact_form | phone_click | appointment | whatsapp
  started_at       TIMESTAMPTZ DEFAULT NOW(),
  ended_at         TIMESTAMPTZ
);

CREATE INDEX IF NOT EXISTS idx_sessions_visitor    ON analytics_sessions (visitor_id);
CREATE INDEX IF NOT EXISTS idx_sessions_source     ON analytics_sessions (source);
CREATE INDEX IF NOT EXISTS idx_sessions_started_at ON analytics_sessions (started_at);
CREATE INDEX IF NOT EXISTS idx_sessions_converted  ON analytics_sessions (converted);


-- ============================================================
-- analytics_events
-- Every tracked action: page_view, click, scroll, form_step, exit
-- ============================================================
CREATE TABLE IF NOT EXISTS analytics_events (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  session_id  TEXT NOT NULL,
  visitor_id  TEXT NOT NULL,
  event_type  TEXT NOT NULL,   -- page_view | click | scroll | form_step | conversion | exit_intent
  page        TEXT NOT NULL,
  element     TEXT,            -- button label / link text / field name / step name
  data        JSONB,           -- { scroll_pct: 75 } | { step_number: 2, step_name: "contact" } | { href: "/services" }
  created_at  TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX IF NOT EXISTS idx_events_session_id  ON analytics_events (session_id);
CREATE INDEX IF NOT EXISTS idx_events_event_type  ON analytics_events (event_type);
CREATE INDEX IF NOT EXISTS idx_events_page        ON analytics_events (page);
CREATE INDEX IF NOT EXISTS idx_events_created_at  ON analytics_events (created_at);


-- ============================================================
-- analytics_conversions
-- Goal completions with full attribution
-- ============================================================
CREATE TABLE IF NOT EXISTS analytics_conversions (
  id               UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  session_id       TEXT NOT NULL,
  visitor_id       TEXT NOT NULL,
  conversion_type  TEXT NOT NULL,  -- contact_form | phone_click | appointment | whatsapp | purchase
  source           TEXT,
  medium           TEXT,
  campaign         TEXT,
  landing_page     TEXT,
  page             TEXT,           -- page where conversion happened
  data             JSONB,          -- form data, service selected, value, etc.
  created_at       TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX IF NOT EXISTS idx_conversions_session_id       ON analytics_conversions (session_id);
CREATE INDEX IF NOT EXISTS idx_conversions_source           ON analytics_conversions (source);
CREATE INDEX IF NOT EXISTS idx_conversions_conversion_type  ON analytics_conversions (conversion_type);
CREATE INDEX IF NOT EXISTS idx_conversions_created_at       ON analytics_conversions (created_at);
```

---

## Row Level Security (RLS)

Enable RLS on all tables. Allow write from anon (tracker sends events from browser) but **read only from service role** (dashboard API routes use service key).

```sql
-- Enable RLS
ALTER TABLE analytics_sessions    ENABLE ROW LEVEL SECURITY;
ALTER TABLE analytics_events      ENABLE ROW LEVEL SECURITY;
ALTER TABLE analytics_conversions ENABLE ROW LEVEL SECURITY;

-- INSERT: allow anon (tracker runs in browser)
CREATE POLICY "anon_insert_sessions"
  ON analytics_sessions FOR INSERT TO anon WITH CHECK (true);

CREATE POLICY "anon_insert_events"
  ON analytics_events FOR INSERT TO anon WITH CHECK (true);

CREATE POLICY "anon_insert_conversions"
  ON analytics_conversions FOR INSERT TO anon WITH CHECK (true);

-- UPDATE sessions (for ending session): allow anon updating own session_id
CREATE POLICY "anon_update_own_session"
  ON analytics_sessions FOR UPDATE TO anon
  USING (true) WITH CHECK (true);

-- SELECT: service role only (dashboard API routes)
-- No SELECT policy needed — service role bypasses RLS automatically.
-- Make sure dashboard API routes use SUPABASE_SERVICE_ROLE_KEY, not the public anon key.
```

---

## Environment Variables Required

```bash
# .env.local (Next.js) or .env
NEXT_PUBLIC_SUPABASE_URL=https://xxxx.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJ...          # used by tracker (browser)
SUPABASE_SERVICE_ROLE_KEY=eyJ...              # used by API routes (server-only)
ANTHROPIC_API_KEY=sk-ant-...                  # used by /api/analytics/ai route
```

**Never expose** `SUPABASE_SERVICE_ROLE_KEY` or `ANTHROPIC_API_KEY` to the browser. These only go in server-side API routes.

---

## How to Apply

### Option A — Supabase MCP (automatic)
```
mcp__supabase__apply_migration with name: "create_analytics_tables" and the SQL above
```

### Option B — Supabase SQL Editor (manual)
1. Go to Supabase Dashboard → SQL Editor
2. Paste the full migration SQL
3. Click Run

### Option C — Supabase CLI (local dev)
```bash
supabase migration new create_analytics_tables
# paste SQL into the generated file in supabase/migrations/
supabase db push
```

---

## Verify Tables Were Created

```sql
SELECT table_name FROM information_schema.tables
WHERE table_schema = 'public'
  AND table_name LIKE 'analytics_%';
-- Should return: analytics_sessions, analytics_events, analytics_conversions
```

---

## Useful Queries for Debugging

```sql
-- Last 10 sessions with attribution
SELECT session_id, source, medium, landing_page, pages_visited, converted, started_at
FROM analytics_sessions
ORDER BY started_at DESC LIMIT 10;

-- Events for a specific session
SELECT event_type, page, element, data, created_at
FROM analytics_events
WHERE session_id = 'YOUR_SESSION_ID'
ORDER BY created_at;

-- Conversion rate by source (last 30 days)
SELECT
  source,
  COUNT(*) AS sessions,
  SUM(CASE WHEN converted THEN 1 ELSE 0 END) AS conversions,
  ROUND(100.0 * SUM(CASE WHEN converted THEN 1 ELSE 0 END) / COUNT(*), 1) AS conv_rate_pct
FROM analytics_sessions
WHERE started_at > NOW() - INTERVAL '30 days'
GROUP BY source
ORDER BY conversions DESC;

-- Funnel drop-off: steps per funnel name
SELECT
  data->>'funnel' AS funnel,
  data->>'step_name' AS step,
  (data->>'step_number')::int AS step_num,
  COUNT(DISTINCT session_id) AS sessions
FROM analytics_events
WHERE event_type = 'form_step'
GROUP BY 1, 2, 3
ORDER BY 1, 3;
```
