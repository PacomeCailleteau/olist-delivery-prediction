# Prédiction des délais de livraison Olist

Nous réalisons ce projet en binôme, **Pacôme Cailleteau et Nicolas CHUSSEAU**, en FIL A3 à IMT Atlantique en 2026-2027. À partir des données Olist, nous estimons le délai de livraison en jours et nous cherchons à repérer les commandes qui arriveront après le jour promis.

[Ouvrir notre notebook principal dans Google Colab](https://colab.research.google.com/github/PacomeCailleteau/olist-delivery-prediction/blob/main/olist_delivery_prediction.ipynb)

[Ouvrir notre notebook des essais dans Google Colab](https://colab.research.google.com/github/PacomeCailleteau/olist-delivery-prediction/blob/main/essais_et_limites.ipynb)

Dans Colab, nous choisissons **Exécution → Tout exécuter**. Les données se chargent automatiquement depuis ce dépôt. En local, nous ouvrons le notebook depuis la racine du dépôt dans un environnement Jupyter, avec les versions de `requirements.txt`. La recherche de paramètres et les courbes d'apprentissage demandent plusieurs minutes.

## Notre démarche

1. Nous agrégeons les articles et joignons les commandes, les paniers et les clients. Nous obtenons 96 470 commandes livrées exploitables, avec onze variables explicatives et deux cibles.
2. Nous répartissons les commandes par client entre entraînement, validation et test. Nous étudions les distributions, les valeurs manquantes et atypiques, les corrélations et les profils obtenus avec l'ACP et K-means.
3. Nous comparons les références naïves, les modèles linéaires régularisés, leurs variantes polynomiales, les forêts et le gradient boosting. Nous cherchons leurs paramètres avec les mêmes plis groupés en validation croisée imbriquée.
4. Nous examinons les coordonnées parallèles, les courbes d'apprentissage et les scores de tous les modèles sur le test. Le notebook des essais montre l'effet d'une jointure directe, d'une définition du retard à l'heure près et d'une réduction à deux axes d'ACP.

Nous utilisons le test pour comparer les modèles après avoir fixé nos choix. Ce jeu a déjà été consulté lors d'une première version du projet. Nous présentons donc une évaluation rétrospective sur l'historique disponible. Une validation prospective demanderait de nouvelles commandes, observées sur une période postérieure.

## Fichiers et données

| Fichier ou dossier | Contenu |
|---|---|
| `olist_delivery_prediction.ipynb` | Notre rendu principal, de la préparation des données à l'évaluation finale |
| `essais_et_limites.ipynb` | Nos essais moins concluants |
| `data/raw/` | Trois CSV d'origine compressés |
| `data/processed/` et `results/` | Table et résultats archivés du rendu intermédiaire |

[Provenance, version et licence des données](data/README.md)

Nous avons consulté le [projet de Camille Le Roy](https://camille-le-roy.github.io/projects/ecommerce_predicting_delivery_delay/), qui utilise XGBoost et davantage de variables logistiques. Nous ajoutons l'estimation du délai en jours et retenons des variables que nous supposons disponibles à l'achat.

Nous nous sommes aidés de l’intelligence artificielle pour rédiger du code et pour comprendre certaines notions.
