# 5. Arbeitsphasen

Wie ich tatsächlich vorgegangen bin, Schritt für Schritt.

## 5.1 Phase 1: HTML-Grundgerüst (09.06.2026)

**Ziel:** Saubere semantische HTML-Struktur, ohne Styling, ohne JS-Logik.

Was ich gemacht habe:

- `<!DOCTYPE html>` + `lang="de"` + `meta charset="UTF-8"` zuerst (W3C-Validator-Vorgabe)
- `<header>` mit Brand + Theme-Toggle-Button + Tab-Navigation
- `<main>` mit zwei `<section class="view">` für Liste und Formular
- Vollständiges Formular mit allen Feldern (alle 11 Inputs aus der Aufgabe)
- Modal-Markup mit `role="dialog"`, `aria-modal`, `aria-labelledby`
- Toast-Container
- Footer mit Kontakt-Links

Wichtigster Lerneffekt: `<fieldset>` + `<legend>` für Radio- und Checkbox-Gruppen, damit Screenreader die Gruppierung verstehen.

Zwischenstand: Funktioniert noch nicht, aber W3C-Validator zeigt schon 0 Errors.

## 5.2 Phase 2: CSS Styling + Dark Mode (11.06.2026)

**Ziel:** Design, Theming, Responsive Layout.

Was ich gemacht habe:

- CSS-Reset (`*, *::before, *::after { box-sizing: border-box; ... }`)
- Design Tokens als CSS Custom Properties auf `:root`
- Dark-Mode-Variante: `[data-theme="dark"] { --bg: ...; ... }`
- Header-Styles mit Sticky-Positionierung
- Tab-Navigation mit aktivem Indikator
- TODO-Cards mit Priority-Border-Left (farbcodiert)
- Formular-Grid (2-spaltig auf Desktop, 1-spaltig auf Mobile via Media Query)
- Modal mit Backdrop, zentriert, fade-in
- Toast-Stack rechts unten
- Footer-Grid 3-spaltig

Längster Teil: Die Design-Tokens richtig zu setzen, damit Dark + Light gleichermassen lesbar sind. Habe Kontrast geprüft (mindestens 4.5:1).

Zwischenstand: Sieht aus wie eine fertige App, hat aber noch keine Funktion.

## 5.3 Phase 3: JavaScript Basis - localStorage + CRUD (12.06.2026)

**Ziel:** TODOs anlegen, anzeigen, bearbeiten, löschen, speichern.

Was ich gemacht habe:

- `getTodos()` / `saveTodos()` mit `JSON.stringify/parse` + try/catch
- `calculatePriority(important, urgent)` (Eisenhower-Logik)
- `escapeHtml()` gegen XSS - jede User-Eingabe wird vor `innerHTML` durchgejagt
- `formatDate()` ISO → DD.MM.YYYY
- `readForm()` / `resetForm()` / `fillForm(todo)`
- `renderCard(todo)` + `renderList(todos)` mit Sortierung nach Priorität
- `handleSubmit()` mit Create + Update (Update via `Object.assign`)
- `handleListClick()` mit Event Delegation für Bearbeiten + Löschen
- Modal-Logik: `openDeleteModal()`, `handleConfirmDelete()`, `closeModal()`
- `setTheme()` / `initTheme()` mit Persistenz im localStorage
- `initApp()` als zentraler Einstiegspunkt

Wichtigster Lerneffekt: Event Delegation. Statt auf jeden Bearbeiten/Löschen-Button einen Listener zu setzen, hängt EIN Listener am `#todoList` und liest aus `event.target.closest('button[data-action]')` raus, was geklickt wurde. Funktioniert auch für später hinzugefügte Cards.

Zwischenstand: CRUD funktioniert, Daten überleben Refresh.

## 5.4 Phase 4: JavaScript Erweiterung - Validierung + Suche + Live-UI (13.06.2026)

**Ziel:** Eigene JS-Validierung mit deutschen Fehlertexten, Live-Suche, Live-Feedback im Formular.

Was ich gemacht habe:

- `<form novalidate>` - Browser-Validierung aus
- Eine Validate-Funktion pro Feld (validateTitle, validateAuthor, ...)
- Cross-Field-Validierung: `validateEndDate(end, start)` prüft, dass End ≥ Start
- `validateForm(data)` sammelt alle Errors in ein Object
- `displayErrors(errors)` schreibt rote Texte unter die Felder + setzt `.invalid`-Klasse
- Live-Suche: `searchInput` → `refreshList()` filtert nach Titel/Autor/Kategorie
- `updatePriorityDisplay()` live, sobald eine der zwei Checkboxen umschaltet
- `updateCharCounters()` live für Titel + Beschreibung + Autor
- `syncProgressInputs()` Range-Slider + Number-Input bleiben synchron
- Toast-System: `showToast(message, type)` für Erfolg + Fehler

Wichtigster Lerneffekt: Cross-Field-Validierung lässt sich nicht mit HTML5 lösen. Deshalb `novalidate` und alles in JS - dafür habe ich volle Kontrolle und kann deutsche Texte zeigen.

Zwischenstand: Alle 7 Anforderungen aus Phase 1 sind erfüllt.

## 5.5 Phase 5: Doku + Reflexion (15.06.2026)

Was ich gemacht habe:

- Journal-Files: 05_arbeitsphasen.md, 06_probleme.md
- Code-Review: Alle Funktionen kommentiert
- README.md final aktualisiert

## 5.6 Phase 6: Polishing + Tests + Abgabe (16.06.2026)

Was ich gemacht habe:

- HTML beim Nu HTML Checker durchgejagt → 3 kleine Issues gefixt (Heading-Hierarchie, doppelte ID, unused for-Attribute)
- Manueller Smoketest:
  - TODO anlegen, speichern, Refresh → bleibt da
  - TODO bearbeiten, speichern → Felder werden überschrieben
  - TODO löschen mit Modal → Modal schliesst, Card weg
  - Suche live → filtert korrekt
  - Dark Mode toggeln + Refresh → bleibt im Dark Mode
  - Validierung: Pflichtfelder leer lassen → rote Fehlertexte erscheinen
  - Cross-Field: Endatum vor Start → Fehler
- 07_zusammenfassung.md geschrieben
- Letzter Commit für Abgabe
