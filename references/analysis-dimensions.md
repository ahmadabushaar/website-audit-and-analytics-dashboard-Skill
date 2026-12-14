# Analysis Dimensions — 8 Categories

Each dimension has a score 0–100 based on the metrics below.
Score = (passed checks / total checks) × 100, rounded to nearest integer.
If PageSpeed API data is available, blend it: (API_score × 0.6) + (code_score × 0.4).

---

## 1. Performance (الأداء)

**What to check:**

| Metric | Source | Threshold (Good) | Weight |
|--------|--------|------------------|--------|
| Lighthouse Performance Score | PageSpeed API | ≥ 90 | ×3 |
| LCP (Largest Contentful Paint) | PageSpeed API / CrUX | < 2.5s | ×3 |
| INP (Interaction to Next Paint) | PageSpeed API / CrUX | < 200ms | ×2 |
| CLS (Cumulative Layout Shift) | PageSpeed API / CrUX | < 0.1 | ×2 |
| FCP (First Contentful Paint) | PageSpeed API | < 1.8s | ×1 |
| TTFB (Time to First Byte) | PageSpeed API | < 800ms | ×1 |
| Images optimized (WebP/AVIF, lazy loading) | Code analysis | Present | ×1 |
| JS bundle size reasonable | Code analysis | < 500KB main bundle | ×1 |
| CSS not render-blocking | Code analysis | Deferred / async | ×1 |

**Scoring:**
- If PageSpeed API available: use `lighthouseResult.categories.performance.score × 100` as base
- Adjust ±10 based on code-level findings (unoptimized images, no lazy loading, etc.)

**Pros examples:** "Core Web Vitals all pass", "Images in WebP format with lazy loading"
**Cons examples:** "LCP of 4.2s — too slow (threshold: 2.5s)", "No image lazy loading found"

---

## 2. SEO (تحسين محركات البحث)

**What to check:**

| Check | Method | Pass Condition |
|-------|--------|----------------|
| `<title>` tag present and unique per page | Code | Present, 30–60 chars |
| `<meta name="description">` | Code | Present, 50–160 chars |
| H1 tag (one per page) | Code | Exactly 1 per page |
| H2–H6 hierarchy logical | Code | H2s before H3s, no skips |
| `<html lang="xx">` attribute | Code | Present |
| `sitemap.xml` exists | File/URL check | Present |
| `robots.txt` exists | File/URL check | Present, no blocking |
| Canonical tags | Code | Present on all pages |
| Schema markup (JSON-LD) | Code | At least Organization schema |
| OG tags for social sharing | Code | Present on key pages |
| Internal links reasonable | Code | > 0 internal links per page |
| Images have alt text | Code | > 90% of images have alt |
| URL structure clean | Code | No query strings in main nav |
| Mobile-friendly (confirmed by API) | PageSpeed | Category: seo score |

**Scoring:** If PageSpeed API available, start with `categories.seo.score × 100`, then adjust based on code checks.

---

## 3. Accessibility (إمكانية الوصول)

**Based on WCAG 2.2 Level AA (the legal standard in EU/US/DE)**

| Check | Standard | Method |
|-------|----------|--------|
| Color contrast ≥ 4.5:1 (normal text) | WCAG 1.4.3 | PageSpeed API + visual check |
| Color contrast ≥ 3:1 (large text/UI) | WCAG 1.4.11 | Visual check |
| All images have alt text | WCAG 1.1.1 | Code analysis |
| Form inputs have labels | WCAG 1.3.1 | Code analysis |
| Focus visible on all interactive elements | WCAG 2.4.7 | Code analysis (`:focus` styles) |
| Keyboard navigation works | WCAG 2.1.1 | Code analysis (no `tabindex=-1` traps) |
| Page has `<h1>` | WCAG 1.3.1 | Code analysis |
| ARIA labels on icon-only buttons | WCAG 4.1.2 | Code analysis |
| No positive `tabindex` values | WCAG 2.4.3 | Code analysis |
| Language attribute set | WCAG 3.1.1 | Code analysis |
| Skip navigation link | WCAG 2.4.1 | Code analysis |
| Error messages are descriptive | WCAG 3.3.1 | Code analysis |

**Scoring:** If PageSpeed API available, use `categories.accessibility.score × 100` as base.

---

## 4. Security (الأمان)

**What to check:**

| Check | How | Pass Condition |
|-------|-----|----------------|
| HTTPS enabled | URL starts with `https://` | Required |
| SSL certificate valid | Response headers | Not expired |
| `Strict-Transport-Security` (HSTS) | Response headers | Present |
| `Content-Security-Policy` (CSP) | Response headers | Present |
| `X-Frame-Options` | Response headers | `DENY` or `SAMEORIGIN` |
| `X-Content-Type-Options` | Response headers | `nosniff` |
| `Referrer-Policy` | Response headers | Present |
| `Permissions-Policy` | Response headers | Present |
| No sensitive data in HTML source | Code analysis | No API keys, passwords |
| `.env` file not publicly accessible | File check | Not in public dir |
| Forms use CSRF protection | Code analysis | Token present |
| Cookies marked `HttpOnly` and `Secure` | Code analysis | Where applicable |

**To check headers (if site is live):**
```bash
curl -I https://site.com
```

**Scoring:** Each header present = +8 points. HTTPS = mandatory (0 if missing). Sensitive data in source = -20.

**Note:** For sites in development (no live URL), score this category based on code-level checks only and note "Headers will be evaluated after deployment."

---

## 5. Content (المحتوى)

**What to check:**

| Check | Pass Condition |
|-------|----------------|
| No broken internal links | 0 broken links |
| No broken images | All `<img src>` resolve |
| No Lorem Ipsum / placeholder text | Not found in prod pages |
| Readable font size | Body ≥ 16px |
| Line height readable | 1.4–1.8 |
| Content not too thin | Key pages > 300 words |
| Headings meaningful (not "click here") | Descriptive text |
| CTA buttons have clear labels | Not "Submit" alone |
| Phone / email / address present (if business) | Present in contact or footer |
| Copyright year up to date | Current year |
| No 404 pages reachable from nav | All nav links work |

**Scoring:** Binary checks (pass/fail). Score = passed / total × 100.

---

## 6. UX & Design (تجربة المستخدم والتصميم)

**What to check:**

| Check | Pass Condition |
|-------|----------------|
| Viewport meta tag | `<meta name="viewport" content="width=device-width, initial-scale=1">` |
| Mobile responsive CSS | Media queries or Tailwind responsive classes present |
| Touch targets ≥ 44×44px | Buttons/links not too small |
| Consistent nav across pages | Same header/footer everywhere |
| Contrast between text and bg | Readable (WCAG overlap) |
| No horizontal scroll on mobile | `overflow-x: hidden` or clean layout |
| Above-the-fold content meaningful | First screen has clear value prop |
| Loading states present | Skeletons or spinners for async content |
| Error states present | 404, empty states handled |
| Consistent spacing/typography | Design tokens used, not arbitrary px values |
| RTL support (if Arabic content) | `dir="rtl"` and proper font |
| Favicon present | `<link rel="icon">` |

**Scoring:** Each check = ~8 points. Max 100.

---

## 7. Technical (الجانب التقني)

**What to check:**

| Check | Pass Condition |
|-------|----------------|
| Valid HTML (no unclosed tags, wrong nesting) | W3C-valid structure |
| No JavaScript console errors | No obvious error patterns in code |
| Structured data / JSON-LD | At least one schema block |
| `<meta charset="UTF-8">` | Present in `<head>` |
| CSS not duplicated / bloated | No major redundancy |
| Images have explicit width/height | Prevents CLS |
| `loading="lazy"` on below-fold images | Present |
| Fonts loaded with `font-display: swap` | Prevents FOIT |
| HTTP/2 (inferred from server config) | Modern hosting |
| 404 page exists | Custom 404 page |
| Service Worker / PWA manifest (if applicable) | For PWA projects |
| No mixed content (HTTP assets on HTTPS page) | All assets HTTPS |

**Scoring:** PageSpeed `best-practices` score as base, adjusted by code findings.

---

## 8. Social Media (وسائل التواصل الاجتماعي)

**What to check:**

| Tag | Expected | Impact |
|-----|----------|--------|
| `og:title` | Present on all shareable pages | High |
| `og:description` | 50–200 chars | High |
| `og:image` | 1200×630px minimum | High |
| `og:url` | Canonical URL | Medium |
| `og:type` | `website` or `article` | Medium |
| `og:locale` | Set correctly (e.g., `ar_SA`, `de_DE`) | Medium |
| `twitter:card` | `summary_large_image` | High |
| `twitter:title` | Present | Medium |
| `twitter:description` | Present | Medium |
| `twitter:image` | Same as OG image or custom | Medium |
| LinkedIn compatible (OG fallback) | OG tags cover this | Low |
| WhatsApp preview works | OG tags cover this | High (Arab market) |

**Scoring:** Each present and valid tag = proportional points. OG image correct size is worth double.

---

## Dimension Weights for Overall Score

| Dimension | Weight |
|-----------|--------|
| Performance | 20% |
| SEO | 18% |
| Accessibility | 15% |
| Security | 15% |
| UX & Design | 12% |
| Content | 10% |
| Technical | 6% |
| Social Media | 4% |

**Overall Score** = Σ (dimension_score × weight)

---

## Generating Recommendations

For every failing check, write a recommendation card with:

```
Title: Short imperative (e.g., "Add meta descriptions to all pages")
Description: What it is, why it matters, exact fix
Impact: High | Medium | Low
Effort: Easy (< 1h) | Medium (1–4h) | Hard (> 4h)
Category: [which of the 8 dimensions]
Code example: (optional, when a snippet clarifies the fix)
```

Sort order in dashboard:
1. High Impact + Easy effort  ← quick wins (most important for user)
2. High Impact + Medium effort
3. High Impact + Hard effort
4. Medium Impact + Easy effort
5. ...etc
