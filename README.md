# Fishnet–MIC–IF Framework for Debris-Flow Susceptibility Mapping

This repository contains the data and Jupyter notebooks accompanying the manuscript on the **Fishnet–MIC–IF framework for positive-sample optimization in debris-flow susceptibility mapping**.

The framework combines fishnet-based positive sampling, maximal information coefficient (MIC) analysis, and Isolation Forest (IF) anomaly detection. It compares different sampling strategies and evaluates XGBoost, Random Forest (RF), and Support Vector Machine (SVM) classifiers before interpreting the selected model with SHAP.

## Workflow

The analysis follows three main stages:

1. **Fishnet-spacing selection**
   Ten fishnet spacings (100–3000 m) are compared using model AUC, cross-validation variability, sample size, and runtime.

2. **MIC–IF positive-sample optimization**
   MIC is used to examine factor–class associations and redundancy among conditioning factors. Isolation Forest is then applied to the positive samples to detect observations that deviate from the dominant feature distribution.

3. **Dataset and classifier comparison**
   Five dataset variants are evaluated with XGBoost, RF, and SVM. Performance is summarized using accuracy, precision, recall, F1 score, Cohen's kappa, AUC, and runtime. SHAP is used to interpret the final XGBoost model.

## Repository structure

```text
fishnet-mic-if-debris-flow/
├── data/          # Input CSV datasets
├── notebooks/     # Reproducible Jupyter notebooks
├── requirements.txt
├── LICENSE
└── README.md
```

## Data

All CSV files use English filenames and column names. The response column is named `label`, where:

- `1` represents a positive debris-flow sample;
- `0` represents a negative sample.

Fishnet-derived positive samples correspond to cell centroids within inventoried debris-flow basins. Equally sized negative sample sets were drawn outside the 1-km exclusion zones surrounding the inventoried basins.

### Dataset files

| File | Description | Samples | Columns |
|---|---|---:|---:|
| `fishnet_100m.csv` | Fishnet sampling with 100-m spacing | 200,682 | 20 |
| `fishnet_200m.csv` | Fishnet sampling with 200-m spacing | 50,170 | 20 |
| `fishnet_300m.csv` | Fishnet sampling with 300-m spacing | 22,312 | 20 |
| `fishnet_400m.csv` | Fishnet sampling with 400-m spacing | 12,496 | 20 |
| `fishnet_500m.csv` | Fishnet sampling with 500-m spacing | 7,994 | 20 |
| `fishnet_1000m.csv` | Fishnet sampling with 1000-m spacing | 2,002 | 20 |
| `fishnet_1500m.csv` | Fishnet sampling with 1500-m spacing | 894 | 20 |
| `fishnet_2000m.csv` | Fishnet sampling with 2000-m spacing | 504 | 20 |
| `fishnet_2500m.csv` | Fishnet sampling with 2500-m spacing | 318 | 20 |
| `fishnet_3000m.csv` | Fishnet sampling with 3000-m spacing | 228 | 20 |
| `fishnet_500m_mic.csv` | 500-m fishnet data after MIC-based factor screening | 7,994 | 12 |
| `fishnet_500m_mic_if.csv` | 500-m data after MIC screening and IF detection | 7,334 | 12 |
| `point_sampling.csv` | Alternative single-point sampling dataset | 130 | 20 |
| `watershed_unit_sampling.csv` | Alternative watershed-unit sampling dataset | 130 | 20 |

The original 500-m fishnet dataset contains 3,997 positive and 3,997 negative samples. Isolation Forest identifies 660 anomalous positive samples. The final Fishnet–MIC–IF dataset therefore contains 3,337 retained positive samples and 3,997 negative samples.

### Conditioning-factor fields

| Field | Description |
|---|---|
| `elevation` | Elevation |
| `slope` | Terrain slope |
| `aspect` | Slope aspect |
| `plan_curvature` | Plan curvature |
| `profile_curvature` | Profile curvature |
| `relief_amplitude` | Relief amplitude |
| `terrain_roughness` | Terrain roughness |
| `tpi` | Topographic Position Index |
| `twi` | Topographic Wetness Index |
| `distance_to_streams` | Distance to streams |
| `mean_annual_temperature` | Mean annual temperature |
| `mean_annual_precipitation` | Mean annual precipitation |
| `pga` | Peak ground acceleration |
| `distance_to_faults` | Distance to faults |
| `engineering_geological_group` | Engineering-geological group |
| `ndvi` | Normalized Difference Vegetation Index |
| `population_density` | Population density |
| `land_use_type` | Land-use type |
| `road_density` | Road density |
| `label` | Binary sample class (`1` = positive; `0` = negative) |

The MIC-screened datasets retain 11 conditioning factors: `slope`, `relief_amplitude`, `twi`, `distance_to_streams`, `mean_annual_temperature`, `mean_annual_precipitation`, `pga`, `distance_to_faults`, `engineering_geological_group`, `population_density`, and `road_density`.

## Installation

Python 3.10 is recommended. A multi-core CPU is useful for the full fishnet experiment; a GPU is not required.

Clone the repository and enter its directory:

```bash
git clone https://github.com/cylin6683/fishnet-mic-if-debris-flow.git
cd fishnet-mic-if-debris-flow
```

Create and activate a virtual environment:

```bash
python -m venv .venv
```

On Windows:

```powershell
.venv\Scripts\Activate.ps1
```

On macOS or Linux:

```bash
source .venv/bin/activate
```

Install the required packages:

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Start Jupyter:

```bash
jupyter lab
```

## Running the analysis

Run the notebooks in numerical order:

### 1. Fishnet-spacing comparison

```text
notebooks/01_fishnet_spacing_selection.ipynb
```

This notebook compares all ten fishnet datasets with XGBoost, RF, and SVM, jointly considering predictive performance, stability, sample size, and runtime.

The full run can be computationally expensive, especially for SVM with the 100-m and 200-m datasets.

### 2. MIC and Isolation Forest optimization

```text
notebooks/02_mic_if_sample_optimization.ipynb
```

This notebook calculates factor–label MIC values and pairwise MIC values, reconstructs the MIC-selected dataset, applies IF to the positive samples, and verifies that the reconstructed datasets match the supplied reference CSV files.

### 3. Model evaluation and SHAP interpretation

```text
notebooks/03_model_evaluation_and_shap.ipynb
```

This notebook evaluates the five dataset variants with XGBoost, RF, and SVM and performs SHAP analysis for model interpretation.

## Optional susceptibility prediction

The third notebook includes an optional grid-based susceptibility-prediction section. This step requires a grid-level conditioning-factor table with the same 11 predictor columns used by the Fishnet–MIC–IF model. Because this complete grid table is not included in the current repository, prediction is skipped by default.

## Limitations and data notes

- The repository provides the tabular datasets used for sampling and model comparison.
- Georeferenced raster layers and the complete grid-level prediction table are not included.

## Citation

If you use this repository, please cite the associated manuscript. The complete bibliographic citation and DOI will be added after publication.

Repository:

```text
https://github.com/cylin6683/fishnet-mic-if-debris-flow
```

## License

This project is distributed under the [MIT License](LICENSE).

## Contact

For questions about the code or data, please open an issue in this GitHub repository.
