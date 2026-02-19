# Fiche : Analyse Exploratoire des Données (EDA)

L'EDA est une étape **fondamentale** avant toute modélisation.
Son but : **comprendre les données** avant de les utiliser.

---

## 1. Comprendre la structure du dataset

| Méthode | Description |
|---|---|
| `df.shape` | Nombre de lignes et colonnes |
| `df.dtypes` | Type de chaque colonne |
| `df.info()` | Résumé complet : types, valeurs non-nulles, mémoire |
| `df.head()` | Aperçu des premières lignes |
| `df.sample()` | Aperçu de lignes aléatoires |

### Focus sur `df.info()`

Affiche pour chaque colonne :
- Son nom
- Le nombre de valeurs **non-nulles** (utile pour repérer les données manquantes)
- Le **dtype** (`int64`, `float64`, `object`, `datetime64`...)
- L'utilisation mémoire du DataFrame

C'est généralement l'une des premières méthodes appelées après chargement d'un dataset.

---

## 2. Statistiques descriptives

| Méthode | Description |
|---|---|
| `df.describe()` | Moyenne, écart-type, min, max, quartiles |
| `df['col'].value_counts()` | Distribution d'une variable catégorielle |
| `df.nunique()` | Nombre de valeurs uniques par colonne |

---

## 3. Gestion des données manquantes

| Méthode | Description |
|---|---|
| `df.isnull().sum()` | Nombre de valeurs manquantes par colonne |
| `df.isnull().mean() * 100` | Pourcentage de valeurs manquantes |

### Stratégies de traitement

- **Suppression** : supprimer les lignes ou colonnes avec trop de valeurs manquantes
- **Imputation** : remplacer par la moyenne, la médiane ou le mode
- **Imputation avancée** : KNN Imputer, interpolation...

---

## 4. Détection des outliers (valeurs aberrantes)

### Méthodes de détection

- **Boxplots** : visualisation des quartiles et valeurs extrêmes
- **Z-score** : valeurs au-delà de 3 écarts-types
- **IQR (Interquartile Range)** : valeurs en dehors de [Q1 - 1.5*IQR, Q3 + 1.5*IQR]

### Stratégies de traitement

- Les conserver si elles sont légitimes
- Les supprimer si elles sont des erreurs
- Les transformer (winsorization, log...)

---

## 5. Visualisations

| Type | Objectif | Outils |
|---|---|---|
| Histogrammes / KDE | Distribution d'une variable numérique | `plt.hist()`, `sns.histplot()` |
| Boxplots | Dispersion et outliers | `sns.boxplot()` |
| Scatter plots | Relation entre 2 variables numériques | `plt.scatter()`, `sns.scatterplot()` |
| Pairplot | Relations entre toutes les variables numériques | `sns.pairplot()` |
| Heatmap | Matrice de corrélation | `sns.heatmap()` |
| Bar plots | Distribution de variables catégorielles | `sns.countplot()`, `sns.barplot()` |

---

## 6. Relations et corrélations

| Méthode | Description |
|---|---|
| `df.corr()` | Matrice de corrélation (Pearson par défaut) |
| `sns.heatmap(df.corr(), annot=True)` | Visualisation de la matrice |

### Points clés

- Identifier les variables les plus liées à la **variable cible**
- Repérer la **multicolinéarité** (variables trop corrélées entre elles, > 0.9)
- Corrélation ne signifie pas causalité

---

## 7. Feature engineering (premières pistes)

- **Transformer** des variables : log, racine carrée, normalisation
- **Encoder** les variables catégorielles : Label Encoding, One-Hot Encoding
- **Créer** de nouvelles features à partir des existantes
- **Supprimer** les variables inutiles ou redondantes

---

## Résumé du workflow EDA

```
Chargement des données
        |
        v
Structure (shape, info, dtypes)
        |
        v
Statistiques descriptives (describe)
        |
        v
Données manquantes (isnull)
        |
        v
Outliers (boxplot, IQR)
        |
        v
Visualisations (distributions, relations)
        |
        v
Corrélations (heatmap)
        |
        v
Feature engineering
        |
        v
Prêt pour la modélisation
```
