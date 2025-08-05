wiki concernant le projet de veille technologique sur la corrélation entre la qualité des eaux des 27 états membres de l'union européenne et des facteurs que nous avons jugés et jugerons pertinents.

# cas d'utilisation de github

                        +-------------------------+
                        |        GitHub           |
                        |-------------------------|
                        | - Scripts ETL           |
                        | - Modèles dbt           |
                        | - Infra (Terraform)     |
                        | - Documentation         |
                        +-----------+-------------+
                                    |
                                    ↓
                          [CI/CD Pipeline (GitHub Actions)]
                                    ↓
                  [Déploiement vers Airflow, dbt, etc.]
                                    ↓
                      [Traitement & Data Lake & Warehouse]


# Architecture Data cible

          [ Sources de données ]
        ┌──────────────────────────┐
        │  Bases, APIs, Logs, CSV  │
        └──────────────────────────┘
                    │
                    ▼
         [ Ingestion (ETL/ELT tools) ]
                    │
                    ▼
           ┌──────────────────┐
           │    Data Lake     │ ← ex : S3, GCS, HDFS
           └──────────────────┘
                    │
          (nettoyage, transformation)
                    ▼
           ┌────────────────────┐
           │  Data Warehouse    │ ← ex : BigQuery, Snowflake, Redshift
           └────────────────────┘
                    │
                    ▼
         [ Outils de BI / visualisation ] ← ex : Power BI, Superset, Tableau


# Dictionnaire de données

   Le template suivant servira de modèle pour le dictionnaire de données

Nom de la colonne | Type | Rôle | Table/Dimension | Description | Exemple
-- | -- | -- | -- | -- | --
id_statistique | entier (PK) | Fait (clé) | F_STATISTIQUES | Identifiant unique de la statistique | 102345
id_date | entier (FK) | Dimension Temps | D_TEMPS | Clé vers la dimension Temps | 2025
id_spatialUnit | entier (FK) | Dimension spatiale | D_SPATIALUNIT | Clé vers la dimension spatiale | 125
lattitude | varchar(100) | Dimension spatiale | D_SPATIALUNIT | latitude de la localité | 35.0002
longitude | entier (FK) | Dimension spatiale | D_SPATIALUNIT | longitude de la localité | 8.00054
code_pays | varchar(50) | Dimension spatiale | D_SPATIALUNIT | Code pays | fr
nom_bassin | entier (FK) | Dimension spatiale | D_SPATIALUNIT | nom du bassin | Danube
eeaIndicator | varchar(50) | Dimension spatiale | D_SPATIALUNIT | Marque du produit | HP
category_eau | entier (FK) | Dimension spatiale | D_SPATIALUNIT | Clé vers la dimension Client | 8742
valeur_moyenne | varchar(100) | Dimension spatiale | D_SPATIALUNIT | valeur moyenne des mesures | Dupont Jean
id_code_pays | varchar(100) | Dimension population | D_POPULATION | code pays | fr
nom_pays | varchar(50) | Dimension population | D_POPULATION | pays de la population | France
id_pays | entier (FK) | Détail Ville | D_VILLE | Lien vers pays (snowflake) | 33
pays | varchar(50) | Dimension Client | D_PAYS | Pays du client | France
segment | varchar(50) | Dimension Client | D_CLIENT | Segment marché (Pro / Particulier) | Particulier
quantite_vendue | entier | Mesure (Fait) | F_VENTES | Nombre d’unités vendues | 12
montant_vente | décimal(10,2) | Mesure (Fait) | F_VENTES | Chiffre d’affaires (€) | 459.99

# Conception des structures de données 

Le shéma est disponible sur dbdiagram.io à l'adresse https://dbdiagram.io/d/6891c5f1dd90d178657aca6f

# Les sources de données

  les sources de données sont pour le moment les csv issues de nos travaux se trouvant sur le drive à l'adresse https://drive.google.com/drive/u/1/folders/1FpZoCprb9E7KKk6wogTnoyM7SlkZeqyi


# DataLake

  pour ce projet nous n'avons pas décidé d'utiliser un datalake, dans le futur nous en intègrerons un dans le cadre de de notre veille technique et technologique. A cet effet, l'ingestion, le nettoyage et la transformation se feront avec des scripts ETL python.

# DataWarehouse

  On utilisera DuckDb

# Outils de BI / visualisation
  on verra avec les datascientists

