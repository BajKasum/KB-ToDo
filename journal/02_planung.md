# 2. Planung

## 2.1 Zeitplan

Ich habe ungefähr 2 Wochen Zeit. Hier mein grober Plan:

| Woche | Phase | Ergebnis |
|---|---|---|
| 1 (Anfang) | Analyse + Planung | 01_analyse.md, 02_planung.md |
| 1 (Mitte) | Konzept + Wireframes | 03_konzept.md, 04_masken.md |
| 1 (Ende) | HTML-Skelett + CSS | grobes Layout sichtbar |
| 2 (Anfang) | JavaScript: Daten + CRUD | TODOs anlegen + speichern geht |
| 2 (Mitte) | JavaScript: Validierung + Suche | Eingaben werden geprüft, Suche live |
| 2 (Ende) | Polishing + Journal | Dark Mode, Modal, Toasts, Doku |

## 2.2 Technologie-Entscheid

Ich habe mich für **Vanilla** (HTML + CSS + JavaScript ohne Framework) entschieden.

**Pro Vanilla:**
- Ich verstehe wirklich was passiert
- Keine Build-Tools, kein npm, kein Webpack
- Doppelklick auf index.html und es läuft
- Kleinere Dateigrösse (nichts unnötig dabei)

**Contra:**
- Etwas mehr Code zu schreiben
- Kein Routing/State-Management out of the box

Bei einer SPA mit so überschaubarem Umfang (eine Liste + ein Formular + ein Modal) überwiegt für mich der Pro-Teil deutlich.

## 2.3 Datei-Struktur

Da SPA = **Single Page**, kommt alles in **eine** Datei: `index.html`.

```
KB ToDo/
├── index.html             # HTML + CSS (inline) + JS (inline)
├── README.md              # Kurzbeschreibung für GitHub
└── journal/               # Doku
    ├── 01_analyse.md
    ├── 02_planung.md
    ├── 03_konzept.md
    ├── 04_masken.md
    ├── 05_arbeitsphasen.md
    ├── 06_probleme.md
    └── 07_zusammenfassung.md
```

CSS und JS könnten in separate Dateien (style.css, app.js), aber:
- Aufgabe verlangt explizit "Single Page" / "in einer Datei"
- Doppelklick-Workflow funktioniert dann ohne Pfad-Probleme
- Bei dem Umfang noch übersichtlich

## 2.4 Datenmodell

Ein TODO ist ein JavaScript-Objekt:

```js
{
  id: "1234567890123",       // String (Date.now() als ID)
  title: "Projekt abgeben",   // String, max. 255
  isEvent: false,             // false = Task, true = Event
  description: "...",         // String, optional, max. 1000
  author: "Kasum",            // String, max. 20
  category: "Arbeit",         // String aus 5er-Liste
  isImportant: true,          // Boolean
  isUrgent: false,            // Boolean
  priority: 2,                // 1-4, berechnet aus Wichtig+Dringend
  startDate: "2026-06-01",    // ISO YYYY-MM-DD
  endDate: "2026-06-15",      // ISO YYYY-MM-DD
  progress: 30                // Integer 0-100
}
```

Alle TODOs zusammen sind ein Array. Wird mit `JSON.stringify()` in localStorage geschrieben und mit `JSON.parse()` wieder gelesen.

**localStorage-Key:** `kbTodo_data_v1`
(Das `_v1` lässt mir die Tür offen, später ein anderes Datenformat einzuführen ohne alte Browser-Daten zu zerschiessen.)

## 2.5 Risiken und Gegenmassnahmen

| Risiko | Massnahme |
|---|---|
| localStorage-Quota voll | try/catch um setItem, Toast bei Fehler |
| Browser ohne localStorage | try/catch, App läuft dann nur ohne Persistenz |
| XSS durch User-Eingaben | escapeHtml() vor jedem innerHTML |
| Cross-Field-Validierung (Datum) | eigene Logik in validateForm() |

## 2.6 Erfolgskriterien

- Die 7 Anforderungen aus 1.2 sind alle umgesetzt
- HTML validiert beim W3C ohne Errors
- Daten überleben Refresh
- Pflichtfelder werden mit JS validiert, eigene Fehlertexte
- Funktioniert auf Mobile (Smartphone-Breite)
- Code ist kommentiert
