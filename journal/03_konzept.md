# 3. Konzept

## 3.1 Idee

KB ToDo ist eine minimalistische Single Page App. Zwei Tabs:

- **Meine TODOs** — die Liste aller gespeicherten Aufgaben
- **Erstellen** — das Formular zum Anlegen / Bearbeiten

Dazu globale UI-Elemente: Header mit Theme-Toggle, Footer, Modal für Lösch-Bestätigung, Toast-Container für kurze Feedback-Meldungen.

## 3.2 Architektur (logische Schichten)

Obwohl alles in einer Datei lebt, trenne ich den Code logisch in Schichten:

```
┌────────────────────────────────────────────┐
│ EVENTS (Click, Submit, Input)              │ ← User-Interaktion
├────────────────────────────────────────────┤
│ HANDLERS (handleSubmit, handleListClick)   │ ← Reaktion auf Events
├────────────────────────────────────────────┤
│ VALIDATION (validateTitle, ...)            │ ← Eingabe-Prüfung
├────────────────────────────────────────────┤
│ DATA (getTodos, saveTodos)                 │ ← localStorage I/O
├────────────────────────────────────────────┤
│ RENDER (renderCard, renderList)            │ ← DOM-Ausgabe
└────────────────────────────────────────────┘
```

Jede Schicht ruft nur "abwärts" - das macht den Code wartbar. Beispiel: Render-Funktionen lesen Daten, schreiben aber nie zurück. Handler orchestrieren mehrere Schichten.

## 3.3 State

State ist minimal und liegt grösstenteils im DOM bzw. localStorage:

- `todos[]` — die einzige Datenquelle, in localStorage persistiert
- `deleteId` — Modul-Variable, merkt sich beim Modal-Öffnen welches TODO gelöscht werden soll
- `lastFocused` — für Focus-Restore nach Modal-Schliessen
- HTML-Hidden-Field `#todoId` — leer = "Neuanlage", befüllt = "Bearbeiten"

Kein Redux, kein Observer-Pattern - der Code wird sonst künstlich aufgebläht.

## 3.4 Single Source of Truth

`getTodos()` ist der einzige Weg, an die Daten zu kommen. `saveTodos()` der einzige Weg, sie zu schreiben. Wenn ich später mal von localStorage auf IndexedDB wechseln will, muss ich nur diese zwei Funktionen anpassen.

## 3.5 Tab-Switching

Beide Views (`#viewList`, `#viewCreate`) liegen immer im DOM. Per CSS-Klasse `.active` wird umgeschaltet:

```css
.view { display: none; }
.view.active { display: block; }
```

Vorteil: Kein Reload, kein React-Router, kein History-API nötig. Browser-Back-Button funktioniert dann zwar nicht für Tabs, aber das ist bei einer so kleinen App akzeptabel.

## 3.6 Eisenhower-Matrix als Logik

Die Priorität ist kein Eingabe-Feld, sondern ein berechneter Wert.

```js
function calculatePriority(isImportant, isUrgent) {
  if (isImportant && isUrgent) return 1;     // Sofort
  if (isImportant && !isUrgent) return 2;    // Einplanen
  if (!isImportant && isUrgent) return 3;    // Abgeben
  return 4;                                   // Weg damit
}
```

Live-Anzeige im Formular: Sobald eine der zwei Checkboxen sich ändert, wird `updatePriorityDisplay()` getriggert und das Label + die Farbe aktualisiert.

## 3.7 Suche

Live-Filter im Eingabefeld - bei jedem Tastendruck wird `refreshList()` aufgerufen und die Liste neu gerendert. Gematcht wird gegen Titel, Autor und Kategorie (case-insensitive).

Bei einem grösseren Datenbestand würde ich debouncen, bei <100 TODOs ist es unnötig.

## 3.8 Validierung

Browser-Validierung ist **aus** (`<form novalidate>`). Stattdessen eine Validate-Funktion pro Feld:

```
validateTitle(value)      → '' wenn ok, sonst Fehlertext
validateAuthor(value)
validateDescription(value)
validateType(isEvent)
validateCategory(value)
validateStartDate(value)
validateEndDate(endDate, startDate)   ← Cross-Field
validateProgress(value)
```

`validateForm(data)` ruft alle auf und sammelt die Fehler in einem Object `{ fieldId: errorText }`. Wenn das Object leer ist, ist die Submission erlaubt.

Warum eigene Validierung statt HTML5 `required` + `pattern`?
- Eigene deutsche Fehlertexte
- Cross-Field (Enddatum nach Startdatum) geht in HTML5 nicht
- Volle Kontrolle über Anzeige/Timing (live, on submit, on blur)

## 3.9 Persistenz-Strategie

- **Schreiben:** Nach jeder Mutation (create, update, delete) sofort `saveTodos()`.
- **Lesen:** Bei jedem Render frisch aus localStorage. Vermeidet Out-of-Sync.
- **Schlüssel:** `kbTodo_data_v1` und `kbTodo_theme`.
- **Fehlerfall:** Wenn localStorage nicht geht, wird einmal in der Console gelogt; die App läuft weiter (Daten gehen halt verloren).

## 3.10 Accessibility

- Semantisches HTML: `<header>`, `<main>`, `<section>`, `<nav>`, `<form>`, `<fieldset>`, `<legend>`
- ARIA: `role="tab"`, `aria-selected`, `aria-controls`, `aria-live`, `aria-describedby`
- Tastatur: Tab/Shift+Tab durch alle Elemente, Esc schliesst Modal
- Focus-Trap im Modal
- Visible Labels für alle Inputs
- Kontrast geprüft für Light + Dark Mode

## 3.11 Dark Mode

Über CSS Custom Properties (`--bg`, `--text`, ...) auf `:root`. Dark-Override:

```css
[data-theme="dark"] {
  --bg: #0a0a0a;
  --text: #fafafa;
  ...
}
```

Per JS wird auf `<html>` das Attribut `data-theme="dark"` oder `light` gesetzt - die ganze App färbt sich um, ohne dass ein einziges Element extra gestylt werden muss.
