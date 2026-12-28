# 🌱 ML-05: Crop Recommendation System

**Machine Learning Internship Project | Agriculture**

A supervised machine learning project that recommends a crop category from soil nutrients and environmental conditions. It compares **Decision Tree** and **Random Forest** classifiers and demonstrates a prediction using seven input measurements.

> **Note:** This is an educational demonstration, not professional agricultural advice. A predicted crop is not a guarantee of suitability for a specific farm.

## Project information

- **Student:** Garaga Anantha Lakshmi
- **Institution:** Swarnandhra College of Engineering and Technology
- **Internship organization:** Bleep
- **Domain:** Agriculture
- **Category:** Machine Learning (Classification)
- **Project code:** ML-05

## Objectives

- Explore and clean the Crop Recommendation dataset.
- Visualize crop distribution and relationships between numeric features.
- Train Decision Tree and Random Forest classification models.
- Compare accuracy, weighted precision, recall, and F1-score.
- Examine the confusion matrix and model feature importance.
- Predict a crop label from user-provided measurements.

## Dataset

The project uses seven numeric inputs to predict a crop label:

| Input | Description |
| --- | --- |
| `N` | Nitrogen |
| `P` | Phosphorus |
| `K` | Potassium |
| `temperature` | Temperature (°C) |
| `humidity` | Relative humidity (%) |
| `ph` | Soil pH |
| `rainfall` | Rainfall (mm) |
| `label` | Target crop category |

The supplied project evidence describes **2,200 records** and **22 crop classes**.

**Dataset source:** [Crop Recommendation Dataset on Kaggle](https://www.kaggle.com/datasets/atharvaingle/crop-recommendation-dataset)

Download the dataset from its source and check its current license before redistributing the CSV.

## Technology stack

- Python and Jupyter Notebook
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Joblib

## Workflow

1. Load and inspect the dataset.
2. Check missing values, duplicates, types, and class counts.
3. Clean invalid or incomplete rows.
4. Perform exploratory data analysis and visualization.
5. Separate features (`X`) and labels (`y`).
6. Use an **80:20 stratified train/test split** with `random_state=42`.
7. Train and evaluate Decision Tree and Random Forest classifiers.
8. Review model comparison, confusion matrix, and feature importance.
9. Demonstrate a crop prediction from seven measurements.

## Model performance

| Model | Test accuracy shown in project evidence |
| --- | ---: |
| Decision Tree | Approximately 97.95% |
| Random Forest | **99.55%** |

The supplied Random Forest confusion matrix shows **438 correct predictions out of 440 test observations**, or **99.55%** accuracy on that split. These are dataset-specific test results, not field-validation results. Exact precision, recall, and F1-score values should be taken from a reproducible notebook run rather than estimated from the chart.

### Model comparison

![Comparison of Decision Tree and Random Forest scores](results/model_comparison.png)

### Random Forest confusion matrix

![Random Forest confusion matrix](results/confusion_matrix.png)

## Feature importance

| Feature | Importance |
| --- | ---: |
| Rainfall | 0.230184 |
| Humidity | 0.224227 |
| Potassium (K) | 0.175393 |
| Phosphorus (P) | 0.150850 |
| Nitrogen (N) | 0.096363 |
| Temperature | 0.072375 |
| pH | 0.050608 |

![Feature importance chart](results/feature_importance.png)

These scores describe how this fitted model used features; they do **not** establish cause and effect.

## Example prediction

| Measurement | Example value |
| --- | ---: |
| Nitrogen | 90 |
| Phosphorus | 42 |
| Potassium | 43 |
| Temperature | 25.5 °C |
| Humidity | 80% |
| Soil pH | 6.5 |
| Rainfall | 200 mm |

**Predicted crop: RICE**

![Crop recommendation output](results/crop_prediction.png)

## Repository layout

```text
ML05-Crop-Recommendation-System/
├── README.md
├── requirements.txt                  # Add dependencies used in your notebook
├── notebooks/
│   └── ML05_Crop_Recommendation_Final.ipynb  # Add your runnable notebook
├── data/
│   └── README.md                     # Dataset download instructions (optional)
├── results/
│   ├── model_comparison.png
│   ├── confusion_matrix.png
│   ├── feature_importance.png
│   └── crop_prediction.png
└── reports/
    └── Crop_Recommendation_Project_Report.pdf
```

> The notebook and `requirements.txt` are **not included** in the companion documentation package. Add your actual files and adjust their names or paths if different.

## Getting started

1. Install Python and Jupyter Notebook.
2. Download the dataset from the [Kaggle source](https://www.kaggle.com/datasets/atharvaingle/crop-recommendation-dataset).
3. Place `Crop_recommendation.csv` where your notebook expects it, and update the notebook's dataset path if necessary.
4. Install the packages used by your notebook. If you have created `requirements.txt`, run:

   ```bash
   python -m pip install -r requirements.txt
   ```

5. Open `notebooks/ML05_Crop_Recommendation_Final.ipynb` in Jupyter and run its cells in order. Confirm the outputs and metrics against the results shown above.

## Project report

📄 [View the full project report (PDF)](reports/Crop_Recommendation_Project_Report.pdf)

## Limitations

- The results come from a single train/test split on the supplied dataset.
- Performance may differ by location, season, soil type, crop variety, or farming practices.
- The input data does not cover all practical factors, including irrigation, pests, soil texture, costs, and market demand.
- Feature importance does not prove causation.

## Future improvements

- Validate with independent regional and seasonal data.
- Apply cross-validation and hyperparameter tuning.
- Include additional verified agricultural features.
- Build a Streamlit interface with input validation and clear units.
- Review usability and recommendations with agricultural experts.

## References

- [Crop Recommendation Dataset (Kaggle)](https://www.kaggle.com/datasets/atharvaingle/crop-recommendation-dataset)
- [Scikit-learn documentation](https://scikit-learn.org/stable/)
- [Pandas documentation](https://pandas.pydata.org/docs/)
- [Matplotlib documentation](https://matplotlib.org/stable/)
- [Seaborn documentation](https://seaborn.pydata.org/)

---

**Prepared by Garaga Anantha Lakshmi**  
Swarnandhra College of Engineering and Technology | Bleep Internship
