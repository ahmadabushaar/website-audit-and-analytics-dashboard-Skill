# Brand Extraction Guide

How to read brand tokens from any project type, so the dashboard looks native to the site.

---

## Step 1 — Identify the Project Type

```
package.json exists?
  ├─ "react" or "next" → React project
  ├─ "vue" or "nuxt"   → Vue project
  └─ no framework      → Plain HTML

tailwind.config.* exists? → Tailwind project
*.css with :root { --vars } → CSS custom properties
design-tokens.json exists  → Design token file
```

---

## Step 2 — Read Brand Tokens by Project Type

### Type A: Tailwind + CSS Variables (most common)

**Read these files in priority order:**

1. `src/index.css` or `src/styles/globals.css` — look for `:root { ... }` block
2. `tailwind.config.ts` or `tailwind.config.js` — look for `theme.extend.colors`
3. `src/styles/tokens.css` or any file named `*tokens*`, `*variables*`, `*theme*`

**What to extract from CSS variables:**
```css
:root {
  --background: ...      → page background
  --foreground: ...      → main text color
  --card: ...            → card surface
  --card-foreground: ... → text on cards
  --primary: ...         → brand accent color (buttons, links, highlights)
  --primary-foreground:  → text on primary buttons
  --muted: ...           → subtle backgrounds
  --muted-foreground: .. → secondary text
  --border: ...          → borders, dividers
  --destructive: ...     → error/danger color
  --radius: ...          → border radius
}
```

**Font families — read from:**
- `body { font-family: ... }` in CSS files
- `@font-face` declarations
- `tailwind.config` → `theme.fontFamily`
- The `<html>` or `<body>` tag's class names (e.g., `font-sans`, `font-inter`)

### Type B: Tailwind with theme config only (no CSS vars)

Read `tailwind.config.ts`:
```javascript
theme: {
  extend: {
    colors: {
      primary: '#3B9EEA',   // ← use this
      background: '#000000',
      // ...
    },
    fontFamily: {
      sans: ['Inter', 'Cairo', 'sans-serif']  // ← use this
    }
  }
}
```

Convert these to CSS variables in the generated dashboard:
```css
:root {
  --primary: #3B9EEA;
  --background: #000000;
  --font-body: 'Inter', 'Cairo', sans-serif;
}
```

### Type C: Plain HTML / Vanilla CSS

Read `styles.css` or `style.css`:
- Look for `:root` custom properties
- Look for repeated color hex values (most-used = primary brand color)
- Look for `body` font-family declaration

If no design system exists: use the most prominent color in the UI (hero button, active nav, links)
as `--primary`, and infer dark/light theme from `background-color` on `body`.

### Type D: Vue / Nuxt

Same as Type A — check `assets/styles/main.css`, `assets/css/variables.css`,
or `nuxt.config.ts` → `css` array for the main stylesheet.

---

## Step 3 — Extract the 10 Values You Need

From whatever you find above, populate this object before generating the dashboard:

```javascript
const brand = {
  // Colors (as valid CSS values — hex, hsl(), rgb(), or var() references)
  bgPage:       '#000000',           // page background
  bgCard:       '#111111',           // card/panel surface
  textMain:     '#ffffff',           // body text
  textMuted:    '#aaaaaa',           // secondary/caption text
  primary:      '#3B9EEA',           // brand accent
  primaryText:  '#ffffff',           // text on primary color
  border:       '#333333',           // borders
  danger:       '#ef4444',           // error/fail color
  
  // Typography
  fontHeading:  "'Poppins', 'Cairo', sans-serif",
  fontBody:     "'Inter', 'Cairo', sans-serif",
  
  // Style
  borderRadius: '0.5rem',            // card/button corner radius
  isDark:       true,                // true = dark theme
  isRTL:        false,               // true = Arabic/Hebrew RTL layout
}
```

---

## Step 4 — Handle Missing Values

If a value isn't found, use these safe defaults:

```javascript
const defaults = {
  bgPage:       isDark ? '#0a0a0a' : '#ffffff',
  bgCard:       isDark ? '#141414' : '#f8f9fa',
  textMain:     isDark ? '#f1f5f9' : '#0f172a',
  textMuted:    isDark ? '#94a3b8' : '#64748b',
  primary:      '#3b82f6',           // neutral blue, works everywhere
  primaryText:  '#ffffff',
  border:       isDark ? '#1e293b' : '#e2e8f0',
  danger:       '#ef4444',
  fontHeading:  'system-ui, sans-serif',
  fontBody:     'system-ui, sans-serif',
  borderRadius: '0.5rem',
  isDark:       true,                // default to dark
  isRTL:        false,
}
```

**Determining isDark:** background lightness < 50% = dark theme.
HSL format: the `L` value. Hex: convert R+G+B / 3 → if < 128, it's dark.

---

## Step 5 — Applying Brand to Dashboard

### For plain HTML output:
Inject the brand values as CSS custom properties in a `<style>` block at the top:
```html
<style>
  :root {
    --dash-bg:      #000000;
    --dash-card:    #111111;
    --dash-text:    #ffffff;
    --dash-muted:   #aaaaaa;
    --dash-primary: #3B9EEA;
    --dash-border:  #333333;
    --dash-danger:  #ef4444;
    --dash-radius:  0.5rem;
    --dash-font-h:  'Poppins', 'Cairo', sans-serif;
    --dash-font-b:  'Inter', 'Cairo', sans-serif;
  }
</style>
```

Use `--dash-*` prefixed names so they don't conflict with the site's own variables.

### For React/Tailwind output:
Reference the existing CSS variables directly (`var(--primary)`, `var(--background)`, etc.)
since the dashboard lives inside the same CSS scope as the rest of the app.

Use Tailwind utility classes matching what the project already uses:
- `bg-background`, `text-foreground`, `bg-card`, `text-muted-foreground`
- `border-border`, `text-primary`, `bg-primary`

---

## Common Patterns in the User's Projects

The user (based on Example Elektro GmbH) typically uses:
- **Stack**: React + TypeScript + Tailwind CSS + shadcn/ui components
- **Theme**: Dark (black background, white text)
- **Primary**: Blue — HSL `207 77% 54%` ≈ `#3B9EEA`
- **Font**: Poppins (headings) + Inter + Cairo (body), with Cairo as Arabic fallback
- **CSS vars in**: `src/index.css` → `:root { }` block
- **RTL**: Not default, but Cairo font is included for Arabic pages

For other projects: always read fresh — don't assume these values.
