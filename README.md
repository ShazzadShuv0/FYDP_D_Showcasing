# Wireless Pacemaker Charger: project website

Companion website for the FYDP Group 6 poster, Department of EEE, BRAC University, Summer 2026.
It shows our wireless pacemaker battery charger: an interactive 3D model, simulation results, charging study and every report figure.

**Live page:** https://claude.ai/artifact/SDVFcaR6bBeFvfkZN4T19e (private until shared from its page)

All results on the site are simulations (HFSS, COMSOL, MATLAB/Simulink). Hardware tests are not included yet.

---

## What the site contains

| Section | What it shows | Interactive |
|---|---|---|
| **Model** (top) | 3D model of the link in skin, fat and muscle. Readouts: bus voltage, DC-to-bus efficiency, coupling k (inductive) or I_SPTA (ultrasound), regulation status. | Drag to turn. Switch inductive / ultrasound. Slide depth, charger offset or charger tilt. |
| **Key figures** | 54.1 % efficiency, ±10 mm offset, 0.46 W/kg SAR, 7.4 h charge, 3/3 packets | — |
| **System** | System overview flowchart, block diagrams of both approaches | Switch block diagram |
| **Field models** | HFSS coil model (tissue and air), COMSOL 1 MHz acoustic field (SPL and signed pressure) | Switch views |
| **Pipeline** | The six simulation stages, from field model to charging study | — |
| **Results** | Inductive vs ultrasound over depth, offset and tilt; loss breakdown at 10 mm; telemetry table; SAR and I_SPTA against limits | Pick metric and sweep; hover for values |
| **Charging** | State of charge and implant temperature over time; time to full per scenario; positions reaching full charge | Nominal (both links) or hot start (inductive) |
| **Decision** | Weighted score 4.30 vs 2.70 and the reasons for choosing the inductive link | — |
| **Figures** | All 24 result figures from the report | Filter, scroll, open full size (arrow keys work) |
| **Footer** | Team, ATC 11 panel, tools used | — |

### How the 3D model moves

- **Depth:** the implant (Rx coil or Rx PZT disc) moves deeper. The charger stays on the skin.
- **Offset and tilt:** the charger (Tx coil or Tx PZT disc) moves or tilts. The implant stays fixed at 10 mm.
- **Readouts:** they come from the tissue-model circuit simulations with V_DD regulation. Ticks under the slider mark the simulated points; values between ticks are linearly interpolated.
- **Graphics:** the field lines (inductive) and wavefronts (ultrasound) are illustrations, not solver output.

---

## Files

```
index.html     the whole page: layout, styles, scripts and simulation data (inline JSON)
img/           31 images in WebP format
  System_Overview, Block_App_01, Block_App_02      system and block diagrams
  hfss_tissue, hfss_air                            HFSS model screenshots
  comsol_spl, comsol_p                             COMSOL acoustic results
  res_A1_*, res_A2_*, res_cmp_*, res_bms_*         report result figures
```

**External libraries** (loaded from a CDN, so an internet connection is needed):
- three.js 0.149.0 from cdn.jsdelivr.net, for the 3D model;
- the Geist font from Google Fonts.

If three.js can't load or the device has no WebGL, the model area shows the HFSS screenshot instead. The rest of the page still works.

---

## Where the numbers come from

| On the site | Source file (simulation results) |
|---|---|
| 3D readouts, results chart | `A1/A1_tissue__circuit_results.csv`, `A2/A2_tissue__circuit_results.csv` (regulated rows) |
| Loss breakdown | `comparison/loss_buckets.csv` (tissue, nominal 10 mm) |
| Telemetry table | `comparison/telemetry_comparison.csv`, `comparison_BMS/bms__bms_link_comparison.csv` |
| Charging curves | `A1_BMS/…bms_nominal.csv`, `A1_BMS/…bms_hot.csv`, `A2_BMS/…bms_nominal.csv` (sampled every 10 min) |
| Scenario and position bars | `comparison_BMS/bms__bms_charge_comparison.csv`, `bms__bms_positions_comparison.csv` |
| SAR, I_SPTA, decision score | Final report (results and decision sections) |

---

## Updating the site

**Change text:** edit `index.html`. Each section is one block, in page order: `nav`, `#model`, `#system`, `#fields`, `#pipeline`, `#results`, `#charging`, `#decision`, `#figures`, `footer`.

**Replace a figure:**
1. Export the new figure as PNG.
2. Convert it to WebP, about 1800 px wide.
3. Save it in `img/` under the same name, e.g. `res_A1_summary.webp`.

**Add a figure to the gallery:** add a line to the `G` list in the script, as `['file_name_without_extension', 'a1' | 'a2' | 'c', 'Caption']`.

**New simulation data:** the data sits in one `<script id="data" type="application/json">` block near the end of `index.html`. Regenerate it from the CSV files above with the same field names:

- **Sweeps (`a1`, `a2`):** one row per position. `d` distance, `o` offset, `t` tilt, `v` bus voltage, `e` efficiency, `l` link efficiency, `ok` whether the bus is regulated at 5 V, `k` coupling (A1), `i` I_SPTA (A2).
- **Charging curves (`c1`, `c2`, `h1`):** rows of `[hours, SoC %, temperature °C, charge current mA, battery V]`.

**Colours:** set in the first `:root` rule. Accent orange `#ff4f00`; the light and dark backgrounds switch automatically with the viewer's theme.

---

## Viewing and hosting

- **On claude.ai:** open the link above. To show it with the poster, share it publicly from the page and print the link as a QR code.
- **Locally:** keep `index.html` and `img/` together and serve the folder, e.g. `python -m http.server`, then open `http://localhost:8000`. Opening the file directly also works in most browsers.
- **Elsewhere (e.g. GitHub Pages):** upload `index.html` and the `img/` folder as they are. No build step.

Tested at desktop (1280 px) and phone (390 px) widths, in light and dark themes.

---

## Team

Risana Rehma Chowdhury · Tirtha Nag · MD Shazzad Ahammed Shuvo · Arnab Mondal Dhruba

ATC 11: Dr. Nahid Akhter Jahan (chair), Dr. Farjana Akter Jhuma, Subhan Zawad Bihan
