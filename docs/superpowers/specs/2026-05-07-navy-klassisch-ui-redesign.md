# Open-Datenschutzcenter — UI-Redesign Spec: Navy Klassisch

## Ziel

Komplette Überarbeitung der Benutzeroberfläche des Open-Datenschutzcenters. Das bestehende Material Design 3 wird durch ein neues, eigenständiges Design-System ersetzt: **Navy Klassisch** — ein seriöser, professioneller Look nach Vorbild von Kanzleien und Finanzinstituten.

---

## Design-Prinzipien

1. **Vertrauen durch Typografie** — Klare Hierarchie, großzügige Schriftgrößen, keine verspielten Elemente
2. **Reduktion auf das Wesentliche** — Kein Glassmorphism, keine übermäßigen Schatten oder Effekte
3. **Farbe mit Zurückhaltung** — Navy als Primär, Slate für Neutral, dezente Farbakzente für Module
4. **Konsistenz in allen Modulen** — Gleiches Raster, gleiche Komponenten, gleiche Interaktionen

---

## Tailwind Config — Design Tokens

### Erweiterung `tailwind.config.js`

```js
module.exports = {
  // ... bestehender Content-Scan bleibt
  theme: {
    extend: {
      fontFamily: {
        sans: ['Inter', 'system-ui', 'sans-serif'],
      },
      colors: {
        primary: {
          DEFAULT: '#0F172A',
          50:   '#F8FAFC',
          100:  '#F1F5F9',
          200:  '#E2E8F0',
          300:  '#CBD5E1',
          400:  '#94A3B8',
          500:  '#64748B',
          600:  '#475569',
          700:  '#334155',
          800:  '#1E293B',
          900:  '#0F172A',
          950:  '#020617',
        },
        accent: {
          DEFAULT: '#0369A1',
          50:   '#F0F9FF',
          100:  '#E0F2FE',
          200:  '#BAE6FD',
          300:  '#7DD3FC',
          400:  '#38BDF8',
          500:  '#0EA5E9',
          600:  '#0284C7',
          700:  '#0369A1',
          800:  '#075985',
          900:  '#0C4A6E',
        },
        success:  { DEFAULT: '#059669' },
        warning:  { DEFAULT: '#D97706' },
        danger:   { DEFAULT: '#DC2626' },
      },
    },
  },
}
```

**Mapping der alten Modul-Farben:**
Die bestehenden Modul-spezifischen Tailwind-Colors (`vvt`, `dsfa`, `tom`, `kontakt`, `datenweitergabe`, `av`, `formular`, `policy`, `software`, `task`, `loeschkonzept`, `datenkategorie`) bleiben als Farbpaletten erhalten, werden aber NUR noch als subtile Akzent-Elemente verwendet (Farbpunkte, Badges), nicht mehr als Card-Hintergründe.

---

## Typografie

| Verwendung | Schrift | Größe | Gewicht |
|---|---|---|---|
| Seiten-Titel (H1) | Inter | 22px / 1.375rem | 600 |
| Abschnitt (H2) | Inter | 17px / 1.063rem | 600 |
| KPI-Zahlen | Inter | 32px / 2rem | 600 |
| Labels, Header | Inter | 13px / 0.8125rem | 600 |
| Body-Text | Inter | 14px / 0.875rem | 400 |
| Sub-Info, Badges | Inter | 12px / 0.75rem | 400/500 |
| Sidebar-Links | Inter | 13px / 0.8125rem | 400 (aktiv: 500) |

**Google Font Import:**
```css
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap');
```

> **Hinweis:** Google Fonts werden lokal gehostet (DSGVO-konform). Die Roboto-Font kann entfernt werden, da sie nicht mehr verwendet wird.

---

## Shell / Layout

### App-Shell (authentifiziert) — `base.html.twig`

```
+------------------+----------------------------------------+
| Sidebar          | Topbar                                 |
| (Navy-800,       | (White, border-bottom)                 |
|  240px breit,    |                                        |
|  fixiert links)  +----------------------------------------+
|                  | Content-Bereich                        |
| Logo             | (Slate-50 Background)                  |
| Nav: Team sel.   |                                        |
|  • Dashboard     |  Container: max-w-6xl, mx-auto         |
|  • VVT           |                                        |
|  • TOMs          |  Cards: White, border Slate-200        |
|  • DSFA          |  Tabellen: gestreift, klare Header     |
|  • Aufgaben      |                                        |
|  • ...           |                                        |
|                  +----------------------------------------+
| Team-Selector    | Footer (White, border-top)             |
+------------------+----------------------------------------+
```

- **Sidebar:** `bg-primary-800` (#1E293B), `w-60`, fixiert, volle Höhe
  - Textfarbe: `#94A3B8` (Slate-400) für inaktive Links
  - Aktiver Link: `text-white` mit `bg-primary-700` Hintergrund, `rounded-md`
  - Team-Selector oben, Logo-Bereich, Navigation via KNP-Menü
  - Keine abgerundeten Ecken am Sidebar-Container (rechteckig, nicht `rounded-r-2xl`)
- **Topbar:** `bg-white`, `border-b border-primary-200`, `h-12`, flex
  - Links: Breadcrumb/Seiten-Titel (13px, Semibold)
  - Rechts: Team-Toggle, User-Menü, Benachrichtigungen
- **Content:** `bg-primary-50` (#F8FAFC), `p-6`
  - `max-w-6xl mx-auto` als Default-Container
- **Footer:** `bg-white`, `border-t border-primary-200`, Text `text-sm text-primary-500`

### Öffentliche Shell — `baseRegistration.html.twig`

- Zentriertes Layout, kein Sidebar
- `min-h-screen bg-primary-50`, flex-center
- Card: `bg-white border border-primary-200`, `max-w-md w-full`
- Logo/App-Name zentriert über der Card

### Customer-Facing Shell — `client_request/base.html.twig`

Wie öffentliche Shell, aber mit Footer-Disclaimer

---

## Komponenten

### Buttons

| Typ | Klasse | Styling |
|---|---|---|
| Primär | `.btn-primary` | `bg-primary-900 text-white px-4 py-2 rounded-md text-sm font-medium hover:bg-primary-800` |
| Sekundär | `.btn-outline` | `bg-white text-primary-900 border-1.5 border-primary-900 px-4 py-2 rounded-md text-sm font-medium hover:bg-primary-50` |
| Tertiär | `.btn-ghost` | `bg-white text-primary-600 border border-primary-200 px-4 py-2 rounded-md text-sm font-medium hover:bg-primary-50` |
| Danger | `.btn-danger` | `bg-red-600 text-white px-4 py-2 rounded-md text-sm font-medium hover:bg-red-700` |
| Link | `.btn-link` | `text-accent-700 text-sm font-medium hover:text-accent-800` |

- Hover: `transition-colors duration-150`
- Keine `::after` Ripple-Effekte
- Keine `rounded-full` — alle Buttons haben `rounded-md`

### Cards

```html
<div class="bg-white border border-primary-200 rounded-lg p-5">
  <h3 class="text-[17px] font-semibold text-primary-900">Titel</h3>
  <p class="text-sm text-primary-600">Beschreibung</p>
</div>
```

- Aktiv hervorgehobene Cards: `border-l-[3px] border-l-primary-900`
- Modul-Akzent: Farbiger Punkt links vom Titel (8x8px, `rounded-sm`)

### Tabellen

- Header: `bg-primary-50 text-xs font-semibold text-primary-500 uppercase tracking-wide`
- Zeilen: `bg-white` / `bg-primary-50` im Zebra-Streifen
- Hover: `hover:bg-primary-100/50`
- Borders: `divide-y divide-primary-100`
- Badges: `text-xs px-2 py-0.5 rounded font-medium`
  - Aktiv: `bg-green-50 text-green-700`
  - Inaktiv: `bg-red-50 text-red-700`
  - Warnung: `bg-amber-50 text-amber-700`
- Pagination: Navy-900 für aktive Seite, `border border-primary-200` für inaktive

### Formulare

- Labels: `text-[13px] font-medium text-primary-700`
- Inputs: `w-full border border-primary-200 rounded-md px-3 py-2 text-sm focus:ring-2 focus:ring-accent-500 focus:border-accent-500`
- Deaktiviert: `bg-primary-50 text-primary-400 cursor-not-allowed`
- Checkboxen/Radios: `w-4 h-4 text-accent-600 border-primary-300`
- Fieldset: `bg-white border border-primary-200 rounded-lg p-5 mb-5`
- Legend: `text-[13px] font-semibold text-primary-900 px-2`
- Pflichtfelder: `after:content-['_*'] after:text-red-600`
- Fehler: `border-red-500`, Fehlertext `text-red-600 text-xs mt-1`

### Modale

- Overlay: `fixed inset-0 bg-primary-950/50 z-50`
- Dialog: `bg-white rounded-lg max-w-lg w-full mx-4 p-6 shadow-xl`
- Header mit Titel + Schließen-Button
- Footer mit Cancel + Aktion-Buttons

### Snackbar / Toasts

- Position: `fixed bottom-4 left-4 z-50`
- Styling: `bg-primary-900 text-white px-4 py-3 rounded-md text-sm shadow-lg`
- Auto-Dismiss: 5 Sekunden
- Error: `bg-red-700 text-white`

### Tabs

- Container: Border-bottom als Trennlinie
- Tab-Button: `text-sm px-4 py-2 border-b-2 border-transparent`
- Aktiver Tab: `border-b-2 border-primary-900 text-primary-900 font-medium`
- Inaktiver Tab: `text-primary-500 hover:text-primary-700`

---

## Seiten

### Dashboard

- 3 KPI-Cards oben (VVT, DSFA, Aufgaben) mit Zahlen + Trend-Indikator
- Schnellzugriff: 2×2 Grid mit Modullinks (Farbpunkt + Text)
- Letzte Änderungen: Zeitgesteuerte Aktivitätsliste
- Flow-Chart: vis.js-Netzwerkdiagramm in Card-Container

### Login / Auth

- Zentrierte Card, 380px breit
- Logo/App-Name zentriert oben
- Zwei Input-Felder (E-Mail, Passwort)
- Navy-900 CTA-Button, volle Breite
- Links: "Passwort vergessen?" links, "Registrieren" rechts

### Listenansicht (pro Modul)

- Toolbar: Titel + Zähler links, Filter + "Neu"-Button rechts
- DataTable mit Zebra-Streifen, Sortier-Header
- Badges für Status
- "Details"-Link pro Zeile
- Pagination unten

### Detail-/Formularseite

- Zurück-Link oben
- Abschnitte als Fieldsets
- Save/Abbrechen-Buttons am Ende
- Inheritance-Info als Alert-Banner

---

## Modul-Farbakzente

Jedes Modul behält seinen Farbakzent als subtiler Indikator:

| Modul | Akzentfarbe | Tailwind |
|---|---|---|
| VVT | Emerald | `bg-emerald-500` (8px Dot) |
| DSFA | Green | `bg-green-500` |
| TOM | Sky | `bg-sky-500` |
| Kontakte | Purple | `bg-purple-500` |
| Datenweitergabe | Violet | `bg-violet-500` |
| AV | Fuchsia | `bg-fuchsia-500` |
| Formulare | Amber | `bg-amber-500` |
| Policies | Zinc | `bg-zinc-500` |
| Software | Blue | `bg-blue-500` |
| Aufgaben | Cyan | `bg-cyan-500` |
| Löschkonzept | Orange | `bg-orange-500` |
| Datenkategorien | Lime | `bg-lime-500` |

Die bestehenden `vvt`, `dsfa` etc. Tailwind-Tokens bleiben in der Config erhalten für Badges und Farbpunkte. Cards und Buttons nutzen diese Farben NICHT mehr als Hauptfarbe.

---

## Dark Mode

Dark Mode wird unterstützt, ist aber nicht der Default. Schema:

| Element | Light | Dark |
|---|---|---|
| Background | `#F8FAFC` | `#0F172A` |
| Cards | `#FFFFFF` | `#1E293B` |
| Text | `#0F172A` | `#F1F5F9` |
| Muted | `#475569` | `#94A3B8` |
| Borders | `#E2E8F0` | `#334155` |
| Sidebar | `#1E293B` | `#020617` |

---

## Zu entfernende Legacy-Elemente

1. `templates/base/__sidenav.html.twig`: `rounded-r-2xl` Klasse entfernen
2. `assets/styles/tailmater.css`: Material-Design-Typografie und Button-Ripple-Effekte ersetzen
3. `assets/styles/colors.css`: Card-Hintergrundfarben (`bg-vvt-50` etc.) entfernen, nur Dot- und Badge-Farben behalten
4. `assets/scripts/tailmater.js`: Modul `Theme` umbenennen, Dark-Mode-Logik anpassen
5. `assets/fonts/`: Roboto und Poppins entfernen, Inter lokal einbinden
6. `public/`: Legacy-Poppins-Font und Login-Hintergrundvideo entfernen
7. `templates/bundles/FOSUserBundle/`: Login-Templates neu schreiben

---

## Implementierungs-Reihenfolge

1. **Tailwind Config + Global CSS** — Inter Font, neue Primärfarben, Tailwind Layer
2. **Shell-Templates** — `base.html.twig`, `baseRegistration.html.twig`, Sidebar, Topbar, Footer
3. **Auth-Seiten** — Login, Registrierung, Passwort-Reset
4. **Dashboard** — KPI-Cards, Schnellzugriff, Aktivitätsliste
5. **Listenansicht (VVT als erstes Modul)** — Tabelle, Filter, Pagination
6. **Detail-/Formularseite (VVT)** — Fieldset, Formulare, Buttons
7. **Alle weiteren Module** — Übernahme des etablierten Patterns
8. **Dark Mode** — `.dark` Klasse und Theme-Toggle
9. **Aufräumen** — Legacy CSS, Fonts, JS entfernen
