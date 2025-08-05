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


  Dans le cadre de cette veille technologique les dictionnaires de données du modèle OLAP et OLTP seront mis en oeuvre


## Dictionnaire modèle OLTP

  le template ci - dessous servira de base pour le dictionnaire de données OLTP de cette veille

  
Table | Nom du champ | Type de données | Taille / Format | Obligatoire | Clé primaire | Clé étrangère | Description | Contraintes / Valeurs possibles | Exemple
-- | -- | -- | -- | -- | -- | -- | -- | -- | --
spatialUnits | spatialUnitIdentifier | INT | - | Oui | ✅ Oui | - | Identifiant unique de l'utilisateur | AUTO_INCREMENT, unique | 1
spatialUnits | countryCode | VARCHAR | 100 | Oui | ❌ Non | - | Nom de famille | - | Durand
spatialUnits | spatialUnitName | VARCHAR | 150 | Oui | ❌ Non | - | Adresse email de l'utilisateur | Unique, format email | durand@example.com
spatialUnits | waterBodyCategory | DATETIME | - | Oui | ❌ Non | - | Date de création du compte | Générée automatiquement | 2023-01-15 14:25:00
spatialUnits | eeaIndicator | INT | - | Oui | ✅ Oui | - | Identifiant unique du produit | AUTO_INCREMENT, unique | 101
spatialUnits | phenomenonTimeRefernceYear | VARCHAR | 255 | Oui | ❌ Non | - | Nom du produit | - | Clavier sans fil
spatialUnits | resultUom | DECIMAL | (10,2) | Oui | ❌ Non | - | Prix unitaire du produit | >= 0 | 49.99
spatialUnits | lat | INT | - | Oui | ❌ Non | - | Quantité disponible | >= 0 | 25
spatialUnits | lon | INT | - | Oui | ✅ Oui | - | Identifiant unique de la commande | AUTO_INCREMENT, unique | 5001
commandes | utilisateur_id | INT | - | Oui | ❌ Non | ✅ Réf. utilisateurs.id_utilisateur | Référence à l'utilisateur | Doit exister dans utilisateurs | 1
commandes | produit_id | INT | - | Oui | ❌ Non | ✅ Réf. produits.id_produit | Référence au produit | Doit exister dans produits | 101
commandes | quantité | INT | - | Oui | ❌ Non | - | Nombre d’exemplaires commandés | >= 1 | 2
commandes | date_commande | DATETIME | - | Oui | ❌ Non | - | Date de la commande | Générée automatiquement | 2024-07-25 09:10:00

## Dictionnaire modèle OLAP

   Le template suivant servira de modèle pour le dictionnaire de données OLAP de cette veille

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

  Les présents modèles conceptuels suivent les formalismes EAR (Entité-Association-Relation) et les formalismes décisionnels

## Modèle conceptuel de données (MCD)
  
 

## Schéma en étoile / flocon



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

