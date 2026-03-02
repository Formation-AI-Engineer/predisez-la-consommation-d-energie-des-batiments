# Présentation -- Anticipez les besoins en consommation de bâtiments

---

## Slide 1 : Page de titre

**Anticipez les besoins en consommation énergétique de bâtiments**

Projet 3 -- Data Scientist

Lamine CAMARA

---

## Slide 2 : Le défi de Seattle

**Le problème** : la ville de Seattle doit attendre les relevés annuels pour connaître la consommation énergétique de ses bâtiments non résidentiels. Ce délai empêche toute action proactive de réduction de la consommation.

**La question** : peut-on prédire la consommation d'un bâtiment uniquement à partir de ses caractéristiques structurelles, sans mesure directe ?

**Les données disponibles** : dataset "2016 Building Energy Benchmarking" -- 3 376 bâtiments, 46 colonnes (caractéristiques structurelles, usages, consommations, émissions).

**Deux variables cibles complémentaires** :
- `SiteEnergyUse(kBtu)` -- consommation totale brute (volume)
- `SiteEUI(kBtu/sf)` -- intensité énergétique par pied carré (efficacité)

`TotalGHGEmissions` a été écartée : corrélation de 0.86 avec `SiteEnergyUse`, c'est une transformation linéaire de la consommation via des facteurs d'émission constants (EPA). Prédire les émissions revient à prédire la consommation avec un changement d'unité.

---

## Slide 3 : Des données brutes aux données exploitables

De 3 376 bâtiments initiaux :

- Exclusion des bâtiments résidentiels (hors périmètre) : -1 708
- Exclusion des non-conformes et lignes incomplètes : -140
- Suppression des outliers extrêmes (méthode IQR sur la cible)

Dataset final : **1 359 lignes** (cible `SiteEnergyUse`) / **1 382 lignes** (cible `SiteEUI` -- seuils IQR différents car distribution différente)

**Colonnes supprimées** : 30 colonnes retirées (identifiants, constantes, valeurs manquantes massives, colonnes causant du data leakage : composantes directes de la consommation comme Electricity, NaturalGas, GHGEmissions). Pour le notebook SiteEUI, `SiteEnergyUse(kBtu)` est aussi supprimée (leakage : EUI = SiteEnergyUse / Surface).

**Valeurs manquantes** : `ENERGYSTARScore` (~36% manquant). L'absence n'est **pas aléatoire** (MNAR) : certains types (Restaurant, Laboratory, Self-Storage, University) ont 100% de valeurs manquantes car non éligibles au programme ENERGY STAR. Traitement : création d'un indicateur binaire `ESTAR_missing` avant imputation par la médiane, pour que le modèle distingue un score réel d'un score imputé.

---

## Slide 4 : Ce que nous apprend l'exploration des données

**Distribution asymétrique** : la majorité des bâtiments consomment moins de 5M kBtu, mais quelques bâtiments dépassent les 15M kBtu. La distribution de l'EUI est beaucoup moins asymétrique (skewness 3.7 vs 17.5), quasi gaussienne après transformation log.

**Le type de bâtiment a un fort impact** -- mais le classement dépend de la cible :
- En **consommation totale** : les Large Office dominent (médiane 13.2M kBtu) -- effet taille
- En **intensité énergétique (EUI)** : les Hotel dominent (médiane 78 kBtu/sf), les Warehouse sont les plus sobres (27 kBtu/sf) -- effet usage

**Surface totale vs cible** -- le contraste fondamental :
- Corrélation avec `SiteEnergyUse` : r = **0.65** (la surface domine)
- Corrélation avec `SiteEUI` : r = **0.03** (la surface n'influence plus)

L'EUI neutralise l'effet taille et force le modèle à capturer les vrais facteurs d'efficacité énergétique.

**Multicolinéarité détectée** : `PropertyGFATotal`, `PropertyGFABuilding(s)` et `LargestPropertyUseTypeGFA` corrélées entre elles (r = 0.89 à 0.93) -- redondance traitée en feature engineering.

---

## Slide 5 : Feature Engineering -- enrichir les données

4 nouvelles features créées (1 supprimée ensuite) :

| Feature | Calcul | r avec SiteEnergyUse | r avec SiteEUI |
|---|---|---|---|
| BuildingAge | 2016 - YearBuilt | -0.24 | -0.12 |
| AvgFloorArea | Surface / Nb étages | 0.27 | -0.005 |
| ParkingRatio | Surface parking / Surface totale | 0.29 | 0.18 |
| DominantUseRatio | Surface usage dominant / Surface totale | -0.07 (supprimée) | -0.16 (supprimée) |

Les corrélations avec l'EUI sont plus faibles : la prédiction de l'intensité énergétique repose davantage sur le type d'usage (variable catégorielle) que sur des métriques numériques continues.

---

## Slide 6 : Préparation des features pour la modélisation

**Suppression des redondances** : 8 colonnes supprimées (features corrélées entre elles ou remplacées par le feature engineering).

**Gestion de `ENERGYSTARScore`** : indicateur `ESTAR_missing` (0/1) créé avant imputation par la médiane. Sans cet indicateur, la corrélation avec l'EUI est diluée de -0.33 à -0.22 (perte de 32%).

**Encodage des variables catégorielles** (`PrimaryPropertyType` : 21 catégories, `Neighborhood` : 19 catégories) :

| Méthode | Colonnes résultantes | Avantage |
|---|---|---|
| OneHotEncoder (drop="first") | ~49 | Pas de biais ordinal |
| TargetEncoder | ~13 | Compact, risque d'overfitting |

**Scaling** : comparaison StandardScaler vs RobustScaler. Le scaler avec le meilleur R2 moyen sur LinearRegression et SVR est retenu.

---

## Slide 7 : Hypothèses et cadre de modélisation

**Hypothèses posées** :

- Les caractéristiques structurelles d'un bâtiment (surface, type, âge, localisation) suffisent à expliquer une part significative de sa consommation.
- Les observations sont indépendantes (pas d'effet de voisinage).
- Pour la régression linéaire : relation linéaire entre features et cible, homoscédasticité des résidus.
- Les colonnes liées directement à la consommation ou à l'EUI ont été exclues pour éviter le data leakage.

**Protocole d'évaluation** (identique pour les deux cibles) :

- Split train/test : 80% / 20%
- Validation croisée à 5 folds sur le train set
- Métriques : R2 (variance expliquée), MAE (erreur moyenne absolue), RMSE

---

## Slide 8 : Comparaison des modèles -- SiteEnergyUse (consommation totale)

5 modèles testés dans les mêmes conditions (mêmes données, mêmes métriques, CV 5-folds) :

| Modèle | R2 CV (moy +/- std) | MAE Test (kBtu) | Observation |
|---|---|---|---|
| DummyRegressor (baseline) | -0.006 +/- 0.007 | 2 959 032 | Prédit toujours la moyenne |
| LinearRegression | 0.583 +/- 0.063 | 1 588 443 | Bon ratio performance/simplicité |
| SVR | -0.159 +/- 0.044 | 2 782 947 | Pire que la baseline |
| **RandomForest** | **0.619 +/- 0.055** | **1 526 090** | **Meilleur R2 CV et MAE** |
| KernelRidge | 0.557 +/- 0.053 | 1 717 907 | Bon R2, inférieur au RF avant optimisation |

**En clair** : le RandomForest se trompe en moyenne de +/-1.53M kBtu, contre +/-2.96M kBtu pour un modèle naïf -- amélioration de 48%.

---

## Slide 9 : Comparaison des modèles -- SiteEUI (intensité énergétique)

| Modèle | R2 Test | R2 CV (moy +/- std) | Overfitting (écart Train-Test) |
|---|---|---|---|
| DummyRegressor (baseline) | -0.004 | -0.008 +/- 0.005 | -- |
| LinearRegression | 0.309 | 0.357 +/- 0.043 | 0.146 |
| SVR | 0.154 | 0.162 +/- 0.038 | 0.042 |
| RandomForest | 0.280 | 0.339 +/- 0.062 | **0.628** (surapprend) |
| KernelRidge | 0.244 | 0.293 +/- 0.064 | 0.158 |

**L'EUI est beaucoup plus difficile à prédire** (R2 max environ 0.31 vs 0.63 pour SiteEnergyUse). En neutralisant l'effet taille, on supprime le prédicteur dominant. Les facteurs restants (type, âge, score ENERGY STAR) expliquent l'intensité de manière plus diffuse. Les facteurs opérationnels (isolation, CVC, occupation) ne sont pas dans le dataset.

**RandomForest surapprend massivement** sur l'EUI (R2 Train = 0.91 vs Test = 0.28).

---

## Slide 10 : Optimisation des modèles

### SiteEnergyUse -- GridSearchCV sur RandomForest et KernelRidge

**RandomForest -- Hyperparamètres testés** (432 combinaisons, CV 5-folds) :

| Hyperparamètre | Valeurs testées | Meilleure valeur |
|---|---|---|
| `n_estimators` | 100, 200, 300 | 300 |
| `max_depth` | 5, 7, 10, 15 | 7 |
| `min_samples_leaf` | 5, 10, 15, 20 | 5 |
| `min_samples_split` | 5, 10, 15 | 5 |
| `max_features` | sqrt, 0.5, 0.7 | 0.7 |

**KernelRidge -- Hyperparamètres testés** (32 combinaisons, CV 5-folds) :

| Hyperparamètre | Valeurs testées | Meilleure valeur |
|---|---|---|
| `kernel` | rbf | rbf |
| `alpha` | 0.01, 0.1, 1, 10 | 0.01 |
| `gamma` | 0.001, 0.01, 0.1, 1 | 0.001 |

**Comparaison après optimisation** :

| Modèle optimisé | R2 Test | R2 CV | Écart Train-Test |
|---|---|---|---|
| RandomForest | 0.577 | 0.619 | 0.176 |
| **KernelRidge** | **0.630** | **0.633** | **0.131** |

**Modèle retenu : KernelRidge** (R2 Test = 0.63, écart Train-Test = 0.13). La régularisation du KernelRidge (kernel RBF) donne une meilleure généralisation que le RandomForest, dont le R2 Test chute de 0.61 (non optimisé) à 0.58 (optimisé avec contraintes de régularisation).

### SiteEUI -- Même constat : KernelRidge retenu

| Modèle optimisé | R2 Test | Écart Train-Test |
|---|---|---|
| RandomForest | 0.262 | 0.304 (surapprend encore) |
| **KernelRidge** | **0.309** | **0.134** (bonne généralisation) |

**KernelRidge domine sur les deux cibles.** Sa régularisation lisse les relations complexes et limite le surapprentissage, que la cible soit dominée par la taille (SiteEnergyUse) ou par l'usage (SiteEUI).

---

## Slide 11 : Quels facteurs pèsent le plus ? -- La hiérarchie s'inverse

### SiteEnergyUse (consommation totale)

*Feature importances calculées sur le RandomForest optimisé (utilisé pour l'interprétabilité grâce à ses feature importances natives).*

| Facteur | Importance (MDI) | Importance (permutation) |
|---|---|---|
| **Surface totale** (PropertyGFATotal) | 0.57 | 0.73 |
| Type : Supermarché | 0.12 | 0.16 |
| Nombre d'étages | 0.08 | 0.02 |
| Score ENERGY STAR | 0.04 | 0.05 |

La **surface** domine largement : un bâtiment plus grand consomme plus.

### SiteEUI (intensité énergétique)

| Facteur | Importance (MDI) | Importance (permutation) |
|---|---|---|
| **Score ENERGY STAR** | 0.30 | **0.32** |
| Type : Warehouse | 0.10 | 0.13 |
| Surface totale | 0.11 | 0.03 |
| BuildingAge | 0.06 | 0.02 |

Le **score ENERGY STAR** domine : c'est le meilleur indicateur d'efficacité. Le **type d'usage** (Warehouse, Self-Storage, Worship Facility) est le 2e facteur -- l'activité du bâtiment détermine son intensité énergétique.

**L'analyse SHAP confirme** : un score ENERGY STAR de 1 (très bas) pousse la prédiction de +31 kBtu/sf. Un bâtiment de type Warehouse fait chuter la prédiction de -25 kBtu/sf.

---

## Slide 12 : Deux modèles, deux lectures complémentaires

| Dimension | SiteEnergyUse (volume) | SiteEUI (efficacité) |
|---|---|---|
| **Question** | Combien consomme ce bâtiment ? | Ce bâtiment est-il efficient ? |
| **R2 Test** | **0.63** | **0.31** |
| **Meilleur modèle** | KernelRidge | KernelRidge |
| **1er prédicteur** | Surface (r=0.65) | Score ENERGY STAR (r=-0.45) |
| **Usage principal** | Dimensionnement, planification | Diagnostic, priorisation des rénovations |

**KernelRidge domine sur les deux cibles** : sa régularisation (kernel RBF) lisse les relations et limite le surapprentissage, ce qui donne une meilleure généralisation que le RandomForest dans les deux cas.

**Pourquoi l'EUI est plus difficile à prédire** : en neutralisant la surface, on expose les facteurs opérationnels (isolation, CVC, comportement des occupants) qui ne sont pas dans le dataset. Un R2 de 0.30 reste significatif : le modèle capture ce qui est prédictible à partir des caractéristiques structurelles.

---

## Slide 13 : Ce que les modèles apportent à Seattle

**3 leviers d'action concrets** :
1. **Prioriser les grands bâtiments** pour les audits -- la surface est le 1er facteur de consommation totale.
2. **Cibler les types intrinsèquement énergivores** (restaurants, supermarchés, hôtels) pour des programmes de réduction -- l'EUI révèle les bâtiments inefficaces indépendamment de leur taille.
3. **Utiliser le score ENERGY STAR** comme signal d'alerte -- c'est le prédicteur dominant de l'intensité énergétique.

**Limites** :
- 37% de la consommation et 69% de l'EUI restent inexpliquées (facteurs opérationnels absents du dataset).
- `ENERGYSTARScore` (36% manquant, MNAR) : l'indicateur `ESTAR_missing` atténue le biais mais ne l'élimine pas.
- Données limitées à Seattle, année 2016.

**Pistes d'amélioration** :
- Enrichir avec des données extérieures (météo, isolation, année de rénovation).
- Tester des modèles plus puissants (GradientBoosting, XGBoost).
- Appliquer une transformation log sur la cible pour mieux capturer la distribution asymétrique.
