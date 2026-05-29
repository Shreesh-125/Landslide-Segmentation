# Landslide Detection using Semantic Segmentation

Deep learning-based semantic segmentation model for pixel-wise landslide detection using the Landslide4Sense benchmark dataset.

### Tech Stack
- PyTorch
- U-Net
- Deep Learning

### Dataset
The dataset used is the Landslide4Sense benchmark dataset containing:
- Sentinel-2 multispectral imagery
- DEM data
- Slope information

Dataset can be directly accessed on Kaggle during execution.

### Running on Kaggle

1. Create a new Kaggle notebook
2. Upload the notebook/code files
3. Add the Landslide4Sense dataset using:
   - Add Input
   - Search for the dataset
4. Enable GPU from:
   - Settings -> Accelerator -> GPU
5. Run all cells

### Features
- 14-channel geospatial input processing
- U-Net based segmentation architecture
- Data preprocessing and augmentation
- Pixel-wise binary segmentation
- Evaluation using Precision, Recall, F1-Score, and IoU
