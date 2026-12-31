# Mini-projet SI — Recherche par le contenu de modèles 3D

Guide de compréhension, de conception et de réalisation du mini-projet.  
**Échéance annoncée : 16 janvier 2027.**

## Objectif

Développer une extension de l'application Web du premier mini-projet afin de rechercher des modèles 3D similaires à partir de leur forme.

Le système doit charger une base de modèles, prétraiter chaque modèle, calculer au moins **3 des 4 descripteurs** de l'article, stocker et indexer les vecteurs, comparer une requête aux modèles de la base, afficher les plus proches et évaluer les performances.

## Parcours de lecture

| Fichier | Sujet |
|---|---|
| [01 — Comprendre le sujet](docs/01_comprendre_le_projet.md) | Problème, objectifs, livrables |
| [02 — Article et synthèse critique](docs/02_article_et_etat_de_art.md) | Article, idées, forces et limites |
| [03 — Dataset](docs/03_dataset.md) | Téléchargement, formats, catégories |
| [04 — Prétraitement 3D](docs/04_pretraitement_3d.md) | Normalisation, voxelisation, squelettisation |
| [05 — Descripteurs](docs/05_descripteurs.md) | Les quatre descripteurs |
| [06 — Indexation et recherche](docs/06_indexation_recherche.md) | Vecteurs, distances, fusion |
| [07 — Évaluation et expériences](docs/07_evaluation_experiences.md) | Precision, Recall, AP, mAP |
| [08 — Architecture et plan](docs/08_architecture_plan.md) | Code, tests et rapport |

## Pipeline général

```text
Dataset 3D
  -> inspection et validation
  -> normalisation
  -> voxelisation
  -> squelettisation
  -> calcul d'au moins 3 descripteurs
  -> stockage et indexation
  -> extraction des descripteurs de la requête
  -> calcul des distances et classement
  -> affichage et évaluation
```

## Technologies de départ

- `trimesh` : lecture et manipulation de maillages ;
- `numpy`, `scipy` : calculs numériques, matrices et distances ;
- `scikit-image` : traitement de volumes, à vérifier pour le thinning 3D ;
- `networkx` : graphe squelettique si le 4e descripteur est implémenté ;
- `sqlite3` : stockage ;
- `plotly` ou `pyvista` : visualisation 3D ;
- `flask` : intégration Web.

Les bibliothèques ne remplacent pas les formules de l'article. Documenter précisément les fonctions et paramètres utilisés.

## Décisions à valider

- formats réels des fichiers ;
- 5 à 7 sous-dossiers choisis ;
- résolution voxel ;
- méthode de squelettisation 3D ;
- définition exacte des rapports géométriques ;
- normalisation des distances ;
- vérité terrain et pertinence ;
- méthode de fusion des descripteurs.

Ne pas inventer de résultats : toutes les performances doivent provenir des expériences exécutées.

## Livrables

- rapport PDF de 8 à 15 pages ;
- dossier du projet avec code commenté ;
- intégration à l'application Web du premier mini-projet ;
- tableaux, courbes et résultats expérimentaux ;
- bibliographie avec notes de fin.

## Sources

Article fourni dans le cours : *Content-based Three-dimensional Engineering Shape Search* (PDF joint).  
Dataset indiqué dans le sujet : https://www.ipet.gr/~akoutsou/benchmark/

## Pilotage du développement

- [Plan de développement](PLAN_DE_DEVELOPPEMENT.md) — étapes, validations et livrables.
- [AGENTS.md](AGENTS.md) — règles à suivre par les agents IA et les contributeurs.
