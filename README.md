<div align="center">

<img src="assets/banner.jpg" alt="TileTrack" width="100%" />

</div>

TileTrack is a plugin for ImageJ/Fiji that automates per-cell quantification of mitochondrial membrane potential and mass from multi-tile confocal microscopy images (TileScan TIFFs).

It pairs ImageJ/Fiji Z-projection and background subtraction with batch Cellpose segmentation to identify individual cells across paired MTG (ch00) and TMRM (ch01) images, measure single-cell fluorescence intensities and TMRM/MTG ratios, and compile condition-level statistics into GraphPad Prism-ready Excel workbooks.

This plugin was developed in the Sergey M. Bezrukov Lab at NICHD, NIH, automating the TMRM-MTG TileScan analysis pipeline created by Dr. Megha Rajendran, Ph.D.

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

Please refer to the **TileTrack Manual** (included in this repository) for installation instructions, Python/Cellpose setup, and step-by-step usage guidance. Download the latest **TileTrack_.jar** directly from this repository by clicking the file in the list above and selecting **Download raw file**, or from the [Releases](https://github.com) page.

<br />
<img src="assets/acknowledgements.jpg" alt="Acknowledgements" width="100%" />

* Based on the TMRM-MTG TileScan pipeline by **Dr. Megha Rajendran, Ph.D.**
* Compatible with Windows and macOS, with automatic one-time Cellpose setup on macOS
* Developed by Joanna Jebasingh ([@JoannaBCI](https://github.com)), NIH Postbac, in the [Sergey M. Bezrukov Lab](https://nih.gov), NICHD, NIH
