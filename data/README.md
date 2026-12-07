# Données Olist

Nous utilisons les données originales publiées par Olist et ses contributeurs sur [Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce).

Nous conservons la licence [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) et l’attribution à Olist et aux contributeurs du jeu Kaggle pour les copies brutes et les données dérivées de ce dossier.

## Version de notre jeu de données

Nous avons téléchargé l’archive Kaggle le 29 novembre 2026 et retenu trois fichiers dans `raw/`. Nous les avons compressés en gzip en conservant exactement les octets des CSV originaux. Nous enregistrons dans `manifest.json` leur empreinte SHA-256 après décompression, leur taille et leur source. Le notebook charge les fichiers GitHub dans la version figée `4a9d15a1a04a6f4f9a18c49d639d0a14320008c3`, ou les copies locales lorsqu'elles sont présentes.

| Fichier | Unité |
|---|---|
| `olist_orders_dataset.csv.gz` | Une commande et ses dates de suivi |
| `olist_order_items_dataset.csv.gz` | Une unité vendue dans une commande |
| `olist_customers_dataset.csv.gz` | Un identifiant client par commande, avec identifiant client stable et localisation |

Nous conservons `processed/olist_orders_model.csv.gz`, issu du rendu intermédiaire, pour reproduire l'essai de réduction de dimension. Ce fichier contient une ligne par commande livrée exploitable, onze variables candidates, deux cibles et deux identifiants utilisés pour les contrôles et le découpage par client.

Le jeu original comprend aussi les produits, les vendeurs, les paiements et les avis. Pour les intégrer, nous devrions vérifier le grain des tables, leur qualité et la disponibilité des informations au moment de l’achat.

## Chargement de nos données

Dans Colab, nous chargeons automatiquement les trois CSV compressés depuis GitHub avec `pandas.read_csv`. En local, nous privilégions les fichiers déjà présents. Dans le notebook principal, nous reconstruisons le DataFrame à partir des trois CSV et affichons les résultats du rendu final directement dans les cellules. Le dossier `results/` conserve les tableaux du rendu intermédiaire.
