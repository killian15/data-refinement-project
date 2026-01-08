# Data Refinement Project – Cafe Sales

## 📌 Contexte
Ce projet a été réalisé dans le cadre du module **Data Refinement**.  
L’objectif est de transformer un **dataset brut et volontairement dégradé** en une **donnée exploitable**, fiable et cohérente, prête pour l’analyse et la prise de décision.

Le dataset utilisé contient des données transactionnelles simulant les ventes d’un café, avec des erreurs typiques rencontrées dans des données réelles.

---

## 📊 Dataset
- **Nom** : Cafe Sales – Dirty Data for Cleaning Training  
- **Format** : CSV  
- **Nombre de lignes initial** : 10 000  
- **Nombre de colonnes** : 8  
- **Source** : Kaggle  

Le dataset contient volontairement :
- des valeurs manquantes
- des valeurs invalides (`ERROR`, `UNKNOWN`)
- des formats incohérents
- des incohérences métier

---

## 🗂️ Structure du projet

data-refinement-project/
│
├── data/
│ ├── raw/ # Données brutes
│ └── processed/ # Données nettoyées et finales
│
├── notebooks/
│ ├── 01_exploration.ipynb
│ ├── 02_cleaning.ipynb
│ └── 03_transformation.ipynb
│
├── reports/
│ └── rapport.pdf
│
├── README.md
└── requirements.txt


---

## 🔍 Démarche suivie

### 1️⃣ Exploration
- Analyse de la structure du dataset
- Identification des valeurs manquantes et invalides
- Analyse des types de données
- Vérification des doublons

Notebook : `01_exploration.ipynb`

---

### 2️⃣ Nettoyage
- Conversion des colonnes numériques
- Conversion des dates
- Gestion des valeurs invalides et manquantes
- Suppression des lignes incohérentes
- Vérification de la qualité finale

Notebook : `02_cleaning.ipynb`

---

### 3️⃣ Transformation
- Standardisation des variables catégorielles
- Création de variables temporelles
- Recalcul et correction du montant total des transactions
- Validation de la cohérence métier

Notebook : `03_transformation.ipynb`

---

## 📈 Résultat final
- Dataset final propre et cohérent
- Types de données adaptés à l’analyse
- Incohérences corrigées
- Données prêtes pour visualisation et prise de décision

Fichier final :
