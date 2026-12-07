# Prédiction des délais de livraison Olist

Projet réalisé par **Pacôme Cailleteau et Nicolas CHUSSEAU**, en FIL A3 à IMT Atlantique en 2026-2027. À partir des données Olist, nous cherchons à estimer le délai de livraison en jours et à repérer les commandes qui arriveront après le jour promis.

[Ouvrir notre notebook principal dans Google Colab](https://colab.research.google.com/github/PacomeCailleteau/olist-delivery-prediction/blob/main/olist_delivery_prediction.ipynb)

[Ouvrir notre notebook des essais dans Google Colab](https://colab.research.google.com/github/PacomeCailleteau/olist-delivery-prediction/blob/main/essais_et_limites.ipynb)

Dans Colab, choisir **Exécution → Tout exécuter**. Les données se chargent automatiquement depuis ce dépôt. En local, ouvrir le notebook depuis la racine du dépôt dans un environnement Jupyter, avec les versions de `requirements.txt`. La recherche de paramètres et les courbes d'apprentissage demandent plusieurs minutes.

## Notre démarche

1. Agrégation des articles et jointure des commandes avec les paniers et les clients. La table obtenue compte 96 470 commandes livrées exploitables, avec onze variables explicatives et deux cibles.
2. Répartition des commandes par client entre entraînement, validation et test. L'exploration couvre les distributions, les valeurs manquantes et atypiques, les corrélations et les profils obtenus avec l'ACP et K-means.
3. Comparaison des références naïves, des modèles linéaires régularisés et de leurs variantes polynomiales, des forêts et du gradient boosting. Les paramètres sont réglés par validation croisée imbriquée, avec les mêmes plis groupés.
4. Analyse des graphiques en coordonnées parallèles, des courbes d'apprentissage et des scores de tous les modèles sur le test.

Nous avons réglé les modèles sur les données de développement (entraînement et validation) et réservé le jeu de test à la comparaison finale de cette version. Il s’agit d’une évaluation rétrospective sur l’historique Olist. Les scores du test portent sur des commandes passées de clients distincts de ceux du développement.

Le notebook des essais explique deux choix de préparation, l'agrégation des articles avant la jointure et la définition du retard en jours calendaires. La comparaison des scores sur la validation, avec et sans réduction à deux axes, motive l'usage de l'ACP pour la visualisation.

## Fichiers et données

| Fichier ou dossier | Contenu |
|---|---|
| `olist_delivery_prediction.ipynb` | Notre rendu principal, de la préparation des données à l'évaluation finale |
| [`essais_et_limites.ipynb`](essais_et_limites.ipynb) | Les essais qui motivent nos choix de préparation et l'usage de l'ACP |
| `data/raw/` | Trois CSV d'origine compressés |
| `data/processed/` et `results/` | Table et résultats archivés du rendu intermédiaire |

[Provenance, version et licence des données](data/README.md)

Nous avons consulté le [projet de Camille Le Roy](https://camille-le-roy.github.io/projects/ecommerce_predicting_delivery_delay/), qui utilise XGBoost et davantage de variables logistiques. Notre étude ajoute l'estimation du délai en jours et se limite aux variables supposées disponibles à l'achat.

Nous avons utilisé l’intelligence artificielle pour rédiger du code et comprendre certaines notions.
