# Real-World Acquisitions — Industrial IoT Segmentation (Muchcolours)

Supporting dataset for the paper *"Edge-Cloud Vision Foundation Models for Industrial IoT Segmentation: A Geometry-Aware and System-Level Study"* (M. Zenadocchio, C. Centofanti, C. Birra, G. De Vincentis, A. Rabuffo, V. Di Nino, L. Mostarda, A. Marotta), submitted to the *IEEE Internet of Things Journal*.

## Description

This repository contains real acquisitions of objects placed on the 120 × 90 cm printing bed of an industrial digital printing workflow, scanned at 600 DPI and provided by Muchcolours srl. Depending on the acquisition, the background of the delivered images ranges from fully suppressed (dark bed) to a raw, non-uniform gray bed showing scanner stripes, stains and marks.

The set was selected to cover this background variability, and every scene comes with a manually verified instance ground truth. In the paper (Sec. IV-A) it is used for the quantitative real-image evaluation of the segmentation pipeline, complementing the synthetic dataset, which is the primary benchmark.

**No ground-truth instance masks are available for these acquisitions.** Accordingly, in the paper they are assessed qualitatively — through visual inspection of the predicted segmentation masks — rather than through the region-based and boundary-sensitive metrics (IoU, Dice, Boundary IoU) computed on the synthetic dataset.

## Contents

- images/: the 7 annotated scenes (PNG, at the annotation resolution).
- gt/: ground-truth instance maps with the same file names (16-bit PNG, pixel-aligned with the images; 0 = background, 1…K = object instances).

## Usage

These images are provided as supporting reference material for the paper above. They are proprietary acquisitions made available by Muchcolours srl for this purpose; please contact the corresponding author before any reuse beyond reviewing or reproducing the results discussed in the paper.

## Citation

If you refer to this data, please cite the paper above (full citation to be updated upon publication).

## Contact

Matteo Zenadocchio — matteo.zenadocchio@graduate.univaq.it
Department of Information Engineering, Computer Science and Mathematics, University of L'Aquila, Italy.
