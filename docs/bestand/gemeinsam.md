# Bestand: gemeinsame Teile und Trennung

Stand: [Bilderrahmen-Swiper](https://github.com/FlorianFriebe/bilderrahmen-swiper) 3.21.0, aufgenommen am 22.12.2026. Ergänzt [funktionen.md](funktionen.md) um das, was
nicht nur zu einem der beiden neuen Programme gehört.

- **P1** = [Foto-Sortierer](https://github.com/FlorianFriebe/foto-sortierer)
- **P2** = [Foto-Collage](https://github.com/FlorianFriebe/foto-collage)
- **beide** = jedes Programm braucht es selbst

Dateinamen beziehen sich auf den Ordner [`src/` des Vorgängers](https://github.com/FlorianFriebe/bilderrahmen-swiper/tree/f754f94fc807a7f01a96b88020aaad1940a17a6c/src).

## 1. Funktionen, die beide Programme brauchen

| Nr. | Funktion | So löst man sie aus | Umsetzung |
|---|---|---|---|
| G1 | Startseite mit Weitermachen | beim Start, Haus | `ui/start.rs`, `app/areas.rs`; zwei Karten entfallen, „Weitermachen“ bleibt je Programm |
| G2 | Farbthema | Zahnrad | `ui/style.rs` |
| G3 | Schriftgröße | Zahnrad; Strg + / − / 0 (in der Collage zoomt das die Fläche) | `ui/frame.rs` `zoom_ui` |
| G4 | Vollbild | F11 | `ui/frame.rs` |
| G5 | Kürzel-Übersicht | ?, F1, Zahnrad | `ui/dialogs/shortcuts.rs` |
| G6 | Tasten ändern, zwei je Aktion, Standard wiederherstellen | Kürzel-Übersicht → „Tasten ändern …“ | `app/keys.rs`, `ui/dialogs/keys.rs`; heute nur fürs Sortieren |
| G7 | Einführung, erneut zeigen | beim ersten Aussuchen, Zahnrad | `ui/dialogs/intro.rs`; heute nur fürs Sortieren |
| G8 | Verknüpfung im Startmenü und auf dem Desktop | Frage beim ersten Start, Zahnrad | `install.rs` |
| G9 | Neue Version melden, laden, prüfen, neu starten | Hinweis oben rechts, Zahnrad | `update.rs`, `system.rs` `check_update` |
| G10 | Problem melden | Zahnrad, nach Absturz | `report.rs` |
| G11 | Hinweis nach einem Absturz | beim nächsten Start | `install.rs` `take_crash`, `ui/dialogs/welcome.rs` |
| G12 | Fehlerprotokoll öffnen | Zahnrad | `system.rs` `log` |
| G13 | Einstellungen (Zahnrad) öffnen | Zahnrad, Strg+B | `ui/popups/gear.rs` |
| G14 | JPG, PNG, WebP, BMP, TIFF, GIF, HEIC und AVIF lesen. HEIC und AVIF über Windows, dafür müssen dort die Erweiterungen installiert sein. | von selbst | `imaging/load.rs`, `wic.rs` |
| G15 | Ausweichen auf OpenGL, wenn die Grafik nicht startet | von selbst | `main.rs` |

## 2. Gespeicherte Felder

`Config` in `src/app/mod.rs`. Gespeichert vom Fenster-Baukasten (eframe) in einer Datei. Hier stehen nur die Felder, die Foto-Collage braucht.

| Feld | nötig für | Voreinstellung | Bedeutung |
|---|---|---|---|
| `keys` | beide | leer (Standard) | geänderte Tasten |
| `intro_done`, `intro_version` | beide | nein, 0 | Einführung gesehen |
| `ui_scale` | beide | 100 % | Schriftgröße, 70 bis 180 % |
| `theme` | beide | wie Windows | auch Dunkel, Hell, Sand, Salbei, Nachtblau |
| `install_asked` | beide | nein | Frage nach Verknüpfungen beantwortet |
| `walls`, `wall` | P2 | leer, 0 | alle Collagen, offene Collage |
| `print_sizes` | P2 | Standard-Fotolabor | echte Druckmaße |
| `wall_bar_pinned` | P2 | an | obere Leiste angeheftet |

Eine Collage (`Wall`) speichert außer den Einstellungen aus [funktionen.md](funktionen.md) ihren Inhalt:
`obstacles`, `pieces` (Plätze), `photos`, `source` (Herkunftsordner), `order` (eigene Reihenfolge), `seed`
(Zufallswert), `hero` (Hauptbild), `frozen` (von Hand angeordnet), `target` (Ordner fürs Aussuchen), `guides`
(eigene Hilfslinien), `rev` (Datenstand). `mix` ist eine Altlast.

## 3. Tasten

In der Collage ist heute keine Taste änderbar, außer der für Rückgängig (Rücktaste).

**Fest, überall:** Strg+Z, Strg+B, Strg + / − / 0, F1 oder ?, F11, Esc.
**Fest, nur hier:** alle Tasten aus [funktionen.md](funktionen.md). Doppelt belegt ist die Rücktaste: In der Collage soll sie
abnehmen, macht aber zuerst rückgängig. Bei einem gewählten Hindernis passiert beides, ebenso bei einem Foto, wenn es
nichts zum Zurücknehmen gibt (`ui/frame.rs` und `ui/wall/keys.rs`, nur im Code gesehen).

## 4. Code

| Dateien in `src/` | gehört zu |
|---|---|
| `main.rs`, `util.rs`, `install.rs`, `report.rs`, `update.rs`, `wic.rs`, `design_check.rs` | beide |
| `system.rs` | beide; der Stick-Abgleich darin nur P1 |
| `workers.rs` | beide; P2 braucht nur die Vorschaubilder |
| `history.rs` | P1; P2 braucht daraus den Papierkorb |
| `folders.rs` | P1; P2 braucht daraus Bildlisten und Namen |
| `imaging/mod.rs`, `imaging/load.rs`, `imaging/tests.rs` | beide |
| `imaging/save.rs`, `imaging/adjust.rs`, `imaging/text.rs` | P1; P2 braucht `text.rs` für die Schrift im Aufhängeplan |
| `imaging/print.rs`, `wall/` (alle) | P2 |
| `app/mod.rs`, `app/areas.rs`, `app/keys.rs`, `app/textures.rs`, `app/tests.rs` | beide, wird aufgeteilt |
| `app/wall.rs`, `wall_edit.rs`, `wall_fine.rs`, `wall_hand.rs`, `wall_export.rs` | P2 |
| `app/wall_sort.rs`, `ui/home/banner.rs` | Übergabe |
| `ui/mod.rs`, `frame.rs`, `style.rs`, `icons.rs`, `start.rs`, `kit/` | beide |
| `ui/walls.rs`, `ui/wall/` | P2 |
| `ui/popups/mod.rs`, `gear.rs`, `ui/dialogs/` (ohne `panels.rs`) | beide |

## 5. Dateien auf dem Rechner

| Ort | Inhalt | gehört zu |
|---|---|---|
| Einstellungsdatei von eframe | alles aus Abschnitt 2 | heute gemeinsam |
| `Collage – <Name>\` | Druckdateien, Plan, Liste, eigener `.papierkorb` | P2 |
| `%LOCALAPPDATA%\Bilderrahmen-Swiper\` | Vorschaubilder, Protokoll, Sicherung, Aufnahmedaten, Fingerabdrücke | heute gemeinsam |
| `%LOCALAPPDATA%\Programs\Bilderrahmen-Swiper\` | abgelegtes Programm | heute gemeinsam |

## 6. Wo beide heute zusammenhängen

Diese Stellen müssen beim Trennen gelöst werden. P1 meint darin das Sortieren, P2 die Collage:

1. **Ein gemeinsamer Zustand:** `SwiperApp` und `Config` enthalten beides.
2. **Aussuchen für eine Collage:** Die Collage legt ein Format im Sortieren an und hält Ziel und Zuschnitt laufend gleich. Getrennte Programme brauchen dafür eine Übergabe mit Name, Zielordner, Seitenverhältnis und Anzahl.
3. **Zurück in die Collage:** Neue Bilder erkennt die Collage am Ordner. Das funktioniert auch zwischen zwei Programmen.
4. **„Schon sortiert“:** Die Collage liest die behaltenen Bilder direkt aus dem Sortieren. Getrennt müsste sie den Zielordner kennen oder die Bilder übergeben bekommen.
5. **Zuschnitt ändern:** Geht heute nur über das Sortieren. Ohne den Foto-Sortierer fehlt der Collage ein eigener Zuschnitt; der Bildausschnitt im Rahmen (C20) bleibt.
6. **Ausgabeordner:** Die Collage speichert neben dem Zielordner des Sortierens und braucht künftig einen eigenen Ort.
7. **Update und Verknüpfung:** Der Name `Bilderrahmen-Swiper.exe` und die Projektadresse sind fest eingetragen.
