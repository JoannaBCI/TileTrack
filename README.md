<div align="center">

<img src="banner.png" alt="TileTrack" width="100%" />

<p>
  <a href="https://fiji.sc"><img src="https://shields.io" alt="ImageJ / Fiji" /></a>
  <a href="https://cellpose.org"><img src="https://shields.io" alt="Cellpose" /></a>
  <a href="https://nih.gov"><img src="https://shields.io" alt="Bezrukov Lab" /></a>
</p>

<p>
  Per-cell TMRM/MTG fluorescence quantification and GraphPad Prism-ready reporting for TileScan TIFFs.<br />
  Built in the Bezrukov Lab at NICHD, NIH.
</p>

[Install](#install) · [Data Format](#data-format) · [Output](#output) · [Settings & Troubleshooting](#settings--troubleshooting)

</div>

---

## Install

Requires **Fiji / ImageJ**, **Python** with **Cellpose**, and two reporting libraries:

```bash
pip install pandas openpyxl
```

1. Download **`TileTrack_.jar`** from this repository and place it in `Fiji.app/plugins/`.
2. Restart Fiji and open **`Plugins > TileTrack`**.
3. Select **`Make Report`**.

> On macOS, TileTrack can install Cellpose automatically on launch. On managed NIH machines, Python package installation may require IT approval.

---

## Data Format

Point TileTrack at a folder of TileScan TIFFs. Subfolders are scanned recursively; any folder named `Analysis` is skipped.

* **Channels:** `ch00` = MTG, `ch01` = TMRM
* **Naming:** Condition and replicate tags are parsed from filenames (e.g., `A6_R2` → Condition `A6`, Replicate `R2`)

```text
Experiment/
├── A6_R1_TileScan_ch00.tif
├── A6_R1_TileScan_ch01.tif
├── A6_R2_TileScan_ch00.tif
├── A6_R2_TileScan_ch01.tif
└── Analysis/
```

---

## Output

| File | Description |
| :--- | :--- |
| `Analysis/MASTER_SUMMARY.csv` | One row per cell (`Area`, `Mean`, `IntDen`, `RawIntDen`, `TMRM/MTG ratio`). |
| `SUMMARY_STATS.xlsx` | Workbook with a `By_Condition` sheet formatted to paste directly into GraphPad Prism. |

---

## Settings & Troubleshooting

<details>
<summary>Pipeline settings</summary>
<br />

* **Channel order:** Defaults to `ch00` (MTG) and `ch01` (TMRM).
* **Folder filtering:** Directories named `Analysis` are excluded from recursive scans.

</details>

<details>
<summary>Troubleshooting</summary>
<br />

* **Plugin not listed in Fiji:** Verify the filename is `TileTrack_.jar` (with the underscore) inside `Fiji.app/plugins/` and restart Fiji.
* **Report fails to export:** Confirm `pandas` and `openpyxl` are installed in the same Python environment as Cellpose.
* **Bugs & feedback:** Use **Give Feedback** inside the plugin launcher or [open an issue](https://github.com).

</details>

---

## Credits

Developed by Joanna Jebasingh ([@JoannaBCI](https://github.com)), NIH Postbac, in the [Sergey M. Bezrukov Lab](https://nih.gov), Section on Molecular Analysis of Biomolecular Interactions, NICHD.

Based on the TMRM-MTG TileScan pipeline by **Megha Rajendran**.
