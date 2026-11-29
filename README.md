# Prédiction des délais de livraison Olist

Nous réalisons ce projet en binôme, **Pacôme Cailleteau et Nicolas CHUSSEAU**, en FIL A3 à IMT Atlantique pour l'année 2026-2027.

## Notre rendu intermédiaire

[Ouvrir notre notebook dans Google Colab](https://colab.research.google.com/github/PacomeCailleteau/olist-delivery-prediction/blob/main/olist_delivery_prediction.ipynb)

Nous suivons une progression en quatre étapes, avec les méthodes vues en cours :

1. **Construire un DataFrame à partir des CSV** : chargement, contrôles des types et des valeurs manquantes, agrégation des articles, jointures, sélection des commandes et création des variables.
2. **Préparer les données** : partitions entraînement / validation / test d'environ 60 % / 20 % / 20 %, sans client commun entre elles, puis imputation, standardisation et encodage dans des pipelines.
3. **Explorer les données** : statistiques, distributions, valeurs extrêmes, déséquilibre des retards, corrélations, ACP et K-means avec comparaison des profils.
4. **Établir les premières références** : modèle naïf, modèle linéaire régularisé et forêt aléatoire pour chaque tâche, avec tableaux et graphiques sur validation.

Nous abordons deux objectifs : estimer le délai réel en jours par **régression**, et prévoir le dépassement du jour promis par **classification**. Nous utilisons Ridge et la régression logistique comme modèles linéaires, puis des forêts aléatoires comme modèles d'ensemble. Nous comparons la MAE et la RMSE pour les délais, et notamment la précision moyenne (AP), la précision et le rappel pour les retards.

## Exécuter notre notebook

Dans Colab, nous lançons **Exécution > Tout exécuter**. La première cellule installe les versions nécessaires, puis nous chargeons les données automatiquement depuis une version figée de notre dépôt GitHub.

En local, nous utilisons Python 3.11, les dépendances de `requirements.txt` et un environnement Jupyter compatible. Nous ouvrons le notebook depuis la racine du dépôt. Les fichiers de données déjà présents sont chargés en priorité. Les résultats affichés sont conservés dans le notebook et les tableaux sont exportés dans `results/`.

## Nos données

Nous utilisons trois tables originales du [jeu Olist sur Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) : commandes, articles et clients. Nous reconstruisons une ligne par commande livrée exploitable, avec **onze variables explicatives : sept numériques et quatre catégorielles**, plus les deux cibles.

Nous agrégeons les articles avant les jointures pour éviter de dupliquer les commandes. Nous excluons des entrées du modèle les identifiants et les informations postérieures à l'achat. Nous supposons que les données du panier, du transport, de l'adresse et de la date promise étaient connues à l'achat ; nous devrons confirmer cette disponibilité pour une utilisation opérationnelle.

[Provenance, version et licence des données](data/README.md)

| Fichier ou dossier | Contenu |
|---|---|
| `olist_delivery_prediction.ipynb` | Notre unique notebook pour le rendu intermédiaire, avec code, explications et résultats |
| `data/raw/` | Trois CSV originaux compressés sans modification |
| `data/manifest.json` | Source, tailles et empreintes SHA-256 des CSV décompressés |
| `data/processed/olist_orders_model.csv.gz` | DataFrame par commande reconstruit dans le notebook |
| `results/` | Contrôles des données, partitions, profils des groupes et métriques de validation |

## Limites et suite du projet

Nous étudions les délais parmi les commandes livrées, sans prévoir les annulations. Nous mesurons la généralisation à d'autres clients du même historique de 2016-2018, sans simuler une période future. Nous comparons les modèles sur validation et ne réévaluons pas le test dans ce rendu. Le test a déjà été consulté dans une première version du projet, ce qui limite son indépendance pour l'évaluation finale.

Nous couvrons les trois attentes du rendu intermédiaire : exploration et non supervisé, préparation et partitions, puis références linéaires et d'ensemble. Pour le **rendu final**, nous devrons encore travailler les améliorations de variables, les variantes polynomiales régularisées, un ensemble plus avancé, l'optimisation avec validation croisée imbriquée, les courbes d'apprentissage, les graphiques en coordonnées parallèles et l'évaluation finale. Nous documenterons alors les essais moins concluants dans un notebook séparé.

## Travail connexe

Nous avons consulté le [projet de Camille Le Roy sur les retards Olist](https://camille-le-roy.github.io/projects/ecommerce_predicting_delivery_delay/), qui utilise XGBoost et des variables logistiques supplémentaires. Nous construisons nos propres références avec les modèles du cours et traitons aussi la régression. Nous ne cherchons pas à reproduire ses scores.

## Utilisation de l'intelligence artificielle

Nous nous sommes aidés de l'intelligence artificielle pour rédiger du code et pour comprendre certaines notions.
