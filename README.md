# FatNet
Model Weights and Inference Pipeline for ventricular Epicardial Adipose Tissue automated Segmentation

## About This Repository

This repository contains the trained model weights and inference pipeline for our deep-learning-based method for ventricular epicardial adipose tissue (EAT) quantification from isotropic 3D Dixon cardiovascular magnetic resonance (CMR) (see [Citation](#citation) below).

## Using This Model on Your Own Data

To apply the trained model to your own 3D Dixon CMR data **without writing any code**, use **[EasyEAT](https://github.com/HalilNoyan/EasyEAT)** — a desktop GUI built around this exact pipeline: DICOM → NRRD conversion (automatic or manual Dixon-phase assignment), nnU-Net inference, and volumetric EAT-volume reporting, end-to-end.

## Citation

If you use this code or method, please cite our preprint:

> Noyan H, Hickstein R, Ammann C, Kuhnt J, Fenski M, Prieto C, Botnar RM, Hadler T, Hickstein C, Daud E, Blaszczyk E, Gröschel J, Lim C, Schulz-Menger J. Deep-Learning-based Quantification of Epicardial Adipose Tissue by 3D Dixon Cardiovascular Magnetic Resonance. medRxiv 2026. https://doi.org/10.64898/2026.06.30.26356920
