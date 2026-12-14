# API Keys Setup Guide

Both keys are **free** and take less than 5 minutes to get.

---

## 1. Google PageSpeed Insights API Key

**Why:** Without a key, the API has a shared global rate limit — you'll get 429 errors.
With a key: 25,000 free requests/day per project.

**Steps:**
1. Go to https://console.cloud.google.com
2. Create a new project (or select an existing one) — top-left dropdown
3. Go to **APIs & Services → Library**
4. Search for `PageSpeed Insights API` → click it → click **Enable**
5. Go to **APIs & Services → Credentials → Create Credentials → API Key**
6. Copy the key — no restrictions needed for development
7. Add to your `.env`:
   ```
   VITE_GOOGLE_PAGESPEED_KEY=AIzaSy...
   ```

**No billing required** for the free tier (25,000 requests/day is the free quota).

---

## 2. Anthropic API Key

**Why:** Powers the AI analysis panel in `/admin/analytics` — the "Jetzt analysieren" button.

**Steps:**
1. Go to https://console.anthropic.com
2. Sign in / create account
3. Go to **API Keys → Create Key**
4. Copy the key
5. Add to your `.env`:
   ```
   VITE_ANTHROPIC_API_KEY=sk-ant-...
   ```

**⚠️ Security Warning:** Keys prefixed with `VITE_` are embedded in the browser bundle and visible
to anyone who opens DevTools. This is acceptable for internal admin tools, but for public-facing
apps use a server-side proxy (Supabase Edge Function, Vercel serverless, etc.) instead.

---

## What happens without these keys

| Missing key | Impact |
|-------------|--------|
| `VITE_GOOGLE_PAGESPEED_KEY` | PageSpeed API returns 429 → Mode 1 falls back to code-only analysis. An info banner appears in the dashboard. |
| `VITE_ANTHROPIC_API_KEY` | The "Analyse" button in `/admin/analytics` returns a 401 error. All other analytics (charts, funnels, traffic sources) still work. |

---

## Testing the tracker (why analytics shows 0)

The behavior tracker only fires **after the user accepts analytics cookies**. To test:

1. Open `localhost:3000` in a **normal browser tab** (not incognito, not the admin page)
2. Accept the cookie banner — click the analytics toggle → confirm
3. Browse 3–4 pages, click some buttons, fill in a form step
4. Open `/admin/analytics` → you should see sessions and events

**If it still shows 0:**
- Open Supabase Dashboard → Table Editor → `analytics_sessions`
- Check if any rows were inserted
- If no rows: the anon INSERT RLS policy may not be applied correctly
  → Re-run the migration from `references/supabase-schema.md`
