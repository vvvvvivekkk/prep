# Medical CT Image Enhance & Compress

**Repo:** [vvvvvivekkk/imagie_enhance-_compress](https://github.com/vvvvvivekkk/imagie_enhance-_compress) · **Last commit:** Mar 2026 · **Tier:** Small tool

## Intro
A Flask web app for CT-scan images: enhancement (CLAHE, global histogram equalisation, Gaussian and median denoising) and compression (JPEG quality 10–100%, resize), with side-by-side preview and file-size savings.

## Stack
Flask, OpenCV, Pillow, NumPy, vanilla JS front end with drag-and-drop.

## Strengths / limitations
Clear image-processing fundamentals in a usable UI. No quality metrics (PSNR/SSIM), no DICOM support, so it works on exported images only.

## Real brief
"Flask + OpenCV tool for CT image enhancement (CLAHE, equalisation, denoising) and adjustable compression with live before/after comparison." Add PSNR/SSIM to make it more convincing.
