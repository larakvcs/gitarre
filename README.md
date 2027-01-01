# Gitarre

Laras Gitarren-App: Stimmgerät mit Mikrofon + Tabs. Läuft als installierbare Web-App (PWA) über GitHub Pages.

- `index.html` – die ganze App
- `tabs.json` – alle Tabs (Liste von Objekten). Neue Tabs einfach hinten anhängen; die App zeigt sie beim nächsten Öffnen mit „Neu“ an.
- `bilder/` – optional Bilder zu Tabs (`"images": ["bilder/datei.png"]`)
- `sw.js`, `manifest.webmanifest`, `icons/` – Installieren und offline

Den Lernstand pro Lied (Angefangen, Wird besser, Sitzt) wählt Lara in der App. Er liegt nur auf dem Gerät (`localStorage`, `tabs-lernstand`, nach Tab-`id`) und gehört nicht in `tabs.json`. Darum die `id` eines Tabs nie ändern.

## Format eines Tabs

```json
{"id":"songtitel-kuenstler","title":"…","artist":"…","tuning":"E A D G B E","tuningName":"Standard",
 "tuningNotes":["E2","A2","D3","G3","B3","E4"],"capo":"2","key":"E-Dur","tempo":"~120","takt":4,"kind":"tab",
 "images":[],"quellen":"Quellen / Hinweis, nicht sichtbar","createdAt":"2026-12-14T19:00:00Z","status":"optional, z. B. Geschätzt",
 "blocks":[{"t":"h","text":"Abschnitt","sub":"Untertitel"},   {"t":"mono","x":"4x","text":"e |---0---|\n…"},{"t":"table","rows":[["a","b"]]},
   {"t":"chords","items":[{"name":"A","frets":"x02220","fingers":"--123-","barre":{"fret":2,"from":5,"to":1}}]},
   {"t":"link","text":"YouTube-Tutorial","url":"https://…"}]}
```

`tuningNotes` immer angeben: Das Stimmgerät übernimmt jede Stimmung aus `tabs.json` automatisch zur Auswahl. Sonderstimmungen heißen in `tuningName` wie der Song.

`key` (Tonart) wird in der App nicht angezeigt, auch nicht in `blocks` schreiben.

`tempo` und `takt` (Schläge pro Takt) steuern den Klick im Tab. Tempo mit zwei Quellen prüfen, auch auf halbes/doppeltes Tempo; „~“ davor, wenn es nicht sicher ist. Ohne `tempo` gibt es keinen Klick.

## Aufbau eines Tabs

Lara will schlichte Tabs: nur Griffe, Noten und wie oft gespielt wird. **Keine Beschreibungen, keine `p`-Blöcke.** Reihenfolge:

1. „Griffe“ (`h`): alle Griffbilder in einem `chords`-Block, `sub` höchstens ein paar Wörter
2. „Ablauf“ (`h` + `table`): nur wenn Teile mehrfach oder in anderer Reihenfolge vorkommen, Zeilen wie `["Strophe 1","A 4x"]`
3. Teile (`h`): „A · Intro“, „B · Strophe“ …, darunter **genau ein** `mono` mit allen Takten des Teils und allen 6 Saiten, beschriftet `e (1) |` bis `E (6) |`, Akkordname über der ersten Note, Anschlagpfeile falls nötig. Die Takte stehen alle in denselben 6 Zeilen nebeneinander, die App bricht selbst um
4. Optional „Leichte Variante“ (Stimmung und Capo im `sub`), zuletzt „Tutorials zum Mitspielen“ (`link`)

**Ein Teil = ein Kasten = eine Anzahl.** `x` am `mono`-Block ist Pflicht und gilt immer für den ganzen Kasten (`"x":"4x"`, die App schreibt „Alles 4x“ in den Kopf des Kastens). Kommt der Teil mehrmals im Song vor, ist `x` eine Liste: `["Intro 2x","Strophe 4x"]`. Einzelne Takte nie mit eigener Anzahl versehen: ausschreiben oder einen eigenen Teil daraus machen. Ins `sub` gehört keine Anzahl, „4 Takte“ ist keine Wiederholungszahl.

Quellen, Schätzungen und Lücken stehen ehrlich in `quellen` (wird in der App nicht angezeigt), `quelle` (Haupt-Link) und `status` („teilweise“ oder „Geschätzt“, in der App nicht sichtbar). Nichts erfinden: Ist die Anzahl nicht belegt, steht „ca. 4x“ (begründet geschätzt) oder bis wohin man im Kreis spielt („im Kreis bis zum Refrain“), nie „Anzahl offen“.
