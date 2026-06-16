# 7. Zusammenfassung

## 7.1 Was wurde umgesetzt

Eine vollständige Single Page Application namens **KB ToDo** zur Verwaltung von Aufgaben und Events:

- Tab-Navigation zwischen "Meine TODOs" und "Erstellen"
- CRUD komplett (Create, Read, Update, Delete) mit Bestätigungs-Modal beim Löschen
- Live-Suche nach Titel, Autor und Kategorie
- Eisenhower-Matrix mit den vom Auftrag vorgegebenen Labels
- Datenpersistenz über localStorage
- Vollständige JavaScript-Validierung mit `novalidate` am Formular
- Live-Updates im Formular: Prioritätsanzeige, Zeichenzähler, Range und Number synchron
- Sortierung der Liste nach Priorität
- Dark- und Light-Mode mit Persistenz
- Toast-Notifications für alle Aktionen
- Accessibility-Features wie semantisches HTML, ARIA-Attribute, Focus-Trap im Modal, Tastatursteuerung
- Responsive Design für Mobile, Tablet und Desktop

## 7.2 Bewertungskriterien

| Kriterium | Wo umgesetzt |
|---|---|
| Singlepage mit allen Feldtypen | Input, Checkbox, Radio, Dropdown, Textarea, Date, Range, Number |
| TODOs listen | `renderList()`, sortiert nach Priorität |
| TODOs suchen | Live-Filter in `refreshList()` |
| TODOs ändern (alle Felder auf einmal) | `fillForm()` und `Object.assign()` im Submit |
| TODOs löschen | Mit Bestätigungs-Modal |
| Optimierte Eingabefelder | maxlength, min/max, ARIA, Placeholders, Zeichenzähler |
| JavaScript-Validierung | 7 Validierungs-Funktionen, Cross-Field (End nach Start) |
| Datenspeicherung | localStorage mit Schlüssel `kbTodo_data_v1` |
| HTML validiert | Nu HTML Checker: 0 Errors, 0 Warnings |
| Qualität Code und Design | Modulare Struktur, Dark Mode, Modal, Toasts, Responsive |
| Journal vollständig | 7 Teile, alle Pflichtpunkte abgedeckt |

## 7.3 Was ich gelernt habe

### Technisch

- Wie localStorage funktioniert und warum man JSON.stringify und JSON.parse braucht
- Was XSS ist und wie man sich mit escapeHtml schützt
- Event Delegation für dynamisch erzeugte Buttons
- CSS Custom Properties als Basis für Theming
- HTML5-Inputs sinnvoll nutzen: type="date", type="range", type="search"
- Dass es manchmal Sinn macht die Browser-Validierung mit novalidate auszuschalten um eigene Fehlertexte zeigen zu können
- Cross-Field-Validierung (Enddatum nach Startdatum), was HTML5 nicht von selbst bietet
- Range-Slider und Number-Input synchron halten

### Konzeptionell

- Eisenhower-Matrix als nützliche Methode, Aufgaben zu strukturieren
- Separation of Concerns funktioniert auch innerhalb einer einzigen Datei, über Abschnitts-Kommentare und klare Funktionsgruppen
- Live-Feedback (Toasts, Zeichenzähler, Prio-Anzeige) macht eine App wertig
- Mobile-First denken spart später Arbeit beim Responsive-Layout

### Soft Skills

- Planung vor Implementierung. Wireframes und Datenmodell vorab haben mir später viel Refactoring erspart
- Journal parallel führen ist viel einfacher als alles am Ende zu rekonstruieren
- Iterativ vorgehen: erst HTML-Skelett, dann CSS, dann JS, Schicht für Schicht
- Validator-Feedback ernst nehmen - drei kleine Heading-Issues hätte ich sonst übersehen

## 7.4 Was ich beim nächsten Mal anders machen würde

- Bei einem grösseren Projekt CSS und JS in separate Dateien auslagern
- Drag and Drop zum Umsortieren der Karten wäre cool
- Filter zusätzlich zur Suche (nach Kategorie, Priorität, Status)
- Export und Import als JSON-Datei für Backup
- Benachrichtigungen für anstehende Enddaten
- Wiederkehrende TODOs (täglich, wöchentlich, monatlich)

## 7.5 Fazit

Das Projekt KB ToDo hat mir geholfen, einen vollständigen Entwicklungszyklus zu durchlaufen: Analyse, Planung, Konzept, Wireframes, Implementierung, Testing, Dokumentation.

Besonders die konsequente JavaScript-Validierung (mit `novalidate` am Formular) hat mir gezeigt, wie viel Kontrolle man bekommt, wenn man die Browser-Defaults bewusst abschaltet - und wie wichtig saubere Fehlertexte und visuelle Markierungen für eine gute User Experience sind. Auch der Dark- und Light-Mode über CSS Custom Properties war ein kleines Aha-Erlebnis: ein einziges Attribut auf `<html>` reicht, um die ganze App umzufärben.

Mitnehmen werde ich vor allem: klare Trennung der Verantwortlichkeiten (Daten, Validierung, Darstellung, Events) macht den Code wartbar, auch dann wenn alles in einer einzigen Datei lebt.
