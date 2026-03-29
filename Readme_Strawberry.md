# Project Overview

This Jupyter Notebook (Strawberry_Greenhouse_.ipynb) performs data analysis on environmental data from two greenhouses for strawberry cultivation. It includes data loading, cleaning, quality checks, statistical summaries, visualizations, correlation analysis, time-series analysis, predictive modeling using machine learning (Random Forest and XGBoost), and generates insights for optimization.
The notebook processes datasets from Excel files (Greenhouse-1.xlsx and Greenhouse-2.xlsx), identifies patterns in temperature, humidity, RSSI, and SNR, and provides recommendations for precision agriculture.

# Prerequisites

To run this notebook, ensure you have the following:

# Software Requirements

- Python Version: 3.6 or higher (tested on Python 3.12.3 in the notebook).
- Jupyter Notebook or JupyterLab: For interactive execution. Alternatively, use Google Colab - for cloud-based running.
- Environment: If running locally, use Anaconda or a virtual environment (e.g., via venv).

# Required Python Libraries
  Install the following packages using pip:
  textpip install pandas numpy matplotlib seaborn scikit-learn xgboost warnings datetime

- pandas: For data manipulation and analysis.
- numpy: For numerical computations.
- matplotlib: For plotting visualizations.
- seaborn: For enhanced data visualization (e.g., heatmaps, pairplots).
- scikit-learn: For machine learning models (e.g., Random Forest) and metrics (e.g., R², MSE).
- xgboost: For XGBoost regression models.
- Other Built-ins: datetime and warnings (included in standard Python).

If using Google Colab, most libraries are pre-installed, but you may need to install xgboost:
text!pip install xgboost
Data Files

- Greenhouse-1.xlsx: Contains data for Greenhouse 1 (columns: Date, Time, Onboard Temperature, Onboard Humidity, RSSI, SNR).
- Greenhouse-2.xlsx: Contains data for Greenhouse 2 (similar columns plus averages and extras, which are cleaned in the code).

# Files Upload in Jupyter Notebook 
  After downloading/uploading the files into Jupiter Notebook, the file paths are copied and pasted directly into Cell 1 of the notebook. The paths appear as:
 /content/Greenhouse-1.xlsx
 /content/Greenhouse-2.xlsx


# Setup Instructions
 Install Jupyter Notebook
  pip install jupyter
 Download or copy the notebook and Excel files to your local machine.
 Open a terminal or command prompt and navigate to the project directory.
 Start Jupyter Notebook:
 jupyter notebook
 Open Strawberry_Greenhouse_Final.ipynb in the browser.
 Ensure the file paths in the code match the local Excel file locations (as shown above).
 Run all cells sequentially.

# How to Run the Notebook

 Load Data: The first cell loads the Excel files and prints basic info.
 Data Cleaning: Subsequent cells clean Greenhouse 2 data, add identifiers, and create datetime columns.
 Analysis Sections:
 Data quality checks (info, missing values).
 Statistical summaries.
 Date/Time analysis.
 Visualizations (histograms, boxplots, time-series plots, correlation heatmaps).
 Time-series decomposition and anomaly detection.
 Predictive modeling (train/test split, Random Forest, XGBoost).
 Model evaluation and feature importance.

# Outputs
 The notebook generates:
  Console prints (e.g., summaries, correlations).
  Plots (saved as images or displayed inline).
  Model files: random_forest_greenhouse_model.pkl, xgboost_greenhouse_model.pkl, feature_scaler.pkl.
  CSV files for feature importance.

Run the entire notebook for end-to-end execution. It may take a few minutes depending on your machine.

# Potential Issues and Troubleshooting

 File Not Found: Ensure Excel files are in the correct path are correctly specified
 Library Errors: Check versions (e.g., XGBoost requires compatible NumPy/SciPy).
 Memory Issues: Datasets are ~20k rows each; should run fine on standard hardware.
 Warnings: The code suppresses warnings with warnings.filterwarnings('ignore'); enable if debugging.
 Plots Not Showing: In Jupyter, ensure %matplotlib inline is set (it's implied in the code).
 Datetime Errors: Ensure 'Date' and 'Time' columns are correctly formatted in Excel.

# Achievements and Outputs

 Analyzes 38,860 records.
 Models achieve high accuracy (R² up to 0.998).
 Generates insights like optimal temperature/humidity ranges.
 Saves models and visualizations for reuse.

# Future Extensions

 Integrate real-time data.
 Add more features (e.g., soil moisture).
 Build a dashboard with Streamlit or Dash.