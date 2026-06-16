# KB ToDo – DUC Projekt

Eine minimalistische Single Page Application zur Verwaltung von Aufgaben und Events nach der Eisenhower-Matrix.

## Features

- TODOs erstellen, anzeigen, bearbeiten, löschen (CRUD) mit Bestätigungs-Modal
- Live-Suche nach Titel, Autor und Kategorie
- Prioritäts-System nach der Eisenhower-Matrix mit Live-Anzeige
- Persistente Speicherung im Browser (`localStorage`)
- Dark- und Light-Mode mit Persistenz
- Toast-Notifications für alle Aktionen
- Responsive Design (Mobile-first, Breakpoint 720 px)
- Vollständige JavaScript-Validierung (`<form novalidate>`)
- Accessible: ARIA-Attribute, Focus-Trap im Modal, Tastatursteuerung

## Technologien

- HTML5
- CSS3 (Vanilla, kein Framework)
- JavaScript (ES6+ Vanilla, kein Framework)
- `localStorage` als Datenspeicher

## Projekt starten

Doppelklick auf `index.html` — fertig. CSS und JavaScript sind direkt in die HTML eingebettet, es wird kein Webserver benötigt.

## Ordnerstruktur

```
KB ToDo/
├── index.html             # Single Page (HTML + CSS + JS inline)
├── README.md
└── journal/               # Projekt-Dokumentation
    ├── 01_analyse.md
    ├── 02_planung.md
    ├── 03_konzept.md
    ├── 04_masken.md
    ├── 05_arbeitsphasen.md
    ├── 06_probleme.md
    └── 07_zusammenfassung.md
```

## Prioritäts-Matrix

| Wichtig | Dringend | Priorität |
|---------|----------|-----------|
| ✓ | ✓ | 1 – Sofort erledigen |
| ✓ | ✗ | 2 – Einplanen und Wohlfühlen |
| ✗ | ✓ | 3 – Gib es ab |
| ✗ | ✗ | 4 – Weg damit |

## Kategorien

Arbeit · Sport · Reisen · Gesundheit · Finanzen

## Autor

Kasum Bajrami – DUC Projekt 2026
