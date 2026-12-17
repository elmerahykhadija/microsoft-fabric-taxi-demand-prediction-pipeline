# New York Taxi Demand Forecasting

[![Microsoft Fabric](https://img.shields.io/badge/Microsoft%20Fabric-742774?logo=microsoft-fabric&logoColor=white)](https://www.microsoft.com/microsoft-fabric)
[![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Apache Spark](https://img.shields.io/badge/Apache%20Spark-E25A1C?logo=apachespark&logoColor=white)](https://spark.apache.org/)
[![Delta Lake](https://img.shields.io/badge/Delta%20Lake-003366?logo=delta&logoColor=white)](https://delta.io/)
[![MLflow](https://img.shields.io/badge/MLflow-0194E2?logo=mlflow&logoColor=white)](https://mlflow.org/)
[![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)

A data and machine learning pipeline built with **Microsoft Fabric**. The project transforms taxi trips and weather data into hourly indicators by Manhattan zone, trains forecasting models, and exposes the results for analysis.

## Business Need

Taxi operations teams need to anticipate when and where pickup demand will increase. Hourly forecasting helps identify activity peaks and improve vehicle allocation.

The project estimates the number of pickups (`pickup_count`) per hour for five TLC zones:

| TLC ID | Zone |
| ---: | --- |
| 230 | Times Square / Theatre District |
| 161 | Midtown Center |
| 237 | Upper East Side South |
| 186 | Penn Station / Madison Sq West |
| 87 | Financial District North |

The data covers 2025. Taxi trips provide observed demand; weather and calendar variables provide context to explain demand variations.

## Technical Architecture

Storage follows the **Medallion** architecture in a Microsoft Fabric Lakehouse / OneLake. PySpark notebooks perform transformations and write tables in Delta format.

![Architecture](imgs/architetcure.png)

![Fabric ingestion, preparation, and training pipeline](imgs/pipeline1.png)

### Data Flow

```text
NYC TLC Yellow Taxi ──┐
                      ├─> Bronze ─> Silver ─> Gold ─> models and predictions ─> Power BI
Open-Meteo ───────────┘
```

| Layer | Processing and content |
| --- | --- |
| **Bronze** | Monthly NYC TLC Parquet files and hourly Open-Meteo JSON responses retained in OneLake. |
| **Silver** | PySpark cleaning: selection of the five zones and 2025 data, missing-value and duplicate handling, and quality checks. Trips and weather are stored in `silver.taxi_trips` and `silver.weather_hourly`. |
| **Gold** | Aggregation of pickups by zone and hour, creation of a dense hourly grid, weather join, and calculation of calendar and historical features. The main table is `gold.taxi_demand_features`. |
| **ML / predictions** | Random Forest and GBT training with Spark MLlib, MLflow tracking, model selection, and prediction generation. Inference notebooks write to the `prediction` schema. |
| **BI** | Preparation of zone dimensions and coordinates to connect the results to a semantic model and visualize them in Power BI. |

### Technologies and Sources

- **Microsoft Fabric**, Lakehouse, and **OneLake** for the compute environment and storage.
- **Python**, **PySpark**, and Spark SQL for ingestion, cleaning, aggregation, and distributed training.
- **Delta Lake** for structured tables; **Parquet** and **JSON** for the Bronze sources.
- **NYC TLC Yellow Taxi** for trips and **Open-Meteo** for weather observations and forecasts.
- **Spark MLlib** (`RandomForestRegressor`, `GBTRegressor`) and **MLflow** for training, comparing, and tracking models.
- **Power BI** for exploring indicators and predictions.

## Repository Notebooks

Run the notebooks in the order below in a Fabric workspace with the expected Lakehouse attached by default.

| Step | Notebook | Purpose |
| --- | --- | --- |
| 1 | [`Data preparation/01_ingestion_bronze_nyc_taxi_2025.ipynb`](Data%20preparation/01_ingestion_bronze_nyc_taxi_2025.ipynb) | Ingest monthly NYC TLC files into the Bronze layer. |
| 2 | [`Data preparation/02_ingestion_bronze_weather_5_zones_taxi_manhattan_2025.ipynb`](Data%20preparation/02_ingestion_bronze_weather_5_zones_taxi_manhattan_2025.ipynb) | Retrieve weather data for the five zones. |
| 3 | [`Data preparation/03_silver_data_processing.ipynb`](Data%20preparation/03_silver_data_processing.ipynb) | Perform quality checks, cleaning, and Silver table creation. |
| 4 | [`Data preparation/04_gold_feature_engineering_option_B.ipynb`](Data%20preparation/04_gold_feature_engineering_option_B.ipynb) | Aggregate demand by zone and hour and join weather, calendar, and historical features. |
| 5 | [`model training/05_RandomForest_PySparkML_MLflow_training.ipynb`](model%20training/05_RandomForest_PySparkML_MLflow_training.ipynb) | Train, validate chronologically, tune, and track Random Forest with MLflow. |
| 6 | [`model training/05_GBT_PySparkML_MLflow_training.ipynb`](model%20training/05_GBT_PySparkML_MLflow_training.ipynb) | Perform the same training and tracking workflow for GBT. |
| 7 | [`predictions/06_model_selection.ipynb`](predictions/06_model_selection.ipynb) | Compare models and register the selected model. |
| 8 | [`predictions/07_inference_feature_engineering.ipynb`](predictions/07_inference_feature_engineering.ipynb) | Prepare weather and calendar features for future inference. |
| 9 | [`predictions/08_hourly_prediction.ipynb`](predictions/08_hourly_prediction.ipynb) | Compute and persist current hourly forecasts. |
| 10 | [`predictions/09_historical_prediction.ipynb`](predictions/09_historical_prediction.ipynb) | Compute retrospective predictions for the test period. |
| BI | [`BI/BI_prep .ipynb`](BI/BI_prep%20.ipynb) | Prepare zone dimensions and coordinates for Power BI. |

## Modeling and Evaluation

The target is the number of pickups in a given zone during a given hour. Input features include the zone, hour, day of week, month, weekend / holiday / rush-hour / night indicators, a cyclic hourly component, historical average demand, and weather measurements.

Data splitting respects chronological order: earlier periods are used for training and validation, and **November–December 2025** is held out as the test period for final model evaluation. The notebooks calculate **MAE**, **RMSE**, and **WAPE**. Spark models are tracked in MLflow with parameters, metrics, and feature importance.

### Reported Results

The visual below compares the Random Forest and GBT scores available in the `imgs/` folder:

![Random Forest and GBT performance comparison](imgs/performance-models.png)

| Model | MAE | RMSE | WAPE |
| --- | ---: | ---: | ---: |
| Random Forest | 34.58 | 59.84 | 22.59% |
| GBT | 35.61 | 64.56 | 23.26% |

Random Forest achieves the lowest error across all three metrics. MAE represents average absolute error in pickups per zone and hour; RMSE gives greater weight to large errors; WAPE expresses total absolute error as a percentage of total observed demand.

## Results and Visualizations

The notebooks create a Gold table containing one row per zone and hour over the studied period, along with prediction tables for historical evaluation and inference. The Power BI report lets users explore results by zone, period, and model.

![Power BI dashboard example](imgs/dash.png)

The following screenshots document the executed pipeline and its scheduling in Fabric:

![Fabric pipeline view](imgs/pipeline2.png)

![Pipeline scheduling configuration](imgs/planification1.png)

![Second scheduling view](imgs/planification2.png)

![Power BI semantic model](imgs/simantic%20model.png)

## Created by

**Khadija El Merahy & Ghizlane Aitelhaj**

