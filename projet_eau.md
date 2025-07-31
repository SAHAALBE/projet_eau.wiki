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

  pour le moment un simple fichier suffira, plustard utilisation d'Apache Atlas. Le template ci-dessous est à titre indicatif
  
Table | Nom du champ | Type de données | Taille / Format | Obligatoire | Clé primaire | Clé étrangère | Description | Contraintes / Valeurs possibles | Exemple
-- | -- | -- | -- | -- | -- | -- | -- | -- | --
utilisateurs | id_utilisateur | INT | - | Oui | ✅ Oui | - | Identifiant unique de l'utilisateur | AUTO_INCREMENT, unique | 1
utilisateurs | nom | VARCHAR | 100 | Oui | ❌ Non | - | Nom de famille | - | Durand
utilisateurs | email | VARCHAR | 150 | Oui | ❌ Non | - | Adresse email de l'utilisateur | Unique, format email | durand@example.com
utilisateurs | date_creation | DATETIME | - | Oui | ❌ Non | - | Date de création du compte | Générée automatiquement | 2023-01-15 14:25:00
produits | id_produit | INT | - | Oui | ✅ Oui | - | Identifiant unique du produit | AUTO_INCREMENT, unique | 101
produits | nom_produit | VARCHAR | 255 | Oui | ❌ Non | - | Nom du produit | - | Clavier sans fil
produits | prix | DECIMAL | (10,2) | Oui | ❌ Non | - | Prix unitaire du produit | >= 0 | 49.99
produits | stock | INT | - | Oui | ❌ Non | - | Quantité disponible | >= 0 | 25
commandes | id_commande | INT | - | Oui | ✅ Oui | - | Identifiant unique de la commande | AUTO_INCREMENT, unique | 5001
commandes | utilisateur_id | INT | - | Oui | ❌ Non | ✅ Réf. utilisateurs.id_utilisateur | Référence à l'utilisateur | Doit exister dans utilisateurs | 1
commandes | produit_id | INT | - | Oui | ❌ Non | ✅ Réf. produits.id_produit | Référence au produit | Doit exister dans produits | 101
commandes | quantité | INT | - | Oui | ❌ Non | - | Nombre d’exemplaires commandés | >= 1 | 2
commandes | date_commande | DATETIME | - | Oui | ❌ Non | - | Date de la commande | Générée automatiquement | 2024-07-25 09:10:00

# Modèle conceptuel de données (MCD)
  
  Le présent modèle conceptuel de données suit le formalisme EAR (Entité-Association-Relation)

# Schéma en étoile / flocon

  Le présent modèle conceptuel de données suit le formalisme d'un schéma en étoile / flocon avec des tables de dimensions et de faits

# Les sources de données

  les sources de données sont pour le moment les csv issues de nos travaux se trouvant sur le drive à l'adresse https://drive.google.com/drive/u/1/folders/1FpZoCprb9E7KKk6wogTnoyM7SlkZeqyi

# Base de données

  on utilisera PostGreSQl

# DataLake

  pour ce projet nous n'avons pas décidé d'utiliser un datalake, dans le futur nous en intègrerons un dans le cadre de de notre veille technique et technologique. A cet effet, l'ingestion, le nettoyage et la transformation se ferront avec des scripts ETL python.

# DataWarehouse

  On utilisera DuckDb

# Outils de BI / visualisation
  on verra avec les datascientists

