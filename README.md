<div align="center">

<img src="banner.png" alt="TileTrack" width="100%" />

</div>

TileTrack is a plugin for ImageJ/Fiji that automates per-cell quantification of mitochondrial membrane potential and mass from multi-tile confocal microscopy images (TileScan TIFFs).

It pairs ImageJ/Fiji Z-projection and background subtraction with batch Cellpose segmentation to identify individual cells across paired MTG (`ch00`) and TMRM (`ch01`) images, measure single-cell fluorescence intensities and TMRM/MTG ratios, and compile condition-level statistics into GraphPad Prism-ready Excel workbooks.

This plugin was developed in the Sergey M. Bezrukov Lab at NICHD, NIH, automating the TMRM-MTG TileScan analysis pipeline created by Dr. Megha Rajendran, Ph.D.

## Features

* Recursively scans experiment folders and subdirectories for paired `ch00` (MTG) and `ch01` (TMRM) TileScan TIFFs while automatically skipping `Analysis` directories
* Generates Max Intensity and Sum Slices Z-projections with rolling-ball background subtraction, combining channels into Gaussian-blurred composite masks for cell detection
* Runs batch Cellpose segmentation (`cyto3` or `cpsam`) with configurable cell diameter, flow threshold, minimum cell size, and compute backend (Intel OpenVINO, NVIDIA CUDA, Apple MPS, or CPU)
* Saves ImageJ ROI sets (`_rois.zip`) and optional numbered RGB cell overlay images (`CELLPOSE_colored_*.tif`) for visual quality control
* Measures per-cell `Area`, `Mean`, `IntDen`, `RawIntDen`, and `TMRM_MTG_Ratio` across Sum projections and writes single-cell data to `MASTER_SUMMARY.csv`
* Parses experimental conditions and replicates from folder paths or filenames (e.g., `A6_R2`, `Position1`)
* Aggregates replicate and condition averages with standard deviations into `SUMMARY_STATS.xlsx` (`Per_Cell`, `Replicate_Means`, and `By_Condition` sheets with embedded bar charts formatted for GraphPad Prism) via a drag-and-drop CSV report launcher

## Download

Download the latest **`TileTrack_.jar`** directly from this repository (click `TileTrack_.jar` in the file list above and select **Download raw file**, or download from the [Releases](https://github.com) page).

## Usage & Documentation

Please refer to the **TileTrack Manual** (included in this repository) for installation instructions, Python/Cellpose setup, and step-by-step usage guidance.

## Notes

* Developed by Joanna Jebasingh ([@JoannaBCI](https://github.com)), NIH Postbac, in the [Sergey M. Bezrukov Lab](https://nih.gov), Section on Molecular Analysis of Biomolecular Interactions, NICHD, NIH.
* Based on the TMRM-MTG TileScan pipeline by **Dr. Megha Rajendran, Ph.D.**
* Compatible with Windows and macOS (with automatic one-time Cellpose environment setup available on macOS). For bugs, issues, or feature requests, use the **Give Feedback** button inside the plugin launcher or [open an issue](https://github.com).
