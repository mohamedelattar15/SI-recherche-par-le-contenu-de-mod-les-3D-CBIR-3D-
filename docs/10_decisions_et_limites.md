# 10 — Registre des décisions et limites

Ce registre distingue les exigences du professeur des choix de conception du groupe. Une proposition peut évoluer sur preuve ; mettre à jour les documents concernés et tracer la justification.

## Choix de conception retenus pour la cible

| ID | Décision | Justification |
|---|---|---|
| D01 | Étendre `Perceptra/` dans ses couches existantes | Annexion exigée et architecture déjà séparée |
| D02 | Créer des entités/routes/services/types 3D dédiés | Champs et clés étrangères actuels liés aux images |
| D03 | Conserver la position du dataset et utiliser un manifeste | Éviter de recopier et recompter les mêmes fichiers |
| D04 | Préparer la base hors des requêtes HTTP | Éviter de recalculer le benchmark à chaque recherche |
| D05 | Proposer MI, GP et PM | Trois familles de l'article, complexité du graphe évitée dans le minimum |
| D06 | Produire aussi la squelettisation | Étape explicitement mentionnée par l'énoncé |
| D07 | Commencer par une recherche exhaustive | Indexation simple, vérifiable et reproductible |
| D08 | Standardiser par composante du corpus et figer les statistiques | Échelles hétérogènes ; requêtes et candidats dans le même espace |
| D09 | Euclidienne ajustée par dimension puis fusion à poids égaux | Baseline explicite sans réglage sur les résultats finaux |
| D10 | Même corpus valide et mêmes requêtes pour E1–E4 | Comparaison équitable |
| D11 | Afficher les distances et les composantes des vecteurs | Lisibilité et exigence d'affichage des descripteurs |

Ces choix ne sont ni des résultats ni des contraintes supplémentaires du professeur.

## Points à résoudre avant les étapes concernées

| Point ouvert | Preuve attendue | Travail concerné |
|---|---|---|
| Sélection finale des six dossiers (337 fichiers proposés) | Contrôles géométriques et métadonnées | Manifeste final et pertinence |
| Provenance et conditions du benchmark local | Informations de distribution disponibles | Documentation des données et redistribution éventuelle |
| Identité des copies et doublons internes | Empreintes, correspondances de labels | Corpus et exclusion de la requête |
| Densité, volume, surface et maillages ouverts | Échantillon inspecté et convention justifiée | Prétraitement, MI, GP et PM |
| Deux aspect ratios et état original/normalisé des paramètres GP | Lecture du PDF et référence méthodologique si nécessaire | Extracteur GP |
| Pas physique, remplissage voxel et résolution | Comparaison visuelle/numérique sur échantillon | Approximation des intégrales et squelette |
| Signes des axes et symétries | Convention déterministe et tests | Alignement et boîte englobante |
| Bibliothèques 3D et versions | Compatibilité avec Python >= 3.13 et fichiers locaux | Installation et implémentation |
| AP, k et classes après exclusions | Effectifs réels et protocole figé | Évaluation finale |
| Format des aperçus et correspondance thumbnails | Contrôle d'identifiants et formats navigateur | Affichage |

Le PDF énumère les paramètres GP mais ne fixe pas explicitement dans son paragraphe les deux rapports et l'état exact de chaque quantité. Ne pas inventer une convention en l'attribuant aux auteurs. Si une précision ne peut être retrouvée, choisir une adaptation explicite avant calcul et la présenter comme telle. Si elle contredit l'énoncé, demander une décision.

## Limites à analyser

Les moments invariants et principaux proviennent tous deux des moments d'ordre 2. Avec densité et normalisation cohérentes, les invariants sont liés aux fonctions symétriques des valeurs propres de la matrice normalisée : ces familles ne garantissent donc pas une information indépendante. Cela n'empêche pas de les implémenter comme trois familles de l'article avec GP ; cela impose d'interpréter les performances de fusion avec prudence.

Une discrétisation voxel peut modifier les volumes, moments et petites structures. Des réparations de maillages peuvent modifier la forme. Les classes sémantiques de récipients ne coïncident pas nécessairement avec la similarité géométrique. Les effectifs sont déséquilibrés. Aucun gain par rapport à l'article ou au projet 1 n'est annoncé avant mesure.

## Audit de cette révision

Réalisé : lecture des documents/code, comptages et comparaison des noms locaux, examen d'en-têtes OBJ, extraction textuelle des sections pertinentes du PDF. Non réalisé : validation de tous les maillages, lecture complète du XLS, comparaison des empreintes, contrôle visuel des formules, installation, exécution de Perceptra et expériences 3D.
