# GEOINT Investigation Report: Summit Geolocation from a Sticker-Covered Register Box

**ID:** GEOINT-2026-001 | **Result:** Wiedersberger Horn, Tyrol, Austria | **Confidence:** High

---

## 01. Executive Summary

This report documents the geolocation of a ground-level mountain photograph showing a sticker-covered metal box mounted on a wooden post. Regional indicators on the stickers focused the search on Tyrol, Austria. A review of summit crosses and surrounding terrain in Google Maps identified the location as **Wiedersberger Horn (2,127 m)**.

**Assessment: High confidence.** The identification is corroborated by two published solutions to the same challenge. The distant skyline has not been independently matched.

---

## 02. Investigation Overview

| Field | Value |
|---|---|
| Investigation ID | GEOINT-2026-001 |
| Title | Summit geolocation: "A Sticky Situation" |
| Type | Image geolocation (training challenge, Bellingcat) |
| Geographic area | Tyrol, Austria |
| Date of investigation | 2026-12-30 |
| Analyst | [Your name] |
| Scope | Location only; no identification of persons |

## 03. Objectives

1. Establish the geographic region depicted in the photograph.
2. Identify the vantage point and record its coordinates.
3. Evaluate the reliability of the identification.

## 04. Methodology

1. **Visual clue extraction:** examination of text, domains and emblems on the stickers.
2. **Infrastructure identification:** assessment of the wooden post, tensioned cable and metal box.
3. **Geospatial search:** manual review of candidate summit crosses in Google Maps.
4. **Terrain analysis:** comparison of ridgeline, forest cover and valley setting with panoramic imagery.
5. **Open-source verification:** cross-checking against reference data and published solutions after the initial identification.

Temporal analysis was outside the scope of this investigation.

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

### IMG-01: Original photograph
![Original photograph](images/01-original.jpg)

*Source: Bellingcat challenge photo by Foeke Postma, August 2022.*

| Sticker | Interpretation | Value |
|---|---|---|
| BERGBUDDYS / ZILLERTAL | Reference to the Zillertal valley | High for region |
| READYFORMOUNTAIN / MYSPREADSHOP.AT | Austrian domain | Supporting |
| @dersteinbockslinz | Possible link to Linz | Low |
| I LOVE HIKING, red-white-red emblem | Hiking theme, possibly Austrian | Low |
| bellingcat, MUY BIEN, others | No geographic value established | None |

Stickers travel with their owners, so they indicate a search area and do not prove a location.

### IMG-02: Terrain comparison
![Original with marked area (top) and panorama (bottom)](images/02-terrain-comparison.jpg)

*Top: original photograph with the compared area marked. Bottom: Google Maps photo sphere by Patrick Uhle, July 2021. The forested ridge and valley setting are broadly similar. Viewing angles differ, and the distant skyline is not conclusively matched.*

## 07. Findings

| ID | Finding | Evidence | Source | Confidence |
|---|---|---|---|---|
| F-01 | The search area is Tyrol | Zillertal sticker, Austrian domain | IMG-01 | Medium |
| F-02 | Camera was beside a summit structure | Wooden post, cable, register box | IMG-01 | High |
| F-03 | The summit has a cable-stayed wooden cross | Published solution | S-03 | High |
| F-04 | The location is Wiedersberger Horn | Terrain similarity, cross, independent solutions | IMG-02, S-03, S-04 | High |

## 08. Geospatial Data

| Latitude | Longitude | CRS | Marker |
|---|---|---|---|
| 47.36083 | 11.92250 | WGS 84 (assumed) | Summit |

Coordinates refer to the summit, not a surveyed camera position.

## 09. Evidence and Sources

Accessed 2026-12-30.

| ID | Source | Type | Supports |
|---|---|---|---|
| S-01 | Wikipedia: Wiedersberger Horn | Reference | Coordinates, elevation, range |
| S-02 | Alpbachtal Tourism: summit tour | Official tourism site | Elevation, access |
| S-03 | Wandering Jackdaw walkthrough | Blog | Summit, cross, stickered box |
| S-04 | OSINT Starter walkthrough | Blog | Summit, photo context |
| S-05 | Google Maps (IMG-02, panorama) | Imagery, July 2021 | Terrain |

## 10. Analytical Assessment

- **Confirmed facts:** summit coordinates and elevation; sticker texts visible in IMG-01.
- **High confidence:** the photograph was taken at the Wiedersberger Horn summit cross.
- **Medium confidence:** stickers reliably indicated the region.
- **Low confidence:** any link between individual stickers and the photographer.
- **Information gaps:** exact camera position and bearing; skyline match; original image metadata.

## 11. Conclusion

The photograph is assessed with **high confidence** to have been taken at the summit of Wiedersberger Horn, Tyrol. Sticker analysis defined the search area, and terrain review produced the candidate. Because the independent terrain comparison is partial, the confidence level also relies on published solutions. Matching identifiable peaks along the distant skyline is the recommended next step.

## 12. Limitations

- Capture dates and seasons differ between images.
- Panorama perspective differs from the target photograph.
- Published solutions concern the same image and may share assumptions.
- Stickers may be added or removed over time.
