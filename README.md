# FatNet
Model Weights and Inference Pipeline for ventricular Epicardial Adipose Tissue automated Segmentation

## About This Repository

This repository contains the trained model weights and inference pipeline for our deep-learning-based method for ventricular epicardial adipose tissue (EAT) quantification from isotropic 3D Dixon cardiovascular magnetic resonance (CMR) (see [Citation](#citation) below).

## Model Weights

The complete trained model (5-fold nnU-Net v2 ensemble, `3d_fullres` configuration) is published as a [GitHub Release](https://github.com/HalilNoyan/FatNet/releases/tag/v1.0-weights), split into two archives because a single file would exceed GitHub's 2 GB release-asset limit:

- `FatNet_EAT_weights_v1_part1.zip` — dataset/plans metadata, training logs, and `checkpoint_final.pth` per fold (the checkpoint nnU-Net uses at inference by default)
- `FatNet_EAT_weights_v1_part2_checkpoint_best.zip` — `checkpoint_best.pth` per fold

Download both and extract them into the **same** destination folder — they merge into one complete model directory:

```bash
mkdir -p nnUNet_results/Dataset003
unzip FatNet_EAT_weights_v1_part1.zip -d nnUNet_results/Dataset003
unzip FatNet_EAT_weights_v1_part2_checkpoint_best.zip -d nnUNet_results/Dataset003
```

Resulting structure:

```
nnUNet_results/
└── Dataset003/
    └── nnUNetTrainer__nnUNetPlans__3d_fullres/
        ├── dataset.json
        ├── plans.json
        ├── fold_0/
        │   ├── checkpoint_final.pth
        │   └── checkpoint_best.pth
        └── ... (fold_1 – fold_4)
```

## Running Inference from the Terminal

1. Install a PyTorch build matching your hardware (see [pytorch.org](https://pytorch.org/get-started/locally/) — the correct command depends on whether you have an NVIDIA GPU, Apple Silicon, or CPU only), then install nnU-Net v2:
   ```bash
   pip install nnunetv2
   ```

2. Point nnU-Net at the extracted weights folder. `nnUNet_raw` and `nnUNet_preprocessed` must exist but are not actually read at inference time — any empty directories work:
   ```bash
   export nnUNet_results=/path/to/nnUNet_results
   export nnUNet_raw=/path/to/some/empty/dir
   export nnUNet_preprocessed=/path/to/some/empty/dir
   ```

3. Prepare your input as four NRRD files per case, one per Dixon phase, named with nnU-Net's channel convention:

   | Suffix | Phase |
   |--------|-------|
   | `_0000` | Opposed-phase |
   | `_0001` | In-phase |
   | `_0002` | Fat-phase |
   | `_0003` | Water-phase |

   e.g. `case001_0000.nrrd`, `case001_0001.nrrd`, `case001_0002.nrrd`, `case001_0003.nrrd` together in one input folder.

4. Run inference:
   ```bash
   nnUNetv2_predict -i /path/to/input -o /path/to/output -d 003 -c 3d_fullres -f 0 1 2 3 4
   ```

   Output segmentations use label `1` for ventricular EAT (`0` = background). Add `-device cpu` or `-device mps` if you don't have an NVIDIA GPU (default is `cuda`).

## Using This Model Without the Terminal

To apply the trained model to your own 3D Dixon CMR data **without writing any code or using the terminal**, use **[EasyEAT](https://github.com/HalilNoyan/EasyEAT)** — a desktop GUI built around this exact pipeline: DICOM → NRRD conversion (automatic or manual Dixon-phase assignment), nnU-Net inference, and volumetric EAT-volume reporting, end-to-end.

## Citation

If you use this code, the model weights, or the method, please cite our paper:

> Noyan H, Hickstein R, Ammann C, Kuhnt J, Fenski M, Prieto C, Botnar RM, Hadler T, Hickstein C, Daud E, Blaszczyk E, Gröschel J, Lim C, Schulz-Menger J. Deep-Learning-based Quantification of Epicardial Adipose Tissue by 3D Dixon Cardiovascular Magnetic Resonance. *Journal of Cardiovascular Magnetic Resonance* 2026:103723. https://doi.org/10.1016/j.jocmr.2026.103723

## License

The code and model weights are released under the [Apache License 2.0](LICENSE). Use, including commercial use, requires attribution to the original authors by citing the paper above (see [NOTICE](NOTICE)).
