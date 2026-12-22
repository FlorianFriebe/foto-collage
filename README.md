# Foto-Collage

[![Prüfung](https://github.com/FlorianFriebe/foto-collage/actions/workflows/pruefung.yml/badge.svg)](https://github.com/FlorianFriebe/foto-collage/actions/workflows/pruefung.yml)
[![Lizenz: MIT](https://img.shields.io/badge/Lizenz-MIT-blue.svg)](LICENSE)

Windows-Programm, das aus Fotos eine Collage für die Wand plant: Fläche ausmessen, Fotos anordnen, Druckdateien und Aufhängeplan ausgeben.

> **Stand: in Planung.** Es gibt noch keinen Download und keinen App-Code. Bis dahin ist der
> [Bilderrahmen-Swiper](https://github.com/FlorianFriebe/bilderrahmen-swiper/releases/latest) die nutzbare Fassung.

## Wozu

Wer viele Abzüge an eine Wand bringen will, muss vorher wissen, welche Größen er bestellt, wie sie auf die Fläche
passen und in welcher Reihenfolge sie hängen. Auf Papier oder in einem Grafikprogramm ist das mühsam und ungenau.

**Ergebnis:** Ein Ordner mit Druckdateien in echter Größe, einem Aufhängeplan und einer Einkaufsliste.

## Was es können soll

- Fläche in cm mit Hindernissen wie Lichtschaltern oder Möbeln
- Von selbst anordnen: Raster, Reihen, Locker, Lückenlos
- Von Hand verschieben, tauschen, ausrichten, Größe ändern
- Mit echten Maßen der Abzüge rechnen und vor unscharfen oder verdeckten Fotos warnen
- Druckdateien, Aufhängeplan und Einkaufsliste ausgeben
- Mehrere Collagen nebeneinander führen

Originale werden nie verändert, und Fotos verlassen den PC nicht.

## Was nicht dazugehört

- Viele Fotos durchgehen und aussortieren: dafür gibt es [Foto-Sortierer](https://github.com/FlorianFriebe/foto-sortierer)
- Abzüge bestellen oder Dateien an ein Fotolabor senden
- Fotobücher, Karten und freie Grafik

## Woher es kommt

Der [Bilderrahmen-Swiper](https://github.com/FlorianFriebe/bilderrahmen-swiper) konnte beides, Sortieren und Collagen. Daraus werden zwei eigenständige Programme:

| Programm | Aufgabe |
|---|---|
| [Foto-Sortierer](https://github.com/FlorianFriebe/foto-sortierer) | Fotos aussuchen und für den digitalen Bilderrahmen zuschneiden |
| [Foto-Collage](https://github.com/FlorianFriebe/foto-collage) | Collagen aus gedruckten Fotos planen |

## Dokumentation

- [Produkt](docs/produkt.md): Zielgruppe, Umfang, Grundsätze
- [Fahrplan](docs/fahrplan.md): Stand und nächste Schritte
- [Bestand](docs/bestand/funktionen.md): alle Funktionen und Einstellungen des Vorgängers
- [Entscheidungen](docs/entscheidungen/README.md): was warum entschieden wurde

## Mitmachen

Fehler und Wünsche gern als [Issue](https://github.com/FlorianFriebe/foto-collage/issues/new/choose). Wie Änderungen ablaufen, steht in
[CONTRIBUTING.md](CONTRIBUTING.md), Sicherheitslücken bitte nach [SECURITY.md](SECURITY.md) melden.

## Lizenz

[MIT](LICENSE)
