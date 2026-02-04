# Implicit Neural Representations for High-Resolution Imaging

This project implements and evaluates implicit neural representations (INRs) for image reconstruction:

- SIREN (sine-activated MLP)
- Fourier Feature MLP (FF-MLP)
- Amortized Autoencoder-INR (AE-INR)

Experiments are conducted on real image data (including a subset of WikiArt) using PSNR, SSIM, and LPIPS metrics.

## Structure
- notebooks/ — main experiment notebook
- results/ — sample outputs and metrics
- figures/ — plots and visualizations

## How to Run
Open the notebook:
notebooks/01_inr_project.ipynb

Install dependencies:
pip install -r requirements.txt

## Notes
- Per-image INRs achieve higher reconstruction quality.
- Amortized models trade accuracy for scalability.
