# Anleitung für KI-Assistenten

Windows-Programm, das aus Fotos eine Collage für die Wand plant: Fläche ausmessen, Fotos anordnen, Druckdateien und Aufhängeplan ausgeben.

**Stand: Etappe 2, Design.** Es gibt bewusst noch keinen App-Code. Lege keinen an, bis der Besitzer das Design und den
Bauplan freigegeben hat ([Fahrplan](docs/fahrplan.md)).

## Zuerst lesen

1. [docs/produkt.md](docs/produkt.md): Zweck, Umfang, Grundsätze, Begriffe
2. [docs/fahrplan.md](docs/fahrplan.md): Stand und offene Fragen
3. [docs/entscheidungen](docs/entscheidungen/README.md): was feststeht
4. [docs/bestand/funktionen.md](docs/bestand/funktionen.md): was der Vorgänger kann (C1 bis C43)

Code zum Nachlesen: [Bilderrahmen-Swiper](https://github.com/FlorianFriebe/bilderrahmen-swiper/tree/f754f94fc807a7f01a96b88020aaad1940a17a6c), Schwesterprojekt: [Foto-Sortierer](https://github.com/FlorianFriebe/foto-sortierer).

## Regeln

- Mit dem Besitzer Deutsch sprechen. Doku, Commits und Texte im Programm sind deutsch, im Programm in Du-Form.
- Originale werden nie verändert. Dateien nie direkt löschen, sondern in den Papierkorb legen.
- Nicht auf `main` pushen oder zusammenführen, ohne dass der Besitzer es freigegeben hat.
- Keine Funktion aus dem Bestand weglassen oder ändern, ohne zu fragen.
- Der Bestand beschreibt den Vorgänger und wird nur bei Fehlern berichtigt. Neues gehört in Produkt, Design oder Entscheidungen.
- Fragen zum Design klickbar und neutral stellen, nichts vorauswählen.

## Prüfen

`python tools/links.py` vor jedem Commit an der Doku. Sobald es eine `Cargo.toml` gibt: `cargo fmt --check`,
`cargo clippy --all-targets -- -D warnings`, `cargo test`.
