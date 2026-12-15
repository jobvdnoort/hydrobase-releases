# Hydrobase

![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS-blue)
![Status](https://img.shields.io/badge/release-v0.1.0--alpha.1-orange)

**Snelle software voor survey, terreinmodellering en uitvoering** — bathymetrie, grids, profielen en volumes, gebouwd in Rust met GPU-versnelde kaartweergave.

> ### ⬇️ Downloaden
> Ga naar de **[Releases-pagina](https://github.com/jobvdnoort/hydrobase-releases/releases)** om de nieuwste installer te downloaden:
> * **Windows (ARM64 & x64):** `Hydrobase-0.1.0-alpha.1-windows-....msi`
> * **macOS (Apple Silicon):** `Hydrobase-0.1.0-alpha.1-macos.dmg`

---

## Wat zit er in deze alpha-versie?

* **Projectopslag (`.hydrodb`):** Lokale SQLite-projectdatabases met onveranderlijke versies, herkomstregistratie en undo/redo.
* **Import & Beeldmateriaal:** Inlezen van `XYZ` / `CSV` / `TXT`, ongecomprimeerde `LAS` (1.2–1.4) en getegelde `GeoTIFF` (hoogtemodellen én luchtfoto's), inclusief meerdere bestanden tegelijk.
* **Geodesie & Basemaps:** Ingebouwde **RDNAPTRANS™2018**-transformaties, de *Coordinate Converter* en optionele achtergrondkaarten (OpenStreetMap, PDOK BRT-Achtergrondkaart en PDOK Luchtfoto).
* **Analyse & Bewerking:**
  * *Quick cross-section* met live dwarsprofiel, verschilweergave ($A - B$) en los venster (*Pop out*).
  * *Quick volume* binnen tijdelijke gebieden of *Polygon Sets* (cut, fill en netto).
  * *Interpolate / Fill gaps* (IDW, TIN Linear, Natural Neighbour en Minimum Curvature).
  * Live GPU-verschilweergave, bewerkbare kleurenschalen en de *Project Explorer* met prullenbak.

---

## Installatie-instructies

### Windows
1. Download het `.msi`-installatiebestand vanaf de [Releases-pagina](https://github.com/jobvdnoort/hydrobase-releases/releases).
2. Dubbelklik op het bestand om Hydrobase te installeren in `C:\Program Files\Hydrobase\` (inclusief Startmenu-snelkoppeling en `.hydrodb`-bestandskoppeling).
3. **Windows SmartScreen:** Omdat deze alpha-versie met een zelf-ondertekend certificaat is ondertekend, geeft Windows bij het openen mogelijk een melding. Klik op **Meer informatie** → **Toch uitvoeren**.

### macOS
1. Download het `.dmg`-installatiebestand vanaf de [Releases-pagina](https://github.com/jobvdnoort/hydrobase-releases/releases).
2. Open het `.dmg`-bestand en sleep **Hydrobase** naar de map **Applications** (*Programma's*).
3. **macOS Gatekeeper:** Klik de eerste keer met de **rechtermuisknop** (of `Ctrl` + klik) op **Hydrobase** in *Applications* en kies **Open** (of sta de app eenmalig toe via *Systeeminstellingen → Privacy en beveiliging*).

---

## Waar staan mijn projecten?

* **Windows:** `Documenten\Hydrobase\<projectnaam>.hydrodb`
* **macOS:** `~/Documents/Hydrobase/<projectnaam>.hydrodb`

> **Alpha-testversie:** Onderdelen zoals de *Projection Editor*, *Surface Calculator* en getijcorrectie volgen in komende releases. Kom je een foutmelding tegen? Klik dan onderin de statusbalk van Hydrobase op het meldingenlogboek en deel de melding.
