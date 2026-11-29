# Prédiction des délais de livraison Olist

Projet d’apprentissage automatique de **Pacôme Cailleteau et Nicolas CHUSSEAU**, FIL A3 à IMT Atlantique, année 2026–2027.

## Exécuter le projet

[Ouvrir le notebook principal dans Google Colab](https://colab.research.google.com/github/PacomeCailleteau/olist-delivery-prediction/blob/main/olist_delivery_prediction.ipynb)

[Ouvrir le notebook des essais dans Google Colab](https://colab.research.google.com/github/PacomeCailleteau/olist-delivery-prediction/blob/main/essais_et_limites.ipynb)

Dans Colab, choisir **Exécution > Tout exécuter**. La première cellule installe les versions nécessaires. Les données sont chargées depuis ce dépôt et leurs empreintes sont vérifiées. Aucun compte Kaggle ni montage Google Drive n'est nécessaire.

En local, utiliser Python 3.11 dans un environnement virtuel, installer `requirements.txt`, puis ouvrir le notebook avec Jupyter ou un IDE compatible. Le notebook est autonome et s'exécute depuis la racine du dépôt. Les optimisations et les courbes demandent plusieurs minutes selon le processeur.

## Objectifs et données

- **Régression** pour estimer le délai réel de livraison, en jours depuis l'achat.
- **Classification** pour prédire si la livraison dépassera la date calendaire promise.

La préparation conserve une ligne par commande livrée admissible et construit **onze variables explicatives**, sept numériques et quatre catégorielles. Les commandes d'un même client restent dans une seule partition.

Les trois tables originales versionnées sont celles des commandes, des articles et des clients. La source contient environ 100 000 commandes réelles anonymisées au Brésil entre 2016 et 2018.

[Jeu original publié par Olist sur Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

[Sources, version, empreintes et licence des données](data/README.md)

## Livrables

| Fichier | Contenu |
|---|---|
| `olist_delivery_prediction.ipynb` | Préparation, EDA, ACP, clustering, anomalies, modèles, optimisation et évaluation |
| `essais_et_limites.ipynb` | Erreurs de jointure et de dates, ablations et variantes moins concluantes |
| `data/raw/` | Trois CSV originaux compressés sans modification |
| `data/manifest.json` | Source et SHA-256 des CSV décompressés |
| `data/processed/olist_orders_model.csv.gz` | Table par commande reconstruite par le notebook |
| `results/` | Audits, métriques et recherches exportés par les notebooks |

## Méthode

Le protocole réserve environ 20 % des observations au test et utilise une validation croisée imbriquée à **3 plis externes et 2 plis internes**, identiques pour tous les modèles. Les imputations, transformations et encodages sont appris dans chaque pli. Les recherches évaluent jusqu'à quatre configurations par modèle. Les ajustements finaux utilisent tout le développement.

Chaque tâche compare une référence naïve, un modèle linéaire régularisé, sa variante polynomiale, une forêt aléatoire et un gradient boosting par histogrammes. Le notebook inclut les courbes d'apprentissage et des graphiques en coordonnées parallèles pour les hyperparamètres. Les modèles sont choisis sur validation avant la comparaison finale sur test.

Le périmètre couvre d'autres clients du même historique de commandes livrées. La disponibilité exacte à l'achat des valeurs de l'export et la généralisation à une période future restent à vérifier avant un usage opérationnel. Le test est considéré comme consulté après l'exécution de la section d'évaluation finale.

## Références et assistance

[Camille Le Roy, prédiction des retards avec XGBoost](https://camille-le-roy.github.io/projects/ecommerce_predicting_delivery_delay/)

[Validation croisée imbriquée, documentation scikit-learn](https://scikit-learn.org/1.7/auto_examples/model_selection/plot_nested_cross_validation_iris.html)

Le lien historique `fang2544/delivery-delay-prediction` renvoie un 404 lors de la vérification du 29 novembre 2026. Les différences de variables et d'instant de prédiction empêchent une comparaison directe des scores publiés avec les nôtres.

Le code et les explications ont été préparés avec l'assistance d'une IA. Les auteurs doivent relire, comprendre et pouvoir défendre la méthodologie et les limites.
