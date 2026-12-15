# TileTrack

**Cellular workflow manager for ImageJ / Fiji.**

TileTrack adds a single launcher window to ImageJ with three actions: **Track Cells**, **Make Report**, and **Give Feedback**. It bundles a TMRM/MitoTracker Green (TMRM-MTG) TileScan analysis pipeline that segments cells with Cellpose, measures both channels per cell, and summarizes results into an Excel workbook ready for GraphPad Prism.

Developed at the NIH for use by our lab and other NIH researchers.

## Features

- One-click launcher window inside ImageJ / Fiji
- Batch processing of TileScan TIFFs, including subfolders
- Max and Sum intensity projections per channel, with background subtraction
- Cell segmentation with Cellpose (cyto3), with choice of compute backend
- Per-cell measurements: Area, Mean, IntDen, RawIntDen for both channels
- Per-cell TMRM/MTG ratio
- Automatic parsing of condition and replicate from folder and file names
- Summary workbook with per-condition averages and standard deviations plus bar charts

## Requirements

- [ImageJ](https://imagej.net/) or [Fiji](https://fiji.sc/)
- Python with [Cellpose](https://github.com/MouseLand/cellpose) installed (a `cellpose3` conda environment is detected automatically)
- For the summary step: `pip install pandas openpyxl`

On macOS, if Cellpose is not found, TileTrack can install Miniforge and Cellpose for you (one time, about 5 to 10 minutes). On Windows, you will be asked for the path to a Python executable that has Cellpose.

> **NIH users:** if you are on a managed NIH computer, you may need IT approval or an NIH-approved software request to install Python packages or Cellpose.

## Installation

1. Download `TileTrack_.jar` from this repository.
2. Copy it into the `plugins` folder of your ImageJ / Fiji installation.
3. Restart ImageJ / Fiji.
4. Launch it from **Plugins > TileTrack**.

## Usage

### Input data

Place your TIFFs in a folder (subfolders are fine). Each image needs a channel pair named with `ch00` and `ch01`:

- `ch00` = MTG
- `ch01` = TMRM

Folders named `Analysis` are skipped.

### Running the pipeline

1. Open the TMRM-MTG pipeline and set parameters:

   | Parameter | Default |
   |---|---|
   | Device | Intel CPU + OpenVINO (also NVIDIA CUDA, Apple MPS, CPU only) |
   | Cell diameter (px) | 30 |
   | Flow threshold (0 skips QC, faster) | 0.2 |
   | Min cell size (px) | 15 |
   | Cellpose batch size (tiles) | 32 |
   | Rolling ball radius (px) | 20 |
   | Gaussian sigma | 1 |
   | Save colored overlay images | on |

2. Select the folder containing your TIFFs.
3. Wait for Cellpose to finish. Results are written to an `Analysis` folder inside your input folder.

### Output

```
Analysis/
├── Cellpose/          # ROIs and colored overlays
├── MASTER_SUMMARY.csv # one row per cell
└── (projections and masks)
```

`MASTER_SUMMARY.csv` columns: `Stem, Cell_Index, CH00_*, CH01_*, TMRM_MTG_Ratio` (Area, Mean, IntDen, RawIntDen per channel).

### Making the summary report

Choose **Make Report**, then drag and drop one or more `MASTER_SUMMARY.csv` files (or click Browse). TileTrack writes `SUMMARY_STATS.xlsx` with these sheets:

- **By_Condition**: averages and standard deviations per condition, with charts. Copy this directly into GraphPad Prism.
- **Per_Cell**: every measured cell
- **Replicate_Means**: means per condition and replicate

### Naming your samples

Conditions and replicates are parsed from folder and file names (for example `A6_R2`). To use named conditions such as `wt` or `ko`, edit the `CONDITION_KEYWORDS` list at the top of the macro. Plain well IDs like `A6` work without any edits.

## Troubleshooting

- **"Cellpose did not finish"**: check the Log window (Window > Log) for the error output.
- **Summary fails**: make sure `pandas` and `openpyxl` are installed in the Python that TileTrack uses.
- **Wrong Python used**: the chosen path is saved in ImageJ preferences and reused automatically.

## Feedback

Use the **Give Feedback** button in the plugin, or open an issue on this repository.

## Author

Joanna Jebasingh ([@JoannaBCI](https://github.com/JoannaBCI)), NIH Postbaccalaureate Fellow

TMRM-MTG pipeline macro by Megha.

## License

No license has been set yet. Check with your PI or NIH technology transfer office before choosing one, since software written at NIH may have specific licensing and release requirements.
