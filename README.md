<div align="center">

<img src="assets/tiletrack-banner.png" alt="TileTrack — Cellular Workflow Manager for ImageJ / Fiji" width="100%" />

<br /><br />

<p>
  <a href="https://fiji.sc">
    <img src="https://shields.io" alt="ImageJ / Fiji" />
  </a>
  <a href="https://cellpose.org">
    <img src="https://shields.io" alt="Cellpose" />
  </a>
  <a href="https://nih.gov">
    <img src="https://shields.io" alt="Bezrukov Lab NICHD NIH" />
  </a>
</p>

<p>
  <strong>Automated per-cell TMRM/MTG fluorescence quantification and GraphPad Prism-ready reporting for TileScan TIFFs.</strong><br />
  Built in the Bezrukov Lab at NICHD, NIH for our lab and fellow NIH researchers.
</p>

[Quick Install](#-quick-install) • [Input Data](#-input-data-structure) • [Outputs](#-generated-outputs) • [Settings & Troubleshooting](#-pipeline-settings--troubleshooting)

</div>

---

## ✨ Core Workflow

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>🎯 Track Cells</h3>
      <p>Automated deep-learning cell segmentation powered by <strong>Cellpose</strong> to monitor active cells and fluorescence data points across multi-tile scans.</p>
    </td>
    <td width="33%" valign="top">
      <h3>📊 Make Report</h3>
      <p>Point TileTrack at a folder of TileScan TIFFs to compute per-cell <strong>TMRM / MTG ratios</strong> and generate condition-level statistical summaries.</p>
    </td>
    <td width="33%" valign="top">
      <h3>💬 Give Feedback</h3>
      <p>Integrated launcher feedback tool to share suggestions or report issues directly from the Fiji plugin interface.</p>
    </td>
  </tr>
</table>

---

## 🚀 Quick Install

### Prerequisites
* **Fiji / ImageJ** (`Fiji.app`)
* **Python** with **Cellpose**
* Reporting dependencies:
  ```bash
  pip install pandas openpyxl
  ```

> **macOS & Managed NIH Devices:** On macOS, TileTrack offers to install Cellpose automatically on launch. If you are using a managed NIH machine, you may need IT approval for Python package installations.

### Plugin Setup
1. Download **`TileTrack_.jar`** from this repository.
2. Drop `TileTrack_.jar` into your **`Fiji.app/plugins/`** folder.
3. Restart Fiji, then open **`Plugins > TileTrack`**.
4. Click **`Make Report`** (`Run >`) in the TileTrack launcher.

---

## 📂 Input Data Structure

TileTrack scans your target directory and all subfolders for paired-channel TileScan TIFFs while automatically skipping any existing `Analysis` folders.

* **Channel Pair:**
  * `ch00` = **MTG** (MitoTracker Green)
  * `ch01` = **TMRM** (Tetramethylrhodamine methyl ester)
* **Filename Parsing:** Condition and replicate labels are extracted automatically from image names (for example, `A6_R2` becomes Condition **`A6`**, Replicate **`R2`**).

```text
Experiment_Folder/
├── A6_R1_TileScan_ch00.tif    # MTG channel
├── A6_R1_TileScan_ch01.tif    # TMRM channel
├── A6_R2_TileScan_ch00.tif
├── A6_R2_TileScan_ch01.tif
└── Analysis/                  # Automatically skipped during scan
```

---

## 📈 Generated Outputs

Clicking **Make Report** outputs two files ready for downstream analysis and graphing:

| Output File | Contents | Best For |
| :--- | :--- | :--- |
| **`Analysis/MASTER_SUMMARY.csv`** | **One row per cell** with `Area`, `Mean`, `IntDen`, `RawIntDen`, and `TMRM/MTG ratio`. | Custom Python/R scripts & cell-level QC |
| **`SUMMARY_STATS.xlsx`** | Excel workbook with a **`By_Condition`** tab formatted to copy-paste straight into **GraphPad Prism**. | Immediate plotting & lab meetings |

---

## ⚙️ Pipeline Settings & Troubleshooting

<details>
<summary><strong>🔧 Pipeline Settings</strong> (Click to expand)</summary>
<br />

* **Channel Mapping:** Expects `ch00` for MTG and `ch01` for TMRM. Verify your microscope export naming matches this convention before running batch reports.
* **Directory Scanning:** Subfolders are traversed automatically; folders named `Analysis` are ignored so re-runs never process previous outputs.

</details>

<details>
<summary><strong>🛠️ Troubleshooting</strong> (Click to expand)</summary>
<br />

* **Plugin missing from `Plugins > TileTrack`:** Ensure the JAR file keeps its trailing underscore (`TileTrack_.jar`) inside `Fiji.app/plugins/` and restart Fiji.
* **Report export fails:** Confirm `pandas` and `openpyxl` are installed in the same Python environment used by Cellpose.
* **Issues or feature requests:** Click **Give Feedback** inside the plugin launcher or [open an issue](https://github.com).

</details>

---

## 🔬 Credits

* **Developer:** Joanna Jebasingh ([@JoannaBCI](https://github.com)), NIH Postbac — [Sergey M. Bezrukov Lab](https://nih.gov), Section on Molecular Analysis of Biomolecular Interactions, **NICHD, NIH**.
* **Methodology:** Based on the TMRM–MTG TileScan pipeline by **Megha Rajendran**.
