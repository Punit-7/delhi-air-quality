# Power BI design: Delhi Air Dusk

Dark, sleek report for the hourly Delhi PM2.5 warehouse. Two pages, 1920 x 1080.
Files: `theme/delhi_air_dusk.json` (the theme) and this layout.

## Identity

- **Tone:** dusk instrument panel. Blue-black slate surfaces, no pure black, no white. Quiet chrome, so the data is the only loud thing.
- **Signature:** the **band rail**. A thin six-segment strip under every page title, in the CPCB colours: Good, Satisfactory, Moderate, Poor, Very Poor, Severe. The PM2.5 card and the table's category text use the same six colours, so one scale ties the whole report together.
- **Type:** Bahnschrift for the big numbers (a condensed DIN-style face that ships with Windows 10 and later), Segoe UI for everything else. In the Power BI service or on a Mac, Bahnschrift falls back to a default font, so the layout still works but the numerals look plainer.
- **Rules:** no visual borders heavier than a hairline, one corner radius (10), no shadows, no legends unless there is more than one line, no gradients.

## Colours

| Role | Hex |
|---|---|
| Page | `#0C1117` |
| Panel | `#141B24` |
| Raised (table header, applied filter) | `#1B2430` |
| Hairline and gridlines | `#222C3A` / `#263140` |
| Text, muted text, axis text | `#E6EBF2` / `#A7B3C4` / `#8A97A8` |
| City PM2.5 line | `#78BBEB` |
| Worst station line | `#C9E4F7` |
| Wind speed | `#4FD1C5` |
| Mixing height | `#A58BE0` |
| Farm fires | `#D96BA8` |

PM2.5 bands (the guide's colours): Good `#2F9E55` (0-30), Satisfactory `#8FC23F` (31-60), Moderate `#E8CF3A` (61-90), Poor `#EE8F33` (91-120), Very Poor `#E0463A` (121-250), Severe `#9A1F33` (above 250).
The band colours carry meaning, so no other series uses them. Series colours are cool blues, teal, violet and rose for that reason.

## How to apply

1. Power BI Desktop → **View → Themes → Browse for themes** → pick `powerbi/theme/delhi_air_dusk.json`.
2. **Format page → Canvas settings → Type: Custom**, width 1920, height 1080. Set **Vertical alignment: Top**.
3. Lay out each visual with **Format → General → Properties → Position and size** using the tables below.
4. Map visual: **Format → Map settings → Style → Grayscale dark** (the theme cannot set this).

## Header band (both pages)

| Element | x | y | w | h | Notes |
|---|---|---|---|---|---|
| Page title (text box) | 32 | 32 | 880 | 56 | Segoe UI Semibold 28, `#E6EBF2`. Write the finding, not the topic. |
| Band rail (6 rectangles) | 32 | 96 | 864 | 8 | Six rectangles, 144 wide each, no gap, no border, filled with the six band colours in order. |
| Page navigator | 928 | 32 | 424 | 56 | Two tabs. Selected tab fill `#1B2430`, text `#E6EBF2`. |
| Station slicer (dropdown, multi-select) | 1368 | 32 | 520 | 56 | Field `dim_station[station_name]`. **View → Sync slicers** so it follows to page 2. |

Body starts at y = 128 and ends at y = 1048 (32 px bottom margin). Gutter 24 everywhere. Every number is a multiple of 8.

## Page 1: "Right now" (operational monitor)

Title suggestion: `Delhi PM2.5 right now, by station and hour`. Replace it with the live finding once you have the data.

| Visual | Type | x | y | w | h | Question it answers |
|---|---|---|---|---|---|---|
| PM2.5 right now | Card (new card visual) | 32 | 128 | 560 | 232 | How bad is it now? Field `PM25 Now`. |
| Minutes since last reading | Card | 32 | 384 | 560 | 160 | Is the pipeline alive? Field `Minutes Stale`. |
| Stations ranked, last 24 h | Bar chart | 32 | 568 | 560 | 480 | Which stations are worst? |
| City PM2.5 over time | Line chart (area under line on) | 616 | 128 | 1272 | 448 | What has the season looked like? |
| Station map | Map | 616 | 600 | 1272 | 448 | Where is it worst? |

**PM2.5 right now card.** Background colour by rules on the value, text `#0C1117` for Good through Very Poor and `#FFFFFF` for Severe. Rules: from 0 → `#2F9E55`, 30 → `#8FC23F`, 60 → `#E8CF3A`, 90 → `#EE8F33`, 120 → `#E0463A`, 250 → `#9A1F33`. Value in Bahnschrift 72, label "PM2.5, µg/m³" at 12.
**Minutes since last reading card.** No fill. Value `#E6EBF2`; rules on the value font colour: from 180 → `#EE8F33`, from 300 → `#F26B5F`. (Pure `#E0463A` text is only 4.2:1 on the panel, so the lighter red is used for text.)
**City PM2.5 over time.** Two lines: city average `#78BBEB`, worst station `#C9E4F7`. Add a constant line at 250 (the Severe threshold), dashed, in `#C23A55`. The Severe band colour `#9A1F33` is too dark to show on this panel, so the line uses a lighter tone.
**Stations ranked.** Sort descending, data labels on, bar colour by the band rules on the value (not one flat colour). Filter: count of `pm25` at least 16 and last 24 hours.
**Map.** Bubbles sized and coloured by average `pm25`, last 3 hours, same band rules, centred on 28.61, 77.21.

## Page 2: "What moves it" (analytical canvas)

Title suggestion: `PM2.5 against wind, mixing height and farm fires`.

| Visual | Type | x | y | w | h | Question it answers |
|---|---|---|---|---|---|---|
| PM2.5 by station | Line chart | 32 | 128 | 1200 | 440 | Do stations move together? |
| Farm fires per day | Column chart | 1256 | 128 | 632 | 440 | Are there fires upwind? |
| PM2.5, wind and mixing height | Line chart (secondary axis) | 32 | 592 | 1200 | 456 | Does PM2.5 rise when wind and mixing height fall? |
| Worst station-days | Table | 1256 | 592 | 632 | 456 | Which days were worst? |

**PM2.5 by station.** Legend by `station_name`, legend off if more than six stations are selected, and rely on the slicer. Lines in the theme palette; no data labels.
**Wind and mixing height.** PM2.5 `#78BBEB` on the left axis, wind `#4FD1C5` and mixing height `#A58BE0` on the secondary axis, legend top right.
**Fires.** Columns `#D96BA8`, no labels, no value axis title.
**Table.** Columns `reading_date`, `station_name`, `pm25_avg`, `pm25_sub_index`, `aqi_category`. Top N 20 by `pm25_sub_index`. Colour the `aqi_category` text with the band colours (rules on the field's font colour, or a small measure that returns the band hex).

## Space audit

Page 1: five visuals cover the body; the left column (560) plus the right column (1272) plus one 24 px gutter equals 1856, the full content width. Page 2: a 1200 + 632 split on both rows, with the same 24 px gutter. No empty cells, no overlaps, no visual under the header band.

## Design contract (for the authoring tool, later)

```yaml
Design Brief:
  generated_by: powerbi-report-cli
  contract_version: 1
  mode: greenfield
  design_identity:
    tone: dusk instrument panel, slate surfaces, band colour as the only loud thing
    signature: band rail (six CPCB segments under every title)
  navigation_model: page_navigator
  theme: { base: powerbi/theme/delhi_air_dusk.json }
  pages:
    - { name: "Right now", role: landing, archetype: Operational, layout_variant: A,
        variant_rationale: "one live hero number, a freshness check and a ranked list" }
    - { name: "What moves it", role: detail, archetype: Analytical, layout_variant: A,
        variant_rationale: "four related series that must be read together" }
  canvas: { width: 1920, height: 1080, margin: 32, gutter: 24, snap: 8 }
```

## Not done

- The `.pbix`/PBIR report itself. The `powerbi-report-author` command-line tool is not installed here, and there is no semantic model yet, so nothing has been rendered. The theme and sizes have not been seen on screen. Expect one pass of nudging after you build page 1.
- The two cards need the `PM25 Now` and `Minutes Stale` measures from step 11 of the guide.
