# 📊 Analyse des comportements d’investissement avec KNIME

## 📝 Description du projet

Ce projet est une **analyse exploratoire** des comportements d’investissement des individus, réalisée à l’aide de **KNIME**, une plateforme no-code/low-code de traitement et visualisation de données.

Le jeu de données, obtenu depuis Kaggle, contient des informations sociodémographiques et comportementales liées aux choix d’investissement (Mutual Funds, Fixed Deposits, Equity Market, etc.).

---

## 🎯 Objectifs

- Identifier les **facteurs influençant** les choix d’investissement  
- Comprendre l’impact du **genre, de l’âge et des attentes de rendement**  
- Réaliser des **visualisations interactives**  
- Générer des **rapports automatisés** à partir des résultats  

---

## 🧩 Données utilisées

- 📁 **Source** : Kaggle  
- 🔢 **Format** : CSV  
- 📊 **Contenu** :
  - Données démographiques (âge, genre)
  - Types d’investissements choisis
  - Raisons et objectifs liés à l’investissement
  - Fréquences d’investissement, attentes de rendement, etc.

---

## 🛠️ Workflow KNIME

Le projet est structuré en plusieurs étapes :

### 1. Importation des données
- `Excel Reader` / `CSV Reader`

### 2. Nettoyage & préparation
- Uniformisation des valeurs (`String Manipulation`)
- Gestion des valeurs manquantes

### 3. Analyse descriptive
- Statistiques de base (`Statistics`, `GroupBy`)
- Agrégations par genre, produits, durée, etc.

### 4. Visualisations
- 📊 **Bar Chart** : répartition par genre
- 📦 **Box Plot** : distribution de l’âge
- 🥧 **Pie Chart** : préférences d’investissement
- 🔥 **Heatmap** : corrélations entre variables

### 5. Analyse croisée
- `Pivoting` : croisement **Objectifs ↔ Genre**, **Attentes ↔ Produits**
- `Interactive Table` pour exploration manuelle

### 6. Reporting
- `Data to Report`
- Création d’un rapport **PDF dynamique** via le **Report Designer**

---

## 📷 Visualisations incluses

| Type de graphique | Description |
|-------------------|-------------|
| Box Plot          | Distribution de l'âge |
| Pie Chart         | Proportion d'investisseurs par type de produit |
| Heatmap           | Corrélation entre attentes et produits |
| Bar Chart         | Répartition par genre ou durée d'investissement |

---

## 🧠 Insights clés

- Des **préférences différentes** selon le genre
- Une **corrélation forte** entre la durée et les objectifs d’investissement
- L'importance de la **sécurité et du rendement** dans le choix des produits


---

## 📐 Structure

![Structure](image/plan.png)

---

## 📦 Technologies utilisées

| Outil            | Rôle                                  |
|------------------|----------------------------------------|
| [KNIME](https://www.knime.com/) | Plateforme principale d'analyse |
| Kaggle           | Source du dataset                      |
| Report Designer  | Génération de rapports PDF             |


---

## 📄 Licence

Ce projet est sous licence [MIT](LICENSE) – libre d'utilisation et de modification.


---

## ⚙️ workflow
![workflow](image/workflow.png) 
---

## 🛠️ Architecture 

![architecture](image/architecture.png)
