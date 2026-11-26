# Oil Spill Detection

A semester 4 machine learning project that classifies images as **oil spill** or **no oil spill**. The project team and methodology are documented in the [course report](project-report.pdf).

The [notebook](Test.ipynb) resizes images to 64 × 64 pixels, normalizes and flattens them, and compares logistic regression with a random forest on a stratified 80/20 split. It tunes the random forest with three-fold cross-validation and explores image groupings using PCA and K-means.

## Run the notebook

Use a labeled image dataset in this folder structure.

```text
data/
├── no_oil_spill/
└── oil_spill/
```

- **Google Colab** — Open `Test.ipynb` and upload the dataset. To use Google Drive, uncomment the Drive setup in the first nonempty code cell and set `DATA_DIR` to your dataset folder.
- **VS Code or Jupyter** — Open `Test.ipynb` with a Python kernel and install the dependencies with `python -m pip install numpy opencv-python pandas matplotlib scikit-learn`. Put the dataset in `data/` next to the notebook or update `DATA_DIR`.

Run the cells from top to bottom. The notebook writes CSVs and plots to `part2_results/`.

## Saved notebook results

The supervised results below come from the notebook's saved run on 57 held-out images. The course report records a different random forest configuration.

| Model | Accuracy | Precision | Recall | F1 |
| --- | ---: | ---: | ---: | ---: |
| Logistic regression | 73.7% | 75.9% | 73.3% | 74.6% |
| Baseline random forest | 80.7% | 82.8% | 80.0% | 81.4% |
| Tuned random forest | 78.9% | 75.0% | 90.0% | 81.8% |

On the 284-image dataset, K-means produced a silhouette score of 0.363 and an adjusted Rand index of 0.158.
