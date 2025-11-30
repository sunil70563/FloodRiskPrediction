
# 🌊 Flood Risk Prediction using PySpark

## 📌 Project Overview

This project implements a Machine Learning pipeline using **Apache Spark (PySpark)** to predict flood risk levels ("Low", "Medium", "High") for various districts.

The system processes rainfall, soil moisture, and river level data to train a **Random Forest Classifier**. It achieves high accuracy and exports prediction results for visualization in an interactive Excel dashboard.

## 🚀 Features & Workflow

1.  **Data Loading:** Loads raw CSV data into a Spark DataFrame with schema validation.
    
2.  **Preprocessing:**
    
    -   **Imputation:** Handles missing rainfall data using the median strategy.
        
    -   **Feature Engineering:** Encodes categorical variables (`region`, `soil_type`) using `StringIndexer` and `OneHotEncoder`.
        
    -   **Vectorization:** Assembles features into a single vector for the model.
        
3.  **Model Training:** Trains a **Random Forest Classifier** on the processed data.
    
4.  **Evaluation:** Evaluates model performance using **Accuracy** and **F1-Score**.
    
5.  **Export:** Exports final predictions (Actual vs. Predicted) to CSV for external visualization.
    
6.  **Visualization:** Compare trends using an Excel Dashboard.
    

## 📂 Project Structure

```
FloodRiskPrediction/
├── flood_predictions_for_dashboard/  # Folder containing Spark output CSVs
│   ├── _SUCCESS
│   └── part-00000-....csv            # The prediction data used for the dashboard
├── venv/                             # Python Virtual Environment (Local only)
├── FinalOutputFile.docx              # Project documentation/report
├── flood_risk_dataset_250.csv        # Input dataset (Rainfall, Soil, River data)
├── GraphsAndDataOutcomes.xlsx        # Excel Dashboard with PivotCharts
├── FloodRiskPrediction_Final.py      # Main PySpark source code
└── README.md                         # Project documentation

```

## 🛠️ Prerequisites

-   **Python 3.x**
    
-   **Apache Spark** (with Java/JDK 8 or 11 installed)
    
-   **PySpark** library
    
-   **Microsoft Excel** (for visualization)
    

## ⚙️ Installation & Setup

1.  **Clone the repository:**
    
    ```
    git clone [https://github.com/your-username/FloodRiskPrediction.git](https://github.com/your-username/FloodRiskPrediction.git)
    cd FloodRiskPrediction
    
    ```
    
2.  **Create and Activate Virtual Environment:**
    
    ```
    python -m venv venv
    # Windows
    venv\Scripts\activate
    # Mac/Linux
    source venv/bin/activate
    
    ```
    
3.  **Install Dependencies:**
    
    ```
    pip install pyspark
    
    ```
    

## 🏃‍♂️ Usage

1.  **Run the PySpark Script:** Execute the main script to train the model and generate predictions.
    
    ```
    spark-submit FloodRiskPrediction_Final.py
    
    ```
    
    _This will create the `flood_predictions_for_dashboard` folder._
    
2.  **View Results:**
    
    -   The console will display the **Accuracy** and **F1-Score** (e.g., ~97-100%).
        
    -   Sample predictions will be shown in the terminal.
        
3.  **Visualize:**
    
    -   Open `GraphsAndDataOutcomes.xlsx`.
        
    -   This file contains PivotCharts comparing the **Actual Risk** vs. **Predicted Risk** side-by-side for each district.
        

## 📊 Model Performance

-   **Algorithm:** Random Forest Classifier (100 Trees)
    
-   **Accuracy:** ~97% - 100% (Dependent on synthetic data variance)
    
-   **F1-Score:** ~0.97 - 1.0
    

## 📝 License

This project is open-source and available for educational purposes.