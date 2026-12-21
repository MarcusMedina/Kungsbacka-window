# The Window – backlog

Meditativ fönstervy. Artefakt: https://claude.ai/artifact/LqhiNYmjmZoJQ8drnVnxYK
Källa: `index.html` (en fil, canvas 2D, inga bibliotek).

## Vision
- Stämning: *Life is Strange* (målat, varmt ljus) + utsikten i *Silent Hill 4: The Room*.
- Lugnt. Få saker händer samtidigt. Inte clipart.
- Fönstret ligger i Kungsbacka: tid, ljus och årstid följer `Europe/Stockholm` för alla tittare.
- Engelska som standard, svenska som val.

## Så ser det ut nu
| Del | Funktion i koden |
|---|---|
| Kungsbacka-tid och solhöjd | `kb()`, `sunElevation()` |
| Målningsfilter (penseldrag, kantljus) | `paintOver()`, `rimLight()`, `sprite()` |
| Hus, mark, träd (ritas en gång) | `build()` |
| Människor, hundar, bilar | `drawPerson`, `drawDog`, `carSprite` |
| Takt och spawn | `update()` |
| Komposition, natt, väder | `outside()` |
| Rum, foton, färgton | `room()`, `wallThings()`, `grade()` |
| Syntetiskt ljud | `initSound()`, `sound()` |

## Först: arkitektur
- [ ] Dela upp i moduler: `clock`, `painter`, `scene`, `actors`, `weather`, `room`, `audio`. Ingen byggkedja, bara ES-moduler.
- [ ] Samla takt, antal och färger i ett `config.js`.
- [ ] Lagergränssnitt: varje lager (himmel, ås, hus, gata, träd, rum) kan vara antingen kodritat eller en PNG.

## Grafik
- [ ] Målade lager från ComfyUI: hus, träd och rum per årstid. Transparent PNG, samma horisont (y≈560 av 900). Koden sköter ljus, väder och rörelse.
  - Promptstart: `hand-painted game background, visible brush strokes, muted teal and amber, swedish wooden houses, overcast nordic light, no people, no text`
- [ ] Figurer som sprite sheets (10 bildrutor per gångcykel).
- [ ] Fåglar, kruka och mugg går inte genom målningsfiltret och ser platta ut.
- [ ] Mer djup: oskarpa i bakgrunden, skarpare i förgrunden.
- [ ] Natten på mobil är mörk och grötig: lys upp gatan och figurerna under lyktan.

## Liv och stämning
- [ ] Sällsynta avvikelser (av som standard): någon tittar upp mot fönstret, ett ljus släcks mittemot.
- [ ] Regndroppar och imma på glaset.
- [ ] Riktigt väder för Kungsbacka (SMHI:s öppna data). Kräver egen hosting, artefakten får inte hämta externt.
- [ ] Ambient musik, valfri.

## Kända brister
- [ ] Nere till vänster visas verklig tid även när tidsreglaget är ändrat.
- [ ] `build()` tar några hundra ms vid storleksändring: lägg in debounce på `resize`.
- [ ] Penseldragen kan flimra mellan gångrutorna.
- [ ] Ingen `prefers-reduced-motion`-hantering.
- [ ] Animationen körs även när panelen och ljudet är inaktiva i bakgrunden: pausa ljudet vid `visibilitychange`.

## Utsikter
- [ ] Slumpad vy per körning finns (`viewSeed`, `forceScene` i `build()`): flytta till egen modul `scenery`.
- [ ] Spara en favoritvy (seed i URL:ens hash).
- [ ] Vågor som rullar in på stranden.

## Teststrategi
- [ ] Gör klocka och slump injicerbara (`?t=2026-07-01T14:00&seed=1`).
- [ ] Enhetstest för solhöjd: midsommar och midvinter i Kungsbacka.
- [ ] Test att en tittare i `America/Santiago` får samma årstid och klockslag.
- [ ] Playwright-skärmdumpar: 4 årstider × dag/natt × mobil/desktop.
- [ ] Mät bildfrekvens på en riktig telefon, mål 30+ fps.
- [ ] Lyssna och titta 5 minuter: känns det lugnt?

## Publicering
- [ ] Eget repo + GitHub Pages, ruta på experimentsidan, PWA.
