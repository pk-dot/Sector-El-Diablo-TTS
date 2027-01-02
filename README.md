# Sector El Diablo – Tabletop-Simulator-Assets

Bilder für den Nachbau des kooperativen Sci-Fi-Brettspiels **Sector El Diablo** von Sebastian im [Tabletop Simulator](https://store.steampowered.com/app/286160/Tabletop_Simulator/).

Dieses Repo enthält nur die fertigen Dateien, die TTS per URL lädt. Erzeugt werden sie per Skript aus den Vorlagen im privaten Projekt-Repo. Bitte hier nichts von Hand ändern, sondern dort neu bauen und den Stand hierher pushen.

> Das Spiel ist in Entwicklung, die Grafiken sind KI-generierte Entwürfe.

## Spielstand laden

`tisch/sector_el_diablo.json` ist der fertige Tisch (vorläufig, Schiff wie im Testaufbau vom 07.12.). Datei in den TTS-Ordner `Saves` legen (Mac: `~/Library/Tabletop Simulator/Saves/`, Windows: `Dokumente/My Games/Tabletop Simulator/Saves/`), dann in TTS unter *Spiele → Spielstände* laden.

## URLs für TTS

```
https://raw.githubusercontent.com/pk-dot/Sector-El-Diablo-TTS/main/<pfad>
```

Beispiel: `https://raw.githubusercontent.com/pk-dot/Sector-El-Diablo-TTS/main/karten/waffen/waffen_bogen_1.jpg`

Wer einem Spiel beitritt, lädt die Bilder automatisch. Nur der Gastgeber braucht den Spielstand.

## Inhalt

| Ordner | Inhalt | Format |
|---|---|---|
| `kacheln/<fassung>/` | Spielfeld-Kacheln 5 × 5 cm: Gänge (4 Fassungen), Räume (3 Fassungen), Weltraum (8 Blätter à 4 × 5), bio-verseuchte Gänge | JPG, max. 1024 px |
| `kacheln_verseucht/<fassung>/` | Bio-verseuchte Variante jeder Schiffskachel (zweiter Zustand in TTS) | JPG wie die Kacheln |
| `filme/` | Animierte Kacheln (Triebwerk, Fusionskern, Brücke; normal und verseucht), Prüfwert im Dateinamen | MP4 (H.264), 600 px, Schleife |
| `karten/<stapel>/` | Kartenbögen `*_bogen_N.jpg` und Rückseite `*_rueckseite.jpg` je Stapel | JPG, max. 10 × 7 Karten, ≤ 4096 px |
| `marker/` | Runde Marker (Rassen, Portal, Mine, Nanobot, Hülle, Biomorph (= Virus/Bio-Hazard), Energie (= EMP/Blitz), Batterie (= Kanalisierungsblocker), +WS, +FNP, 2 Stiefel, X-Marker, Maschinenraum), dazu `symbole/` | PNG mit Transparenz, 256 px |
| `boards/` | Spieler-Boards: Android, Etherpriest, Gunslinger, Mad Boy, Mechanic, Scientist | JPG, 3000 px |
| `regeln/` | Regelblätter: Gegner-Übersicht, Räume-Übersicht | JPG, 3000 px |
| `tisch/` | Spielstand `sector_el_diablo.json`, Weltraum-Plan (16 × 10 Felder), Zähler, Tischplatte | JSON, JPG, PNG |
| `release/` | Feste Fassungen für den Steam Workshop; ihre Adressen zeigen auf den git-Tag (`v1` …). Tags nie verschieben oder löschen | JSON |

## Kartenbögen

In TTS: *Objects → Components → Custom → Deck*, Bogen als *Face*, Rückseite als *Back*, dazu Spalten (*Width*) und Zeilen (*Height*) wie unten. Die letzte Zelle eines Bogens bleibt frei. Mehrfach vorhandene Karten liegen nur einmal auf dem Bogen. Die Rückseiten sind vorerst Platzhalter.

| Bogen | Spalten | Zeilen | Motive |
|---|---|---|---|
| `karten/waffen/waffen_bogen_1.jpg` | 9 | 5 | 37 |
| `karten/ausruestung/ausruestung_bogen_1.jpg` | 9 | 4 | 28 |
| `karten/ausruestung/ausruestung_bogen_2.jpg` | 9 | 4 | 27 |
| `karten/aktionen/aktionen_bogen_1.jpg` | 9 | 4 | 30 |
| `karten/gegner/gegner_bogen_1.jpg` | 6 | 4 | 18 |
| `karten/patrouille/patrouille_bogen_1.jpg` | 1 | 1 | 1 |
| `karten/alien_schiffe/alien_schiffe_bogen_1.jpg` | 10 | 3 | 20 |
