# Datenschutz-Compliance für Analytics-Systeme

Rechtlicher Rahmen für Website-Analytics in Deutschland (Stand: 2025/2026).
Dieser Leitfaden gilt für ALLE generierten Tracker und Dashboard-Seiten.

> **Wichtig:** Deutsches Datenschutzrecht entwickelt sich kontinuierlich.
> Vor dem Go-Live immer die aktuellen Stellungnahmen der Aufsichtsbehörden prüfen:
> - BfDI: bfdi.bund.de
> - DSK: datenschutzkonferenz-online.de
> - LDI NRW (für NRW-ansässige Betreiber): ldi.nrw.de
> - Und ggf. die Landesbehörde des jeweiligen Bundeslandes

---

## Rechtlicher Rahmen

| Gesetz | Inhalt | Relevanz |
|--------|--------|----------|
| **DSGVO** (EU 2016/679) | Grundverordnung: Grundsätze, Rechtsgrundlagen, Betroffenenrechte | Basisrahmen |
| **BDSG** | Deutsches Ausführungsgesetz zur DSGVO | Ergänzungen für Deutschland |
| **TTDSG** §25 | Einwilligung für jede Speicherung auf dem Endgerät (Cookies, localStorage, SessionStorage) | Tracking-Einwilligung |
| **ePrivacy-VO** | Geplante EU-Verordnung (noch nicht in Kraft) | Wird TTDSG §25 ablösen — beobachten |

---

## Was der generierte Tracker zwingend einhalten muss

### 1. Einwilligung vor jeder Speicherung (TTDSG §25)

Jede Speicherung auf dem Endgerät des Nutzers — auch localStorage, sessionStorage, Cookies — erfordert eine **vorherige, informierte, freiwillige und eindeutige Einwilligung** (Opt-In).

```js
// Tracker darf ERST nach Einwilligung starten:
function hasAnalyticsConsent() {
  try {
    return JSON.parse(localStorage.getItem('cookie-consent') || '{}').analytics === true
  } catch { return false }
}

// Einwilligung muss jederzeit widerrufbar sein:
// → Im Cookie-Banner: "Einwilligung widerrufen" muss genauso leicht erreichbar sein
//   wie das Erteilen der Einwilligung (DSGVO Art. 7(3))
```

**Unzulässig:**
- Opt-Out-Lösungen (Tracking standardmäßig aktiv, Nutzer muss abwählen)
- Vorausgewählte Checkboxen
- Tracking ohne sichtbaren Cookie-Banner
- "Berechtigtes Interesse" als Rechtsgrundlage für Analytics (von deutschen DPAs abgelehnt)

---

### 2. Datensparsamkeit (DSGVO Art. 5(1)(c))

Nur das Minimum an Daten erheben, das für den Zweck notwendig ist.

**Erlaubt (pseudonymisiert):**
```js
// Session-ID: gehashter Wert, kein direkter Identifier
const visitorId = await crypto.subtle.digest(
  'SHA-256',
  new TextEncoder().encode(navigator.userAgent + Date.now())
).then(buf => Array.from(new Uint8Array(buf)).map(b => b.toString(16)).join('').slice(0, 16))
```

**Nicht erheben:**
- Vollständige IP-Adressen (sind personenbezogene Daten — BVerwG bestätigt)
- Geräte-Fingerprints die zur eindeutigen Identifikation reichen
- Namen, E-Mail, Telefon ohne separaten Verarbeitungsgrund
- Tastatureingaben oder Mausbewegungsprofile

**IP-Anonymisierung:** Falls die IP irgendwo gespeichert wird (z.B. Supabase-Logs), muss das letzte Oktett nullgestellt werden (xxx.xxx.xxx.0).

---

### 3. Speicherbegrenzung (DSGVO Art. 5(1)(e))

Analytics-Daten dürfen nicht unbegrenzt aufbewahrt werden.

```sql
-- Empfohlene Aufbewahrungsfristen:
-- analytics_sessions: 90 Tage
-- analytics_events: 90 Tage
-- analytics_conversions: 12 Monate (Geschäftszweck)

-- Automatisches Löschen via Supabase scheduled function oder pg_cron:
DELETE FROM analytics_sessions WHERE started_at < NOW() - INTERVAL '90 days';
DELETE FROM analytics_events WHERE created_at < NOW() - INTERVAL '90 days';
DELETE FROM analytics_conversions WHERE created_at < NOW() - INTERVAL '12 months';
```

**Dem Nutzer immer mitteilen**, wie lange seine Daten gespeichert werden (Datenschutzerklärung).

---

### 4. Zweckbindung (DSGVO Art. 5(1)(b))

Analytics-Daten dürfen NUR für den angegebenen Zweck (Website-Analyse / Verbesserung) genutzt werden.
Unzulässig: selbe Daten für Werbung, Profiling oder Weitergabe an Dritte ohne neue Einwilligung.

---

### 5. Auftragsverarbeitung (DSGVO Art. 28)

Jeder externe Dienst, der personenbezogene Daten verarbeitet, benötigt einen **Auftragsverarbeitungsvertrag (AVV)**.

| Dienst | AVV verfügbar | Link |
|--------|--------------|------|
| **Supabase** | Ja | supabase.com/privacy → DPA |
| **Anthropic** | Ja (für API-Kunden) | anthropic.com/legal/privacy → DPA on request |
| **Google PageSpeed** | Daten werden nicht gespeichert | kein AVV nötig |

**Supabase EU-Region:** Unbedingt `eu-central-1` (Frankfurt) als Region wählen.
US-Regionen erfordern zusätzliche Garantien (EU-US Data Privacy Framework / SCCs).

```
Supabase Projekt → Settings → General → Region: EU Central (Frankfurt)
```

---

### 6. Datenschutzerklärung (Pflicht)

Der Betreiber muss eine Datenschutzerklärung vorhalten, die folgendes enthält:

```
✓ Welche Daten werden gesammelt (Seitenaufrufe, Klicks, Sitzungsdauer)
✓ Warum (Zweck: Website-Analyse)
✓ Rechtsgrundlage: Art. 6(1)(a) DSGVO (Einwilligung)
✓ Wie lange (Aufbewahrungsfrist, z.B. 90 Tage)
✓ Dienstleister: Supabase Inc. / Supabase EU (mit AVV)
✓ Widerspruchsrecht / Widerruf der Einwilligung
✓ Betroffenenrechte: Auskunft (Art. 15), Löschung (Art. 17), Einschränkung (Art. 18)
```

---

### 7. Betroffenenrechte implementieren

Der Betreiber muss auf Anfrage:

```
Art. 15 DSGVO — Auskunft: Welche Daten wurden gespeichert?
→ SELECT * FROM analytics_sessions WHERE visitor_id = hash(nutzerkennung)

Art. 17 DSGVO — Löschung (Recht auf Vergessenwerden):
→ DELETE FROM analytics_* WHERE visitor_id = hash(nutzerkennung)

Art. 18 DSGVO — Einschränkung der Verarbeitung
Art. 20 DSGVO — Datenübertragbarkeit (JSON-Export)
```

**Im Dashboard:** Ein Admin-Bereich oder Kontaktmöglichkeit für Datenschutzanfragen vorsehen.

---

## Was der Skill dem Nutzer mitteilen muss

Beim Generieren des Trackers immer diesen Hinweis ausgeben:

```
⚠️ Datenschutz-Checkliste (vor Go-Live):
□ Cookie-Banner mit Opt-In für Analytics ist aktiv
□ Datenschutzerklärung erwähnt das Analytics-System
□ AVV mit Supabase ist unterzeichnet
□ Supabase-Region ist EU (Frankfurt), nicht US
□ Aufbewahrungsfristen sind konfiguriert (empfohlen: 90 Tage)
□ Betroffenenanfragen können bearbeitet werden (Auskunft + Löschung)
□ Bei Anthropic AI-Analyse: keine personenbezogenen Daten im Prompt senden
```

---

## Anthropic AI-Panel: Besondere Vorsicht

Beim Senden von Daten an die Anthropic API:

```js
// ERLAUBT: aggregierte, anonymisierte Statistiken
const prompt = `Sessions: 142, Conv-Rate: 3.2%, Top-Seite: /leistungen`

// VERBOTEN: personenbezogene Daten im Prompt
// Niemals: IP-Adressen, Namen, E-Mail-Adressen, visitor_id-Hashes
// Niemals: Daten, die auf einzelne Personen zurückführbar sind
```

Anthropic verarbeitet Prompt-Daten auf US-Servern.
Aggregierte Statistiken ohne Personenbezug fallen nicht unter DSGVO.

---

## Aktuelle Rechtsentwicklungen beobachten

Der Skill muss beim Generieren von Tracking-Code den Nutzer darauf hinweisen:

> "Deutsches Datenschutzrecht entwickelt sich. Prüfe vor dem Go-Live:
> - DSK-Beschlüsse: datenschutzkonferenz-online.de
> - BfDI-Meldungen: bfdi.bund.de
> - Deine zuständige Landesbehörde (z.B. LDI NRW für Nordrhein-Westfalen)
> - ePrivacy-Verordnung: aktueller Stand der EU-Gesetzgebung"

Insbesondere prüfen:
- Neue Stellungnahmen zu Consent-Management-Plattformen (CMPs)
- Entscheidungen zu Supabase / US-Cloud-Diensten
- Status der ePrivacy-Verordnung (ersetzt ggf. TTDSG §25)
- Neue Urteile zu Analytics-Tools (Entwicklung seit Google Analytics 2022)
