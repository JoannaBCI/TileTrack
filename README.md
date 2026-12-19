<div align="center">

<img width="2048" height="512" alt="banner" src="https://github.com/user-attachments/assets/5cf07156-04b5-4a7f-8031-444dd2068204" />

</div>

TileTrack is a plugin for ImageJ/Fiji that automates per-cell quantification of mitochondrial membrane potential and mass from multi-tile confocal microscopy images (TileScan TIFFs).

It pairs ImageJ/Fiji Z-projection and background subtraction with batch Cellpose segmentation to identify individual cells across paired MTG (ch00) and TMRM (ch01) images, measure single-cell fluorescence intensities and TMRM/MTG ratios, and compile condition-level statistics into GraphPad Prism-ready Excel workbooks.

<br />
<img width="2816" height="352" alt="features" src="https://github.com/user-attachments/assets/6f4e794f-f9ab-4bd7-93c6-6768b9fd850f" />


* Recursively scans folders for paired MTG and TMRM TileScan images
* Exports ImageJ ROI sets and optional RGB overlays for visual QC
* Builds background-subtracted Max and Sum Z-projections for segmentation
* Parses conditions and replicates directly from folder paths or filenames
* Measures single-cell area, intensity, and TMRM/MTG ratios into a master CSV
* Runs batch Cellpose with OpenVINO, NVIDIA CUDA, Apple MPS, or CPU acceleration
* Compiles replicate and condition statistics into GraphPad Prism-ready Excel workbooks

<br />
<img width="2816" height="352" alt="download" src="https://github.com/user-attachments/assets/42754d7f-46af-41b2-ab6f-9258225e8959" />


* Requires [Fiji](https://fiji.sc) or [ImageJ](https://imagej.net) and an Excel viewer for reports
* No Python install needed: on first run, TileTrack sets up [Cellpose](https://github.com/MouseLand/cellpose) automatically (one time, about 5 to 10 minutes, no admin rights required)
* Refer to the [TileTrack Manual](TileTrack%20Manual.pdf) for installation steps, first-run setup, and usage guidance
* Download the latest `TileTrack_.jar` by selecting it in the file list above and clicking **Download raw file**, or from the [Releases](../../releases) page


<br />
<img width="2816" height="352" alt="acknowledgements" src="https://github.com/user-attachments/assets/56aee1d1-c112-4e41-86c4-7cf887eee0d7" />


This plugin was developed by Joanna Jebasingh (NIH Postbac and programmer) in the Sergey M. Bezrukov Lab at NICHD, NIH, automating the TMRM-MTG TileScan analysis pipeline created by Dr. Megha Rajendran, Ph.D.

Cell segmentation uses [Cellpose](https://github.com/MouseLand/cellpose) (cyto3 model). If you use TileTrack, please cite Cellpose:

> Stringer, C., Wang, T., Michaelos, M. & Pachitariu, M. Cellpose: a generalist algorithm for cellular segmentation. *Nature Methods* 18, 100-106 (2021). https://doi.org/10.1038/s41592-020-01018-x

> Stringer, C. & Pachitariu, M. Cellpose3: one-click image restoration for improved cellular segmentation. *Nature Methods* 22, 592-599 (2025). https://doi.org/10.1038/s41592-025-02595-5
