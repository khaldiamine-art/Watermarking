Robust Medical Image Watermarking (Ridgelet + ACO + QIM)

This repository contains a Python implementation of a robust blind medical image watermarking framework based on:
- Ridgelet transform (for directional features in medical images)
- QR decomposition (for numerical stability)
- Ant Colony Optimization (ACO) (for coefficient selection)
- Adaptive Quantization Index Modulation (QIM) (for watermark embedding)

The code is modular, reproducible, and suitable for research in telemedicine security.

PROJECT STRUCTURE
watermarking/
  main.py            - Entry point (command-line interface)
  embed.py           - Embedding functions
  extract.py         - Extraction functions
  ridgelet.py        - Ridgelet decomposition & reconstruction
  quantization.py    - QIM quantization/dequantization
  aco.py             - Ant Colony Optimization selection
  utils.py           - Utility functions (I/O, metrics, bit/byte conversions)
  requirements.txt   - Required dependencies
  README.txt         - This file

INSTALLATION
1. Clone the repository:
   git clone https://github.com/watermarking.git
   cd watermarking

2. Create and activate a virtual environment (recommended):
   python -m venv venv
   source venv/bin/activate    # Linux / macOS
   venv\Scripts\activate       # Windows

3. Install dependencies:
   pip install -r requirements.txt

USAGE

Embedding a watermark
python main.py --mode embed --input brain_mri.png --output watermarked.png --text "Patient123" --seed 42

- --input : Path to the medical image (grayscale, e.g. MRI slice).
- --output: Path for saving the watermarked image.
- --text  : Payload text (e.g. patient ID, metadata).
- --seed  : Random seed for reproducibility.

This will create:
- watermarked.png                : The watermarked medical image.
- watermarked.png.meta.json      : Metadata needed for extraction.

Extracting a watermark
python main.py --mode extract --input watermarked.png --output recovered.bin --meta watermarked.png.meta.json

- --input : Path to the watermarked image.
- --output: File where the recovered payload will be written.
- --meta  : Metadata JSON produced during embedding.

EXAMPLE OUTPUT
After embedding, the script prints PSNR, SSIM, and number of embedded bits, for example:
{"psnr": 48.6, "ssim": 0.9917, "bits": 73728}

DEPENDENCIES
Required Python packages:
- numpy
- pywt
- scikit-image

Add the following to requirements.txt:
numpy
pywt
scikit-image

Install via:
pip install -r requirements.txt

IMPLEMENTATION NOTES
- The implementation supports grayscale images (e.g., MRI slices).
- The Ridgelet decomposition uses Radon projections followed by 1D wavelet transforms.
- QR decomposition is applied to subband matrices; ACO selects embedding locations in the R matrices.
- Adaptive QIM quantizes coefficients according to local texture variance.
- The code is research-oriented and not fully optimized for real-time use.

LIMITATIONS
- The method shows vulnerability to strong geometric attacks (large rotations, aggressive cropping).
- Embedding very large payloads may reduce robustness to some attacks.
- Current implementation is CPU-based; performance can be improved with parallelization or GPU acceleration.

RECOMMENDED FUTURE WORK
- Integrate geometric-invariant descriptors (e.g., ORB, Radon-based alignment) for stronger robustness to rotation/cropping.
- Optimize ACO and matrix processing (parallel ACO variants, vectorized operations) to lower runtime.
- Explore deep-learning-based adaptive embedding strategies and adversarial training for evolving attacks.

REPRODUCIBILITY
- The repository stores metadata (angles, scales, wavelet, selected coefficient locations, quantization parameters) in the .meta.json file generated during embedding; use it for blind extraction.
- For publication, include a link to the code repository (GitHub) and the dataset. Example dataset used in experiments:
  Brain Tumor Detection MRI Dataset (Kaggle) — https://www.kaggle.com/datasets/abhranta/brain-tumor-detection-mri

CITATION
If you use this code in your research, please cite:
"Robust medical image watermarking based on Ridgelet transform and Ant Colony Optimization for telemedicine security"

AUTHORS
- Beggari Ahmed Saïd
- Wali Ali
- Khaldi Amine
- Kafi Med Redouane
- Aditya Kumar Sahu

LICENSE & DISCLAIMER
- This implementation is provided for research and educational use.
- Verify legal and ethical constraints before embedding patient data in production systems.
- The authors provide no warranty; use at your own risk.

CONTACT
For questions or contributions, create an issue or PR on the repository or contact the authors listed in the paper.
