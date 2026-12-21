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

## Aufbau eines Tabs (Vorlage: Old Pine von Ben Howard)

Alle Tabs folgen demselben Schema, neue bitte auch:

1. Einleitung (`p`): Capo-Hinweis, Saitennummern, Technik
2. Teile mit Buchstaben (`h`): „A · Intro“, „B · Strophe“, „C · Refrain“ …
3. In jedem Teil: kurze Anleitung mit **Zupffolge** oder Anschlag, dann ein Tab (`mono`) mit allen 6 Saiten, beschriftet `e (1) |` bis `E (6) |`. Griffbilder (`chords`) stehen im ersten Teil, der sie braucht.
4. „Ablauf“ (`table`): welcher Teil wann kommt, mit Verweis auf die Buchstaben
5. Optional Stimmung und Tutorial-Link; Quellen, Schätzungen und Lücken ehrlich in `note` oder im Text nennen
