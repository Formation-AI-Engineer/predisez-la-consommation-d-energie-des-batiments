# Présentation — Anticipez les besoins en consommation de bâtiments

---

## Slide 1 : Page de titre

**Anticipez les besoins en consommation énergétique de bâtiments**

Projet 3 — Data Scientist

Lamine CAMARA

---

## Slide 2 : Le défi de Seattle

**Le problème** : la ville de Seattle doit attendre les relevés annuels pour connaître la consommation énergétique de ses bâtiments non résidentiels. Ce délai empêche toute action proactive de réduction de la consommation.

**La question** : peut-on prédire la consommation d'un bâtiment uniquement à partir de ses caractéristiques structurelles, sans mesure directe ?

**Les données disponibles** : dataset "2016 Building Energy Benchmarking" — 3 376 bâtiments, 46 colonnes (caractéristiques structurelles, usages, consommations, émissions).

**Variable cible** : `SiteEnergyUse(kBtu)` — consommation énergétique totale du site en kBtu.

---

## Slide 3 : Des données brutes aux données exploitables

De 3 376 bâtiments initiaux, nous en conservons **1 359** après filtrage :

- Exclusion des bâtiments résidentiels (hors périmètre) : -1 708
- Exclusion des non-conformes et lignes incomplètes : -140
- Suppression des outliers extrêmes (méthode IQR) : -169

**Colonnes supprimées** : 30 colonnes retirées (identifiants, constantes, valeurs manquantes massives, colonnes causant du data leakage : composantes directes de la consommation comme Electricity, NaturalGas, GHGEmissions).

**Valeurs manquantes** : `ENERGYSTARScore` (~36% manquant) imputé par la médiane (71.0).

---

## Slide 4 : Ce que nous apprend l'exploration des données

![Distribution de la consommation énergétique](../outputs/01_distribution_consommation.png)

**Distribution asymétrique** : la majorité des bâtiments consomment moins de 5M kBtu, mais quelques bâtiments dépassent les 15M kBtu.

![Consommation selon le type de bâtiment](../outputs/02_consommation_par_type.png)

**Le type de bâtiment a un fort impact** : les Large Office ont la médiane la plus élevée, les Worship Facility la plus basse. La consommation varie de 1M à 13M kBtu selon le type.

![Surface totale vs Consommation](../outputs/03_surface_vs_consommation.png)

**La surface totale est le facteur le plus corrélé** avec la consommation (r = 0.65) : plus un bâtiment est grand, plus il consomme.

**Multicolinéarité détectée** : `PropertyGFATotal`, `PropertyGFABuilding(s)` et `LargestPropertyUseTypeGFA` sont corrélées entre elles (r = 0.89 à 0.93) — redondance à traiter avant la modélisation.

---

## Slide 5 : Feature Engineering — enrichir les données

3 nouvelles features créées, regroupées par catégorie :

| Catégorie | Feature | Exemple de calcul | Corrélation avec la cible |
|---|---|---|---|
| **Temporalité** | BuildingAge | 2016 - YearBuilt | r = -0.24 |
| **Structure** | AvgFloorArea | Surface totale / Nb étages | r = 0.27 |
| **Structure** | ParkingRatio | Surface parking / Surface totale | r = 0.29 |

Une 4e feature (`DominantUseRatio`) a été testée puis supprimée car non prédictive (r = -0.07).

---

## Slide 6 : Préparation des features pour la modélisation

**Suppression des redondances** : 8 colonnes supprimées (features corrélées entre elles ou remplacées par le feature engineering). Dataset final : **12 features + 1 cible**.

**Encodage des variables catégorielles** (`PrimaryPropertyType` : 21 catégories, `Neighborhood` : 19 catégories) :

| Méthode | Colonnes résultantes | R² (LinearRegression) |
|---|---|---|
| OneHotEncoder (drop="first") | 48 | 0.42 |
| TargetEncoder | 12 | 0.42 |

TargetEncoder retenu : même performance, modèle plus compact.

**Scaling** : StandardScaler appliqué pour les modèles sensibles aux échelles (LinearRegression, SVR).

---

## Slide 7 : Hypothèses et cadre de modélisation

**Hypothèses posées** :

- Les caractéristiques structurelles d'un bâtiment (surface, type, âge, localisation) suffisent à expliquer une part significative de sa consommation énergétique.
- Les observations sont indépendantes les unes des autres (pas d'effet de voisinage entre bâtiments).
- Pour la régression linéaire : relation linéaire entre les features et la cible, homoscédasticité des résidus.
- Les colonnes liées directement à la consommation (Electricity, NaturalGas, GHGEmissions) ont été exclues pour éviter le data leakage.

**Protocole d'évaluation** :

- Split train/test : 80% / 20% (stratification non applicable en régression).
- Validation croisée à 5 folds sur le train set pour estimer la performance de généralisation et réduire la variance de l'estimation.
- Métriques : R² (part de variance expliquée) et MAE (erreur moyenne en valeur absolue, interprétable en kBtu).

---

## Slide 8 : Quel modèle choisir ?

4 modèles testés dans les mêmes conditions (mêmes données, mêmes métriques, CV 5-folds) :

| Modèle | R² CV (moy ± std) | MAE Test (kBtu) | Interprétation |
|---|---|---|---|
| DummyRegressor (baseline) | -0.006 ± 0.007 | 2 959 032 | Prédit toujours la moyenne |
| LinearRegression | 0.579 ± 0.062 | 1 597 221 | Bon ratio performance/simplicité |
| SVR | -0.159 ± 0.044 | 2 782 947 | Pire que la baseline |
| **RandomForest** | **0.617 ± 0.052** | **1 530 186** | **Meilleur R² CV et MAE** |

**En clair** : le RandomForest se trompe en moyenne de **±1.53M kBtu** dans son estimation, contre ±2.96M kBtu pour un modèle naïf — soit une **amélioration de 48%**.

Le RandomForest présente de l'overfitting (R² Train = 0.95 vs Test = 0.61), mais sa performance en validation croisée est stable — il est retenu pour l'optimisation.

---

## Slide 9 : Optimisation du RandomForest (GridSearchCV)

**Hyperparamètres testés** (27 combinaisons, CV 5-folds) :

| Hyperparamètre | Valeurs testées | Meilleure valeur |
|---|---|---|
| `n_estimators` | 100, 200, 300 | **300** |
| `max_depth` | 10, 20, None | **10** |
| `min_samples_leaf` | 1, 3, 5 | **3** |

**Impact de l'optimisation** :

| Métrique | Avant | Après | Évolution |
|---|---|---|---|
| R² CV | 0.617 | **0.625** | +0.008 |
| R² Train | 0.95 | **0.85** | Overfitting réduit |
| MAE Test | 1 530 186 kBtu | **1 552 720 kBtu** | +22 534 |

L'optimisation régularise le modèle : `max_depth=10` et `min_samples_leaf=3` limitent la profondeur des arbres, ce qui réduit l'overfitting au prix d'une MAE légèrement plus élevée.

---

## Slide 10 : Quels facteurs pèsent le plus sur la consommation ?

![Importance des variables](../outputs/04_feature_importance.png)

Les deux méthodes d'analyse (MDI et permutation) convergent :

| Facteur | Importance (MDI) | Importance (permutation) |
|---|---|---|
| **Surface totale** (PropertyGFATotal) | 0.60 | 0.94 |
| **Type : Supermarché** | 0.11 | 0.16 |
| **Score ENERGY STAR** | 0.06 | 0.07 |
| Surface moyenne par étage | 0.04 | 0.02 |

**Ce que cela signifie concrètement** :
- La **surface** est de loin le 1er facteur : un bâtiment plus grand consomme proportionnellement plus.
- Le **type d'activité** compte : un supermarché (réfrigération permanente) consomme bien plus qu'un entrepôt à surface égale.
- Le **score ENERGY STAR** confirme que les bâtiments mal notés énergétiquement consomment effectivement plus.

---

## Slide 11 : Ce que le modèle apporte à Seattle

**Capacité du modèle** : estimer la consommation d'un bâtiment à partir de sa surface, son type et ses caractéristiques, avec une erreur moyenne de ±1.55M kBtu. Le modèle explique environ 59% de la variance (R² = 0.59).

**3 leviers d'action concrets pour la ville** :
1. **Prioriser les grands bâtiments** pour les audits énergétiques — la surface est le 1er facteur de consommation.
2. **Cibler les types énergivores** (supermarchés, laboratoires, grands bureaux) pour des programmes de réduction spécifiques.
3. **Utiliser le score ENERGY STAR** comme signal d'alerte pour identifier les bâtiments sous-performants.

**Limites à garder en tête** :
- 41% de la consommation reste inexpliquée (comportement des occupants, qualité de l'isolation, météo locale).
- Données limitées à Seattle, année 2016.

**Pistes d'amélioration** :
- Enrichir avec des données extérieures (météo, isolation, année de rénovation).
- Tester des modèles plus puissants (GradientBoosting, XGBoost).
- Appliquer une transformation log sur la cible pour mieux capturer la distribution asymétrique.
