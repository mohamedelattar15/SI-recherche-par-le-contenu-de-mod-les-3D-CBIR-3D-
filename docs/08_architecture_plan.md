# 08 — Architecture et plan de réalisation

## Architecture suggérée

```text
MiniProjet-SI/
├── README.md
├── docs/
├── dataset/
│   ├── raw/
│   ├── selected/
│   └── processed/
├── src/
│   ├── preprocessing/
│   │   ├── normalization.py
│   │   ├── voxelization.py
│   │   └── skeletonization.py
│   ├── descriptors/
│   │   ├── moment_invariants.py
│   │   ├── geometric_parameters.py
│   │   └── principal_moments.py
│   ├── indexing/
│   │   ├── storage.py
│   │   └── similarity.py
│   ├── evaluation/
│   │   ├── metrics.py
│   │   └── experiments.py
│   └── visualization/
├── app/
├── tests/
├── results/
└── requirements.txt
```

Adapter cette structure au premier mini-projet au lieu de réécrire inutilement l'application existante.

## Ordre de réalisation

### Étape 1 — Données
Télécharger, extraire, compter, vérifier les formats, choisir les catégories et créer l'inventaire CSV.

**Validation :** tous les fichiers sélectionnés sont lisibles ou les erreurs sont documentées.

### Étape 2 — Prétraitement
Implémenter normalisation, voxelisation et squelettisation 3D. Sauvegarder les sorties intermédiaires.

**Validation :** visualiser plusieurs modèles à chaque étape.

### Étape 3 — Descripteurs
Implémenter les trois descripteurs choisis et tester les dimensions, la stabilité et la reproductibilité.

**Validation :** aucun vecteur ne contient NaN ou infini.

### Étape 4 — Stockage et recherche
Enregistrer les vecteurs, calculer les distances, trier et afficher les voisins.

**Validation :** une requête retourne des résultats valides.

### Étape 5 — Évaluation
Définir la pertinence, exécuter les quatre expériences, calculer les métriques et produire tableaux et courbes.

**Validation :** même protocole pour toutes les méthodes.

### Étape 6 — Intégration Web
Ajouter la sélection/importation d'une requête, afficher le modèle, les résultats 3D ou aperçus et les distances.

### Étape 7 — Rapport
Rédiger à partir des expériences réellement exécutées.

## Tests logiciels minimaux

- chargement d'un modèle valide et rejet d'un modèle invalide ;
- normalisation reproductible ;
- dimensions voxel correctes ;
- vecteurs de dimension fixe ;
- distances finies et non négatives ;
- distance d'un vecteur avec lui-même égale à zéro ;
- tri croissant des résultats ;
- exclusion de la requête ;
- métriques correctes sur un petit exemple connu.

## Plan du rapport (8 à 15 pages)

1. Introduction.
2. État de l'art et synthèse critique.
3. Dataset et prétraitement.
4. Calcul des descripteurs.
5. Métriques d'évaluation.
6. Simulations et résultats comparatifs.
7. Conclusion.
8. Bibliographie et notes de fin.

## Checklist

- [ ] Dataset inspecté et décrit.
- [ ] Entre 5 et 7 sous-dossiers sélectionnés.
- [ ] Normalisation implémentée.
- [ ] Voxelisation implémentée.
- [ ] Squelettisation 3D implémentée.
- [ ] Au moins trois descripteurs calculés.
- [ ] Vecteurs stockés.
- [ ] Distance définie et justifiée.
- [ ] Recherche top-k fonctionnelle.
- [ ] Descripteurs évalués séparément.
- [ ] Combinaison évaluée.
- [ ] Tableaux et courbes produits.
- [ ] Code commenté et exécutable.
- [ ] Rapport PDF de 8 à 15 pages.
