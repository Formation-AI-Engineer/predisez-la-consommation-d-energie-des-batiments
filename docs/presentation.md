# Anticipez les besoins en consommation de batiments
## Ville de Seattle — Projet 3

**Auteur** : Lamine CAMARA
**Date** : Fevrier 2026

---

# SLIDE 1 — Contexte et objectifs

**Contexte** : La ville de Seattle souhaite atteindre la neutralite carbone d'ici 2050. Des releves de consommation energetique sont effectues chaque annee, mais ces releves sont couteux. L'objectif est de predire la consommation et les emissions des batiments a partir de leurs caracteristiques structurelles.

**Donnees** : Seattle Building Energy Benchmarking (2016) — 3 376 batiments, 46 variables

**2 variables cibles modelisees** :
- **SiteEnergyUse (kBtu)** — consommation energetique totale
- **TotalGHGEmissions (MetricTonsCO2e)** — emissions de gaz a effet de serre

**Question cle** : Peut-on predire la consommation et les emissions d'un batiment sans effectuer de releve, uniquement a partir de ses caracteristiques (surface, type, age, nombre d'etages, etc.) ?

---

# SLIDE 2 — Nettoyage des donnees

**Donnees brutes** : 3 376 lignes, 46 colonnes

**Etapes de nettoyage** :
1. Exclusion des batiments residentiels : 3 376 → 1 668 lignes (-50.6%)
2. Exclusion des batiments non-conformes : 1 668 → 1 548 lignes
3. Suppression des lignes incoherentes (etages <= 0, cible manquante) : 1 548 → 1 528 lignes
4. Suppression des outliers (methode IQR sur la cible) :
   - SiteEnergyUse : 1 528 → **1 359 lignes** (169 outliers, 11.1%)
   - TotalGHGEmissions : 1 526 → **1 365 lignes** (161 outliers, 10.6%)
5. Suppression de 30 colonnes (valeurs manquantes massives, redondances) : 46 → 16 colonnes

**Gestion des valeurs manquantes** :
- ENERGYSTARScore : environ 36% de valeurs manquantes (MNAR — certains types non eligibles)
- Creation d'un indicateur binaire `ESTAR_missing` + imputation par la mediane

---

# SLIDE 3 — Analyse exploratoire — Observations cles

**Surface totale (PropertyGFATotal)** : feature la plus correlée avec les deux cibles
- Correlation avec SiteEnergyUse : r = 0.65
- Correlation avec TotalGHGEmissions : r = 0.44

**Type de batiment** : influence forte sur la consommation et les emissions
- SiteEnergyUse : medianes de 1M kBtu (42% de la mediane globale) a 7.5M kBtu (369%) selon le type (Large Office en tete)
- TotalGHGEmissions : Hotel (environ 140 MetricTonsCO2e, 334% de la mediane globale), Large Office (environ 100, 255%), K-12 School (environ 80, 158%)

**Batiments multi-usages** : consommation mediane comparable aux mono-usages, mais moyenne 1.9x plus elevee (tiree par quelques batiments exceptionnels)

**Redondances** : 3 variables de surface tres correlees (0.89 a 0.93) → 2 supprimees en feature engineering

---

# SLIDE 4 — Feature Engineering

**Variables creees** :
- **BuildingAge** = 2016 - YearBuilt (plus interpretable)
- **AvgFloorArea** = Surface totale / Nombre d'etages
- **ParkingRatio** = Surface parking / Surface totale
- **ESTAR_missing** : indicateur binaire (score manquant ou non)
- **DominantUseRatio** = Surface usage dominant / Surface totale → supprimee (correlation negligeable avec les cibles)

**Scaling** : comparaison StandardScaler vs RobustScaler — le scaler avec le meilleur R2 moyen en cross-validation est retenu

**Encodage des variables categorielles** :
- **TargetEncoder** retenu (13 colonnes) vs OneHotEncoder (49 colonnes)
- Performances equivalentes en cross-validation (R2 environ 0.42)
- TargetEncoder 4x plus compact, stabilite legerement meilleure

**Dataset final** : 13 features, 1 359 lignes (SiteEnergyUse) / 1 365 lignes (TotalGHGEmissions)

---

# SLIDE 5 — Hypotheses et cadre de modelisation

**Hypotheses posees** :
- Les caracteristiques structurelles d'un batiment (surface, type, age, localisation) suffisent a expliquer une part significative de sa consommation et de ses emissions
- Les observations sont independantes (pas d'effet de voisinage)
- Pour la regression lineaire : relation lineaire entre features et cible, homoscedasticite des residus
- Les colonnes liees directement a la consommation, ou aux emissions GES ont ete exclues pour eviter le data leakage

**Protocole d'evaluation (identique pour les deux cibles)** :
- Split train/test : 80% / 20%
- Validation croisee a 5 folds sur le train set
- Metriques : R2 (variance expliquee), MAE (erreur moyenne absolue), RMSE

---

# SLIDE 6 — Comparaison des modeles — SiteEnergyUse

| Modele | R2 Train | R2 Test | R2 CV | MAE Test (kBtu) |
|--------|----------|---------|-------|-----------------|
| DummyRegressor (baseline) | 0.00 | -0.01 | -0.01 | 2 959 032 (84.9%) |
| LinearRegression | 0.67 | 0.61 | 0.58 | 1 588 443 (45.6%) |
| SVR | -0.16 | -0.20 | -0.16 | 2 782 947 (79.9%) |
| RandomForest | 0.95 | 0.61 | 0.62 | 1 526 090 (43.8%) |
| KernelRidge | 0.74 | 0.52 | 0.56 | 1 717 907 (49.3%) |

*% = MAE rapportee a la moyenne de la cible (3 483 834 kBtu)*

**Apres optimisation (GridSearchCV, 432 combinaisons)** :

| Modele optimise | R2 Train | R2 Test | R2 CV moyen | Ecart | MAE Test |
|-----------------|----------|---------|-------------|-------|----------|
| RandomForest | 0.75 | 0.58 | 0.62 ± 0.05 | 0.18 | 1 640 821 (47.1%) |
| **KernelRidge** | **0.76** | **0.63** | **0.63** | **0.13** | **1 538 836 (44.2%)** |

**En clair** : le RandomForest se trompe en moyenne de ±1.53M kBtu, contre ±2.96M kBtu pour la baseline — amelioration de 48%.

**Modele retenu : KernelRidge** (meilleur R2 Test et R2 CV, ecart Train/Test le plus faible). Le R2 Test du RandomForest chute de 0.61 a 0.58 apres optimisation (les contraintes de regularisation le brident), tandis que KernelRidge progresse de 0.52 a 0.63.

---

# SLIDE 7 — Comparaison des modeles — TotalGHGEmissions

| Modele | R2 Train | R2 Test | R2 CV | MAE Test (MetricTonsCO2e) |
|--------|----------|---------|-------|-----------------|
| DummyRegressor (baseline) | 0.00 | -0.03 | -0.00 | 55 |
| LinearRegression | 0.46 | 0.39 | 0.37 | 39 |
| SVR | 0.07 | 0.10 | 0.04 | 42 |
| RandomForest | 0.92 | 0.37 | 0.39 | 39 |
| KernelRidge | 0.46 | 0.32 | 0.35 | 41 |

**Apres optimisation** :

| Modele optimise | R2 Train | R2 Test | R2 CV moyen | Ecart | MAE Test |
|-----------------|----------|---------|-------------|-------|----------|
| RandomForest | 0.68 | 0.37 | 0.36 ± 0.05 | 0.32 | 40 |
| **KernelRidge** | **0.48** | **0.39** | **0.41** | **0.10** | **39** |

**Modele retenu : KernelRidge** (meilleur R2 CV = 0.41, ecart Train/Test tres faible)

---

# SLIDE 8 — Feature Importance — SiteEnergyUse (RandomForest)

**Feature Importance native** :

| Rang | Feature | Importance | % |
|------|---------|-----------|---|
| 1 | PropertyGFATotal | 0.5734 | 57.3% |
| 2 | Supermarket / Grocery Store | 0.1181 | 11.8% |
| 3 | NumberofFloors | 0.0763 | 7.6% |
| 4 | ENERGYSTARScore | 0.0447 | 4.5% |
| 5 | AvgFloorArea | 0.0334 | 3.3% |

**Permutation Importance (sur jeu de test)** :

| Rang | Feature | Baisse R2 | % |
|------|---------|----------|---|
| 1 | PropertyGFATotal | 0.7331 | 71.5% |
| 2 | Supermarket / Grocery Store | 0.1560 | 15.2% |
| 3 | ENERGYSTARScore | 0.0507 | 4.9% |
| 4 | Warehouse | 0.0277 | 2.7% |
| 5 | NumberofFloors | 0.0185 | 1.8% |

**Convergence** : PropertyGFATotal et Supermarket dominent dans les deux methodes.

---

# SLIDE 9 — Feature Importance — TotalGHGEmissions (RandomForest)

**Feature Importance native** :

| Rang | Feature | Importance | % |
|------|---------|-----------|---|
| 1 | PropertyGFATotal | 0.3418 | 34.2% |
| 2 | NumberofFloors | 0.0926 | 9.3% |
| 3 | AvgFloorArea | 0.0775 | 7.8% |
| 4 | Supermarket / Grocery Store | 0.0715 | 7.1% |
| 5 | Longitude | 0.0581 | 5.8% |

**Permutation Importance (sur jeu de test)** :

| Rang | Feature | Baisse R2 | % |
|------|---------|----------|---|
| 1 | PropertyGFATotal | 0.4295 | — |
| 2 | Supermarket / Grocery Store | 0.1059 | — |
| 3 | Other | 0.0400 | — |
| 4 | ENERGYSTARScore | 0.0320 | — |
| 5 | Hotel | 0.0302 | — |

**Difference notable** : Latitude/Longitude (environ 5.7% chacun en Feature Importance) reculent fortement en Permutation Importance → leur importance native etait surestimee.

---

# SLIDE 10 — Analyse SHAP — SiteEnergyUse

**SHAP globale (bar plot — moyenne des |SHAP values|)** :
- PropertyGFATotal : environ 1.6M kBtu (70% du total SHAP)
- Supermarket / Grocery Store : environ 0.3M kBtu (13%)
- ENERGYSTARScore : environ 0.2M kBtu (9%)
- NumberofFloors : environ 0.2M kBtu (9%)

**Insights du bee swarm plot** :
- PropertyGFATotal : grande surface (rouge) → forte hausse de la prediction
- ENERGYSTARScore : score eleve (rouge) → **reduction** de la consommation predite (batiments plus efficaces)
- Supermarket : etre un supermarche → augmentation significative (refrigeration permanente)

**Coherence** : SHAP confirme le meme trio de tete (PropertyGFATotal, Supermarket, ENERGYSTARScore) et apporte le **sens de l'effet** que les autres methodes ne fournissent pas.

---

# SLIDE 11 — Analyse SHAP — TotalGHGEmissions

**SHAP globale (bar plot — moyenne des |SHAP values|)** :
- PropertyGFATotal : environ 24 MetricTonsCO2e (domine largement)
- PrimaryPropertyType_Other : environ 6
- NumberofFloors : environ 5
- ENERGYSTARScore : environ 4
- Supermarket / Grocery Store : environ 4

**Insights du bee swarm plot** :
- PropertyGFATotal : grande surface → forte hausse des emissions predites
- ENERGYSTARScore : score eleve → **reduction** des emissions (batiments efficaces emettent moins)
- Other, Hotel : ces types de batiments augmentent les emissions predites

**Difference avec SiteEnergyUse** : l'importance est plus repartie. La surface domine moins (34% vs 57%), et les types de batiments (Other, Hotel, Warehouse) jouent un role plus important dans les emissions GES.

---

# SLIDE 12 — Analyse SHAP locale — Exemples concrets

## SiteEnergyUse — 3 predictions individuelles

| | Prediction HAUTE | Prediction MEDIANE | Prediction BASSE |
|---|---|---|---|
| Valeur reelle | 9 512 829 kBtu | 2 436 063 kBtu | 608 755 kBtu |
| Valeur predite | 13 772 061 kBtu (+45%) | 2 484 950 kBtu (+2%) | 884 582 kBtu (+45%) |
| Feature dominante | PropertyGFATotal = 307 557 (+7.6M, +210%) | PropertyGFATotal = 30 498 (-1.3M, -36%) | PropertyGFATotal = 21 936 (-856k, -24%) |
| 2e contribution | NumberofFloors = 13 (+1.4M, +39%) | Other = 1 (+334k, +9%) | ENERGYSTARScore = 96 (-348k, -10%) |

## TotalGHGEmissions — 3 predictions individuelles

| | Prediction HAUTE | Prediction MEDIANE | Prediction BASSE |
|---|---|---|---|
| Valeur reelle | 287 MetricTonsCO2e | 32 MetricTonsCO2e | 4 MetricTonsCO2e |
| Valeur predite | 246 MetricTonsCO2e (-14%) | 55 MetricTonsCO2e (+72%) | 17 MetricTonsCO2e (+325%) |
| Feature dominante | PropertyGFATotal = 1 052 469 (+123.3, +166%) | AvgFloorArea = 14 893 (-6.9, -9%) | PropertyGFATotal = 20 150 (-32.0, -43%) |
| 2e contribution | NumberofFloors = 37 (+50.5, +68%) | NumberofFloors = 6 (-5.5, -7%) | ENERGYSTARScore = 80 (-6.3, -8%) |

**Constat** : Le modele est plus precis pour les valeurs medianes que pour les extremes.

---

# SLIDE 13 — Synthese comparative des 2 variables cibles

| | SiteEnergyUse (kBtu) | TotalGHGEmissions (MetricTonsCO2e) |
|---|---|---|
| **Modele retenu** | KernelRidge | KernelRidge |
| **R2 Test** | 0.63 | 0.39 |
| **Ecart Train/Test** | 0.13 | 0.10 |
| **MAE Test** | 1 538 836 kBtu | 39 MetricTonsCO2e |
| **Feature n1** | PropertyGFATotal (57%) | PropertyGFATotal (34%) |
| **Feature n2** | Supermarket (12%) | NumberofFloors (9%) |
| **Feature n3** | NumberofFloors (8%) | AvgFloorArea (8%) |
| **Difficulte** | Moderee | Elevee (R2 = 0.39) |

**Pourquoi les emissions sont plus difficiles a predire ?**
- TotalGHGEmissions est tres fortement correlee avec SiteEnergyUse (r = 0.88) — la consommation seule explique deja 78% de la variance des emissions
- Les 22% restants dependent du **mix energetique** (gaz, electricite, vapeur) : un batiment chauffe au gaz emet plus qu'un equivalent electrique, a consommation egale
- Or les colonnes d'energie (Electricity, NaturalGas, Steam) ont ete exclues pour eviter le data leakage → le modele ne peut pas capter cette nuance
- L'importance est plus repartie entre les features (pas de feature ultra-dominante)

**Consequence** : les conclusions de la modelisation sur la cible TotalGHGEmissions sont largement convergentes avec celles sur SiteEnergyUse. Ce que la prediction des emissions apporte en plus, c'est la preuve que les caracteristiques structurelles seules (surface, type, age) ne suffisent pas a predire les emissions — il faudrait connaitre le type d'energie utilise (gaz, electricite, vapeur), qui est le facteur manquant determinant.

---

# SLIDE 14 — Conclusions et recommandations

**Ce qui fonctionne** :
- La consommation energetique (SiteEnergyUse) est predite avec un R2 de 0.63 — le modele explique 63% de la variance
- La **surface totale** est le facteur le plus determinant (57% de l'importance)
- Le **type de batiment** (Supermarket, Warehouse, Hotel) et le **score ENERGY STAR** sont les 2e et 3e facteurs cles
- KernelRidge offre le meilleur compromis performance/generalisation

**Limites** :
- 37% de la consommation reste inexpliquee (facteurs operationnels absents du dataset : isolation, CVC, comportement des occupants)
- Les emissions GES sont plus difficiles a predire (R2 = 0.39) — d'autres variables non disponibles (type de chauffage, mix energetique) seraient necessaires
- Le modele sous-estime les fortes consommations et surestime les faibles (regression vers la moyenne)
- Donnees limitees a Seattle, annee 2016

**Recommandations pour la ville de Seattle** :
- Cibler en priorite les **grands batiments** (surface > 100 000 sqft) et les **supermarches** pour les audits energetiques
- Utiliser le **score ENERGY STAR** comme levier : un score eleve reduit significativement la consommation predite
- Enrichir les donnees avec le **type de chauffage** et le **mix energetique** pour ameliorer la prediction des emissions GES

---

# SLIDE 15 — Pistes d'amelioration

1. **Enrichir les features** : ajouter le type de chauffage, le mix energetique, les donnees meteorologiques
2. **Tester d'autres modeles** : XGBoost, LightGBM, stacking (ensemble de modeles)
3. **Transformation de la cible** : appliquer une transformation log pour mieux capter les valeurs extremes
4. **Segmentation** : entrainer des modeles specialises par type de batiment (ex : un modele pour les supermarches, un autre pour les bureaux)
5. **Donnees multi-annees** : utiliser les donnees 2015-2017 pour augmenter le dataset et capter les tendances temporelles
