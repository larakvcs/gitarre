# Gitarre

Laras Gitarren-App: Stimmgerät mit Mikrofon + Tabs. Läuft als installierbare Web-App (PWA) über GitHub Pages.

- `index.html` – die ganze App
- `tabs.json` – alle Tabs (Liste von Objekten). Neue Tabs einfach hinten anhängen; die App zeigt sie beim nächsten Öffnen mit „Neu“ an.
- `bilder/` – optional Bilder zu Tabs (`"images": ["bilder/datei.png"]`)
- `sw.js`, `manifest.webmanifest`, `icons/` – Installieren und offline

## Format eines Tabs

```json
{"id":"songtitel-kuenstler","title":"…","artist":"…","tuning":"E A D G B E","tuningName":"Standard",
 "tuningNotes":["E2","A2","D3","G3","B3","E4"],"capo":"2","key":"E-Dur","tempo":"~120","kind":"tab",
 "images":[],"note":"Quellen / Hinweis","createdAt":"2026-12-14T19:00:00Z","status":"optional, z. B. Geschätzt",
 "blocks":[{"t":"h","text":"Abschnitt","sub":"Untertitel"},{"t":"p","text":"Text mit **fett**"},
   {"t":"mono","text":"e |---0---|\n…"},{"t":"list","items":["…"]},{"t":"table","rows":[["a","b"]]},
   {"t":"chords","items":[{"name":"A","frets":"x02220","fingers":"--123-","barre":{"fret":2,"from":5,"to":1}}]},
   {"t":"link","text":"YouTube-Tutorial","url":"https://…"}]}
```

## Aufbau eines Tabs

Alle Tabs haben genau diese Reihenfolge, neue bitte auch:

1. Einleitung (`p`): Capo-Hinweis, Saitennummern, Technik, was belegt und was Vorschlag ist
2. „Griffe“ (`h`): alle Griffbilder des Songs in einem `chords`-Block, danach Grifftipps. Bei anderer Stimmung steht hier zuerst die Umstimm-Tabelle
3. „Zupfmuster und Anschlag“ (`h`): **Zupffolge** und/oder Anschlag mit Zählweise, je Muster ein Beispieltakt (`mono`: Akkord, Zählzeile, Pfeile, 6 Saiten)
4. „Ablauf“ (`h` + `table`): alle Songteile in Reihenfolge mit Buchstabe, Wiederholungen und Akkordfolge
5. Teile mit Buchstaben (`h`): „A · Intro“, „B · Strophe“, „C · Refrain“ …, je eine kurze Anleitung und ein Tab (`mono`) mit allen 6 Saiten, beschriftet `e (1) |` bis `E (6) |`. Der Akkordname steht genau über seiner ersten Note, bei zwei Akkorden im Takt kommt der zweite auf die 3
6. Optional: leichte Variante, Original-Stimmung, zuletzt „Tutorials zum Mitspielen“ (`link`)

Quellen, Schätzungen und Lücken stehen ehrlich in `note`, `quelle` (Haupt-Link) und `status` („teilweise“ oder „Geschätzt“). Nichts erfinden: Was keine Quelle belegt, heißt im Tab „Vorschlag“, „geschätzt“ oder „offen“.
