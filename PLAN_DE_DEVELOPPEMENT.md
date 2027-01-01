# Plan de développement — extension 3D de Perceptra

Conception révisée le 1er janvier 2027 ; implémentation 3D à réaliser. Échéance officielle : 16 janvier 2027. Ce plan organise le travail sans remplacer l'énoncé.

## 0 — Conception et inspection

- [x] Relire l'énoncé, analyser Perceptra et extraire les sections pertinentes de l'article.
- [x] Inspecter le dataset local et compter les fichiers.
- [x] Proposer architecture intégrée, contrats et protocole.
- [ ] Confirmer les six dossiers après validation des modèles et des métadonnées.
- [ ] Contrôler visuellement les formules et résoudre les conventions ouvertes.

Références : [index documentaire](docs/README.md), [registre des décisions](docs/10_decisions_et_limites.md).

## 1 — Environnement et corpus

Vérifier versions et fichiers de verrouillage ; exécuter les contrôles du projet 1 pour établir une référence. Vérifier la compatibilité des bibliothèques 3D avant ajout. Construire un inventaire par modèle, détecter les doublons par contenu, vérifier les classes et figer un manifeste de 5 à 7 dossiers. Ne pas additionner `All Models` aux catégories.

Validation : sources préservées, effectifs réels, erreurs explicites et pertinence documentée.

## 2 — Prétraitement

Sur un échantillon de chaque catégorie, définir densité et volume ; produire normalisation, voxelisation et squelettisation. Enregistrer transformations et paramètres ; résoudre le cas des modèles ouverts avant toute division par le volume.

Validation : contrôles visuels/numériques, cas invalides et reproductibilité. La squelettisation reste dans le périmètre même sans descripteur spectral.

## 3 — Descripteurs

Implémenter les moments invariants, paramètres géométriques et moments principaux après résolution des conventions. Documenter les adaptations et préparer l'affichage des composantes et versions.

Validation : dimensions attendues 3/5/3 pour ce trio, valeurs finies, invariances appropriées et cas synthétiques connus.

## 4 — Persistance et indexation

Ajouter les entités par migration additive ; construire matrice d'index, identifiants et standardisation de corpus. Enregistrer la signature de configuration.

Validation : reconstruction déterministe, refus des vecteurs incompatibles et activation de l'index seulement après succès.

## 5 — Recherche et intégration Web

Ajouter catalogue, détail, sélection de requête et résultats dans Perceptra. Implémenter distances et fusion selon le document 06.

Validation : distances finies/non négatives, tri sans arrondi, exclusion de la requête, droits d'accès, états sans index, parcours complet et non-régression image.

## 6 — Expériences

Figer corpus commun et paramètres avant E1–E4. Mesurer P@k, R@k et mAP sur les mêmes requêtes ; conserver effectifs, exclusions et résultats par classe. Examiner la redondance entre les moments ; ne pas présupposer un gain de fusion.

Validation : métriques vérifiées sur un exemple connu et expériences reproductibles. La recherche multi-étapes peut compléter E1–E4 ensuite.

## 7 — Livraison

Rédiger le rapport de 8 à 15 pages, documenter les commandes réellement implémentées et livrer le code commenté.

Validation : reconstruction depuis un environnement préparé, chiffres cohérents avec les sorties et absence de données lourdes ajoutées involontairement à Git.

## Règle de progression

Valider une étape par ses preuves. Consigner les conventions indéterminées dans le registre et poursuivre les tâches indépendantes. Signaler toute contradiction avec l'énoncé et demander une décision avant le travail concerné.
