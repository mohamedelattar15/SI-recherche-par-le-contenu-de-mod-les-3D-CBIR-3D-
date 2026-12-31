# 03 — Dataset : téléchargement et préparation

## Source officielle

Le sujet du cours donne l'adresse :

https://www.ipet.gr/~akoutsou/benchmark/

Ouvrir cette page et suivre le lien de téléchargement proposé. Ne pas supposer qu'une URL directe de ZIP reste valide.

## Procédure

1. Ouvrir la page du benchmark.
2. Repérer la section de téléchargement.
3. Télécharger l'archive et lire les éventuelles instructions/licences.
4. Extraire l'archive dans `dataset/raw/`.
5. Conserver l'archive originale.
6. Examiner les extensions et l'arborescence réelles.

## Inspection obligatoire

Produire un inventaire indiquant :
- nombre total de fichiers ;
- extensions présentes ;
- nombre de modèles par dossier ;
- fichiers absents ou illisibles ;
- métadonnées ou fichiers de classification disponibles ;
- unités et conventions géométriques si elles sont documentées.

Ne pas annoncer un nombre de modèles ou une liste de catégories avant d'avoir vérifié l'archive téléchargée.

## Choisir 5 à 7 sous-dossiers

Le sujet demande entre cinq et sept sous-dossiers pour les tests.

1. Lister les sous-dossiers.
2. Compter les modèles exploitables dans chacun.
3. Choisir cinq catégories avec un effectif raisonnable.
4. Ajouter une ou deux catégories si le volume reste gérable.
5. Expliquer les critères de sélection dans le rapport.

Si les dossiers représentent des catégories, elles peuvent servir à définir la pertinence : deux modèles d'une même catégorie sont considérés pertinents. Vérifier cette interprétation dans les métadonnées et expliquer que l'appartenance à une catégorie ne signifie pas nécessairement une identité géométrique.

> **Constat sur le dataset local (`3DPotteryDataset_v_1/3D Models`) :** 37 sous-dossiers de fichiers `.obj` sont présents. Le dossier `All Models` (1012 fichiers) est un agrégateur et doit être exclu de la sélection. Les dossiers `Abstract` et `Other` regroupent des formes hétérogènes ; privilégier des catégories homogènes et suffisamment peuplées (par exemple parmi `Amphora`, `Alabastron`, `Kalathos`, `Modern-Vase`, `Modern-Glass`, `Psykter`, `Native American - Bottle`).

## Organisation locale

```text
dataset/
├── raw/
├── selected/
├── processed/
│   ├── normalized/
│   ├── voxels/
│   └── skeletons/
└── metadata/
    ├── inventory.csv
    └── ground_truth.csv
```

## Formats

Ne pas supposer que tous les fichiers sont OBJ. Vérifier les extensions et confirmer que la bibliothèque sait lire sommets, faces et composants. Vérifier aussi les unités, les maillages ouverts et les géométries dégénérées.

## Contrôles de qualité

Pour chaque modèle : vérifier qu'il s'ouvre, contient sommets et faces, possède des coordonnées finies et que son volume peut être calculé si nécessaire. Journaliser les erreurs sans arrêter le traitement de toute la base.

Exemple de colonnes CSV :

```text
model_id,relative_path,category,format,n_vertices,n_faces,is_watertight,status
```
