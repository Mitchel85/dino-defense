# Dino Defense

Prozeduraler Dschungel-Dino-Egoshooter mit Tower Defense — komplett in einer einzigen `index.html` (WebGL 2 mit WebGL1-Fallback). Keine Libraries, kein CDN, keine externen Dateien.

**▶ Spielen:** https://mitchel85.github.io/dino-defense/

## Features (Version 6.4)

- **Einzeldatei:** ~40 MB, ~15.400 Zeilen — darin eingebettet: Sound-Samples (Base64) und die Dino-Modelle als skelettierte Meshes; alles andere (Terrain, Texturen, Vegetation, Effekte) entsteht zur Laufzeit.
- **Grafik:** WebGL2 mit Cascaded Shadow Maps, HDR, Bloom, SSAO, God-Rays, Motion Blur, ACES-Tonemapping, volumetrischem Tag-Nacht-Himmel, dynamischen Gewittern mit Regen und Pfützen, reflektierendem Wasser, Instancing bis 28.000 Grashalme; WebGL1-Fallback.
- **Ego-Shooter + Tower Defense:** Den Generator (600 HP) gegen Dino-Wellen verteidigen — über feste Dschungel-, Felsen-, Brücken- und Tempel-/Sumpf-Routen.
- **Deployables mit 3D-Geistervorschau:** `[C]` Auto-Turret (150 ₡), `[V]` Barrikade (80 ₡, 420 HP), `[X]` Schock-Mine (100 ₡, 6 m Radius, 120 Schaden + 2,5 s Stun) — platzieren mit `[E]`.
- **Arsenal & Perks (`[B]`):** 8 Upgrades mit je 5 Stufen, aufgewertete Waffenmodelle, Drohne, Frost- und Explosiv-Perks, Generator-Reparatur, Munitionskauf, Abwehr-Reparatur.
- **12 Waffen mit eigenen 3D-Viewmodels & Sounds:** Tek-Bogen (`1`), Schrotflinte (`2`), Minigun (`3`), Raketenwerfer (`4`), Flammenwerfer (`5`), Blitz-Kettenwaffe (`6`), Void-/Schwarzloch-Werfer (`7`), Railgun (`8`), Nuklear-Werfer (`9`), Orbitaler Schlag (`0`), Streu-Granatwerfer (`-`), Kryo-Plasmagewehr (`=`). Echtes ADS mit Kimme/Korn, Zoom-FOV und Tiefenschärfe.
- **10 Dino-Arten:** Raptor, Alpha-Raptor, Compy-Schwarm, Spitter, Stalker, Pteranodon, Anky (gepanzert, Kopf-Schwachstelle), T-Rex-Boss mit 3 Phasen — dazu friedliche Triceratops- und Brachiosaurus-Herden.
- **5 Missionen:** 1 Erwachen · 2 Tempel-Ruine · 3 Gewitter-Generator · 4 Krater des Königs · 5 Endlos-Krone. Schwierigkeitsgrade Leicht / Normal / Hart; Fortschritt, XP und Upgrades werden gespeichert (`localStorage`).
- **Zerstörbare 3-Biom-Welt:** Dschungel, Tempel-Ruine, Sumpf/Krater — 114 knick-/brennbare Bäume, 42 zersplitternde Felsen/Ruinen, zerstörbare Brücken, dynamische Heightmap-Krater, Trümmer-Pool, Ragdolls.
- **Mehrspieler:** Koop oder Versus über Raumcode.
- **Mobil:** Touch-Steuerung (Joystick links, Zielen rechts, Feuer/ADS/Nachladen/Springen, tippbare Waffen- und Deployable-Leiste), Querformat, Auto-Grafikprofil.

## Steuerung

| Taste | Aktion |
|---|---|
| `WASD` / `Shift` / `Space` | Laufen / Sprinten / Springen |
| `LMB` / `RMB` / `R` | Schießen / ADS bzw. Vorschau abbrechen / Nachladen |
| `1–0`, `-`, `=`, `Q`, Mausrad | Waffen wechseln (`Q` = nächste Waffe) |
| `C` / `V` / `X` + `E` | Auto-Turret / Barrikade / Schock-Mine wählen & platzieren |
| `B` | Arsenal & Perks (Upgrades, Shop) |
| `F` / `G` / `M` / `O` | Taschenlampe / Grafikmenü / Motion Blur / FPS-Anzeige |
| `Esc` | Pause |

## URL-Parameter

- `?q=low|med|high|ultra` — Qualitätsstufe
- `?touch=1` — Touch-Steuerung erzwingen
- `?debug` — Debug-Modus (`TK`-Hooks, `?debug=shadows` für Schatten-Kaskaden)
- `#play` — direkt ins Spiel starten

## Technik

- Eine Datei, keine Abhängigkeiten: HTML + CSS + JS in `index.html`
- Läuft per Doppelklick (file://) und überall, wo WebGL verfügbar ist; Grafik-Einstellungen (Presets, Einzeloptionen, FPS-Limit, Renderauflösung) im Start-Overlay und mit `G`, gespeichert in `localStorage`

## Lizenz

MIT — siehe [LICENSE](LICENSE).
