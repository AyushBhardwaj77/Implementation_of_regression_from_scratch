# California Housing Price Analysis

An exploratory data analysis (EDA) project on the **California Housing** dataset from `scikit-learn` (`fetch_california_housing`), examining the key factors driving median house prices (`MedHouseVal`, in $100,000s).

## Key Steps
- **Data Overview:** Loaded 20,640 rows and 9 numerical features with 0 missing values and 0 duplicates.
- **Distribution & Outlier Analysis:** Plotted target price distribution (highlighting the $500k cap) and feature boxplots to spot outliers in `AveRooms` and `AveOccup`.
- **Correlation & Spatial Analysis:** Generated a correlation heatmap (showing `MedInc` as the strongest predictor) and scatter plots mapping median income and geographic location (`Latitude`/`Longitude`) against house prices.

## Tech Stack
Python, Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn

## Run
Open and run the notebook in Jupyter Notebook or Google Colab—no external CSV is required since the dataset loads directly from `sklearn.datasets`.
```[cite: 5]
