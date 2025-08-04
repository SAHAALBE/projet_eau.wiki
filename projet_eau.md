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
id_vente | entier (PK) | Fait (clé) | F_VENTES | Identifiant unique de la vente | 102345
id_date | entier (FK) | Dimension Temps | D_TEMPS | Clé vers la dimension Temps | 20250101
jour | tinyint | Détail Dimension Temps | D_TEMPS | Jour du mois | 01
id_mois | entier (FK) | Détail Dimension Temps | D_TEMPS | Lien vers table Mois (snowflake) | 1
nom_mois | varchar(15) | Dimension Temps | D_MOIS | Nom du mois | Janvier
trimestre | tinyint | Dimension Temps | D_MOIS | Trimestre | 1
annee | smallint | Dimension Temps | D_ANNEE | Année | 2025
id_produit | entier (FK) | Dimension Produit | D_PRODUIT | Clé vers la dimension Produit | 125
nom_produit | varchar(100) | Détail Produit | D_PRODUIT | Nom du produit | Ordinateur X200
id_categorie | entier (FK) | Détail Produit | D_PRODUIT | Lien vers catégorie (snowflake) | 10
categorie | varchar(50) | Dimension Produit | D_CATEGORIE | Catégorie produit | Informatique
id_marque | entier (FK) | Détail Produit | D_PRODUIT | Lien vers marque (snowflake) | 5
marque | varchar(50) | Dimension Produit | D_MARQUE | Marque du produit | HP
id_client | entier (FK) | Dimension Client | D_CLIENT | Clé vers la dimension Client | 8742
nom_client | varchar(100) | Détail Client | D_CLIENT | Nom du client | Dupont Jean
id_ville | entier (FK) | Détail Client | D_CLIENT | Lien vers ville (snowflake) | 91
ville | varchar(50) | Dimension Client | D_VILLE | Ville du client | Paris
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

