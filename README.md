# Prédiction des délais de livraison Olist

Nous réalisons ce projet d’apprentissage automatique en binôme, **Pacôme Cailleteau et Nicolas CHUSSEAU**, en FIL A3 à IMT Atlantique pour l’année 2026–2027.

## Exécuter notre projet

[Ouvrir notre notebook principal dans Google Colab](https://colab.research.google.com/github/PacomeCailleteau/olist-delivery-prediction/blob/main/olist_delivery_prediction.ipynb)

[Ouvrir notre notebook des essais dans Google Colab](https://colab.research.google.com/github/PacomeCailleteau/olist-delivery-prediction/blob/main/essais_et_limites.ipynb)

Dans Colab, nous lançons les cellules avec **Exécution > Tout exécuter**. Nous installons les versions nécessaires dans la première cellule, puis nous chargeons automatiquement les données depuis GitHub et vérifions leurs empreintes.

En local, nous utilisons Python 3.11 dans un environnement virtuel et les dépendances de `requirements.txt`. Nous ouvrons ensuite le notebook avec Jupyter ou un IDE compatible, depuis la racine du dépôt. Les optimisations et les courbes demandent plusieurs minutes selon le processeur.

## Nos objectifs et nos données

Nous abordons le problème de deux façons.

- **Régression** pour estimer le délai réel de livraison, en jours depuis l’achat.
- **Classification** pour prédire si la livraison dépassera la date calendaire promise.

Nous construisons une table avec une ligne par commande livrée admissible et **onze variables explicatives**, sept numériques et quatre catégorielles. Nous gardons les commandes d’un même client dans une seule partition lors des découpages.

Nous utilisons trois tables originales, celles des commandes, des articles et des clients. Le jeu de données contient environ 100 000 commandes réelles anonymisées, passées au Brésil entre 2016 et 2018.

[Jeu original publié par Olist sur Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

[Sources, version, empreintes et licence des données](data/README.md)

## Nos livrables

| Fichier | Contenu |
|---|---|
| `olist_delivery_prediction.ipynb` | Préparation, EDA, ACP, clustering, anomalies, modèles, optimisation et évaluation |
| `essais_et_limites.ipynb` | Erreurs de jointure et de dates, ablations et variantes moins concluantes |
| `data/raw/` | Trois CSV originaux compressés sans modification |
| `data/manifest.json` | Source et SHA-256 des CSV décompressés |
| `data/processed/olist_orders_model.csv.gz` | Table par commande que nous reconstruisons dans le notebook |
| `results/` | Audits, métriques et recherches que nous exportons depuis les notebooks |

## Notre méthode

Nous réservons environ 20 % des observations au test et utilisons une validation croisée imbriquée à **3 plis externes et 2 plis internes**, identiques pour tous les modèles. Nous ajustons les imputations, transformations et encodages dans chaque pli. Nous évaluons jusqu’à quatre configurations par modèle, puis réajustons les modèles retenus sur tout le jeu de développement.

Pour chaque tâche, nous comparons une référence naïve, un modèle linéaire régularisé, sa variante polynomiale, une forêt aléatoire et un gradient boosting par histogrammes. Nous présentons les courbes d’apprentissage et les recherches d’hyperparamètres avec des graphiques en coordonnées parallèles. Nous choisissons les modèles sur validation avant notre comparaison finale sur test.

Nous évaluons la généralisation à d’autres clients du même historique de commandes livrées. Avant une utilisation opérationnelle, nous devrions confirmer que les valeurs exportées étaient bien disponibles à l’achat et évaluer la généralisation à une période future. Après notre évaluation finale, nous considérons le jeu de test comme déjà consulté.

## Nos références

[Camille Le Roy, prédiction des retards avec XGBoost](https://camille-le-roy.github.io/projects/ecommerce_predicting_delivery_delay/)

[Validation croisée imbriquée, documentation scikit-learn](https://scikit-learn.org/1.7/auto_examples/model_selection/plot_nested_cross_validation_iris.html)

## Utilisation de l’intelligence artificielle

Nous nous sommes aidés de l’intelligence artificielle pour rédiger du code et pour comprendre certaines notions.
