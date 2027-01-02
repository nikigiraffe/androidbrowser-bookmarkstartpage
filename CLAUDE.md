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
- «Hell und dunkel wie das Gerät» (`S.auto`): `shade()` rechnet zum gewählten Schema die helle Fassung. Farben immer über `shade()` holen, `colors()` liefert nur das Schema selbst.
- Gruppen stehen frei auf einem Raster, siehe «Raster». Ohne eigene Anordnung: am Handy eine Spalte, am PC mehrere, jede Gruppe kommt in die gerade kürzeste.
- Kacheln: Icon 30 px auf neutraler Fläche 46 px. Ohne Icon der Anfangsbuchstabe auf einem gedämpften Farbton aus dem Host (`hue()`).
- Beim Bearbeiten wie Ansicht 2 im Startmenü: Kachel mit Rand, Stift links oben, × rechts oben, gestrichelte Flächen zum Hinzufügen. Der Gruppenname ist dann direkt ein Eingabefeld, links davon der Griff, rechts «…» mit dem Menü. Am rechten Rand der Gruppe zieht man die Breite.
- Menüs haben Symbole. Was den Platz wechselt, federt (`glide()`, `settle()`), ausser Windows oder Android verlangen weniger Bewegung.
- In Fenstern stehen die Knöpfe unten rechts, erst «Abbrechen», dann «Speichern», «Löschen» links.

## Daten

- `localStorage`, Schlüssel **`meine-startseite-v1`**. Diesen Schlüssel nicht ändern, sonst verliert der Nutzer seine Einrichtung. Bei neuen Feldern immer mit Standardwert ergänzen (in `clean()`). `clean()` prüft alles, was aus dem Speicher oder aus eingefügtem Text kommt, und übersetzt alte Stände ohne `theme`.
- Aufbau: `{ sample, name, theme, accent, bg, engine, icons, iconSrc, shuffle, day, grid, size, wide, low, auto, pages:[{ id, name }], groups:[{ id, name, page?, shut?, type?, s?, l?, face?, kind?, tint?, links:[{ id, t, u, img? }] }] }`
  - `t` = Name, `u` = URL, `img` = eigenes Icon als Data-URL (128×128, WebP oder PNG)
- Eigene Schlüssel, alle nicht in der Sicherung: `…-oft` (Zähler), `…-bild` (Hintergrundbild), `…-netz` (letzte Antworten von Wetter und Abfahrten). Welche Seite offen ist, steht im `sessionStorage`.
- Übertragen zwischen Browsern: ⚙ → «Kopieren» (ganzes JSON, inklusive eigener Bilder) → im anderen Browser einfügen → «Übernehmen». So überträgt der Nutzer von Firefox zu Nightly.

## Bedienung: wie im Startmenü (gewünscht, Januar 2027)

- **Suche** (`hits()`, `query()`): Lostippen genügt. Gleiche Bewertung wie `Search.Score` in `src\Data.cs`: Name, Wortanfang, Anfangsbuchstaben, Tippfehler. Dazu Rechnen (`sum()`), Adressen, `wiki Bern` oder `reddit …` und Befehle mit `>` (`verbs()`).
  - Bewusst anders als im Startmenü: Nur klare Treffer (ab `STRONG`) stehen vor der Websuche. Bei Vermutungen («Meintest du») sucht Enter weiter im Web, sonst öffnet sich beim Googeln ungewollt ein Link.
- **Menü** bei Rechtsklick und am Handy bei langem Drücken: für Kachel, Gruppe und leere Fläche (`linkMenu`, `groupMenu`, `pageMenu`). Mit Umschalttaste kommt das Menü des Browsers. Beim Bearbeiten heisst langes Drücken verschieben.
- **Suchleiste unten** (`S.low`, Standard aus, nur unter 760 px): fest am unteren Rand, scrollt nicht mit, Treffer direkt darüber (`.low`). Die Tastatur verkleinert die Seite (`interactive-widget`), sonst hebt `keys()` die Leiste mit `--kb` an. Was unten am Rand steht (Meldung, Abstand, Scrollen beim Ziehen), muss auf `--foot` Rücksicht nehmen.
- **Tasten:** Pfeile, Enter, Strg+Enter (neuer Tab), F2, Entf, Strg+Z, Strg+V mit einer Adresse. Esc schliesst immer das Oberste (`shut()`).
- **Zurück-Taste am Handy** schliesst Menü, Fenster oder Bearbeiten (`layers()`). Ein Verlaufseintrag gilt für alles Offene zusammen. `history.back()` braucht etwas Zeit, darum `skip` nicht entfernen.
- **Ziehen:** Kacheln, Gruppen (am Griff) und die Breite einer Gruppe (am rechten Rand), ausserdem Links von aussen auf eine Gruppe.
- **Jeden Tag ein anderes Farbschema** (`S.shuffle`, `S.day`, `daily()`), Standard aus.
- Wie oft ein Link geöffnet wurde, steht unter `meine-startseite-v1-oft`, nur in diesem Browser und nicht in der Sicherung. Es ordnet nur die Treffer.

## Raster, Grösse und Designs (gewünscht, Januar 2027)

- **Frei platzieren:** Leere Flächen sind erlaubt und bleiben. Eine Spalte ist eine Kachel breit, eine Zeile 84 px (mal Grösse). Kopf samt Rändern und Abstand ist genau eine Zeile, eine Kachelreihe auch, bei Liste und «Nur Symbole» sind es zwei Reihen pro Zeile (`tall()`, `per()`). **Jede Gruppe muss ein Vielfaches der Zeile hoch sein**, sonst stehen Nachbarn und alles darunter nicht bündig. Das war mit Schritten von 31 px so und hat gestört.
- **Platz:** `g.s` (Handy, unter 760 px) und `g.l` (PC), je `[Spalte, Zeile, Breite]`, Breite 0 heisst ganze Breite. Fehlt das Feld bei allen, ordnet die Seite selbst. Gespeichert wird erst beim Verschieben (`pin()`), dann für alle Gruppen dieser Bildschirmart.
- **Schmaleres Fenster:** Passt die gespeicherte Anordnung nicht in die Breite (`fits()`), stellt `refit()` sie in derselben Lesefolge neu und lückenlos zusammen und speichert dabei nichts. Breiter gezogen steht alles wieder wie vorher. Wer im schmalen Fenster selbst umordnet, ändert nur diese Breite: `g.sm` / `g.lm` `[Spalte, Zeile, Breite, Spaltenzahl]`, `spots()` sagt, welche Plätze gerade gelten.
- `arrange()` und `aim()` sind rein (rechnen nur, zeichnen nichts) und so prüfbar. Nichts darf sich je überlappen. Wird eine Gruppe höher, weicht die untere nur in der Anzeige aus, ihr gespeicherter Platz bleibt.
- Beim Ziehen: nach unten rücken die Gruppen im Weg in die entstandene Lücke hinauf, nebeneinander tauschen sie, sonst weichen sie nach unten aus.
- **Ansehen und Bearbeiten müssen gleich hoch sein**, sonst stimmt die Anordnung nachher nicht. Darum erscheint die gestrichelte Fläche «Link» nur, wenn in der letzten Reihe Platz ist, sonst steht oben ein +.
- `S.grid` ist 2. Fehlt es, stammen die Plätze aus dem alten Raster, und `regrid()` rechnet sie beim Laden um.
- **Grösse** `S.size` `{s,l}` von 0.7 bis 1.4, als `--z` auf `#list`. Alle Masse in Gruppen mit `calc(… * var(--z))` angeben, Schrift mit `--f` (schrumpft weniger). `S.wide`: Raster bis an den Rand.
- **Designs je Gruppe:** `g.face` (Fläche, `FACE`, CSS `s-…`), `g.kind` (Art der Links, `KIND`, CSS `k-…`) und `g.tint` (Farbe, sonst Akzent). Leer heisst Standard, dann fehlt das Feld. Die Vorschau im Fenster ist die echte Gruppe im Kleinen.
- «Ordnen» hat zwei Wege: Lücken schliessen oder wieder automatisch ordnen.

## Seiten, Kacheln mit Inhalt, Import (gewünscht, Januar 2027)

- **Seiten** (`S.pages`): Reiter über den Gruppen, erst ab zwei Seiten sichtbar. Mit dem Finger wischen (`sw`), am Handy und auf jedem Touchscreen, ganz am Rand nicht, dort gehört die Geste dem Gerät. Am Touchpad mit zwei Fingern seitwärts (`wheel`): eine Bewegung blättert eine Seite, der Schwung danach zählt nicht (`turned`, `weak`). Die Markierung (`pill()`) gleitet wie im Startmenü und folgt dem Finger. Reiter nicht bei jedem Zeichnen neu bauen, sonst gleitet sie nicht. `g.page` fehlt, solange es nur eine Seite gibt. **Alles, was das Raster betrifft, nimmt `here()`** (Gruppen dieser Seite), nicht `S.groups`. Vor Änderungen an den Seiten `settlePages()` aufrufen. Die Suche geht über alle Seiten.
- **Einklappen** (`g.shut`): Tippen auf den Namen. `view` ist immer die offene Anordnung, `fold()` rechnet nur für die Anzeige. Beim Bearbeiten ist alles offen.
- **Kacheln mit Inhalt** sind Gruppen mit `type` (`TYPE`): `weather`, `transit`, `note`, `todo`. Inhalt zeichnet `body()`, Höhe sagt `rowsOf()` (eine Rasterzeile sind zwei Reihen). Neue Arten: `TYPE`, `clean()`, `rowsOf()`, `body()` und `groupMenu()` ergänzen. Sie haben nie `.tiles`, darum landet dort kein gezogener Link. Wer Links meint, nimmt `lists()` oder `home()`.
- **Daten aus dem Netz** nur über `source()` und `pullOne()`: Open-Meteo (30 Minuten gültig) und transport.opendata.ch (50 Sekunden), ohne Schlüssel. Gefragt wird nie, bevor die Person eine solche Kachel anlegt. Andere Quellen müssen fremde Webseiten zulassen (CORS). Geprüft im Januar 2027: SRF, Watson, Tagesschau, Heise, Wikipedia, ESPN, TVmaze und Frankfurter ja, NZZ, 20 Minuten, Golem und Spiegel nein. Alles von dort mit `esc()` ausgeben.
- «wetter» oder «notiz» in der Suche geht ins Web. Kacheln hinzufügen geht dort nur mit `>`.
- **Mehrere Links einfügen** (`bulkSheet()`, `readLinks()`): Zeilen, Lesezeichen als HTML, Firefox-Sicherung als JSON. Nur http und https, Vorhandenes wird übersprungen.
- `overflow-x` muss bei `html` **und** `body` stehen. Sonst machen Handybrowser die Seite beim Wischen breiter und das Hintergrundbild hüpft. Das Sperren hinter Fenstern gehört darum auch zu `html`.
- **Hintergrundbild** (`pic`, `veil()`): verkleinert auf höchstens 1,3 MB. Der Schleier darüber wird aus den hellsten und dunkelsten Stellen so gerechnet, dass Schrift mindestens Kontrast 4,5 hat. Nicht schwächer machen.

## Funktionen (alle vorhanden)

- Bearbeiten-Modus: Links hinzufügen, bearbeiten (Name, Adresse, Gruppe, eigenes Icon) und verschieben (nach vorne/hinten, andere Gruppe). Gruppen hinzufügen, umbenennen, löschen und verschieben.
- Mit der Maus lässt sich eine Kachel sofort ziehen, Esc bricht ab.
- **Langes Drücken (ca. 380 ms) und Ziehen** ordnet Kacheln neu, auch über Gruppen hinweg (Pointer-Events, Ghost-Element, Auto-Scroll am Rand, `touchmove` mit `preventDefault` nur während des Ziehens).
- **×** oben rechts an jeder Kachel löscht direkt. Danach erscheint ein Toast mit «Rückgängig».
- Eigenes Icon hochladen: Fotos werden quadratisch aus der Mitte zugeschnitten, PNG/SVG/GIF nur verkleinert (transparent bleibt transparent). Angezeigt **klein und zentriert** (30 px, Radius 7 px) auf der Kachelfläche, wie die normalen Favicons.
- Einstellungen: Farbschema, Akzentfarbe (7 Vorgaben und eigene), Quelle der Icons, Sichern als Datei oder Text, Zurücksetzen.

## Bekannte Stolpersteine (schon behoben, nicht wieder einbauen)

- `.wrap` darf nur `padding-inline` setzen. Ein `padding`-Kürzel hat früher die Abstände von `header` und `main` überschrieben (Uhr klebte am Rand, Suchfeld an den Kacheln).
- Dialoge: `#dlg` ist selbst der Scroll-Container (`height:100dvh`, `overscroll-behavior:contain`), der Body wird gesperrt (`body.lock`). **Kein Autofokus** beim Öffnen, sonst springt die Tastatur auf und schneidet das Fenster ab. Im Viewport-Meta steht `interactive-widget=resizes-content`.
- Die Einstellungen sind früher beim Scrollen hin und her gesprungen, weil Firefox seine Leiste ein- und ausblendet. Gelöst durch das Sperren des Bodys.
- Jede Änderung an `S` läuft durch `change()` (oder `quiet()`, wenn nichts neu gezeichnet werden darf, etwa beim Umbenennen: sonst verschwindet der Knopf, auf den man gerade klickt). «Rückgängig» gilt nur bis zur nächsten Änderung, sonst verwirft es Neues.
- Die Seite ist oft in mehreren Tabs offen. `pull()` übernimmt Änderungen aus anderen Tabs, sonst überschreibt ein alter Tab sie beim nächsten Speichern.
- Unvollständiger Text beim Einfügen hat die Seite früher dauerhaft leer gemacht. Darum nie ungeprüft nach `S` schreiben.
- Fenster schliessen sich bei einem Klick daneben nur, wenn auch das Drücken daneben begann (sonst beim Markieren von Text).
- Im Header nur Icon-Knöpfe verwenden. Der Text «Bearbeiten» hat auf dem Handy überlappt.

## Verwandtes Repository

Die Android-Widgets, die diese Startseite öffnen, liegen in einem eigenen Repository (Startseite-Widgets). Dort steht eine eigene `CLAUDE.md`.
