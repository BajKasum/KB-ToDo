# 6. Probleme und Lösungen

Hier dokumentiere ich die konkreten Probleme, die mir während der Entwicklung begegnet sind, und wie ich sie gelöst habe.

## 6.1 Problem: W3C-Validator "Fatal Error: Changing encoding"

**Symptom:** Beim ersten Check mit dem Nu HTML Checker bekam ich:

> Fatal Error: Changing encoding ... non-streamable

**Ursache:** Ich hatte ganz oben in der Datei einen langen Kommentar stehen, und das `<meta charset="UTF-8">` kam erst danach. HTML5 verlangt aber: das Charset muss in den ersten 1024 Bytes der Datei sein. Sonst beginnt der Parser mit dem Default-Encoding (windows-1252) zu lesen und kann nicht mehr umschalten.

**Lösung:**

```html
<!DOCTYPE html>
<html lang="de" data-theme="light">
<head>
  <meta charset="UTF-8">                            ← MUSS hier oben stehen
  <meta name="viewport" content="...">
  <title>KB ToDo</title>

  <!-- Lange Kommentare kommen erst NACH dem charset -->
```

Lerneffekt: Reihenfolge im `<head>` matters.

## 6.2 Problem: Cross-Field-Validierung Enddatum ≥ Startdatum

**Symptom:** Mit `<input type="date" required>` und Browser-Validierung lässt sich nur einzeln prüfen, ob ein Datum gesetzt ist. Aber nicht, ob ein Datum nach einem anderen liegt.

**Lösung:** `<form novalidate>` setzen und alles selber machen:

```js
function validateEndDate(endDate, startDate) {
  if (!endDate) return 'Enddatum ist Pflicht';
  if (startDate && endDate < startDate) {
    return 'Enddatum muss nach dem Startdatum liegen';
  }
  return '';
}
```

Da ISO-Strings (YYYY-MM-DD) lexikographisch sortierbar sind, reicht ein simpler String-Vergleich (`endDate < startDate`).

## 6.3 Problem: Range-Slider und Number-Input synchron halten

**Symptom:** Zwei Inputs für denselben Wert (Fortschritt 0-100): ein Range-Slider und ein Number-Feld. Wenn ich einen ändere, soll der andere mitziehen.

**Lösung:** Beide bekommen einen `input`-Listener, der `syncProgressInputs(source)` aufruft. Der Parameter `source` sagt, welcher Input gerade verändert wurde - damit kein Endlos-Loop entsteht:

```js
function syncProgressInputs(source) {
  const range = document.getElementById('progressRange');
  const number = document.getElementById('progressNumber');
  if (source === 'range') number.value = range.value;
  else range.value = number.value;
}
```

Mit `input` (statt `change`) wird sofort beim Schieben aktualisiert.

## 6.4 Problem: Modal — Focus-Trap und Schliessen mit ESC

**Symptom:** Beim Öffnen des Lösch-Modals konnte ich mit Tab aus dem Modal raustabben in dahinter liegende Elemente. Auch ESC schloss nicht.

**Lösung:** Ein zentraler Keydown-Handler:

```js
function handleModalKeydown(event) {
  if (event.key === 'Escape') closeModal();
  if (event.key === 'Tab') {
    // Erstes und letztes fokussierbares Element finden
    // Wenn am Ende → springe zurück zum ersten
    // Wenn am Anfang + Shift → springe ans Ende
  }
}
```

Beim Öffnen merke ich mir `lastFocused = document.activeElement`. Beim Schliessen `lastFocused.focus()` - so springt der Fokus zurück auf den Lösch-Button der Karte.

## 6.5 Problem: XSS bei Render

**Symptom:** Ich habe TODOs zuerst mit Template-Literals direkt ins innerHTML geschrieben:

```js
list.innerHTML = `<h3>${todo.title}</h3>`;
```

Was passiert, wenn der User als Titel `<script>alert('XSS')</script>` eingibt? Der Script wird ausgeführt.

**Lösung:** `escapeHtml()`-Funktion für jede User-Eingabe vor dem Einbinden in HTML:

```js
function escapeHtml(str) {
  return String(str || '')
    .replace(/&/g, '&amp;')
    .replace(/</g, '&lt;')
    .replace(/>/g, '&gt;')
    .replace(/"/g, '&quot;')
    .replace(/'/g, '&#39;');
}

list.innerHTML = `<h3>${escapeHtml(todo.title)}</h3>`;
```

Lerneffekt: Niemals User-Input ungefiltert in `innerHTML`. Entweder `textContent` benutzen (keine HTML-Interpretation) oder escapen.

## 6.6 Problem: localStorage-Quota

**Symptom:** Theoretisch könnte localStorage voll sein (5 MB Limit pro Origin in den meisten Browsern). Dann wirft `setItem()` eine `QuotaExceededError`.

**Lösung:** try/catch + Toast:

```js
function saveTodos(todos) {
  try {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(todos));
  } catch (e) {
    showToast('Speichern fehlgeschlagen - Speicher voll?', 'error');
    console.error(e);
  }
}
```

Realistisch wird das bei dieser App nie passieren (selbst 10'000 TODOs sind kein MB).

## 6.7 Problem: Heading-Hierarchie für Validator

**Symptom:** Nu HTML Checker meckerte: "section lacks heading".

**Ursache:** Meine `<section class="view">` für die Liste hatte kein sichtbares Heading - nur ein Such-Input.

**Lösung:** `<h2 class="visually-hidden">Meine TODOs</h2>` - für Screenreader und Validator sichtbar, optisch versteckt:

```css
.visually-hidden {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border: 0;
}
```

Damit ist die Heading-Hierarchie h1 → h2 → h3 sauber, ohne dass das Design leidet.

## 6.8 Problem: Doppelte ID `priorityLabel`

**Symptom:** Validator meldete eine doppelte ID. Ich hatte das Label-Element zweimal mit derselben ID.

**Lösung:** ID einmal vergeben, beim zweiten Vorkommen `aria-labelledby` benutzen statt erneut `<label for="...">`.

## 6.9 Problem: Toast verschwindet zu schnell

**Symptom:** Erste Implementierung: Toast 1 Sekunde, dann weg. Zu kurz, man konnte nicht lesen.

**Lösung:**

```js
function showToast(message, type) {
  const toast = createToastElement(message, type);
  container.appendChild(toast);
  setTimeout(() => toast.classList.add('toast-out'), 2700);  // fade-out starten
  setTimeout(() => toast.remove(), 3000);                    // dann entfernen
}
```

3 Sekunden total, davon die letzten 300ms als Fade-Out animiert.

## 6.10 Problem: Edit-Modus zeigt nicht "Aktualisieren"

**Symptom:** Beim Klick auf "Bearbeiten" wurden die Felder zwar gefüllt, aber der Submit-Button hiess weiterhin "Speichern" - verwirrend.

**Lösung:** In `fillForm(todo)` zusätzlich:

```js
document.getElementById('formTitle').textContent = 'TODO bearbeiten';
document.getElementById('submitBtn').textContent = 'Aktualisieren';
```

Und in `resetForm()` umgekehrt zurück auf "Neues TODO" / "Speichern". Kleines UX-Detail, das viel ausmacht.

## 6.11 Problem: Suche unterscheidet Gross- und Kleinschreibung

**Symptom:** Bei der Suche "arbeit" wurden keine TODOs der Kategorie "Arbeit" gefunden.

**Lösung:** Beide Seiten auf Lowercase ziehen:

```js
const term = searchInput.value.trim().toLowerCase();
const match = todo.title.toLowerCase().includes(term)
  || todo.author.toLowerCase().includes(term)
  || todo.category.toLowerCase().includes(term);
```

## 6.12 Problem: Submit feuert auch bei Enter im Suchfeld

**Symptom:** Wenn ich im Suchfeld auf Enter gedrückt habe, hat das Formular submitted und mich auf die Listen-View geworfen.

**Ursache:** Das Suchfeld war ausserhalb des Formulars, ABER das `Enter`-Default in einem `<input type="search">` triggert ein "form submit", wenn es in einem Form steht. War es nicht - also war es ein anderes Problem.

**Lösung:** Beim Suchfeld `event.preventDefault()` für die Enter-Taste:

```js
searchInput.addEventListener('keydown', e => {
  if (e.key === 'Enter') e.preventDefault();
});
```

Alternativ: Ich habe es schliesslich gelassen, weil Live-Suche so oder so funktioniert.
