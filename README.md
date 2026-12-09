# Independent-Study-Domain-Shift-in-YOLO-Based-Strawberry-Ripeness
## Environmental and Imaging Factors in YOLO-Based Strawberry Ripeness Detection

## Project Overview

This project examines how environmental and imaging conditions may affect YOLO-based strawberry ripeness detection. The study focuses on possible sources of domain shift, including lighting variation, camera source, occlusion, viewing angle, and greenhouse environment.

The project also develops a causal Directed Acyclic Graph (DAG) as a conceptual framework for representing hypothesized relationships among environmental conditions, image characteristics, ripeness labels, and model predictions. Because the dataset is observational, the DAG does not establish proven causal effects.

## Research Question

How do environmental and imaging conditions influence YOLO-based strawberry ripeness detection, and can a causal DAG provide an explanatory framework for observed performance differences?

## Dataset

The project uses the [Multi-Class Strawberry Ripeness Detection Dataset](https://www.kaggle.com/datasets/mahyeks/multi-class-strawberry-ripeness-detection-dataset) from Kaggle.

Reported dataset characteristics include:

- 566 images
- 1,201 annotated strawberries
- Two greenhouse environments
- Multiple camera sources
- Variable lighting conditions
- Three maturity classes
- YOLO-format object-detection annotations

The dataset is not included in this repository. It must be downloaded separately through Kaggle or KaggleHub.

## Variables

| Variable | Role | Data source or status |
|---|---|---|
| Ripeness class | Target variable | YOLO annotation labels |
| Greenhouse | Possible domain variable | Requires confirmation from dataset metadata |
| Camera source | Imaging/domain variable | Requires confirmation from metadata or filenames |
| Lighting condition | Environmental variable | May be represented using image-derived measurements |
| Occlusion | Visual variable | May require manual labeling or an image-based estimate |
| Background complexity | Visual variable | May require manual labeling or an image-based estimate |
| Viewing angle | Visual variable | May require manual labeling or an image-based estimate |

The environmental and imaging variables are treated as possible influences or sources of domain variation rather than proven causal factors.

## Methodology

1. Download and inspect the dataset.
2. Read the YOLO annotation files.
3. Create a strawberry-level annotation table containing image identifiers, class labels, and bounding-box information.
4. Train a YOLO-based object-detection model to identify strawberry ripeness classes.
5. Estimate or manually label relevant environmental and visual variables when appropriate.
6. Evaluate model performance across different conditions or domains.
7. Develop a conceptual causal DAG to organize possible relationships among the variables.

## Image-Derived Measurements

When direct metadata are unavailable, image-based proxy variables may be calculated. Possible measurements include:

- Mean brightness
- Image contrast
- Color saturation
- Dark-pixel ratio as a possible shadow or underexposure indicator
- Bright-pixel ratio as a possible overexposure indicator
- Image sharpness as a possible image-quality measure

These measurements should be described as estimates or proxies, not verified ground-truth environmental measurements.

## Repository Contents

```text
.
├── README.md
├── strawberryRipeness.ipynb
└── data/
    └── Downloaded separately from Kaggle
```

## Software Requirements

The notebook uses Python and may require the following packages:

```bash
pip install kagglehub pandas numpy opencv-python tensorflow
```

Additional packages may be required for YOLO model training and evaluation.

## Dataset Download

The notebook uses KaggleHub to download the dataset:

```python
import kagglehub

path = kagglehub.dataset_download(
    "mahyeks/multi-class-strawberry-ripeness-detection-dataset"
)

print("Path to dataset files:", path)
```

Users may need to authenticate with Kaggle before downloading the dataset.

## Limitations

- The dataset is observational and does not establish causal relationships.
- Some environmental and imaging variables may not be directly documented.
- Lighting, occlusion, viewing angle, and image quality may require manual annotation or proxy measurements.
- A random train-test split may not adequately measure cross-domain generalization.
- Stronger domain-shift evaluation would separate training and testing by greenhouse, camera, lighting condition, or another domain variable when sufficient metadata are available.
- The DAG represents hypothesized relationships and should not be interpreted as proof of causation.

## Dataset Citation

Yurdakul, M. (2026). *Multi-Class strawberry ripeness detection dataset* [Data set]. Kaggle. https://www.kaggle.com/datasets/mahyeks/multi-class-strawberry-ripeness-detection-dataset

The author and publication year should be verified against the current Kaggle dataset record before final submission.

## Project Status

This project is under development. The dataset inspection and annotation-reading stages have been initiated. Model training, domain-specific evaluation, and causal DAG development remain subject to the final project design and instructor approval.

