# Projet Machine Learning — Prédiction du prix des maisons

Projet de **Licence en Génie Logiciel et Systèmes d'Information** (Faculté des Sciences de Monastir).

Comparaison de deux algorithmes de régression sur le dataset **California Housing** :

- **KNeighborsRegressor (KNN)**, avec `k = 5`
- **RandomForestRegressor**, avec 100 arbres

## Résultats

| Modèle | MAE (dollars) | RMSE (dollars) | R² |
|---|---:|---:|---:|
| KNN | 40 763,48 | 61 309,75 | 0,71 |
| **Random Forest** | **31 628,41** | **48 941,70** | **0,82** |

La forêt aléatoire est le meilleur modèle : elle capture mieux les relations non linéaires et les interactions entre le revenu et la localisation, et la moyenne de 100 arbres réduit le sur-apprentissage.

## Rapport en ligne

La version web du projet est publiée sur **GitHub Pages** :

**https://bfchoueib.github.io/projet-ml-prix-maisons/**

Le rapport PDF, le guide de soutenance et les figures sont accessibles depuis cette page.

## Contenu du dépôt

| Fichier | Description |
|---|---|
| `Projet_ML_Prix_Maisons.ipynb` | Notebook complet (6 étapes), déjà exécuté |
| `Rapport_Projet_ML_Prix_Maisons.pdf` | Rapport final (11 pages) |
| `Rapport_Projet_ML_Prix_Maisons.docx` | Rapport modifiable |
| `Guide_Soutenance_Projet_ML.pdf` | Guide de préparation à la soutenance (10 pages, 30 questions) |
| `Guide_Soutenance_Projet_ML.docx` | Guide modifiable |
| `requirements.txt` | Bibliothèques nécessaires |

## Dataset

Le dataset est chargé directement depuis une URL, sans téléchargement manuel :

```
https://raw.githubusercontent.com/ageron/handson-ml2/master/datasets/housing/housing.csv
```

- 20 640 lignes, 10 colonnes
- 9 variables explicatives, cible : `median_house_value`
- 207 valeurs manquantes dans `total_bedrooms`
- Prix plafonné à 500 001 dollars

## Lancer le notebook

Le notebook est prévu pour **Google Colab**. Toutes les bibliothèques utilisées y sont préinstallées.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BFChoueib/projet-ml-prix-maisons/blob/main/Projet_ML_Prix_Maisons.ipynb)

Sinon, en local :

```bash
pip install -r requirements.txt
jupyter notebook Projet_ML_Prix_Maisons.ipynb
```

## Méthodologie

1. Collecte des données depuis l'URL GitHub
2. Exploration : statistiques, valeurs manquantes, distributions, corrélations
3. Séparation 80 % / 20 % (`random_state=42`) et Pipeline de prétraitement
4. Création des modèles KNN et Random Forest
5. Entraînement sur le train et prédiction sur le test
6. Évaluation avec MAE, RMSE et R², graphiques et comparaison

Le prétraitement comprend l'imputation par la médiane, la normalisation (`StandardScaler`) et l'encodage one-hot de `ocean_proximity`. Il est ajusté uniquement sur le train pour éviter toute fuite de données.

## Auteur

**Choueib Ben Fraj** — Licence GLSI, Faculté des Sciences de Monastir
