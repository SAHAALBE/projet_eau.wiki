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

  les types, les structures et les liaisons données sont disponibles sur dbdiagram.io à l'adresse https://dbdiagram.io/d/6891c5f1dd90d178657aca6f 

# Conception des structures de données 

Le schéma est disponible sur dbdiagram.io à l'adresse https://dbdiagram.io/d/6891c5f1dd90d178657aca6f

# Les sources de données

  les sources de données sont pour le moment les csv issues de nos travaux se trouvant sur le drive à l'adresse https://drive.google.com/drive/u/1/folders/1FpZoCprb9E7KKk6wogTnoyM7SlkZeqyi


# DataLake

  pour ce projet nous n'avons pas décidé d'utiliser Google drive comme un datalake, dans le futur nous en intègrerons un plus approprié. 

# l'ingestion, le nettoyage et la transformation

L'ingestion, le nettoyage et la transformation se feront avec des scripts ETL python.

# DataWarehouse

  On utilisera DuckDb

# Outils de BI / visualisation
  on verra avec les datascientists

