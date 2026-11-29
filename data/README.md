# Données Olist

Source originale publiée par Olist et ses contributeurs sur [Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce).

Les données sont distribuées sous [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Les copies brutes et les données dérivées présentes dans ce dossier conservent cette licence, avec attribution à Olist et aux contributeurs du jeu Kaggle. La licence des données est distincte de celle du code.

## Version du projet

Les trois fichiers de `raw/` proviennent de l'archive Kaggle téléchargée le 29 novembre 2026. La compression gzip conserve exactement les octets des CSV originaux. Le fichier `manifest.json` contient leur empreinte SHA-256 après décompression, leur taille et leur source. Le notebook vérifie ces empreintes avant le chargement.

| Fichier | Unité |
|---|---|
| `olist_orders_dataset.csv.gz` | Une commande et ses dates de suivi |
| `olist_order_items_dataset.csv.gz` | Une unité vendue dans une commande |
| `olist_customers_dataset.csv.gz` | Un identifiant client par commande, avec identifiant client stable et localisation |

`processed/olist_orders_model.csv.gz` est reconstruit par le notebook. Il contient une ligne par commande livrée admissible, onze variables candidates, deux cibles et les identifiants nécessaires à l'audit et au regroupement par client. Les identifiants ne sont pas des prédicteurs.

Les fichiers originaux incluent d'autres tables, notamment produits, vendeurs, paiements et avis. Leur utilisation demanderait de reprendre les contrôles de grain, de qualité et de disponibilité au moment de l'achat.

## Accès dans Colab

Le notebook utilise les URL de fichiers de ce dépôt et vérifie les empreintes. Aucun compte Kaggle ni montage Google Drive n'est nécessaire. Lors d'une exécution locale, il privilégie les fichiers déjà présents. Les exports de préparation écrivent uniquement dans `data/processed/` et `results/`.

