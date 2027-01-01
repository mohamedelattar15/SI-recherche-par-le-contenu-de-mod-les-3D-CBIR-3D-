# 08 — Architecture intégrée à Perceptra

## Décision structurante

Conserver `Perceptra/` comme application unique. Ajouter le domaine 3D dans ses couches existantes, sans déplacer le code image ni créer un second `src/` ou `app/` à la racine.

```mermaid
flowchart TD
    UI[Tableau de bord SvelteKit] --> IMG[Fonctionnalités images existantes]
    UI --> WEB[Catalogue, détail et recherche 3D]
    WEB --> API[Blueprints Flask 3D]
    API --> QUERY[Service de recherche 3D]
    CLI[Préparation hors requête HTTP] --> LOAD[Validation des modèles]
    LOAD --> PRE[Normalisation, voxels, squelette]
    PRE --> DESC[Descripteurs 3D]
    DESC --> DB[SQLAlchemy et stockage existants]
    DB --> INDEX[Index numérique versionné]
    QUERY --> INDEX
    QUERY --> DB
    INDEX --> EVAL[Évaluation reproductible]
```

## Implantation cible — à créer ultérieurement

```text
Perceptra/
├── src/
│   ├── app.py                         # enregistrement des blueprints
│   ├── cli.py                         # futur groupe 3D distinct de dataset image
│   ├── models/
│   │   └── shape3d.py                 # Model3D, ProcessingRun3D, Descriptor3D
│   ├── routes/
│   │   ├── models3d.py                # catalogue, détail, représentations, vecteurs
│   │   └── query3d.py                 # configuration et recherche
│   └── services/
│       ├── storage.py                # abstraction existante réutilisée
│       └── cbir3d/
│           ├── loading.py            # lecture et validation
│           ├── preprocessing.py      # transformations
│           ├── descriptors/
│           │   ├── moment_invariants.py
│           │   ├── geometric_parameters.py
│           │   └── principal_moments.py
│           ├── indexing.py           # matrice, identifiants, scaler, versions
│           ├── search.py             # distances, fusion, exclusion et tri
│           ├── service.py            # orchestration base et stockage
│           └── evaluation.py         # métriques et expériences
├── migrations/versions/              # migrations additives
├── tests/                           # tests 3D et non-régression image
├── configs/cbir3d/                   # futurs paramètres et manifeste versionnés
├── storage/cbir3d/                   # futures sorties lourdes locales ignorées
└── web/src/
    ├── lib/models3d.ts               # futur client typé
    ├── lib/query3d.ts                # futur client de recherche
    └── routes/(dashboard)/dashboard/3d/
        ├── +page.svelte             # catalogue
        ├── models/[id]/+page.svelte  # détail
        ├── search/+page.svelte       # recherche
        └── evaluation/+page.svelte   # consultation des expériences
```

Cette arborescence décrit la cible, pas des fichiers déjà créés. Scinder `preprocessing.py` si sa taille le justifie ; éviter les abstractions sans besoin concret. Les contrats du document 09 donnent les entités minimales.

## Flux de préparation

1. Lire le manifeste, contrôler les fichiers et les métadonnées.
2. Valider chaque modèle, attribuer son identité et enregistrer les erreurs.
3. Produire représentations et vecteurs avec une configuration versionnée.
4. Persister métadonnées et descripteurs ; stocker les représentations sur disque.
5. Construire un index homogène avec les paramètres de standardisation.
6. Activer l'index après validation complète ; garder l'ancien si la reconstruction échoue.

Les calculs du benchmark passent par une future extension de la CLI existante, hors des requêtes HTTP. Aucune file de tâches supplémentaire n'est prévue à ce stade.

## Flux de recherche

L'interface envoie modèle requête, méthode et k. Le backend contrôle l'accès, charge les vecteurs compatibles, calcule les distances et exclut la requête. Il retourne rang, distances et références des modèles. Les représentations déjà calculées ne sont pas recalculées à chaque recherche.

Un futur import externe applique le pipeline exact de l'index. Si le calcul est long, il doit présenter un statut consultable avant recherche ; aucun temps de réponse n'est garanti sans mesure.

## Écrans

| Écran proposé | Contenu |
|---|---|
| Catalogue | Catégorie, aperçu disponible, nom, état, action de requête |
| Détail | Métadonnées, original/normalisé/voxels/squelette disponibles, valeurs nommées des descripteurs et versions |
| Recherche | Requête, famille ou fusion, k, résultats classés et distances |
| Évaluation | Configuration, effectifs, exclusions, tableaux E1–E4 et graphiques réellement produits |

Ajouter les liens à la sidebar, garder authentification, composants, langues et style existants. Les filtres de catalogue ne restreignent pas silencieusement l'évaluation à la classe de la requête.

## Stockage et configuration

Le dataset reste à `3DPotteryDataset_v_1/`. Une configuration fournit sa racine ; aucun chemin utilisateur absolu n'est codé. Les petits manifestes et paramètres iront dans `Perceptra/configs/cbir3d/`.

Sous le stockage configuré de Perceptra, proposer `cbir3d/processed/`, `cbir3d/indexes/` et `cbir3d/experiments/`. Les données lourdes restent locales. Les figures/tableaux choisis pour le rapport seront exportés explicitement après les expériences.

Le plan d'exécution se trouve uniquement dans [PLAN_DE_DEVELOPPEMENT.md](../PLAN_DE_DEVELOPPEMENT.md).
