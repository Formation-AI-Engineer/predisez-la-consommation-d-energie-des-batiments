# Diagnostic — Retours du mentor (Projet 3)

## Contexte

Retours recus du mentor apres soumission du notebook `CAMARA_Lamine_3_notebooks_022026.ipynb`.
Le notebook couvre l'analyse exploratoire et la modelisation de la consommation energetique des batiments de Seattle (dataset 2016 Building Energy Benchmarking).

---

## 1. KernelRidge

**Constat** : Le notebook teste 4 modeles (DummyRegressor, LinearRegression, SVR, RandomForest) mais pas KernelRidge.

**Action** : Ajouter `KernelRidgeRegressor` a la comparaison des modeles. Ce modele combine regression Ridge (regularisation L2) et noyaux (kernel trick), ce qui lui permet de capturer des relations non-lineaires tout en controlant l'overfitting.

**Implementation** :
- Importer `from sklearn.kernel_ridge import KernelRidge`
- L'ajouter au dictionnaire `models` avec les donnees scalees (sensible a l'echelle comme SVR)
- Tester avec `kernel="rbf"` et `alpha=1.0` en configuration par defaut

---

## 2. Sur-apprentissage (Overfitting)

**Constat** : Le RandomForest presente un ecart important entre Train et Test :
- Avant optimisation : R2 Train = 0.95, R2 Test = 0.61 (ecart = 0.34)
- Apres GridSearch : R2 Train = 0.85, R2 Test = 0.59 (ecart = 0.25)

L'ecart reste trop important meme apres la GridSearch. Le modele memorise encore trop les donnees d'entrainement.

**Actions** :
- Tester des valeurs de `max_depth` plus basses (5, 7, 10)
- Augmenter `min_samples_leaf` (5, 10, 15, 20)
- Ajouter `max_features` ("sqrt", 0.5, 0.7) pour limiter les features par split
- Ajouter `min_samples_split` (5, 10, 15)
- Objectif : reduire l'ecart Train/Test a < 0.15 tout en maintenant un R2 Test correct

---

## 3. Revoir les optimisations

**Constat** : La GridSearch actuelle est trop restreinte :
- Seulement 3 hyperparametres (n_estimators, max_depth, min_samples_leaf)
- 27 combinaisons (3x3x3)
- Le R2 Test a baisse apres optimisation (0.606 -> 0.592)

**Actions** :
- Elargir la grille avec `max_features` et `min_samples_split`
- Utiliser `RandomizedSearchCV` si la grille devient trop grande
- Egalement optimiser KernelRidge (alpha, gamma, kernel)
- Verifier que l'optimisation ameliore effectivement le R2 Test (ou au minimum le R2 CV)

---

## 4. Analyse SHAP (locale et globale)

**Constat** : Le notebook inclut Feature Importance native et Permutation Importance, mais pas d'analyse SHAP. Le mentor demande explicitement SHAP pour l'interpretabilite.

**Actions** :

### Analyse globale (SHAP Summary Plot)
- Calculer les SHAP values avec `shap.TreeExplainer` (adapte aux modeles RandomForest)
- Tracer un `summary_plot` (bee swarm plot) montrant l'impact de chaque feature sur les predictions
- Tracer un `summary_plot(plot_type="bar")` pour l'importance globale

### Analyse locale (SHAP Waterfall / Force Plot)
- Selectionner 2-3 exemples individuels (prediction haute, basse, et mediane)
- Tracer un `waterfall_plot` pour chaque exemple montrant la contribution de chaque feature
- Interpreter les differences entre ces cas individuels

---

## 5. 2eme variable cible (TotalGHGEmissions)

**Constat** : Seule `SiteEnergyUse(kBtu)` est modelisee. Le mentor demande une 2eme variable cible. `TotalGHGEmissions` est le candidat naturel (mentionne dans le notebook comme alternative).

**Actions** :
- Creer une nouvelle section "Modelisation — TotalGHGEmissions"
- Reprendre le meme pipeline : split, scaling, comparaison des modeles, optimisation
- Attention : supprimer `SiteEnergyUse(kBtu)` des features (sinon data leakage car les deux sont tres correlees)
- Supprimer aussi `SiteEnergyUseWN(kBtu)`, `GHGEmissionsIntensity` et autres colonnes derivees si presentes
- Comparer les resultats avec la 1ere cible

---

## Resume des modifications a apporter au notebook

| # | Action | Localisation |
|---|--------|-------------|
| 1 | Ajouter `KernelRidge` import | Cell imports (42) |
| 2 | Ajouter `KernelRidge` dans la comparaison | Cell models (60) |
| 3 | Elargir la GridSearch (+ hyperparametres, + valeurs) | Cell GridSearch (65) |
| 4 | Reduire l'overfitting (regularisation plus agressive) | Cell GridSearch (65) |
| 5 | Ajouter analyse SHAP globale (summary_plot) | Nouvelle section apres cell 70 |
| 6 | Ajouter analyse SHAP locale (waterfall_plot) | Nouvelle section apres cell 70 |
| 7 | Ajouter modelisation avec TotalGHGEmissions | Nouvelle section en fin de notebook |
