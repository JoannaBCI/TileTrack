<div align="center">

# TILETRACK

**Cellular workflow manager for ImageJ / Fiji**

<img src="docs/tiletrack.png" width="480" alt="TileTrack launcher">

</div>

Point it at a folder of TileScan TIFFs. Get per-cell TMRM/MTG measurements and a Prism-ready Excel summary. Built in the Bezrukov Lab at NICHD, NIH, for our lab and other NIH researchers.

## Install

1. Download `TileTrack_.jar` and drop it in `Fiji.app/plugins/`
2. Restart, then open **Plugins > TileTrack**
3. Click **Make Report**

**Needs:** Fiji or ImageJ, Python with [Cellpose](https://github.com/MouseLand/cellpose), and `pip install pandas openpyxl` for reports. On macOS, TileTrack offers to install Cellpose for you. On a managed NIH machine, you may need IT approval.

## Your data

Images need a channel pair: `ch00` = MTG, `ch01` = TMRM. Subfolders are scanned, `Analysis` folders are skipped. Names like `A6_R2` become condition `A6`, replicate `R2`.

## Output

- `Analysis/MASTER_SUMMARY.csv`: one row per cell (Area, Mean, IntDen, RawIntDen, TMRM/MTG ratio)
- `SUMMARY_STATS.xlsx`: copy the **By_Condition** sheet straight into GraphPad Prism

<details>
<summary>Pipeline settings</summary>

Cellpose cyto3. Defaults: diameter 30 px, flow threshold 0.2, min size 15 px, batch 32, rolling ball 20 px, Gaussian sigma 1. Device options: Intel OpenVINO, NVIDIA CUDA, Apple MPS, CPU.

</details>

<details>
<summary>Troubleshooting</summary>

- **Cellpose did not finish:** check Window > Log
- **Report fails:** install `pandas` and `openpyxl` in the Python TileTrack uses

</details>

## Credits

Developed by **Joanna Jebasingh** ([@JoannaBCI](https://github.com/JoannaBCI)), NIH Postbac, in the [Sergey M. Bezrukov Lab](https://www.nichd.nih.gov/research/atNICHD/Investigators/bezrukov), Section on Molecular Analysis of Biomolecular Interactions, NICHD.

Based on the TMRM-MTG TileScan pipeline by **Megha Rajendran**.

Feedback: use **Give Feedback** in the plugin or open an issue.
