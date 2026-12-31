# Dino Defense

Prozedurales Browser-Spiel: Dschungel-Dino-Ego-Shooter gemischt mit Tower Defense — vollständig in einer einzelnen `index.html`, ohne externe Assets, CDNs, Bilder oder Audiodateien. Geometrie, Texturen, Sounds und Effekte entstehen zur Laufzeit im Browser (WebGL 2 mit WebGL1-Fallback).

**▶ Spielen:** https://mitchel85.github.io/dino-defense/

## Features

- **Einzeldatei & Technik:** WebGL2 (CSM-Schatten, HDR, Bloom, SSAO, God-Rays, Motion Blur, ACES-Tonemapping, Vignette/Filmkorn, Instancing bis 28.000 Grashalme) mit WebGL1-Fallback (ACES & Gamma im Shader) sowie prozeduraler WebAudio-Synthese und Touch-Steuerung fürs Handy.
- **Ego-Shooter + Tower Defense:** Verteidige den zentralen Generator (600 HP) gegen Dino-Wellen über 4 feste Dschungel-, Felsen-, Brücken- und Tempel-/Sumpf-Routen.
- **Deployables mit 3D-Geistervorschau:**
  - `[C]` **Auto-Turret** (150 ₡, 75 s Wellen-Laufzeit, 35 m Reichweite mit Vorhalt, max. 3–6)
  - `[V]` **Barrikade** (80 ₡, 420 HP, auf Routen platzierbar, max. 4)
  - `[X]` **Schock-Mine** (100 ₡, 6 m Radius, 120 Schaden + 2,5 s Stun, max. 6)
- **Shop & Upgrades (`[B]` in der Bauphase):** 8 Upgrades mit je 5 Stufen (Preis ×1,5), Generator-Reparatur (+150 HP, 1× pro Bauphase), Munitionskauf für alle 12 Waffen und Abwehr-Reparatur.
- **12 Waffen mit eigenen 3D-Viewmodels & Sounds:** Tek-Bogen (`1`), Schrotflinte (`2`), Minigun (`3`), Raketenwerfer (`4`), Flammenwerfer (`5`), Blitz-Kettenwaffe (`6`), Schwarzloch-Werfer (`7`), Railgun (`8`), Nuklear-Werfer (`9`, ab Welle 3), Orbitaler Schlag (`0`, ab Welle 3), Streu-Granatwerfer (`ß`), Kryo-Plasmagewehr (`´`).
- **8 prozedurale Dino-Arten:** Raptor, Alpha-Raptor, Compy-Schwarm, Spitter, Stalker, Pteranodon, Anky (Panzer −80 %, Kopf-Schwachstelle), T-Rex-Boss (3 Phasen: Stampfen, Brüllen/Stun, Minions + Raserei).
- **Kampagne (Wellen 1–5) & Endlos-Modus:** Versorgungskisten (Welle 1), Dino-Nest-Artefakte (Welle 2), 90 s Halten (Welle 3), Großwelle (Welle 4), T-Rex-Boss (Welle 5), danach Endlos-Modus mit rotierenden Modifikatoren (`Gepanzert`, `Schnell`, `Nacht`, `Sturm`, `Schwarm`, `Eisenhaut`).
- **Zerstörbare 3-Biom-Welt:** Dschungel, Tempel-Ruine, Sumpf/Krater mit Brücke, reflektierendem Wasser, Tag-Nacht-Zyklus, Gewitter, 114 knick-/brennbare Bäume, 42 zersplitternde Felsen/Ruinen, dynamische Heightmap-Krater, Trümmer-Pool (340 Teile), Ragdolls.

## Steuerung

| Taste | Aktion |
|---|---|
| `WASD` / `Shift` / `Space` | Laufen / Sprinten / Springen |
| `LMB` / `RMB` / `R` | Schießen / ADS (oder Vorschau abbrechen) / Nachladen |
| `1–0`, `ß`, `´`, Mausrad | 12 Waffen wechseln |
| `C` / `V` / `X` + `E` | Auto-Turret / Barrikade / Schock-Mine wählen & platzieren |
| `B` / `N` | Shop öffnen (Bauphase) / Welle sofort starten |
| `G` / `M` / `F` / `Esc` | Grafik-Menü / Motion Blur / FPS-Anzeige / Pause |
| **Mobil / Touch** | Virtueller Joystick links (Sprint bei vollem Ausschlag), Zielen rechts, `FEUER`-Taste inkl. Zielen beim Ziehen, `ZIEL` (ADS), `LADE`, `SPRUNG`, tippbare Waffen- & Deployable-Leiste, `SHOP`/`WELLE`/`⏸`/`⛶` |

## URL-Parameter

- `?q=low|med|high|ultra` — Qualitätsstufe direkt setzen
- `#play` — direkt ins Spiel starten
- `?debug` — Debug-Modus (`N` Welle überspringen, `K` +1000 ₡, `T` Gott-Modus, `window.studio`-Hooks)

## Technik

- Eine Datei, keine Abhängigkeiten: HTML + CSS + JS (~400 KB, ~8.700 Zeilen) in `index.html`
- Läuft per Doppelklick (file://) und überall, wo WebGL verfügbar ist; Grafik-Einstellungen (Presets, Einzeloptionen, FPS-Limit, Renderauflösung) im Start-Overlay und mit `G` im Spiel, gespeichert in `localStorage`

## Lizenz

MIT — siehe [LICENSE](LICENSE).
