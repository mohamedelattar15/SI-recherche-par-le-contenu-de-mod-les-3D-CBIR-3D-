# AGENTS.md — Consignes pour les agents de développement

## 1. Mission

Développer un système de recherche par le contenu de modèles 3D (CBIR 3D), en extension de l'application Web réalisée dans le mini-projet 1.

Le travail doit rester conforme à l'énoncé du professeur et à l'article fourni. Ce fichier guide l'agent de développement ; il ne remplace ni l'énoncé ni les définitions scientifiques de l'article.

## 2. Sources de vérité

Respecter cet ordre de priorité :
1. Énoncé officiel du professeur : exigences, livrables et contraintes.
2. Article fourni : définitions des descripteurs, prétraitement et méthode décrite.
3. Code et structure du mini-projet 1 : conventions et intégration Web.
4. Fichiers `README.md` et `docs/` : explications et organisation du travail.

En cas de contradiction, ne pas choisir silencieusement : signaler le conflit et demander une décision. Ne jamais présenter une hypothèse comme une exigence du professeur.

## 3. Périmètre fonctionnel

- Exploiter le benchmark indiqué dans l'énoncé.
- Sélectionner et documenter 5 à 7 sous-dossiers de modèles.
- Prévoir normalisation, voxelisation et squelettisation 3D selon les besoins des descripteurs.
- Implémenter au moins 3 des 4 descripteurs décrits dans l'article :
  - invariants de moments ;
  - paramètres géométriques ;
  - moments principaux ;
  - valeurs propres de la matrice d'adjacence du graphe squelettique.
- Stocker les descripteurs et effectuer une recherche des modèles les plus similaires.
- Justifier la distance et la stratégie de fusion.
- Intégrer la fonctionnalité dans l'application Web du mini-projet 1.
- Évaluer les descripteurs séparément et leur combinaison.

Ne pas ajouter de fonctionnalités sans rapport avec ces objectifs.

## 4. Règles avant toute modification

- Lire ce fichier et le plan de développement avant de coder.
- Examiner les fichiers existants et respecter l'architecture du dépôt.
- Ne pas écraser, supprimer ou réorganiser le code du mini-projet 1 sans nécessité démontrée.
- Inspecter le dataset réel avant de coder un chargeur ou de fixer des extensions, chemins, catégories ou volumes.
- Vérifier les versions et dépendances déjà présentes avant d'en ajouter.
- Proposer des changements ciblés et expliquer leur raison.
- Ne pas inventer de résultats, mesures, captures d'écran ou références bibliographiques.

## 5. Qualité scientifique et numérique

- Implémenter les formules à partir de l'article, sans les remplacer par des approximations non signalées.
- Documenter toute adaptation rendue nécessaire par les formats ou limites des bibliothèques.
- Vérifier la cohérence des unités, de l'échelle, de l'orientation et de la normalisation.
- Traiter explicitement les divisions par zéro, matrices dégénérées, modèles vides et valeurs `NaN`/infinies.
- Normaliser les composantes de descripteurs avant une fusion si leurs échelles diffèrent, et justifier la méthode retenue.
- Garder le même protocole d'évaluation pour comparer les méthodes.
- Exclure le modèle requête des résultats lorsqu'il s'agit d'une recherche dans la base.
- Ne pas attribuer au projet les résultats publiés dans l'article.

## 6. Organisation du code

Séparer clairement, selon l'architecture déjà présente : chargement et validation des modèles ; prétraitement 3D ; calcul des descripteurs ; stockage/indexation ; calcul des distances et fusion ; évaluation ; intégration Web.

Éviter les modules monolithiques. Utiliser des noms explicites, des fonctions courtes et des commentaires pour les choix mathématiques non évidents. Ne pas introduire une architecture complexe si une solution simple suffit.

## 7. Tests et vérifications

Pour chaque étape :
- ajouter ou mettre à jour des tests ciblés ;
- tester au moins un cas nominal et des cas invalides pertinents ;
- vérifier que les vecteurs ont la dimension attendue ;
- vérifier que les distances sont finies, non négatives et correctement ordonnées ;
- vérifier qu'une requête ne se retourne pas elle-même ;
- tester l'intégration Web sans casser les fonctionnalités antérieures.

Ne déclarer un test réussi que s'il a réellement été exécuté. Indiquer les commandes lancées et les éventuels échecs.

## 8. Reproductibilité

- Documenter l'installation et les commandes d'exécution.
- Fixer ou documenter les versions importantes des dépendances.
- Séparer les données sources, les sorties intermédiaires et les index générés.
- Ne pas versionner de gros fichiers de données ou d'artefacts générés, sauf demande explicite.
- Rendre les expériences reproductibles avec une configuration clairement indiquée.

## 9. Rapport et communication

Le rapport doit respecter la longueur et les rubriques de l'énoncé. Il doit distinguer les informations issues de l'article, les choix d'implémentation du groupe, les résultats réellement obtenus et les limites/interprétations.

Avant de terminer une tâche, fournir un compte rendu bref : objectif, fichiers modifiés, choix effectués, tests exécutés et points restant à traiter.

## 10. Définition de « terminé »

Une tâche est terminée uniquement si le code est cohérent avec le projet, les tests pertinents ont été exécutés, la documentation nécessaire est mise à jour et aucune exigence du professeur n'a été écartée silencieusement.
