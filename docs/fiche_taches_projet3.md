# Fiche de tâches - Projet 3 : Anticipez les besoins en consommation de bâtiments

> Cochez chaque tâche une fois réalisée pour suivre votre avancement.

---

## Etape 1 : Analyse exploratoire

**Compétences visées** : Préparer les jeux de données / Appliquer des analyses statistiques descriptives

| # | Tâche | Indicateur d'évaluation | Fait |
|---|-------|------------------------|------|
| 1.1 | Configurer l'environnement virtuel Python avec tous les packages du notebook template | Réalisé les analyses dans JupyterLab (ou équivalent) | [x] |
| 1.2 | Lire l'énoncé et identifier les types pertinents de bâtiments | Justifier les choix de filtrage des lignes et colonnes | [x] |
| 1.3 | Explorer la structure du dataset (`shape`, `info()`, `dtypes`, `head()`) | - | [x] |
| 1.4 | Bien comprendre le libellé et le contenu de chaque colonne avant de commencer l'analyse | - | [x] |
| 1.5 | Identifier les colonnes pouvant repérer des bâtiments aberrants ou peu pertinents | Justifier les choix de filtrage | [x] |
| 1.6 | Choisir la variable target (une seule pour tout le projet) | - | [x] |
| 1.7 | Analyser les valeurs manquantes (`isnull().sum()`) et comprendre pourquoi elles existent | Ne pas supprimer toutes les lignes avec NaN | [x] |
| 1.8 | Produire des statistiques descriptives (`describe()`, `value_counts()`) | Interpréter les statistiques descriptives sur la target sans erreurs techniques | [x] |
| 1.9 | Créer des visualisations adaptées (quanti/quanti, quanti/quali, quali/quali) | Graphiques avec axes, titres, échelles et légendes cohérents | [x] |
| 1.10 | Identifier et supprimer les bâtiments avec des valeurs incohérentes | - | [x] |
| 1.11 | Conserver une trace du nombre de lignes avant et après chaque filtrage/nettoyage | Expliquer la démarche de nettoyage de façon cohérente | [x] |

**Ressource** : Chapitre "Améliorez un jeu de données" du cours d'initiation au ML

---

## Etape 2 : Feature Engineering

**Compétences visées** : Appliquer des analyses statistiques descriptives / Préparer les jeux de données

| # | Tâche | Indicateur d'évaluation | Fait |
|---|-------|------------------------|------|
| 2.1 | Créer au moins 3 nouvelles features à partir de celles existantes | Au moins 3 nouvelles features créées | [ ] |
| 2.2 | Couvrir plusieurs catégories d'informations (localisation, temporalité, structure...) | Satisfait de la qualité des features | [ ] |
| 2.3 | Créer des features binaires/proportions pour les bâtiments à usages multiples | Présenter des exemples de feature engineering | [ ] |
| 2.4 | Compresser les features catégorielles à haute cardinalité en tranches de valeurs | - | [ ] |
| 2.5 | Créer des features indiquant les types de sources d'énergie (sans les valeurs de consommation) | Pas de data leakage | [ ] |
| 2.6 | Vérifier l'absence de data leakage sur toutes les features créées | Pas de feature calculée à partir de la consommation d'énergie | [ ] |

**Ressources** : Section "Feature Engineering" des cours d'initiation et avancé

---

## Etape 3 : Préparation des features pour la modélisation

**Compétences visées** : Préparer les jeux de données / Automatiser le processus de nettoyage

| # | Tâche | Indicateur d'évaluation | Fait |
|---|-------|------------------------|------|
| 3.1 | Traiter les outliers (IQR, z-score ou quantiles) sans trop réduire le dataset | Equilibre entre conservation et nettoyage des données | [ ] |
| 3.2 | Dégager des tendances dans les données (feature vs target) | - | [ ] |
| 3.3 | Encoder les features catégorielles (OneHotEncoder ou LabelEncoder selon la nature) | Encodage avec méthode adaptée à la nature des features | [ ] |
| 3.4 | Utiliser `max_categories` du OneHotEncoder pour les features à haute cardinalité | - | [ ] |
| 3.5 | Normaliser les features si nécessaire | Features normalisées si nécessaire | [ ] |
| 3.6 | Vérifier la matrice de corrélation (uniquement sur features numériques) | - | [ ] |
| 3.7 | Etre capable d'expliquer et justifier chaque choix fait jusqu'ici | Justifier la qualité de la préparation en vue de la modélisation | [ ] |

**Ressource** : Chapitre "Transformez les variables pour faciliter l'apprentissage du modèle"

---

## Etape 4 : Comparaison de plusieurs modèles supervisés

**Compétences visées** : Choisir un algorithme adapté / Définir la procédure d'entraînement

| # | Tâche | Indicateur d'évaluation | Fait |
|---|-------|------------------------|------|
| 4.1 | Séparer les données en train/test | - | [ ] |
| 4.2 | Commencer par un modèle linéaire (régression linéaire) | - | [ ] |
| 4.3 | Tester au moins 3 modèles de catégories différentes | Au moins 3 modèles testés | [ ] |
| 4.4 | Mettre en place une validation croisée (`cross_validate`) | Validation croisée mise en place | [ ] |
| 4.5 | Utiliser plusieurs métriques d'évaluation (R2, MAE...) | Plusieurs métriques utilisées pour comparer les modèles | [ ] |
| 4.6 | Fixer le `random_state` pour la reproductibilité | - | [ ] |
| 4.7 | S'assurer de la cohérence : mêmes données, mêmes métriques pour chaque modèle | Comparaison cohérente | [ ] |
| 4.8 | Refactorer le code dans une fonction réutilisable | - | [ ] |

**Ressources** : Chapitre "Augmentez la robustesse de vos modèles" + doc `cross_validate`

---

## Etape 5 : Optimisation et interprétation du modèle

**Compétences visées** : Choisir un algorithme adapté / Définir la procédure d'entraînement

| # | Tâche | Indicateur d'évaluation | Fait |
|---|-------|------------------------|------|
| 5.1 | Tester une petite grille GridSearchCV (~10 combinaisons) pour valider le code | - | [ ] |
| 5.2 | Lancer la GridSearchCV à grande échelle (100-500 combinaisons max) | Hyperparamètres optimisés via Grid Search | [ ] |
| 5.3 | Identifier les meilleurs hyperparamètres | - | [ ] |
| 5.4 | Calculer la feature importance globale du meilleur modèle | Feature importance globale identifiée | [ ] |
| 5.5 | Représenter la feature importance sous forme d'histogramme | - | [ ] |
| 5.6 | Interpréter les features les plus influentes | Capable de présenter la feature importance | [ ] |

**Ressources** : Chapitre "Augmentez la robustesse de vos modèles" + doc `GridSearchCV`

---

## Etape 6 : Formalisation des résultats (Présentation PPT)

**Compétences visées** : Synthétiser et simplifier ses résultats

| # | Tâche | Indicateur d'évaluation | Fait |
|---|-------|------------------------|------|
| 6.1 | Présenter le contexte du projet et le contenu de la donnée | - | [ ] |
| 6.2 | Résumer les résultats de l'analyse exploratoire | Expliquer la démarche de nettoyage de façon cohérente | [ ] |
| 6.3 | Expliquer la préparation de la donnée | Présenter les transformations nécessaires à la modélisation | [ ] |
| 6.4 | Présenter les groupes de features (avec exemples) plutôt que chaque feature | Présenter des exemples de feature engineering | [ ] |
| 6.5 | Résumer les métriques de performances dans un tableau | Interpréter les métriques de performances | [ ] |
| 6.6 | Présenter la comparaison et l'optimisation des modèles | Présenter comment les modèles ont été comparés et optimisés | [ ] |
| 6.7 | Présenter la feature importance du meilleur modèle | Présenter une méthode de feature importance globale | [ ] |
| 6.8 | Justifier l'approche de modélisation et citer les hypothèses | Justifier l'approche de modélisation | [ ] |
| 6.9 | Utiliser du storytelling (donner du sens métier aux résultats) | Eléments de storytelling dans la présentation | [ ] |
| 6.10 | S'assurer que les graphiques sont lisibles et cohérents | Graphiques adaptés au message | [ ] |
| 6.11 | Rester concis et adapté au temps de soutenance | - | [ ] |

**Ressources** : Cours "Communiquez et formalisez vos idées par le storytelling" + "Améliorez l'impact de vos présentations"

---

## Récapitulatif des livrables

| Livrable | Statut |
|----------|--------|
| Notebook - Analyse exploratoire | [ ] |
| Notebook - Feature Engineering | [ ] |
| Notebook - Préparation des features | [ ] |
| Notebook - Comparaison de modèles | [ ] |
| Notebook - Optimisation et interprétation | [ ] |
| Présentation PPT | [ ] |
