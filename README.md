# Despeckling: Techniques and Applications in Image Processing

## 📖 Overview
This repository contains research work on **despeckling techniques** in image processing, focusing on methods to reduce **speckle noise** while preserving critical image details. Speckle noise is a multiplicative granular noise that commonly degrades images acquired by coherent imaging systems such as **Synthetic Aperture Radar (SAR)**, **Ultrasound**, and **Optical Coherence Tomography (OCT)**.  

Our research provides a detailed exploration of classical and modern despeckling methods, mathematical modeling, evaluation metrics, and real-world applications across domains like **medical imaging, remote sensing, and non-destructive testing**.

---

## ✨ Key Highlights
- **Definition & Causes of Speckle Noise**  
  - Explains mathematical modeling and statistical properties (Rayleigh, Gamma, K-distribution, Log-normal).  
  - Differentiates between additive and multiplicative noise.  

- **Techniques for Despeckling**  
  - **Spatial Domain Filters**: Mean, Median, Lee, Frost, and Kuan filters.  
  - **Transform Domain Approaches**: Wavelet, Curvelet, and Contourlet transforms.  
  - **Variational & PDE-Based Methods**: Total Variation (TV) minimization, Anisotropic Diffusion.  
  - **Deep Learning Approaches**: CNNs (U-Net, DnCNN), GANs for advanced despeckling.  

- **Evaluation Metrics**  
  - PSNR (Peak Signal-to-Noise Ratio)  
  - SSIM (Structural Similarity Index)  
  - ENL (Equivalent Number of Looks)  
  - EPI (Edge Preservation Index)  

- **Applications**  
  - SAR image despeckling for environmental monitoring & disaster management.  
  - Medical imaging (ultrasound, OCT) for better diagnostic accuracy.  
  - Remote sensing and land cover mapping.  

- **Case Studies**  
  - TV-based despeckling for SAR flood mapping.  
  - CNN-based despeckling for ultrasound breast cancer imaging.  

- **Future Directions**  
  - Hybrid approaches (wavelets + deep learning).  
  - Physics-informed deep learning.  
  - Self-supervised and explainable AI methods.  
  - Real-time on-device despeckling frameworks.  

---

## 📂 Repository Structure
