# Startseite (Mitternacht) – Übergabe

Persönliche Browser-Startseite als Ersatz für start.me. Läuft über **GitHub Pages** aus diesem Repository und wird vor allem in **Firefox und Firefox Nightly auf einem Samsung-Android-Handy** benutzt, später auch am Computer.

## Zusammenarbeit mit dem Nutzer

- Antworten auf **Deutsch (Schweiz)**: «ss» statt «ß», Anführungszeichen «…».
- Vor jeder Aufgabe kurz empfehlen, welches Claude-Modell und welchen Effort der Nutzer wählen soll (Usage sparen).
- Der Nutzer arbeitet oft **am Handy**. Dort kann er auf GitHub nur einzelne Dateien hochladen, keine Ordner. Deshalb alles in **einer Datei** halten.
- Er testet auf dem Handy und schickt Screenshots. Fixes immer für kleine Bildschirme (ca. 360–412 px breit) prüfen.
- Änderungen gehen online, indem `index.html` im Repository ersetzt wird. Nach 1–2 Minuten ist die neue Version live (Tab neu laden).

## Aufbau

- **Alles in `index.html`**: HTML, CSS und JavaScript, ohne Build-Schritt und ohne Bibliotheken.
- Schrift: Inter Tight (Titel, Uhr) und Inter (Text) über Google Fonts.
- Webseiten-Icons: `https://icons.duckduckgo.com/ip3/<host>.ico`. Fehlt ein Icon, erscheint der Anfangsbuchstabe als Ersatz.
- Reihenfolge im Code: globale Styles im `<head>`, danach pro Abschnitt ein kleiner `<style>`-Block mit HTML (Kopf, Liste, Dialog), das Script ganz am Ende in `{ … }`.

## Design «Mitternacht» (vom Nutzer gewählt)

- Immer dunkel. Der Nutzer hat fast immer den Nachtmodus an.
- CSS-Variablen: `--bg` (einstellbar, Standard `#0b1220`), `--mx` (Mischfarbe: `#fff` bei dunklem, `#000` bei hellem Hintergrund), `--card`, `--card2` und `--line` werden per `color-mix()` aus `--bg` berechnet, dazu `--ink`, `--mute` und `--ac` (Akzent, Standard `#5b8def`).
- Bei einem hellen Hintergrund schaltet `applyLook()` die Schrift automatisch auf dunkel um (Luminanz > 0.6).
- Kopfbereich: grosse Uhr, darunter das Datum (**ohne Begrüssung**, ausdrücklich so gewünscht), rechts zwei quadratische Icon-Knöpfe: ✎ (Bearbeiten, im Bearbeiten-Modus ✓) und ⚙ (Einstellungen).
- Suchfeld mit Auswahl der Suchmaschine. **Nur Google (Standard), DuckDuckGo, Reddit, Wikipedia**, in dieser Reihenfolge.
- Gruppen stehen als Karten untereinander, ab 760 px in zwei Spalten. Die Kacheln sind farbige, abgerundete Quadrate (46 px, Radius 13 px), die Farbe wird per Hash aus dem Host berechnet (`hue()`).
- Der Hinweistext «Beispiel-Links …» wurde auf Wunsch **entfernt**.

## Daten

- `localStorage`, Schlüssel **`meine-startseite-v1`**. Diesen Schlüssel nicht ändern, sonst verliert der Nutzer seine Einrichtung. Bei neuen Feldern immer mit Standardwert ergänzen (siehe Migration am Ende des Scripts).
- Aufbau: `{ sample, name, accent, bg, engine, icons, groups:[{ id, name, links:[{ id, t, u, img? }] }] }`
  - `t` = Name, `u` = URL, `img` = eigenes Icon als Data-URL (128×128, WebP oder PNG)
- Übertragen zwischen Browsern: ⚙ → «Kopieren» (ganzes JSON, inklusive eigener Bilder) → im anderen Browser einfügen → «Einfügen übernehmen». So überträgt der Nutzer von Firefox zu Nightly.

## Funktionen (alle vorhanden)

- Bearbeiten-Modus: Links hinzufügen, bearbeiten (Name, Adresse, Gruppe, eigenes Icon) und verschieben (nach vorne/hinten, andere Gruppe). Gruppen hinzufügen, umbenennen, löschen und mit ↑ nach oben verschieben.
- **Langes Drücken (ca. 380 ms) und Ziehen** ordnet Kacheln neu, auch über Gruppen hinweg (Pointer-Events, Ghost-Element, Auto-Scroll am Rand, `touchmove` mit `preventDefault` nur während des Ziehens).
- **Rotes ×** oben links an jeder Kachel löscht direkt. Danach erscheint ein Toast mit «Rückgängig».
- Eigenes Icon hochladen: Fotos werden quadratisch aus der Mitte zugeschnitten, PNG/SVG/GIF nur verkleinert (transparent bleibt transparent). Angezeigt **klein und zentriert** (30 px, Radius 7 px) auf der farbigen Kachel, wie die normalen Favicons.
- Einstellungen: Hintergrund (7 dunkle Vorgaben und eigene Farbe), Akzentfarbe (7 Vorgaben und eigene), Icons laden ja/nein, Sichern/Übertragen, Zurücksetzen.

## Bekannte Stolpersteine (schon behoben, nicht wieder einbauen)

- `.wrap` darf nur `padding-inline` setzen. Ein `padding`-Kürzel hat früher die Abstände von `header` und `main` überschrieben (Uhr klebte am Rand, Suchfeld an den Kacheln).
- Dialoge: `#dlg` ist selbst der Scroll-Container (`height:100dvh`, `overscroll-behavior:contain`), der Body wird gesperrt (`body.lock`). **Kein Autofokus** beim Öffnen, sonst springt die Tastatur auf und schneidet das Fenster ab. Im Viewport-Meta steht `interactive-widget=resizes-content`.
- Die Einstellungen sind früher beim Scrollen hin und her gesprungen, weil Firefox seine Leiste ein- und ausblendet. Gelöst durch das Sperren des Bodys.
- Im Header nur Icon-Knöpfe verwenden. Der Text «Bearbeiten» hat auf dem Handy überlappt.

## Verwandtes Repository

Die Android-Widgets, die diese Startseite öffnen, liegen in einem eigenen Repository (Startseite-Widgets). Dort steht eine eigene `CLAUDE.md`.
