<div align="center">

<img src="assets/banner.jpg" alt="TileTrack" width="100%" />

</div>

TileTrack is a plugin for ImageJ/Fiji that automates per-cell quantification of mitochondrial membrane potential and mass from multi-tile confocal microscopy images (TileScan TIFFs).

It pairs ImageJ/Fiji Z-projection and background subtraction with batch Cellpose segmentation to identify individual cells across paired MTG (`ch00`) and TMRM (`ch01`) images, measure single-cell fluorescence intensities and TMRM/MTG ratios, and compile condition-level statistics into GraphPad Prism-ready Excel workbooks.

This plugin was developed in the Sergey M. Bezrukov Lab at NICHD, NIH, automating the TMRM-MTG TileScan analysis pipeline created by Dr. Megha Rajendran, Ph.D.

### Features

* Recursively scans experiment folders for paired `ch00` (MTG) and `ch01` (TMRM) TIFFs, skipping `Analysis` directories
* Builds background-subtracted Max and Sum Z-projections, combining channels into blurred masks for segmentation
* Runs batch Cellpose (`cyto3` or `cpsam`) with configurable cell parameters and hardware acceleration (OpenVINO, CUDA, MPS, or CPU)
* Exports ImageJ ROI sets (`_rois.zip`) and optional numbered RGB overlays (`CELLPOSE_colored_*.tif`) for visual QC
* Measures per-cell `Area`, `Mean`, `IntDen`, `RawIntDen`, and `TMRM_MTG_Ratio` into `MASTER_SUMMARY.csv`
* Automatically parses conditions and replicates from folder paths or filenames (e.g., `A6_R2`, `Position1`)
* Aggregates statistics into `SUMMARY_STATS.xlsx` (`Per_Cell`, `Replicate_Means`, and Prism-ready `By_Condition` sheets with bar charts) via a drag-and-drop CSV launcher

### Download

Please refer to the **TileTrack Manual** (included in this repository) for installation instructions, Python/Cellpose setup, and step-by-step usage guidance. Download the latest **`TileTrack_.jar`** directly from this repository (click `TileTrack_.jar` in the file list above and select **Download raw file**, or download from the [Releases](https://github.com) page).

## Acknowledgements

* Developed by Joanna Jebasingh ([@JoannaBCI](https://github.com)), NIH Postbac, in the [Sergey M. Bezrukov Lab](https://nih.gov), Section on Molecular Analysis of Biomolecular Interactions, NICHD, NIH
* Based on the TMRM-MTG TileScan pipeline by **Dr. Megha Rajendran, Ph.D.**
* Compatible with Windows and macOS (with automatic one-time Cellpose setup on macOS); use **Give Feedback** in the plugin or [open an issue](https://github.com) for bugs and requests
