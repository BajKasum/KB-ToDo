# 4. Masken / Wireframes

Bevor ich angefangen habe zu coden, habe ich die zwei Hauptmasken auf Papier skizziert und dann hier mit ASCII nochmal sauber dokumentiert.

## 4.1 View "Meine TODOs" (Liste)

```
+----------------------------------------------------+
|  [KB] ToDo                                  [☀/🌙] |
|  +----------+  +----------+                        |
|  | TODOs(3) |  | Erstellen|                        |
|  +----------+  +----------+                        |
+----------------------------------------------------+
|  [ Suche nach Titel, Autor, Kategorie...    ]      |
|                                                    |
|  +------------------------------------------+      |
|  | 1 Sofort erledigen          [Bearb] [×] |       |
|  | Projekt abgeben                          |      |
|  | Arbeit · Kasum · 01.06 - 16.06 · 80%     |      |
|  +------------------------------------------+      |
|                                                    |
|  +------------------------------------------+      |
|  | 2 Einplanen                  [Bearb] [×] |      |
|  | Sport machen                             |      |
|  | Sport · Kasum · 03.06 - 30.06 · 25%      |      |
|  +------------------------------------------+      |
|                                                    |
|  +------------------------------------------+      |
|  | 4 Weg damit                  [Bearb] [×] |      |
|  | Alte Mails löschen                       |      |
|  | Arbeit · Kasum · 04.06 - 10.06 · 0%      |      |
|  +------------------------------------------+      |
|                                                    |
+----------------------------------------------------+
|  Footer mit Kontakt + Über + Spruch                |
+----------------------------------------------------+
```

Sortierung: Priorität aufsteigend (1 zuerst).

Wenn keine TODOs vorhanden: Empty-State mit Hinweis + Button "TODO erstellen".

## 4.2 View "Erstellen" / "Bearbeiten"

```
+----------------------------------------------------+
|  Header (gleich wie oben)                          |
+----------------------------------------------------+
|                                                    |
|  Neues TODO                                        |
|  Pflichtfelder mit *                               |
|                                                    |
|  Titel *                                           |
|  [____________________________________]            |
|                                       0 / 255       |
|                                                    |
|  Typ *               Kategorie *                   |
|  ( ) Task            [Kategorie wählen ▾]          |
|  ( ) Event                                         |
|                                                    |
|  Beschreibung                                      |
|  [____________________________________]            |
|  [____________________________________]            |
|                                       0 / 1000      |
|                                                    |
|  Autor *             Eisenhower-Matrix             |
|  [____________]      [ ] Wichtig                   |
|              0/20    [ ] Dringend                  |
|                                                    |
|  Priorität                                         |
|  4 - Weg damit                                     |
|                                                    |
|  Startdatum *        Enddatum *                    |
|  [__.__.____]        [__.__.____]                  |
|                                                    |
|  Fortschritt                                       |
|  [============o------]  [  0 ]                     |
|                                                    |
|  [ Speichern ]  [ Zurücksetzen ]                   |
|                                                    |
+----------------------------------------------------+
```

Layout: Grid mit `full`-Spannweite für Felder, die einen länger gestreckten Bereich brauchen (Titel, Beschreibung, Priorität, Fortschritt). Die anderen sind 2-spaltig (auf Desktop).

Auf Mobile: alles 1-spaltig.

## 4.3 Lösch-Bestätigung (Modal)

```
+----------------------------------------------------+
|                  (dunkler Backdrop)                |
|                                                    |
|      +--------------------------------+            |
|      |  TODO löschen                  |            |
|      |                                |            |
|      |  Möchtest du dieses TODO       |            |
|      |  wirklich löschen? Diese       |            |
|      |  Aktion kann nicht rückgängig  |            |
|      |  gemacht werden.               |            |
|      |                                |            |
|      |   [ Löschen ] [ Abbrechen ]    |            |
|      +--------------------------------+            |
|                                                    |
+----------------------------------------------------+
```

ESC schliesst. Klick auf Backdrop schliesst. Fokus springt nach Schliessen zurück auf den Lösch-Button der Karte.

## 4.4 Toast (Erfolg / Fehler)

```
                                                   ┌─────────────────────────┐
                                                   │ ✓ TODO gespeichert      │
                                                   └─────────────────────────┘
```

Rechts unten, fade in / fade out nach ~3 Sekunden.

Drei Varianten:
- Success (grün) — Speichern, Löschen erfolgreich
- Error (rot) — Validierungsfehler, Speicher voll
- Info (neutral) — Theme gewechselt o.ä.

## 4.5 Responsive Verhalten

**Desktop (≥ 720px)**

- Header: Logo links, Toggle rechts in einer Zeile
- Tab-Nav darunter horizontal
- Liste: 1-Spalten-Grid mit komfortabler Breite
- Formular: 2-Spalten-Grid

**Mobile (< 720px)**

- Tab-Nav stack-bar oder gleich darunter
- Formular komplett 1-spaltig
- Cards mit weniger Padding
- Modal: 90% Bildschirmbreite

## 4.6 Farbsystem (Tokens)

| Token | Light | Dark |
|---|---|---|
| --bg | #fafafa | #0a0a0a |
| --surface | #ffffff | #18181b |
| --text | #18181b | #fafafa |
| --border | #e4e4e7 | #27272a |
| --priority-1 | #b91c1c (rot) | #ef4444 |
| --priority-2 | #b45309 (orange) | #f59e0b |
| --priority-3 | #a16207 (gelb) | #facc15 |
| --priority-4 | #71717a (grau) | #a1a1aa |

Alle Tokens sind CSS-Variablen auf `:root`, im Dark Mode auf `[data-theme="dark"]` überschrieben.
