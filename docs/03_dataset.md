# 03 — Dataset et sélection du corpus

## Sources et inspection

Le sujet indique `http://www.ipet.gr/~akoutsou/benchmark/`. Une copie locale est présente à `3DPotteryDataset_v_1/`. Les en-têtes de deux OBJ examinés indiquent « 3D Pottery Benchmark Ver. 1.0 ». Cette inspection locale ne constitue pas une vérification de la provenance du téléchargement ou de sa licence.

Comptages exécutés le 1er janvier 2027 avec PowerShell et Python standard :

| Élément observé | Effectif |
|---|---:|
| Sous-dossiers de `3D Models/`, agrégateur compris | 37 |
| Fichiers OBJ dans `All Models/` | 1 012 |
| Fichiers OBJ dans les 36 autres dossiers | 1 012 |
| Noms de fichiers distincts dans ces 36 dossiers | 1 012 |
| Fichiers JPG dans `Thumbnails/` | 1 012 |
| Fichiers de métadonnées à la racine | 1 XLS et 2 TXT |

Les ensembles de noms OBJ des catégories et de l'agrégateur sont égaux. L'identité des contenus n'a pas été contrôlée par empreinte. Indexer les catégories sélectionnées, sans ajouter `All Models` comme catégorie. L'[inventaire par dossier](inventaire_dataset.csv) décrit des fichiers présents, pas des géométries validées.

Les fichiers disponibles sont `3D Pottery_Groundtruth_and_Metadata.xls`, `Database_vessels_sorted_per_id_and_groundtruth.txt` et `Vessel Categories.txt`. Les premières lignes du fichier de correspondance contiennent identifiant, nom OBJ et catégorie. Contrôler toutes les lignes et les correspondances avant de produire la vérité terrain ; la simple liste des catégories ne prouve pas leur présence dans les dossiers.

## Six dossiers proposés

| Dossier exact | Fichiers OBJ observés | Motif de la proposition |
|---|---:|---|
| Alabastron | 55 | Effectif permettant plusieurs requêtes |
| Amphora | 96 | Catégorie de référence plus représentée |
| Kalathos | 54 | Diversifier les familles de récipients |
| Modern-Glass | 48 | Ajouter des formes modernes |
| Native American - Bottle | 36 | Diversifier l'origine des formes |
| Psykter | 48 | Compléter les six classes |
| **Total avant validation** | **337** | **Six sous-dossiers, dans la plage imposée** |

Ce choix est une proposition d'implémentation. L'homogénéité géométrique et la lisibilité ne sont pas encore démontrées. La sélection devra être confirmée après examen de modèles représentatifs et des métadonnées. `Abstract` et `Other` sont écartés de cette proposition parce que leurs étiquettes sont peu spécifiques ; il ne s'agit pas d'une conclusion mesurée sur leur qualité.

## Organisation retenue

Conserver le dataset à son emplacement actuel, ignoré par Git. Ne pas créer de deuxième copie `dataset/raw/` ou `selected/`. Un futur manifeste versionné sous `Perceptra/configs/cbir3d/` contiendra chemins relatifs, identifiants, catégories et empreintes. La configuration résoudra les chemins à partir d'une racine de données explicite.

Les sorties iront sous le stockage configuré de Perceptra, dans `cbir3d/processed/`, `cbir3d/indexes/` et `cbir3d/experiments/`. L'archive d'origine, si disponible, reste une source locale ; elle n'est pas requise pour la réorganisation documentaire.

## Contrôles avant ingestion

Pour chaque modèle : lecture effective des sommets/faces, coordonnées finies, étendue non nulle, composants, faces dégénérées, fermeture et orientation. La présence d'un fichier OBJ ne garantit ni un volume bien défini ni un maillage fermé. Les deux en-têtes examinés ne permettent pas de généraliser ces propriétés.

Vérifier les noms avec espaces et les éventuelles ressources externes référencées par les OBJ. Le chargeur ne doit pas dépendre de textures pour calculer les descripteurs de forme. Détecter les doublons par empreinte ; résoudre les étiquettes contradictoires avant évaluation.

Le futur inventaire par modèle indiquera : identifiant, chemin relatif, classe, empreinte, sommets/faces, fermeture, statut et raison d'exclusion. Les effectifs finaux seront recalculés après validation ; le nombre 337 ne doit jamais être présenté comme le nombre de modèles déjà indexés.
