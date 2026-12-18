<div align="center">

<img src="assets/banner.jpg" alt="TileTrack" width="100%" />

</div>

TileTrack is a plugin for ImageJ/Fiji that automates per-cell quantification of mitochondrial membrane potential and mass from multi-tile confocal microscopy images (TileScan TIFFs).

It pairs ImageJ/Fiji Z-projection and background subtraction with batch Cellpose segmentation to identify individual cells across paired MTG (ch00) and TMRM (ch01) images, measure single-cell fluorescence intensities and TMRM/MTG ratios, and compile condition-level statistics into GraphPad Prism-ready Excel workbooks.

<br />
<img src="assets/features.jpg" alt="Features" width="100%" />

* Recursively scans folders for paired MTG and TMRM TileScan images
* Exports ImageJ ROI sets and optional RGB overlays for visual QC
* Builds background-subtracted Max and Sum Z-projections for segmentation
* Parses conditions and replicates directly from folder paths or filenames
* Measures single-cell area, intensity, and TMRM/MTG ratios into a master CSV
* Runs batch Cellpose with OpenVINO, NVIDIA CUDA, Apple MPS, or CPU acceleration
* Compiles replicate and condition statistics into GraphPad Prism-ready Excel workbooks

<br />
<img src="assets/download.jpg" alt="Download" width="100%" />

* Requires [Fiji](https://fiji.sc) or [ImageJ](https://imagej.net) and an Excel viewer for reports
* No Python install needed: on first run, TileTrack sets up [Cellpose](https://github.com/MouseLand/cellpose) automatically (one time, about 5 to 10 minutes, no admin rights required)
* Refer to the [TileTrack Manual](TileTrack%20Manual.pdf) for installation steps, first-run setup, and usage guidance
* Download the latest `TileTrack_.jar` by selecting it in the file list above and clicking **Download raw file**, or from the [Releases](../../releases) page


<br />
<img src="assets/acknowledgements.jpg" alt="Acknowledgements" width="100%" />

This plugin was developed by Joanna Jebasingh (NIH Postbac and programmer) in the Sergey M. Bezrukov Lab at NICHD, NIH, automating the TMRM-MTG TileScan analysis pipeline created by Dr. Megha Rajendran, Ph.D.

Cell segmentation uses [Cellpose](https://github.com/MouseLand/cellpose) (cyto3 model). If you use TileTrack, please cite Cellpose:

> Stringer, C., Wang, T., Michaelos, M. & Pachitariu, M. Cellpose: a generalist algorithm for cellular segmentation. *Nature Methods* 18, 100-106 (2021). https://doi.org/10.1038/s41592-020-01018-x

> Stringer, C. & Pachitariu, M. Cellpose3: one-click image restoration for improved cellular segmentation. *Nature Methods* 22, 592-599 (2025). https://doi.org/10.1038/s41592-025-02595-5
