# Prévision de la demande de taxis à New York

[![Microsoft Fabric](https://img.shields.io/badge/Microsoft%20Fabric-742774?logo=microsoft-fabric&logoColor=white)](https://www.microsoft.com/microsoft-fabric)
[![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Apache Spark](https://img.shields.io/badge/Apache%20Spark-E25A1C?logo=apachespark&logoColor=white)](https://spark.apache.org/)
[![Delta Lake](https://img.shields.io/badge/Delta%20Lake-003366?logo=delta&logoColor=white)](https://delta.io/)
[![MLflow](https://img.shields.io/badge/MLflow-0194E2?logo=mlflow&logoColor=white)](https://mlflow.org/)
[![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)

Pipeline de données et de machine learning réalisé avec **Microsoft Fabric**. Le projet transforme les courses de taxis et les données météo en indicateurs horaires par zone de Manhattan, entraîne des modèles de prévision et expose les résultats pour l’analyse.

## Besoin métier

Les équipes qui pilotent l’offre de taxis ont besoin d’anticiper les périodes et les lieux où les prises en charge vont augmenter. Une prévision horaire aide à repérer les pics d’activité et à mieux répartir les véhicules.

Le projet estime le nombre de prises en charge (`pickup_count`) par heure pour cinq zones TLC :

| Identifiant TLC | Zone |
| ---: | --- |
| 230 | Times Square / Theatre District |
| 161 | Midtown Center |
| 237 | Upper East Side South |
| 186 | Penn Station / Madison Sq West |
| 87 | Financial District North |

Les données couvrent 2025. Les courses fournissent la demande observée ; la météo et les variables calendaires apportent du contexte pour expliquer ses variations.

## Architecture technique

Le stockage suit l’architecture **Medallion** dans un Lakehouse Microsoft Fabric / OneLake. Les notebooks PySpark assurent les transformations et écrivent les tables au format Delta.

![Pipeline Fabric d’ingestion, préparation et entraînement](imgs/pipeline1.png)

### Flux de données

```text
NYC TLC Yellow Taxi ──┐
                      ├─> Bronze ─> Silver ─> Gold ─> modèles et prédictions ─> Power BI
Open-Meteo ───────────┘
```

| Couche | Traitement et contenu |
| --- | --- |
| **Bronze** | Fichiers mensuels Parquet NYC TLC et réponses JSON horaires Open-Meteo conservés dans OneLake. |
| **Silver** | Nettoyage avec PySpark : sélection des cinq zones et de 2025, traitement des valeurs manquantes et doublons, contrôles de qualité. Les courses et la météo sont stockées dans `silver.taxi_trips` et `silver.weather_hourly`. |
| **Gold** | Agrégation des pickups par zone et heure, création d’une grille horaire dense, jointure météo et calcul des attributs calendaires et historiques. La table centrale est `gold.taxi_demand_features`. |
| **ML / prédictions** | Entraînement Random Forest et GBT avec Spark MLlib, suivi MLflow, sélection du modèle et génération de prédictions. Les notebooks d’inférence écrivent dans le schéma `prediction`. |
| **BI** | Préparation de dimensions et de coordonnées de zones pour relier les résultats à un modèle sémantique et les visualiser dans Power BI. |

### Technologies et sources

- **Microsoft Fabric**, Lakehouse et **OneLake** pour l’environnement de calcul et le stockage.
- **Python**, **PySpark** et Spark SQL pour l’ingestion, le nettoyage, l’agrégation et l’entraînement distribué.
- **Delta Lake** pour les tables structurées ; **Parquet** et **JSON** pour les sources Bronze.
- **NYC TLC Yellow Taxi** pour les trajets et **Open-Meteo** pour les observations / prévisions météo.
- **Spark MLlib** (`RandomForestRegressor`, `GBTRegressor`) et **MLflow** pour entraîner, comparer et suivre les modèles.
- **Power BI** pour l’exploration des indicateurs et des prédictions.

## Notebooks du dépôt

Exécuter les notebooks dans l’ordre indiqué, dans un espace Fabric avec le Lakehouse attendu attaché par défaut.

| Étape | Notebook | Rôle |
| --- | --- | --- |
| 1 | [`Data preparation/01_ingestion_bronze_nyc_taxi_2025.ipynb`](Data%20preparation/01_ingestion_bronze_nyc_taxi_2025.ipynb) | Ingestion des fichiers mensuels NYC TLC en Bronze. |
| 2 | [`Data preparation/02_ingestion_bronze_weather_5_zones_taxi_manhattan_2025.ipynb`](Data%20preparation/02_ingestion_bronze_weather_5_zones_taxi_manhattan_2025.ipynb) | Récupération des données météo pour les cinq zones. |
| 3 | [`Data preparation/03_silver_data_processing.ipynb`](Data%20preparation/03_silver_data_processing.ipynb) | Contrôle qualité, nettoyage et création des tables Silver. |
| 4 | [`Data preparation/04_gold_feature_engineering_option_B.ipynb`](Data%20preparation/04_gold_feature_engineering_option_B.ipynb) | Agrégation zone-heure, jointure météo, calendrier et variables historiques. |
| 5 | [`model training/05_RandomForest_PySparkML_MLflow_training.ipynb`](model%20training/05_RandomForest_PySparkML_MLflow_training.ipynb) | Entraînement, validation chronologique, recherche de paramètres et suivi MLflow du Random Forest. |
| 6 | [`model training/05_GBT_PySparkML_MLflow_training.ipynb`](model%20training/05_GBT_PySparkML_MLflow_training.ipynb) | Même démarche d’entraînement et de suivi pour le GBT. |
| 7 | [`predictions/06_model_selection.ipynb`](predictions/06_model_selection.ipynb) | Comparaison des modèles et enregistrement du modèle sélectionné. |
| 8 | [`predictions/07_inference_feature_engineering.ipynb`](predictions/07_inference_feature_engineering.ipynb) | Préparation des caractéristiques météo et calendaires pour l’inférence à venir. |
| 9 | [`predictions/08_hourly_prediction.ipynb`](predictions/08_hourly_prediction.ipynb) | Calcul et persistance des prévisions horaires courantes. |
| 10 | [`predictions/09_historical_prediction.ipynb`](predictions/09_historical_prediction.ipynb) | Calcul des prédictions rétrospectives sur la période de test. |
| BI | [`BI/BI_prep .ipynb`](BI/BI_prep%20.ipynb) | Préparation des dimensions de zones et de leurs coordonnées pour Power BI. |

## Modélisation et évaluation

La cible est le nombre de pickups dans une zone pour une heure donnée. Les variables d’entrée comprennent notamment la zone, l’heure, le jour de la semaine, le mois, les indicateurs de week-end / jours fériés / heures de pointe / nuit, une composante horaire cyclique, une moyenne historique de demande et les mesures météo.

La séparation des données respecte l’ordre temporel : les périodes passées servent à l’apprentissage et à la validation, et **novembre–décembre 2025** constitue la période de test tenue à l’écart de la sélection du modèle. Les notebooks calculent la **MAE**, la **RMSE** et la **WAPE**. Les modèles Spark sont suivis dans MLflow, avec paramètres, métriques et importance des variables.

### Résultats affichés

Le visuel ci-dessous reprend les scores comparatifs Random Forest et GBT présents dans le dossier `imgs/` :

![Comparaison des performances Random Forest et GBT](imgs/performance-models.png)

| Modèle | MAE | RMSE | WAPE |
| --- | ---: | ---: | ---: |
| Random Forest | 34,58 | 59,84 | 22,59 % |
| GBT | 35,61 | 64,56 | 23,26 % |

Sur ces résultats, le Random Forest obtient les erreurs les plus faibles pour les trois métriques. La MAE représente l’erreur absolue moyenne en pickups par zone et par heure ; la RMSE pénalise davantage les erreurs importantes ; la WAPE rapporte l’erreur absolue totale à la demande observée totale.

## Résultats et visualisations

Les notebooks construisent une table Gold contenant une ligne par zone et heure sur la période étudiée, ainsi que des tables de prédictions pour l’évaluation historique et l’inférence. Le rapport Power BI permet de consulter les résultats par zone, période et modèle.

![Exemple de tableau de bord Power BI](imgs/dash.png)

Les captures suivantes documentent le pipeline exécuté et sa planification dans Fabric :

![Vue du pipeline Fabric](imgs/pipeline2.png)

![Configuration de planification du pipeline](imgs/planification1.png)

![Deuxième vue de planification](imgs/planification2.png)

![Modèle sémantique Power BI](imgs/simantic%20model.png)

## Points d’attention

- La météo historique utilisée pour l’apprentissage représente des observations passées. Pour l’inférence, le notebook dédié interroge une prévision météo et construit les caractéristiques à l’heure cible.
- Les coordonnées météo sont des points représentatifs des zones. Leur précision et leur cohérence avec les zones TLC méritent une validation métier.
- Le nettoyage Silver supprime notamment les lignes comportant des valeurs manquantes. Cette règle stricte peut écarter des trajets valides ; les rapports d’audit doivent être examinés avant de relancer une écriture en mode remplacement.
- Les heures locales de la grille ne distinguent pas les deux occurrences de l’heure lors du changement d’heure d’automne. Une utilisation opérationnelle sensible à cette distinction doit s’appuyer sur des horodatages désambiguïsés.
- Les notebooks sont conçus pour Fabric et dépendent des tables Delta et des services externes mentionnés. Ils ne s’exécutent pas tels quels dans un environnement Python local sans adaptation.

## Améliorations possibles

- Orchestrer automatiquement les notebooks dans un pipeline Fabric et superviser les exécutions.
- Valider régulièrement la qualité des données, la couverture météo et la dérive des erreurs par zone.
- Confirmer les conventions de calendrier, les coordonnées météo et la gestion du changement d’heure avec les utilisateurs métier.
- Enrichir le rapport Power BI avec les prévisions courantes et des indicateurs de qualité opérationnelle.
