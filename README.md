# PCA of Galaxy Spectra

This is a Python notebook I wrote for my **PH2123 (Mathematical Methods in Physics)** class at IISER Pune. It applies Principal Component Analysis (PCA) and Singular Value Decomposition (SVD) to real galaxy spectra from the Sloan Digital Sky Survey (SDSS).

## What is inside
* **Plotting Spectra:** Looking at how flux changes with wavelength for 500 galaxies, and spotting emission and absorption lines.
* **Mean-Centering:** Finding the average spectrum across all galaxies and subtracting it from the data.
* **SVD & Principal Components:** Using SVD in NumPy to find the main spectral patterns (eigenspectra) that vary the most between galaxies.
* **Reconstruction:** Checking how much variance is captured by the first few components and rebuilding galaxy spectra using just those components.

## Files
* `PCA_galaxy_spectra_annotated_new.ipynb` — My code, plots, and notes.
* `sdss_galaxy_spectra_500.npz` — The galaxy data file (wavelength and flux arrays).

## Tools
* Python (NumPy, Matplotlib)

