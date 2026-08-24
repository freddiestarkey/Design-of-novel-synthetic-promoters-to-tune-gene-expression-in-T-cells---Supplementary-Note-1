# Design-of-novel-synthetic-promoters-to-tune-gene-expression-in-T-cells---Supplementary-Note-1

[![DOI](https://zenodo.org/badge/1335822642.svg)](https://doi.org/10.5281/zenodo.22079493)

Requirements: 
Python
Libraries (install through pip): 
Tensorflow, Deeplift, Numpy, Scipy, tqdm, Pandas, Biopython, Matplotlib
Install time should be minimal on any system.

Software was developed on Python3 Google Compute Engine Backend with Nvidea L4 GPU.

Please be aware runtime on systems without a GPU may be substantial.

In general please note the user may have to change some file paths to match their own system. 

EPDNet.ipynb - Code for the training and testing of our network on the promoters from the EPD dataset.

CAR_T_Ranking.ipynb - Code for applying the trained EPDNet to the problem of ranking the CAR-T promoters by strength. Produces Figure 2K.

EPDNet_Filters.ipynb - Code for examining the filters of the EPDNet network with respect to the CAR-T promoters. Produces Supplementary Figure 23.

Further commentary can be found within each notebook.

All software provided under MIT License.
