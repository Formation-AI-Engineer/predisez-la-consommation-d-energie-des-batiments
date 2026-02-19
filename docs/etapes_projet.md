# Etapes du Projet 3 - Modélisation supervisée

---

## Etape 1 : Analyse exploratoire

### Prérequis

- Avoir préparé un environnement virtuel Python avec tous les packages spécifiés dans la partie importation du notebook template.

### Résultat attendu

- Le notebook template avec la partie "Analyse exploratoire" complétée.

### Recommandations

- Bien lire tout d'abord l'énoncé pour se restreindre uniquement aux types pertinents de bâtiments.
- Identifier les colonnes qui peuvent aider à repérer des bâtiments aberrants ou peu pertinents.
- Il y a plusieurs colonnes candidates pouvant être une target de votre modèle. Il faut en choisir une pour tout le reste du projet.
- Le libellé et le contenu de certaines colonnes vous aidera à comprendre pourquoi certaines valeurs manquantes existent et ce que vous devez en faire.
- Bien choisir le type de graphique en fonction des features que vous voulez comparer :
  - **quanti vs quanti** : scatter plot, heatmap de corrélation
  - **quanti vs quali** : boxplot, violin plot
  - **quali vs quali** : bar plot, tableau croisé
- Conserver une trace du nombre de lignes avant et après un filtrage/nettoyage de la donnée.
- Identifier et supprimer des bâtiments avec des valeurs de features incohérentes.

### Points de vigilance

- **Ne pas supprimer toutes les lignes** où une colonne présente une valeur manquante car vous allez vous retrouver avec trop peu de bâtiments pour la partie modélisation.
- **Ne pas se précipiter** vers l'analyse avant d'avoir bien compris le libellé et le contenu des colonnes.

### Ressources

- Le chapitre "Améliorez un jeu de données" du cours d'initiation au ML.

---

## Etape 2 : Feature Engineering

### Prérequis

- S'être familiarisé avec le jeu de données via l'analyse exploratoire.
- Avoir compris ce qu'est le feature engineering en regardant les chapitres indiqués en ressources.

### Résultat attendu

- Le notebook template avec la partie "Feature Engineering" complétée.

### Recommandations

- Si le code de l'analyse exploratoire est long, ne pas hésiter à créer un second notebook pour l'alléger.
- Essayer de couvrir, dans la création des features, plusieurs catégories d'informations du jeu de données (localisation, temporalité, structure du bâtiment, etc.).

#### Pistes de réflexion

- Indiquer si un bâtiment a **plusieurs types d'usages** via des features binaires ou des proportions.
- Pour certaines features catégorielles à **haute cardinalité**, créer des tranches de valeurs pour les compresser.
- Les valeurs des sources d'énergie (gaz, électricité) **ne peuvent pas être utilisées** (data leakage), mais on peut créer des features indiquant **quels types de sources d'énergie existent** au sein de chaque bâtiment (informations structurelles, indépendantes de l'intensité de la consommation).

### Points de vigilance

- **Data leakage** : on ne peut pas donner à un modèle de ML des features qui ne peuvent être calculées qu'en connaissant la consommation d'énergie, alors que c'est cette quantité qu'il faut prédire.
- **Se fixer un nombre d'heures à ne pas dépasser** sur cette partie. On pourrait infiniment réfléchir à rajouter des features avant de réaliser un 1er modèle. L'objectif est surtout de comprendre par la pratique l'importance du feature engineering. Vous ne serez pas jugé sur la performance du modèle.

### Ressources

- La section "Feature Engineering" du chapitre "Transformez les variables pour faciliter l'apprentissage du modèle" du cours d'initiation.
- La section "Feature Engineering" du cours "Maîtrisez l'apprentissage supervisé" (techniques classiques et data leakage).

---

## Etape 3 : Préparation des features pour la modélisation

### Prérequis

- Avoir complété l'étape 2.

### Résultat attendu

- Avoir complété la partie "Préparation des features pour la modélisation" du notebook template.
- Etre capable d'expliquer votre démarche et votre logique jusqu'ici. Demandez-vous quelle(s) question(s) on pourrait vous poser sur vos choix et comment vous pourriez y répondre.

### Recommandations

- Si la méthode **IQR** ou **z-score** supprime trop de bâtiments outliers, utiliser des seuils sur la base de **quantiles**.
- Dégager des **tendances** dans vos données (par exemple, quand la feature prend X valeurs, on observe tel comportement de la target).
- Regarder l'ensemble des méthodes importées via **scikit-learn** par le template dans la section modélisation. Votre code utilisera ces méthodes.
- Bien comprendre dans quelle situation on utilise un **OneHotEncoder** au lieu d'un **LabelEncoder** et vice-versa. Au besoin, consulter le chapitre indiqué dans la rubrique Ressources.

### Points de vigilance

- **Equilibre suppression / conservation** : éviter de réduire significativement la taille du dataset en supprimant les valeurs extrêmes. Trouver le bon équilibre entre garder suffisamment de données pour entraîner le modèle et supprimer des bâtiments avec des valeurs très hétérogènes.
- **Matrice de corrélation** : elle n'est applicable que pour certains types de features (numériques).
- **OneHotEncoder et haute cardinalité** : ne pas utiliser le OneHotEncoder sur une feature qualitative qui peut prendre énormément de valeurs différentes. Utiliser l'argument `max_categories` de `OneHotEncoder` pour endiguer ce phénomène.

### Ressources

- Le chapitre "Transformez les variables pour faciliter l'apprentissage du modèle" du cours d'initiation.

---

## Etape 4 : Comparaison de plusieurs modèles supervisés

### Prérequis

Avoir compris :
- Ce qu'est une **séparation train-test** et ce qu'est une **validation croisée**.
- Comment utiliser un modèle de sklearn avec les méthodes `fit()` et `predict()`.
- Ce qu'est l'**overfit**.
- Les **métriques d'évaluation** incontournables pour les algorithmes de régression (**R2**, **MAE**).

### Résultat attendu

- Partie "Comparaison de différents modèles supervisés" du notebook template complétée.

### Recommandations

- Privilégier l'utilisation de la méthode `cross_validate`, déjà importée au début de la section modélisation du notebook template. Consulter la documentation scikit-learn pour bien l'adapter à votre usage.
- Il n'est pas attendu de maitriser finement les différences entre les modèles. Comprendre dans les grandes lignes :
  - Comment fonctionne une **régression linéaire**.
  - Ce que signifie au sens large un **modèle non-linéaire**.
- **Commencer par un modèle linéaire**, car il sera plus facile à comprendre.
- Penser à fixer le **`random_state`** afin de garantir la reproductibilité des résultats.
- À ce stade, **pas besoin de toucher aux paramètres par défaut** de chaque algorithme.
- **Refactoring** : une fois fixé sur votre approche de modélisation (métriques, séparation train-test...), réécrire votre code au sein d'une **fonction réutilisable** que vous pouvez appeler pour chaque modèle et qui réalise toute la démarche de modélisation d'un seul coup.

### Points de vigilance

- **Cohérence de la comparaison** : s'assurer d'avoir le même nombre de lignes, d'utiliser les mêmes jeux de train/test et les mêmes métriques pour évaluer chaque modèle. Sinon vous comparez des choux et des carottes.

### Ressources

- La partie "Implémentez la validation croisée" du chapitre "Augmentez la robustesse de vos modèles" du cours d'initiation.
- La dernière partie du chapitre du cours avancé, pour comprendre les enjeux du **scaling**.
- La documentation de la méthode `cross_validate` de scikit-learn.
- L'article "Random State in Sklearn and K-mean Clustering" pour comprendre l'intérêt du `random_state`.

---

## Etape 5 : Optimisation et interprétation du modèle

### Prérequis

- Avoir terminé l'étape 4.

### Résultat attendu

- La partie "Optimisation et interprétation du modèle" du notebook template complétée.

### Recommandations

- Utiliser la méthode `GridSearchCV` importée plus haut dans le notebook. Consulter la documentation scikit-learn pour bien l'adapter à votre usage.
- **Tester d'abord une petite grille** (~10 combinaisons) pour s'assurer que le code fonctionne. Il serait dommage de découvrir un bug au bout de l'avant-dernière combinaison et de perdre tout le travail.
- Il est de coutume de lancer la GridSearch "à grande échelle" **en fin de journée** et de la laisser tourner pendant la soirée, puis de reprendre le lendemain avec les résultats.
- Il est de coutume de représenter la **feature importance** sous forme d'un **histogramme**.

### Points de vigilance

- **Temps de calcul** : le calcul d'une GridSearch peut être extrêmement chronophage. Se limiter à un **maximum de 500 combinaisons** (100 minimum si la puissance de calcul est limitée). Google Colab peut être utilisé pour bénéficier d'une puissance de calcul suffisante.
- **Feature importance après optimisation** : ne pas s'intéresser à la feature importance avant d'avoir fini la phase d'optimisation. Même un modèle avec des performances très légèrement supérieures peut avoir des feature importances complètement différentes d'un autre modèle. Il n'y a pas de lien prévisible entre performances et feature importance.

### Ressources

- Le chapitre "Augmentez la robustesse de vos modèles" du cours d'initiation.
- La documentation de la méthode `GridSearchCV` de scikit-learn.

---

## Etape 6 : Formalisation des résultats

### Prérequis

- Avoir terminé l'étape 5.

### Résultat attendu

Une présentation au format **PPT** claire et professionnelle :
- Présentant le **contexte du projet** ainsi que le contenu de la donnée.
- Résumant les **résultats d'analyse exploratoire**.
- Expliquant la **démarche de modélisation** :
  - Comment la donnée a été préparée au préalable.
  - Comment vous avez évalué différents modèles.
  - Comment vos features influencent votre modèle.

### Recommandations

- Partir du principe que **l'audience ne suit pas le sujet** d'aussi près que vous.
- S'assurer que les **graphiques** (axes, titres, échelles et légendes) sont cohérents et adaptés au message à transmettre.
- **Gagner du temps** en présentant les groupes de features (avec un exemple ou deux par groupe) plutôt que chaque feature individuellement.
- S'assurer que les **hypothèses de modélisation** sont bien citées.
- Résumer les **métriques de performances** des modèles dans un **tableau** pour améliorer la lisibilité.

#### Storytelling

- Ne pas présenter les résultats de façon scolaire.
- Donner du **sens métier** aux résultats de modélisation. Par exemple :
  - Au lieu de dire "MAE de 5000", dire que **le modèle se trompe de plus ou moins 5000 dans son estimation de la consommation d'énergie**.

### Points de vigilance

- **Rester concis** : vous avez peu de temps en soutenance pour rentrer dans le détail.
- L'équilibre entre richesse de contenu et temps imparti peut être difficile à trouver. Vous progresserez en gagnant en expérience.

### Ressources

- Le cours OpenClassrooms "Communiquez et formalisez vos idées par le storytelling".
- Le cours OpenClassrooms "Améliorez l'impact de vos présentations".
