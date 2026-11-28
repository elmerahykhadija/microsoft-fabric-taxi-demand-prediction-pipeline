# Prédiction de la demande de taxis à New York avec Microsoft Fabric

## Présentation et objectif

Ce projet construit un pipeline de données et de machine learning dans Microsoft Fabric pour prédire la demande de taxis à New York.

L'objectif est d'estimer, **heure par heure**, le nombre de prises en charge (`pickup_count`) dans **5 zones de Manhattan** : Times Square / Theatre District (230), Midtown Center (161), Upper East Side South (237), Penn Station / Madison Sq West (186) et Financial District North (87). Les données utilisées couvrent l'année **2025** et combinent les courses de taxis, la météo et des variables calendaires.

## Technologies utilisées

- **Microsoft Fabric** et **OneLake Lakehouse** pour stocker les données.
- **Python** et **PySpark / Spark SQL** pour le traitement des données.
- **Delta Lake** pour les tables Silver et Gold ; fichiers **Parquet** et **JSON** en Bronze.
- **NYC TLC Yellow Taxi** comme source des courses de taxis.
- **Open-Meteo Historical Forecast API** comme source météo.
- **Spark MLlib** (`RandomForestRegressor`, `GBTRegressor`) et une Baseline pour les modèles.
- **MLflow** pour le suivi des expériences.

## Architecture Medallion

| Couche | Contenu | Résultat |
| --- | --- | --- |
| **Bronze** | Fichiers sources bruts, conservés sans transformation : 12 Parquet mensuels NYC TLC et 60 JSON météo (5 zones × 12 mois). | Données d'origine immuables et journaux d'ingestion. |
| **Silver** | Nettoyage et normalisation avec PySpark : suppression des `NULL`, `NaN`, doublons et trajets invalides ; restriction à 2025 et aux 5 zones. | `silver.taxi_trips` : **6 613 032** trajets ; `silver.weather_hourly` : **43 800** observations. |
| **Gold** | Une ligne par **zone × heure locale**, avec la cible, la météo et les variables calendaires. | `gold.taxi_demand_features` : **43 800** lignes et 22 colonnes ; tables de modèles et de prédictions. |

La table Gold sert à la fois à l'entraînement, à l'évaluation des modèles et à l'inférence.

## Structure du dépôt

```text
.
├── README.md
├── 05_ml_experiments.ipynb
├── 06_batch_inference.ipynb
└── Data preparation/
    ├── 01_ingestion_bronze_nyc_taxi_2025.ipynb
    ├── 02_ingestion_bronze_weather_5_zones_taxi_manhattan_2025.ipynb
    ├── 03_silver_data_processing.ipynb
    └── 04_gold_feature_engineering.ipynb
```

| Notebook | Rôle |
| --- | --- |
| `01_ingestion_bronze_nyc_taxi_2025.ipynb` | Télécharge les fichiers Parquet mensuels NYC TLC 2025 dans la couche Bronze, avec vérification des signatures et journal d'ingestion. |
| `02_ingestion_bronze_weather_5_zones_taxi_manhattan_2025.ipynb` | Récupère les réponses JSON horaires d'Open-Meteo pour les 5 zones et valide les 60 fichiers. |
| `03_silver_data_processing.ipynb` | Analyse la qualité des données, applique les règles de nettoyage et écrit les deux tables Delta Silver. |
| `04_gold_feature_engineering.ipynb` | Construit la grille zone-heure, joint les pickups et la météo, crée les variables temporelles et prépare la Baseline. |
| `05_ml_experiments.ipynb` | Compare Baseline, Random Forest et GBT, puis journalise les expériences dans MLflow. |
| `06_batch_inference.ipynb` | Génère les prévisions des 24 prochaines heures avec la Baseline et les enregistre dans une table Delta. |

## Comparaison et optimisation des modèles

Les données sont séparées dans l'ordre du temps :

- **Train** : janvier à août 2025 — 29 160 lignes ;
- **Validation** : septembre à octobre 2025 — 7 320 lignes ;
- **Test** : novembre à décembre 2025 — 7 320 lignes.

La comparaison est faite sur la **validation**. Les métriques utilisées sont **MAE**, **RMSE** et **WAPE** ; les prédictions négatives sont ramenées à zéro.

Les étapes testées sont :

1. Baseline : moyennes par zone/jour/heure, zone/heure, zone, puis moyenne globale en secours.
2. Random Forest et GBT avec 19 variables.
3. Sélection des 10 variables les plus importantes.
4. Réglage des hyperparamètres du Random Forest (`RF_10_reference`, `RF_A`, `RF_B`, `RF_C`, `RF_D`).
5. Feature engineering : heures de pointe, nuit, jours fériés et moyenne historique strictement passée.

Les configurations et métriques sont enregistrées dans l'expérience MLflow `nyc_taxi_demand_ml_experiments_v1`.

## Résultats obtenus

Résultats sur la période de validation :

| Modèle / configuration | MAE | RMSE | WAPE |
| --- | ---: | ---: | ---: |
| **Baseline** | **25,37** | **43,12** | **15,95 %** |
| Random Forest — 19 variables | 34,20 | 55,63 | 21,50 % |
| GBT — 19 variables | 36,20 | 56,45 | 22,76 % |
| Random Forest — 10 variables | 28,73 | 46,84 | 18,06 % |
| GBT — 10 variables | 43,25 | 66,32 | 27,19 % |
| Random Forest — meilleur tuning (`RF_B`) | 27,14 | 45,69 | 17,06 % |
| Random Forest — toutes les améliorations (`RF_all`) | 26,02 | 43,92 | 16,36 % |

Le notebook note aussi les gains successifs du Random Forest : **-16,0 %** après sélection des variables, **-5,52 %** après tuning et **-4,12 %** après feature engineering. Malgré ces améliorations, la Baseline reste la meilleure sur la validation.

Pour l'évaluation finale, la Baseline est réentraînée sur **Train + Validation** (36 480 lignes), puis testée sur novembre-décembre 2025 :

- **MAE : 37,25**
- **RMSE : 63,49**
- **WAPE : 24,33 %**

**Choix de la Baseline :** elle obtient la plus faible MAE et le plus faible WAPE en validation, avec une structure simple de moyennes par zone, jour et heure. Le jeu de test n'a pas servi à sélectionner le modèle. Ses paramètres sont sauvegardés dans les tables `gold.ml_baseline_v2_full`, `gold.ml_baseline_v2_hour`, `gold.ml_baseline_v2_zone` et `gold.ml_baseline_v2_global` ; les prédictions de test sont dans `gold.ml_test_predictions`.

## Batch Inference

Le notebook `06_batch_inference.ipynb` utilise la Baseline entraînée, sans réentraînement :

1. Il génère les **24 prochaines heures entières** à partir de l'heure UTC courante, puis les convertit en heure locale `America/New_York`.
2. Il croise ces 24 heures avec les 5 zones, soit une grille de **120 lignes**.
3. Il calcule `hour_of_day` et `day_of_week`, puis applique les moyennes de la Baseline dans cet ordre : zone + jour + heure, zone + heure, zone, moyenne globale lue dans la table Gold.
4. Il force les prédictions à être positives ou nulles et ajoute `model_name = Baseline`, `model_version = v2` et `generated_at_utc`.
5. Il vérifie les 120 lignes, 120 clés uniques, 5 zones, 24 heures et l'absence de prédictions nulles avant d'écrire dans `gold.taxi_demand_predictions` en mode `append`.

Si la table de prédictions n'existe pas encore, elle est créée lors de la première exécution.

## Prochaines étapes

- **Orchestration :** créer un pipeline ou une planification Microsoft Fabric pour enchaîner les notebooks ; le notebook 01 indique qu'une exécution programmée nécessite une configuration séparée.
- **Power BI :** construire des tableaux de bord sur les tables Gold de demande, de prédictions de test et de prévisions batch.
- **Gouvernance :** documenter les accès et les règles de qualité ; revoir la suppression stricte des lignes contenant un `NULL`, vérifier la correspondance des points météo avec les zones TLC et prévenir le risque de fuite temporelle des *historical forecasts*.
- **Data Lineage :** les journaux JSON actuels sont des audits d'ingestion et non une lignée au niveau des colonnes ; il reste à activer et compléter la lignée dans Microsoft Fabric.
