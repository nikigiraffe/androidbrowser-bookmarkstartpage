# Startseite – Übergabe

Persönliche Browser-Startseite als Ersatz für start.me. Läuft über **GitHub Pages** aus diesem Repository und wird vor allem in **Firefox und Firefox Nightly auf einem Samsung-Android-Handy** benutzt, später auch am Computer.

## Zusammenarbeit mit dem Nutzer

- Antworten auf **Deutsch (Schweiz)**: «ss» statt «ß», Anführungszeichen «…».
- Vor jeder Aufgabe kurz empfehlen, welches Claude-Modell und welchen Effort der Nutzer wählen soll (Usage sparen).
- Der Nutzer arbeitet oft **am Handy**. Dort kann er auf GitHub nur einzelne Dateien hochladen, keine Ordner. Deshalb alles in **einer Datei** halten.
- Er testet auf dem Handy und schickt Screenshots. Fixes immer für kleine Bildschirme (ca. 360–412 px breit) prüfen.
- Änderungen gehen online, indem `index.html` im Repository ersetzt wird. Nach 1–2 Minuten ist die neue Version live (Tab neu laden).

## Aufbau

- **Alles in `index.html`**: HTML, CSS und JavaScript, ohne Build-Schritt und ohne Bibliotheken.
- Webseiten-Icons: DuckDuckGo (Standard) oder Google, wählbar, oder nur Buchstaben. Für Adressen im eigenen Netz wird nie ein Dienst gefragt.
  - DuckDuckGo schickt bei fehlenden Icons ein graues Ersatzbild mit Code 404. Browser zeigen es trotzdem an, `onerror` kommt nicht, und in Firefox lässt es sich auf keinem Weg erkennen.
  - Google schickt dann ein Bild mit 16 statt 64 Pixeln. Daran erkennt es `letter()` und zeigt den Buchstaben.
- Reihenfolge im Code: globale Styles im `<head>`, danach pro Abschnitt ein kleiner `<style>`-Block mit HTML (Kopf, Liste, Dialog), das Script ganz am Ende in `{ … }`.

## Design: gleich wie das Startmenü (vom Nutzer gewünscht, Januar 2027)

Die Seite soll wie ein Teil seines eigenen Windows-Startmenüs wirken (WPF-Programm, eigenes privates Repository). Ändert sich dort der Look, hier nachziehen. Die alte Fassung «Mitternacht» ist abgelöst.

- Weich und ruhig, Verläufe und Glas sparsam. Flächen sind leicht aufgehellt mit feiner Lichtkante (`.rim`), Radius 12 px, Knöpfe 10 px, Fenster 20 px.
- Farbschemata in `LOOKS`, dieselben Werte wie `src\Theme.cs` im Startmenü. Standard ist «Mein Schema» (Graphit mit grünem Akzent). «Eigenes» erlaubt einen eigenen Hintergrund, der Rest wird daraus gerechnet (`colors()`), auch für helle Hintergründe.
- `applyLook()` setzt alle CSS-Variablen: `--bg`, `--side`, `--tile`, `--ink`, `--mute`, `--ac` (Akzentfläche), `--on` (Schrift darauf), `--lit` (Akzent für Linien und Ringe, so aufgehellt, dass er sichtbar bleibt).
- Symbole in `GL`, dieselben Zeichnungen wie `src\Ui.cs` im Startmenü. Keine Emoji oder Schriftzeichen als Symbole.
- Schrift: Segoe UI Variable unter Windows, sonst Inter.
- Kopfbereich: grosse Uhr, darunter das Datum (**ohne Begrüssung**, ausdrücklich so gewünscht), rechts Stift (beim Bearbeiten ein Haken auf Akzentfarbe) und Zahnrad. Ab 760 px steht die Suche daneben.
- Suchfeld mit Auswahl der Suchmaschine. **Nur Google (Standard), DuckDuckGo, Reddit, Wikipedia**, in dieser Reihenfolge.
- Gruppen als Karten: eine Spalte, ab 760 px zwei, ab 1100 px drei. Jede Gruppe kommt in die gerade kürzeste Spalte.
- Kacheln: Icon 30 px auf neutraler Fläche 46 px. Ohne Icon der Anfangsbuchstabe auf einem gedämpften Farbton aus dem Host (`hue()`).
- Beim Bearbeiten wie Ansicht 2 im Startmenü: Kachel mit Rand, Stift links oben, × rechts oben, gestrichelte Flächen zum Hinzufügen.
- In Fenstern stehen die Knöpfe unten rechts, erst «Abbrechen», dann «Speichern», «Löschen» links.

## Daten

- `localStorage`, Schlüssel **`meine-startseite-v1`**. Diesen Schlüssel nicht ändern, sonst verliert der Nutzer seine Einrichtung. Bei neuen Feldern immer mit Standardwert ergänzen (in `clean()`). `clean()` prüft alles, was aus dem Speicher oder aus eingefügtem Text kommt, und übersetzt alte Stände ohne `theme`.
- Aufbau: `{ sample, name, theme, accent, bg, engine, icons, iconSrc, groups:[{ id, name, links:[{ id, t, u, img? }] }] }`
  - `t` = Name, `u` = URL, `img` = eigenes Icon als Data-URL (128×128, WebP oder PNG)
- Übertragen zwischen Browsern: ⚙ → «Kopieren» (ganzes JSON, inklusive eigener Bilder) → im anderen Browser einfügen → «Übernehmen». So überträgt der Nutzer von Firefox zu Nightly.

## Funktionen (alle vorhanden)

- Bearbeiten-Modus: Links hinzufügen, bearbeiten (Name, Adresse, Gruppe, eigenes Icon) und verschieben (nach vorne/hinten, andere Gruppe). Gruppen hinzufügen, umbenennen, löschen und mit ↑ nach oben verschieben.
- Mit der Maus lässt sich eine Kachel sofort ziehen, Esc bricht ab.
- **Langes Drücken (ca. 380 ms) und Ziehen** ordnet Kacheln neu, auch über Gruppen hinweg (Pointer-Events, Ghost-Element, Auto-Scroll am Rand, `touchmove` mit `preventDefault` nur während des Ziehens).
- **×** oben rechts an jeder Kachel löscht direkt. Danach erscheint ein Toast mit «Rückgängig».
- Eigenes Icon hochladen: Fotos werden quadratisch aus der Mitte zugeschnitten, PNG/SVG/GIF nur verkleinert (transparent bleibt transparent). Angezeigt **klein und zentriert** (30 px, Radius 7 px) auf der Kachelfläche, wie die normalen Favicons.
- Einstellungen: Farbschema, Akzentfarbe (7 Vorgaben und eigene), Quelle der Icons, Sichern/Übertragen, Zurücksetzen.

## Bekannte Stolpersteine (schon behoben, nicht wieder einbauen)

- `.wrap` darf nur `padding-inline` setzen. Ein `padding`-Kürzel hat früher die Abstände von `header` und `main` überschrieben (Uhr klebte am Rand, Suchfeld an den Kacheln).
- Dialoge: `#dlg` ist selbst der Scroll-Container (`height:100dvh`, `overscroll-behavior:contain`), der Body wird gesperrt (`body.lock`). **Kein Autofokus** beim Öffnen, sonst springt die Tastatur auf und schneidet das Fenster ab. Im Viewport-Meta steht `interactive-widget=resizes-content`.
- Die Einstellungen sind früher beim Scrollen hin und her gesprungen, weil Firefox seine Leiste ein- und ausblendet. Gelöst durch das Sperren des Bodys.
- Jede Änderung an `S` läuft durch `change()`. «Rückgängig» gilt nur bis zur nächsten Änderung, sonst verwirft es Neues.
- Die Seite ist oft in mehreren Tabs offen. `pull()` übernimmt Änderungen aus anderen Tabs, sonst überschreibt ein alter Tab sie beim nächsten Speichern.
- Unvollständiger Text beim Einfügen hat die Seite früher dauerhaft leer gemacht. Darum nie ungeprüft nach `S` schreiben.
- Fenster schliessen sich bei einem Klick daneben nur, wenn auch das Drücken daneben begann (sonst beim Markieren von Text).
- Im Header nur Icon-Knöpfe verwenden. Der Text «Bearbeiten» hat auf dem Handy überlappt.

## Verwandtes Repository

Die Android-Widgets, die diese Startseite öffnen, liegen in einem eigenen Repository (Startseite-Widgets). Dort steht eine eigene `CLAUDE.md`.
