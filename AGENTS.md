# GDI Tools – Hinweise für Agenten

Interaktive Lehrwerkzeuge für die GDI-Vorlesung (Grundlagen der Informatik). Sie werden live im Unterricht gezeigt, oft direkt neben den Java-Quelltexten.

Live: https://trhhn.github.io/algo-visualizations/ (Einstieg ist `index.html`).

## Repo, Deploy, Push

- **Öffentliches** GitHub-Repo `trhhn/algo-visualizations`. Hier nichts Privates ablegen, also keine Stimmaufnahmen, Videos, Klausuren oder Lösungen, die nicht öffentlich sein sollen.
- **Deploy = Push auf `main`.** GitHub Pages (legacy, Branch `main`, Pfad `/`) baut automatisch. Prüfen: `gh api repos/trhhn/algo-visualizations/pages/builds/latest --jq '.status,.commit'`.
- **Push nur als `trhhn`.** Mit dem Account `ngtdev` gibt es 403. Am besten den Account nur für den einen Befehl nehmen, ohne global umzuschalten:
  ```bash
  git -c credential.helper= -c "credential.helper=!f() { echo username=trhhn; echo password=\$(gh auth token --user trhhn); }; f" push origin main
  ```
  Alternative: `gh auth switch -u trhhn`, pushen und danach wieder zurückschalten.
- **Kein Build-Schritt.** Jedes Tool ist eine einzelne, eigenständige HTML-Datei mit CSS und JS inline. Keine Frameworks und keine Abhängigkeiten.
- Nicht anfassen, was der Nutzer uncommittet liegen hat, z. B. `marshmallow/`.
- Andere Sessions oder Agenten können parallel im selben Checkout arbeiten. Vor dem Committen `git status` und `git diff --cached` prüfen und nur die eigenen Dateien bzw. Hunks stagen.

## Dateien

| Datei | Tool |
|---|---|
| `index.html` | Landing Page „GDI Tools“, Karten-Grid mit allen Tools |
| `sorting_visualization.html` | Bubble Sort / Selection Sort mit Euro-Münzen, Code-Panel = `src/BubbleSort.java`, `src/SelectionSort.java` |
| `dijkstra_visualization.html` | Graph bauen + Dijkstra schrittweise, Code-Panel = `src/Dijkstra.java` |
| `logic_simulator.html` | Schaltkreis-Simulator (Gatter, Schalter, Takt, Lampe), Beispiele in `samples/*.json` |
| `ieee_float_converter.html` | IEEE 754 (32 Bit), Dezimal ↔ Bits, Rundungsmodi, Rechenweg |
| `number_conversion.html` | Zahlensysteme: Binär/Dezimal (beide Methoden), Hex, Zweierkomplement, Festkomma |
| `binary_addition.html` | Binäre Addition: mathematisch, unsigned, Zweierkomplement mit Überlauf |
| `bit_operations.html` | Bitweise Logik (AND/OR/XOR/NOT/…) und Shifts (logisch/arithmetisch) |
| `expression_tree.html` | Ausdrucksbaum, arithmetisch und boolesch |
| `src/*.java` | Referenz-Java aus der Vorlesung, Kopien von `~/dev/GDI/src` |
| `test_float_converter.js`, `test_float_steps.js` | Tests für den IEEE-Konverter: `node test_float_converter.js` |

Neue Tools bekommen eine Karte auf `index.html` (DE/EN) und einen `← Tools`-Link zurück.

## Schnittstelle zum Skript (`trhhn/gdi-script`)

Das private Skript-Repo `trhhn/gdi-script` verlinkt in den Simulator. Der Link enthält die Schaltung:
`logic_simulator.html#c=<base64url des Schaltungs-JSON>` (Format wie Save/Load: `components[]`, `wires[]`, `labels[]`).
Dieses Format und den Hash-Loader nicht brechen, sonst gehen die Übungsblätter kaputt.

## Inhaltliche Regeln

- **Code-Panels spiegeln die echte `.java`-Datei exakt:** gleiche Variablennamen, Hilfsaufrufe (`swap()`, `printArray()`) und Kontrollfluss (z. B. do-while mit `changed`). Keinen generischen Pseudocode. Ändert sich das Java, das Panel anpassen und umgekehrt.
- **Zahlensysteme:** Dezimal → binär immer mit beiden Methoden aus der Vorlesung zeigen, also wiederholt ÷2 und Stellenwerte von links abziehen.
- **Münzen beim Sortieren:** Euro-Münzen 5, 10, 20, 50 Cent, 1 €, 2 €. Auf den Münzen stehen blanke Zahlen bzw. „€“ (`lbl()`), im Erklärtext „Cents“/„Cent“ (`mlbl()`). Diese Trennung beibehalten.
- **Logik-Schreibweise:** AND als `*`, OR als `+`, NOT als Überstrich. ∧ ∨ ¬ nicht verwenden. Vor der booleschen Algebra Gatter-Wörter (AND/OR/NOT/XOR) statt Formeln.
- **Deutsche Texte für Studierende siezen** („Klicken Sie …“, „Ihr Fortschritt“).
- **Dezimaleingaben akzeptieren Komma und Punkt** („16,5“ wie „16.5“). Nicht `parseFloat` nehmen (schneidet bei „,“ still ab), sondern `Number(raw.replace(',', '.'))`.

## Gestaltung

- **Schlicht und statisch statt Animation:** Für „aktuelles Minimum / beste Schätzung“ eine gestrichelte Outline (`outline: 3px dashed <farbe>; outline-offset: 5px`) plus Legende. Kein Pulsieren, keine Icons oder Kronen, außer der Nutzer wünscht es.
- **Visuelle Sprache über Tools hinweg wiederverwenden**, z. B. die gestrichelte Outline aus Selection Sort auch in Dijkstra.
- **Dunkles Chrome-Theme:** `#1e1e22` Body · `#252528` Panels · `#13131a` Code/Canvas · `#22c55e` grüner Akzent · `#383840` Buttons · `#505055` Trenner · `#b83030` Gefahr · `#226633` Play. Manche Tools haben zusätzlich ein helles Theme über `tc(dunkel, hell)`.
- **Tabs-Zeile:** 3-spaltiges Grid `grid-template-columns: 1fr auto 1fr`. Tabs in der Mitte, rechts die Sprachauswahl, links der `← Tools`-Link. Gleiche `max-width` und `margin: auto` wie die Bühne.
- **Mobil:** Auf schmalen Screens in Zeile 1 Zurück-Link und Bedienelemente, in Zeile 2 die Tabs. Bei 375 px Breite prüfen. In Flex-Zeilen brauchen Inputs `min-width: 0` und Buttons `flex-shrink: 0`, sonst überlappen lange deutsche Button-Texte.
- **iOS:** Inputs mindestens 16 px Schriftgröße (sonst Auto-Zoom beim Fokus).

## Sprachsystem (DE/EN)

- In jeder Datei `STRINGS = { en: {...}, de: {...} }` und `S()` → `STRINGS[lang]`.
- `let lang`, beim Start aus `localStorage.getItem('lang')`. Der Schlüssel `lang` wird von allen Tools und der Landing Page gemeinsam genutzt.
- `setLang(l)` speichert in `localStorage` und setzt `#langSelect`.
- Umschalter ist ein `<select id="langSelect">` mit Label, **keine** zwei Buttons.
- Schritt- und Erklärtexte werden beim Sprachwechsel neu erzeugt, nicht als englischer Text eingebacken.
- Achtung: `applyStaticLang()` nutzt die globale `lang`, nicht den Parameter `l`. Mit `l` gab es beim Start auf DE einen ReferenceError, und die Palette blieb leer.
- Deutsche Titel kurz halten (z. B. „Schaltkreis-Simulator“), sonst wird die Wortmarke abgeschnitten.

## Versionsnummer

Jede Tool-Seite hat unten eine gedämpfte Versionsnummer `vX.Y`. **Bei jeder Änderung hochzählen.** So erkennt man, ob der Browser noch eine gecachte Version zeigt.

## Logik-Simulator: Bedienung (Stand v2.2)

- Ziehen verschiebt Bauteile. Ein kurzer Klick schaltet Schalter/Takt um. Die Bewegungsschwelle zählt in Bildschirm-Pixeln (> 4 px), damit ein Touchpad-Tipp mit leichtem Wackeln noch als Klick gilt.
- Ansicht verschieben: Zwei-Finger-Scrollen (Touchpad), Leertaste + Ziehen, Strg + Klick-Ziehen, mittlere Maustaste, Shift + Mausrad.
- Zoomen: Pinch (Touchpad), Mausrad, Strg/⌘ + Mausrad, Buttons + / − / ⊙.
- Das Browser-Kontextmenü ist auf der Zeichenfläche unterdrückt. Auf macOS ist Strg+Klick ein Rechtsklick, das Menü verschluckte sonst das Loslassen der Maustaste.
- Ziehen endet auch, wenn die Taste außerhalb des Fensters losgelassen wird (`ev.buttons === 0` im Move-Handler).
- Touch: Zwei-Finger-Pinch und -Pan, Verdrahten per Ziehen vom Ausgangs-Pin.
- Bewusst nicht enthalten: 7-Segment-Anzeige, Taster, flankengesteuerte Flipflops.

## Prüfen

- Lokal mit einem statischen Server testen, z. B. `python3 -m http.server 8765`, dann `http://localhost:8765/<tool>.html`. Über `file://` laufen manche Skripte in Vorschau-Browsern nicht.
- Beide Sprachen und eine schmale Breite (375 px) ansehen.
- IEEE-Konverter: `node test_float_converter.js` und `node test_float_steps.js`.
