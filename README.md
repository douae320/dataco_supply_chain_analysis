# 📦 Analyse Supply Chain — DataCo

Analyse des **retards de livraison** et de la **rentabilité** d'une entreprise de e-commerce
à partir de 180 000 lignes de commandes, avec **Python (Pandas)**, **SQL (SQLite)** et **Seaborn**.

## 🎯 Contexte
DataCo vend des produits en ligne et les livre dans le monde entier.
L'objectif est de répondre, comme un responsable supply chain, à 5 questions métier :

1. Quelle proportion des commandes est livrée en retard ?
2. Quel mode de livraison est le plus souvent en retard, et pourquoi ?
3. Les retards dépendent-ils de la région ?
4. Quelles catégories de produits sont les plus rentables ?
5. Comment évoluent les ventes dans le temps ?

## 🗂️ Données
- Source : [DataCo Smart Supply Chain for Big Data Analysis](https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis) (Kaggle)
- 180 519 lignes × 53 colonnes (une ligne = un produit dans une commande)

## 🧹 Méthode
1. **Exploration** : structure, types, valeurs manquantes
2. **Nettoyage** : suppression des colonnes vides ou personnelles, conversion des dates,
   renommage des colonnes, suppression des espaces parasites, création d'une colonne d'écart de délai
3. **Détection d'une anomalie** : en octobre 2017, le nombre de commandes est divisé par 2,5.
   L'analyse montre un **changement de catalogue** (seulement 13 catégories sur 50 communes aux deux périodes).
   L'analyse temporelle est donc limitée à janv. 2015 – sept. 2017.
4. **Analyse** en Pandas, puis vérification des résultats en **SQL (SQLite)**
5. **KPIs et visualisations** avec Seaborn

## 📊 Résultats clés
| Indicateur | Valeur |
|---|---|
| Taux de retard global | **≈ 55 %** |
| Taux de retard en First Class | **95 %** |
| Taux de retard en Standard Class | 38 % |
| Catégorie la plus rentable (bénéfice moyen par vente) | **Fishing (≈ 44 $)** |
| Chiffre d'affaires mensuel moyen | ≈ 1 M$ |

- **Les retards viennent des délais promis, pas du transport** : la First Class prend 2 jours
  pour 1 jour promis, la Second Class 4 jours pour 2 promis. La Standard Class tient sa promesse.
- **La région n'explique pas les retards** : tous les taux sont entre 49 % et 58 %.
- **Rentabilité** : Fishing est la catégorie la plus rentable en total comme par vente ;
  Camping & Hiking et Cardio Equipment rapportent plus par vente que Cleats, malgré moins de ventes.
- **Ventes** : stables autour de 1 M$/mois, avec un creux chaque février et une hausse en 2017.

## 💡 Recommandations
1. **Revoir les délais promis** : 2 jours pour la First Class, 4 jours pour la Second Class,
   ou accélérer réellement ces modes de livraison.
2. **Mettre en avant les catégories à forte marge** (Fishing, Camping & Hiking, Cardio Equipment).
3. **Surveiller la qualité des données** : documenter les changements de catalogue pour éviter
   les fausses interprétations.

## 🛠️ Outils
Python · Pandas · SQL (SQLite) · Seaborn · Matplotlib · Kaggle Notebooks

## 📁 Contenu du dépôt
- `dataco_analysis.ipynb` : le notebook complet (exploration, nettoyage, SQL, graphiques)

## 👩‍💻 Auteure
**Douae Ait Taleb** — élève ingénieure en Smart Supply Chain & Logistics, ENSIAS
