# Fiche d'explication - Etape 1 : Analyse exploratoire

> Cette fiche résume ce qui a été fait dans le notebook et pourquoi, pour que tu puisses comprendre et expliquer chaque choix à ton mentor.

---

## 0. Glossaire des colonnes du dataset

Le dataset contient **46 colonnes**. Voici la signification de chacune, regroupées par thématique.

### Identification du bâtiment

| Colonne | Signification | Exemple |
|---------|--------------|---------|
| `OSEBuildingID` | Identifiant unique du bâtiment dans le programme OSE (Office of Sustainability & Environment) de Seattle | 1, 2, 3... |
| `DataYear` | Année des données | 2016 (identique pour toutes les lignes) |
| `PropertyName` | Nom du bâtiment / de la propriété | "Mayflower park hotel" |
| `BuildingType` | Catégorie générale du bâtiment | NonResidential, Multifamily LR (1-4), Multifamily MR (5-9), Multifamily HR (10+), Campus, SPS-District K-12 |
| `PrimaryPropertyType` | Type d'usage principal du bâtiment (plus précis que BuildingType) | Hotel, Large Office, Low-Rise Multifamily, Warehouse... |

### Localisation

| Colonne | Signification | Exemple |
|---------|--------------|---------|
| `Address` | Adresse postale du bâtiment | "405 Olive way" |
| `City` | Ville | Seattle (identique pour toutes les lignes) |
| `State` | Etat | WA = Washington (identique pour toutes les lignes) |
| `ZipCode` | Code postal américain (équivalent du code postal français) | 98101 |
| `TaxParcelIdentificationNumber` | Numéro de parcelle cadastrale (identifiant fiscal du terrain) | "0659000030" |
| `CouncilDistrictCode` | Numéro du district du conseil municipal de Seattle (découpage politique) | 1 à 7 |
| `Neighborhood` | Nom du quartier | DOWNTOWN, CAPITOL HILL, BALLARD... |
| `Latitude` | Latitude GPS du bâtiment | 47.61220 |
| `Longitude` | Longitude GPS du bâtiment | -122.33799 |

### Caractéristiques physiques du bâtiment

| Colonne | Signification | Exemple |
|---------|--------------|---------|
| `YearBuilt` | Année de construction du bâtiment | 1927, 1996, 2015... |
| `NumberofBuildings` | Nombre de bâtiments sur la parcelle (une propriété peut contenir plusieurs bâtiments) | 1, 2, 3... |
| `NumberofFloors` | Nombre d'étages du bâtiment principal | 1 à 76 |
| `PropertyGFATotal` | **GFA** = Gross Floor Area = Surface brute totale en **pieds carrés** (1 pied² = 0.093 m²). Inclut la surface bâtie + parking | 88434 |
| `PropertyGFAParking` | Surface brute dédiée au parking (pieds carrés) | 0, 15064... |
| `PropertyGFABuilding(s)` | Surface brute des bâtiments uniquement, sans le parking (pieds carrés). PropertyGFATotal = PropertyGFAParking + PropertyGFABuilding(s) | 88434 |

### Types d'usage du bâtiment

Un bâtiment peut avoir jusqu'à 3 types d'usage différents (ex: un bâtiment avec un hôtel, un parking et un restaurant).

| Colonne | Signification | Exemple |
|---------|--------------|---------|
| `ListOfAllPropertyUseTypes` | Liste de tous les usages du bâtiment, séparés par des virgules | "Hotel, Parking, Restaurant" |
| `LargestPropertyUseType` | Usage principal (celui qui occupe la plus grande surface) | "Hotel" |
| `LargestPropertyUseTypeGFA` | Surface (pieds²) occupée par l'usage principal | 83880 |
| `SecondLargestPropertyUseType` | Deuxième usage (si le bâtiment est multi-usages). **NaN si mono-usage** | "Parking" |
| `SecondLargestPropertyUseTypeGFA` | Surface du deuxième usage. **NaN si mono-usage** | 15064 |
| `ThirdLargestPropertyUseType` | Troisième usage (si existant). **NaN si moins de 3 usages** | "Restaurant" |
| `ThirdLargestPropertyUseTypeGFA` | Surface du troisième usage. **NaN si moins de 3 usages** | 4622 |

> **Pourquoi autant de NaN dans SecondLargest/ThirdLargest ?** Ce n'est pas un problème de données manquantes : c'est simplement que la majorité des bâtiments n'ont qu'un seul usage.

### Performance énergétique et certification

| Colonne | Signification | Exemple |
|---------|--------------|---------|
| `YearsENERGYSTARCertified` | Années où le bâtiment a obtenu la certification ENERGY STAR (label d'efficacité énergétique américain). **96% manquant** car peu de bâtiments sont certifiés | "2015, 2016" |
| `ENERGYSTARScore` | Score ENERGY STAR de 1 à 100. 100 = très efficace, 1 = très peu efficace. Comparable au DPE français (Diagnostic de Performance Energétique) | 60, 75, 43... |

### Consommation d'énergie (CIBLE et composantes)

| Colonne | Signification | Unité |
|---------|--------------|-------|
| `SiteEnergyUse(kBtu)` | **CIBLE** — Consommation totale d'énergie du site = Electricité + Gaz + Vapeur | kBtu (kilo British Thermal Units) |
| `SiteEnergyUseWN(kBtu)` | Consommation totale **corrigée du climat** (WN = Weather Normalized). Ajustée pour tenir compte d'une météo "normale" | kBtu |
| `SiteEUI(kBtu/sf)` | **EUI** = Energy Use Intensity = Consommation par unité de surface = SiteEnergyUse / PropertyGFATotal | kBtu par pied² |
| `SiteEUIWN(kBtu/sf)` | EUI corrigé du climat | kBtu par pied² |
| `SourceEUI(kBtu/sf)` | EUI côté source (inclut les pertes de production et transport de l'énergie, pas seulement ce qui arrive au bâtiment) | kBtu par pied² |
| `SourceEUIWN(kBtu/sf)` | EUI source corrigé du climat | kBtu par pied² |
| `SteamUse(kBtu)` | Consommation de **vapeur** (réseau de chauffage urbain de Seattle) | kBtu |
| `Electricity(kWh)` | Consommation d'**électricité** | kWh |
| `Electricity(kBtu)` | Même chose convertie en kBtu | kBtu |
| `NaturalGas(therms)` | Consommation de **gaz naturel** | therms (1 therm = 100 000 BTU) |
| `NaturalGas(kBtu)` | Même chose convertie en kBtu | kBtu |

> **Relation clé** : `SiteEnergyUse(kBtu)` ≈ `Electricity(kBtu)` + `NaturalGas(kBtu)` + `SteamUse(kBtu)`.
> C'est pour cela que les composantes sont supprimées (data leakage).

> **kBtu** = kilo British Thermal Unit. 1 kBtu ≈ 1.055 kJ. C'est l'unité standard d'énergie aux Etats-Unis.

### Emissions de gaz à effet de serre

| Colonne | Signification | Unité |
|---------|--------------|-------|
| `TotalGHGEmissions` | Emissions totales de gaz à effet de serre (**GHG** = GreenHouse Gas). Calculées à partir de la consommation d'énergie et des facteurs d'émission de chaque source | Tonnes de CO2 équivalent |
| `GHGEmissionsIntensity` | Emissions par unité de surface = TotalGHGEmissions / PropertyGFATotal | kg CO2e par pied² |

> **Pourquoi c'est du data leakage ?** Les émissions sont directement calculées à partir de la consommation d'énergie. Si on connaît les émissions, on peut en déduire la consommation.

### Colonnes administratives

| Colonne | Signification | Valeurs |
|---------|--------------|---------|
| `DefaultData` | Indique si les données ont été remplies par défaut (estimées) plutôt que mesurées | True / False |
| `Comments` | Commentaires. **100% vide** | NaN |
| `ComplianceStatus` | Statut de conformité au programme de benchmarking | Compliant, Non-Compliant, Error - Correct Default Data, Missing Data |
| `Outlier` | Indique si le bâtiment a été marqué comme outlier par le programme. **99% vide** = pas un outlier | "High outlier", "Low outlier", ou NaN |

### Conversions utiles

| De | Vers | Facteur |
|----|------|---------|
| 1 pied² (sq ft) | mètres² | × 0.093 |
| 1 kBtu | kJ | × 1.055 |
| 1 therm | kBtu | × 100 |
| 1 kWh | kBtu | × 3.412 |

---

## 1. Chargement et exploration initiale

**Ce qu'on a fait :**
- Chargé le dataset Seattle Building Energy Benchmarking 2016 (3376 lignes, 46 colonnes)
- Examiné la structure avec `shape`, `head()`, `info()`, `dtypes`

**Pourquoi ?**
- Comprendre le contenu du dataset avant toute manipulation
- `info()` donne d'un coup d'oeil les types de données et les valeurs manquantes
- `head()` permet de voir à quoi ressemble concrètement une ligne de données

**Sources :**
- [pandas.DataFrame.info()](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.info.html)
- [pandas.DataFrame.head()](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.head.html)
- [Dataset Seattle Building Energy Benchmarking](https://data.seattle.gov/dataset/2016-Building-Energy-Benchmarking/2bpz-gwpy)

---

## 2. Exploration des types de bâtiments

**Ce qu'on a fait :**
- Examiné la distribution de `BuildingType` (8 types) et `PrimaryPropertyType` (24 types)
- Vérifié les colonnes constantes (`DataYear`, `City`, `State` → mêmes valeurs partout)
- Compté les bâtiments non conformes (165) et ceux marqués comme outliers (32)

**Pourquoi ?**
- L'énoncé demande de "se restreindre aux types pertinents de bâtiments"
- Les colonnes constantes n'apportent aucune information prédictive
- Les bâtiments non conformes ont des données potentiellement fausses

**Comment l'expliquer au mentor :**
> "J'ai commencé par explorer les types de bâtiments pour comprendre la composition du dataset. J'ai identifié 8 catégories de bâtiments (NonResidential, Multifamily, Campus...) et 24 usages principaux. J'ai aussi repéré que 165 bâtiments n'étaient pas conformes et 32 étaient déjà marqués comme outliers."

**Source :**
- [pandas.Series.value_counts()](https://pandas.pydata.org/docs/reference/api/pandas.Series.value_counts.html)

---

## 3. Choix de la variable cible

**Quelle cible ?** `SiteEnergyUse(kBtu)`

**Pourquoi cette variable ?**
- C'est la consommation **totale** d'énergie du bâtiment en kBtu (kilo British Thermal Units)
- Elle agrège toutes les sources (électricité, gaz naturel, vapeur)
- C'est la variable la plus directe pour "anticiper les besoins en consommation"

**Pourquoi pas `TotalGHGEmissions` ?**
- Les émissions de GHG sont **calculées** à partir de la consommation d'énergie
- Prédire les émissions reviendrait indirectement à prédire la consommation
- Il vaut mieux prédire la consommation directement, c'est plus interprétable

**Comment l'expliquer au mentor :**
> "J'ai choisi `SiteEnergyUse(kBtu)` car c'est la mesure la plus directe de la consommation d'énergie. `TotalGHGEmissions` était un candidat mais elle est dérivée de la consommation, donc moins pertinente comme cible."

---

## 4. Filtrage des données

**Ce qu'on a filtré :**

| Filtre | Lignes supprimées | Raison |
|--------|:-----------------:|--------|
| Bâtiments non conformes (`ComplianceStatus != "Compliant"`) | ~165 | Données potentiellement non fiables |
| Bâtiments marqués outliers (colonne `Outlier` non vide) | ~32 | Valeurs extrêmes identifiées par le programme de benchmarking |
| Lignes sans cible (`SiteEnergyUse(kBtu)` manquant) | ~5 | Impossible à utiliser pour l'entraînement |
| Lignes sans usage principal (`LargestPropertyUseType` manquant) | ~15 | Information structurelle essentielle manquante |
| ZipCode / NumberofBuildings manquants | ~10 | Très peu, on peut se le permettre |
| Consommation <= 0 | ~18 | Incohérent : un bâtiment occupé consomme de l'énergie |
| Nombre d'étages <= 0 | ~16 | Incohérent : un bâtiment a au moins 1 étage |

**Pourquoi garder les lignes avec `ENERGYSTARScore` manquant (~25%) ?**
- Supprimer 25% du dataset réduirait trop les données pour la modélisation
- On gérera ces valeurs manquantes par **imputation** (remplacement par la médiane par ex.) en étape 3

**Comment l'expliquer au mentor :**
> "J'ai suivi une logique progressive de filtrage : d'abord les données non fiables (non conformes, outliers flaggés), puis les valeurs manquantes critiques, et enfin les valeurs incohérentes (consommation nulle, 0 étages). J'ai conservé les lignes avec ENERGYSTARScore manquant car en supprimer 25% aurait trop réduit le dataset."

---

## 5. Suppression des colonnes non pertinentes

**3 catégories de colonnes supprimées :**

### a) Valeurs manquantes massives ou constantes
- `Comments` (100% manquant), `YearsENERGYSTARCertified` (96% manquant)
- `DataYear`, `City`, `State` (mêmes valeurs pour toutes les lignes → aucune information)

### b) Identifiants (pas de pouvoir prédictif)
- `OSEBuildingID`, `PropertyName`, `Address`, `TaxParcelIdentificationNumber`
- Ce sont des identifiants uniques, pas des caractéristiques du bâtiment

### c) Data leakage
- `SteamUse`, `Electricity`, `NaturalGas` (toutes variantes) → ce sont les **composantes** de la cible
- `SiteEUI`, `SourceEUI` (toutes variantes) → **ratios** calculés à partir de la cible et de la surface
- `TotalGHGEmissions`, `GHGEmissionsIntensity` → **dérivés** de la consommation d'énergie

**Comment expliquer le data leakage au mentor :**
> "Le data leakage, c'est quand on donne au modèle des informations qu'il ne pourrait pas avoir en situation réelle de prédiction. Ici, les colonnes d'électricité, gaz et vapeur sont les composantes de la consommation totale. Les garder reviendrait à demander au modèle de faire une simple addition au lieu de vraiment prédire. De même, TotalGHGEmissions est calculé à partir de la consommation, donc la garder serait aussi du leakage."

**Sources :**
- [Data Leakage in Machine Learning - Kaggle](https://www.kaggle.com/code/alexisbcook/data-leakage)
- [sklearn - Common pitfalls (data leakage)](https://scikit-learn.org/stable/common_pitfalls.html)

---

## 6. Statistiques descriptives

**Ce qu'on a fait :**
- `describe()` pour les variables numériques → moyenne, écart-type, min, max, quartiles
- `describe(include="object")` pour les variables catégorielles → fréquences, mode

**Points clés à retenir :**
- La consommation d'énergie a une distribution très **asymétrique** : mean (~5.4M kBtu) >> median (~1.8M kBtu)
- Cela signifie que quelques bâtiments consomment énormément → présence d'outliers
- Les surfaces varient de quelques milliers à plusieurs millions de pieds carrés

**Sources :**
- [pandas.DataFrame.describe()](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.describe.html)

---

## 7. Visualisations réalisées

| Graphique | Type | Ce qu'il montre | Observation clé |
|-----------|------|-----------------|-----------------|
| Histogramme de la cible | quanti | Distribution de la consommation | Très asymétrique (right-skewed) |
| Histogramme log de la cible | quanti | Distribution après transformation log | Plus proche d'une gaussienne |
| Boxplots par feature | quanti | Outliers dans chaque variable numérique | Outliers extrêmes dans les surfaces |
| Boxplot par type de bâtiment | quanti vs quali | Consommation par usage (top 10) | Hôpitaux et grandes surfaces consomment plus |
| Scatter surface vs consommation | quanti vs quanti | Relation linéaire | Plus la surface est grande, plus ça consomme |
| Heatmap de corrélation | quanti vs quanti | Corrélations entre features numériques | Surface fortement corrélée avec la consommation |
| Boxplot mono vs multi-usage | quanti vs quali | Comparaison des deux groupes | Multi-usages consomment plus en moyenne |

**Comment expliquer les choix de graphiques au mentor :**
> "J'ai choisi les graphiques en fonction du type de variables comparées :
> - **quanti vs quanti** → scatter plot pour voir la relation, heatmap pour les corrélations globales
> - **quanti vs quali** → boxplot pour comparer les distributions entre catégories
> - **quanti seul** → histogramme pour voir la distribution"

**Sources :**
- [seaborn.heatmap()](https://seaborn.pydata.org/generated/seaborn.heatmap.html)
- [seaborn.boxplot()](https://seaborn.pydata.org/generated/seaborn.boxplot.html)
- [matplotlib.pyplot.hist()](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.hist.html)
- [matplotlib.pyplot.scatter()](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.scatter.html)
- [Corrélation de Pearson - Wikipedia](https://fr.wikipedia.org/wiki/Corr%C3%A9lation_(statistiques))

---

## 8. Analyse mono-usage vs multi-usages

**Ce qu'on a fait :**
- Créé une variable `IsMultiUse` pour distinguer les bâtiments à usage unique de ceux à usages multiples
- Un bâtiment est "multi-usages" s'il est de type "Campus" ou "Mixed Use Property"
- Comparé la consommation et la surface entre les deux groupes

**Observation clé :**
- Les bâtiments multi-usages tendent à avoir une surface et une consommation plus élevées
- Cette information servira de base pour le feature engineering (étape 2)

---

## 9. Principales conclusions

| Observation | Impact pour la suite |
|-------------|---------------------|
| Distribution asymétrique de la cible | Envisager une transformation log en modélisation |
| Surface = meilleur prédicteur | Feature à conserver absolument |
| Corrélations fortes entre features de surface | Redondance à traiter (suppression ou PCA) |
| ENERGYSTARScore manquant à 25% | Imputation nécessaire en étape 3 |
| Type de bâtiment influence la consommation | Feature catégorielle importante à encoder |
| Bâtiments multi-usages consomment plus | Piste pour le feature engineering |

---

## Questions que le mentor pourrait poser

| Question | Réponse |
|----------|---------|
| Pourquoi `SiteEnergyUse(kBtu)` comme cible ? | Mesure directe de la consommation totale, la plus pertinente pour le projet |
| Pourquoi supprimer les colonnes d'électricité et gaz ? | Data leakage : ce sont les composantes de la cible |
| Pourquoi supprimer `TotalGHGEmissions` ? | Elle est calculée à partir de la consommation → leakage |
| Pourquoi garder les lignes avec `ENERGYSTARScore` manquant ? | 25% des données, les supprimer réduirait trop le dataset |
| Quel type de graphique pour comparer quanti vs quali ? | Boxplot ou violin plot |
| Que signifie une distribution asymétrique ? | Beaucoup de bâtiments consomment peu, quelques-uns consomment énormément |
| Pourquoi une transformation log ? | Pour rapprocher la distribution d'une gaussienne, ce qui aide certains modèles |
| Qu'est-ce que le data leakage ? | Donner au modèle des infos qu'il ne pourrait pas avoir en situation réelle |
| Pourquoi avoir filtré les non-conformes ? | Leurs données sont potentiellement incorrectes ou incomplètes |

---

## Sources et ressources utiles

### Documentation pandas
- [pandas.DataFrame.info()](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.info.html)
- [pandas.DataFrame.describe()](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.describe.html)
- [pandas.DataFrame.head()](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.head.html)
- [pandas.Series.value_counts()](https://pandas.pydata.org/docs/reference/api/pandas.Series.value_counts.html)
- [pandas.DataFrame.isnull()](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.isnull.html)
- [pandas.DataFrame.dropna()](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.dropna.html)
- [pandas.DataFrame.corr()](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.corr.html)

### Documentation visualisation
- [seaborn.heatmap()](https://seaborn.pydata.org/generated/seaborn.heatmap.html)
- [seaborn.boxplot()](https://seaborn.pydata.org/generated/seaborn.boxplot.html)
- [matplotlib.pyplot.hist()](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.hist.html)
- [matplotlib.pyplot.scatter()](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.scatter.html)

### Concepts clés
- [Data Leakage in Machine Learning - Kaggle](https://www.kaggle.com/code/alexisbcook/data-leakage)
- [sklearn - Common pitfalls](https://scikit-learn.org/stable/common_pitfalls.html)
- [Corrélation de Pearson - Wikipedia](https://fr.wikipedia.org/wiki/Corr%C3%A9lation_(statistiques))
- [EDA - Comprehensive Data Exploration (Kaggle)](https://www.kaggle.com/code/pmarcelino/comprehensive-data-exploration-with-python)

### Dataset
- [Seattle Building Energy Benchmarking 2016](https://data.seattle.gov/dataset/2016-Building-Energy-Benchmarking/2bpz-gwpy)

### Cours OpenClassrooms
- [Améliorez un jeu de données - Initiation au ML](https://openclassrooms.com/fr/courses/8063076-initiez-vous-au-machine-learning/8205925-ameliorez-un-jeu-de-donnees)
