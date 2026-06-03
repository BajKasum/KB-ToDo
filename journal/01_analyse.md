# 1. Analyse

## 1.1 Projektbeschreibung

Im Projekt soll ich eine kleine Web-App schreiben, mit der man TODOs verwalten kann. Also Aufgaben und Events anlegen, anzeigen, bearbeiten, suchen und löschen. Alles auf einer einzigen Seite, ohne dass die Seite bei jeder Aktion neu lädt. Sowas nennt man SPA (Single Page Application).

Die App heisst **KB ToDo** und läuft komplett im Browser. Ohne Server, ohne Datenbank, ohne Login. Daten werden direkt im Browser-Storage gespeichert.

## 1.2 Was die App können muss

| # | Anforderung | Beschreibung |
|---|---|---|
| 1 | TODOs erstellen | Neue Aufgaben oder Events über ein Formular anlegen |
| 2 | TODOs auflisten | Alle gespeicherten TODOs sortiert nach Priorität anzeigen |
| 3 | TODOs suchen | Live-Filter nach Titel, Autor oder Kategorie |
| 4 | TODOs ändern | Bestehende TODOs bearbeiten, alle Felder auf einmal |
| 5 | TODOs löschen | Mit Bestätigung über ein Modal |
| 6 | Speichern | Daten müssen einen Browser-Refresh überleben |
| 7 | Validierung | Alle Pflichtfelder werden mit JavaScript geprüft |

## 1.3 Datenfelder pro TODO

Aus dem Auftrag rausgeschrieben:

| Feld | Typ | Regel |
|---|---|---|
| Titel | Text | Pflicht, maximal 255 Zeichen |
| Typ | Task oder Event (Boolean) | Pflicht, Auswahl per Radio |
| Beschreibung | Mehrzeiliger Text | optional |
| Autor | Text | Pflicht, maximal 20 Zeichen |
| Kategorie | Dropdown | Pflicht, 5 Auswahlmöglichkeiten |
| Wichtig | Boolean | Checkbox |
| Dringend | Boolean | Checkbox |
| Priorität | nur Anzeige | wird aus Wichtig + Dringend berechnet |
| Startdatum | Datum | Pflicht |
| Enddatum | Datum | Pflicht, muss nach dem Startdatum liegen |
| Fortschritt | Zahl | zwischen 0 und 100 |

## 1.4 Eisenhower-Matrix

Die Priorität wird nicht selbst eingegeben sondern aus Wichtig und Dringend kalkuliert. Das ist die klassische Eisenhower-Matrix.

| Wichtig | Dringend | Stufe | Bedeutung |
|---|---|---|---|
| ja | ja | 1 (Rot) | Sofort erledigen |
| ja | nein | 2 (Orange) | Einplanen und Wohlfühlen |
| nein | ja | 3 (Gelb) | Gib es ab |
| nein | nein | 4 (Grau) | Weg damit |

## 1.5 Technische Vorgaben

- Frontend mit HTML, CSS und JavaScript
- Kein PHP, kein Backend
- Frameworks wären erlaubt, ich nehme aber Vanilla weil ich verstehen will was passiert
- Speicherung im localStorage des Browsers
- HTML muss validiert sein
- JavaScript-Code muss kommentiert sein und Coding-Standards einhalten

## 1.6 Meine 5 Kategorien

- Arbeit
- Sport
- Reisen
- Gesundheit
- Finanzen

## 1.7 Zielgruppe

Leute die ihre Aufgaben kurz strukturieren wollen, ohne sich bei einer Cloud-App registrieren zu müssen. Einfach App öffnen, TODO eintragen, fertig.

## 1.8 Was die App nicht kann

- Keine Benutzerverwaltung, kein Login
- Keine Synchronisation zwischen Geräten
- Keine Push-Benachrichtigungen
- Keine Mehrsprachigkeit, nur Deutsch
- Keine Cloud-Anbindung
