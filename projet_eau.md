wiki concernant le projet de veille technolique data sur la corrélation entre la qualité des eaux des 27 états membres de l'union européenne et des facteurs que nous avons jugés et jugerons pertinent.

# Sch&ma d'utilisation de github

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

  pour le moment un simple fichier suffira, plustard utilisation d'Apache Atlas

# Modèle conceptuel de données (MCD)
  
  Le présent modèle conceptuel de données suit le formalisme EAR (Entité-Association-Relation)

# Les sources de données

  les sources de données sont les csv issues de nos travaux se trouvant sur le drive à l'adresse https://drive.google.com/drive/u/1/folders/1FpZoCprb9E7KKk6wogTnoyM7SlkZeqyi

# DataLake

  pour ce projet nous n'avons pas décidé d'utiliser un datalake, dans le futur nous en intègrerons un dans le cadre de de notre veille technique et technologique. A cet effet, l'ingestion, le nettoyage et la transformation se ferront avec des scripts ETL python.

# DataWarehouse

  On utilisera DuckDb

# Outils de BI / visualisation
  on verra avec les datascientists

