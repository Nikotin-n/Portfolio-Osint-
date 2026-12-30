# GEOINT Investigation Report: Summit Geolocation from a Sticker-Covered Register Box

**ID:** GEOINT-2026-001 | **Result:** Wiedersberger Horn, Tyrol, Austria | **Confidence:** High

---

## 01. Executive Summary

The objective was to identify the summit from which a mountain photograph was taken. Regional references on stickers narrowed the search to Tyrol. A search of summit crosses and comparable terrain in Google Maps identified **Wiedersberger Horn (2,127 m)**. Two published solutions of the same challenge reach the same result.

## 02. Investigation Overview

| Field | Value |
|---|---|
| Investigation ID | GEOINT-2026-001 |
| Title | Summit geolocation: "A Sticky Situation" |
| Type | Image geolocation (training challenge, Bellingcat) |
| Geographic area | Tyrol, Austria |
| Date of investigation | 2026-12-30 |
| Analyst | [Nervix] |
| Scope | Location only; no identification of persons |

## 03. Objectives

1. Determine the region shown in the photograph.
2. Identify the summit and its coordinates.
3. Assess the strength of the match.

## 04. Methodology

1. **Clue extraction:** review of the stickers on the metal box.
2. **Infrastructure identification:** wooden post, tensioned cable and register box, consistent with an Alpine summit cross.
3. **Geospatial search:** manual review of summit crosses and terrain in Google Maps.
4. **Terrain analysis:** comparison of ridges, forest cover and valley layout with panoramic imagery.
5. **Open-source verification:** reference data and published solutions, consulted after the initial identification.

Temporal analysis was not performed.

## 05. Geographic Analysis

| Parameter | Value |
|---|---|
| Summit | Wiedersberger Horn |
| Elevation | 2,127 m |
| Range | Kitzbühel Alps |
| Area | Alpbachtal, Tyrol |
| Terrain | Grassy ridges, coniferous stands, broad valley with settlements |
| Infrastructure | Summit cross; cableway access; reservoir below the summit (panorama) |

## 06. Imagery Analysis

### IMG-01: Target photograph
![Target photograph with sticker area highlighted](images/01-target-stickers.png)

*Source: Bellingcat challenge photo by Foeke Postma, August 2022. Red frame marks the sticker area.*

| Sticker | Interpretation | Value |
|---|---|---|
| BERGBUDDYS / ZILLERTAL | Reference to the Zillertal valley | High for region |
| READYFORMOUNTAIN / MYSPREADSHOP.AT | Austrian domain | Supporting |
| @dersteinbockslinz | Possible link to Linz | Low |
| I LOVE HIKING, red-white-red emblem | Hiking theme, possibly Austrian | Low |
| bellingcat, MUY BIEN, others | No geographic value established | None |

![Key sticker details](images/05-sticker-details.jpg)

*Crops from IMG-01, left to right: Bergbuddys Zillertal, READYFORMOUNTAIN shop, @dersteinbockslinz, hiking emblem.*

Stickers travel with their owners, so they indicate a search area and do not prove a location.

![Terrain area used for matching](images/06-terrain-area.jpg)

*IMG-01 with the terrain area used for matching marked: forested ridge and the valley behind it.*

### IMG-02: Panorama from Wiedersberger Horn
![Panorama with reservoir](images/02-panorama-reservoir.jpg)

*Source: Google Maps, photo sphere by Patrick Uhle, July 2021. Shows the ridge and valley setting below the summit.*

### IMG-03: Summit cross
![Summit cross with guy cables](images/03-summit-cross.jpg)

*Source and capture date: Not Verified. Shows a wooden cross secured by cables, consistent with the cable in IMG-01.*

### IMG-04: Terrain comparison
![Target (top) and panorama (bottom)](images/04-terrain-comparison.jpg)

*Top: target photograph. Bottom: Google Maps panorama. The forested ridge and valley setting are broadly similar. Viewing angles differ, and the distant skyline is not conclusively matched.*

## 07. Findings

| ID | Finding | Evidence | Source | Confidence |
|---|---|---|---|---|
| F-01 | The search area is Tyrol | Zillertal sticker, Austrian domain | IMG-01 | Medium |
| F-02 | Camera was beside a summit structure | Wooden post, cable, register box | IMG-01 | High |
| F-03 | The summit has a cable-stayed wooden cross | Visual observation | IMG-03, S-03 | High |
| F-04 | The location is Wiedersberger Horn | Terrain similarity, cross, independent solutions | IMG-02, IMG-04, S-03, S-04 | High |

## 08. Geospatial Data

| Latitude | Longitude | CRS | Marker |
|---|---|---|---|
| 47.36083 | 11.92250 | WGS 84 (assumed) | Summit |

[Open in Google Maps](https://www.google.com/maps?q=47.36083,11.9225). Coordinates refer to the summit, not a surveyed camera position.

## 09. Evidence and Sources

Accessed 2026-12-30.

| ID | Source | Type | Supports |
|---|---|---|---|
| S-01 | [Wikipedia: Wiedersberger Horn](https://en.wikipedia.com/wiki/Wiedersberger_Horn) | Reference | Coordinates, elevation, range |
| S-02 | [Alpbachtal Tourism: summit tour](https://www.alpbachtal.at/en/search-and-book/tours/Gipfeltour-Sudgrat-Wiedersberger-Horn-2.127m_tour_17382972) | Official tourism site | Elevation, access |
| S-03 | [Wandering Jackdaw walkthrough](https://wanderingjackdaw.bearblog.dev/walkthrough-for-bellingcats-a-sticky-situation-challenge/) | Blog | Summit, cross, stickered box |
| S-04 | [OSINT Starter walkthrough](https://osint-starter.pages.dev/challenges/bellingcat/bellingcat-globetrotters/a-sticky-situation) | Blog | Summit, photo context |
| S-05 | Google Maps (IMG-02) | Imagery, July 2021 | Terrain |

## 10. Analytical Assessment

- **Confirmed facts:** summit coordinates and elevation; sticker texts visible in IMG-01.
- **High confidence:** the photograph was taken at the Wiedersberger Horn summit cross.
- **Medium confidence:** stickers reliably indicated the region.
- **Low confidence:** any link between individual stickers and the photographer.
- **Information gaps:** exact camera position and bearing; skyline match; original image metadata.

## 11. Conclusion

The photograph is assessed with high confidence to have been taken at Wiedersberger Horn. The assessment rests partly on independent published solutions; the analyst's own terrain comparison alone would support a lower confidence.

## 12. Limitations

- Capture dates and seasons differ between images.
- Panorama perspective differs from the target photograph.
- Published solutions concern the same image and may share assumptions.
- Stickers may be added or removed over time.
