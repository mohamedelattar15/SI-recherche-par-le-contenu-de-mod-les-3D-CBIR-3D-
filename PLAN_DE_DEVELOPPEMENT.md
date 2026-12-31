# Plan de développement — CBIR 3D

> Ce plan organise le travail demandé dans l'énoncé. Il ne remplace pas les consignes du professeur. Les choix techniques restent à confirmer après inspection du dataset et du mini-projet 1.

## Objectif

Étendre l'application Web du mini-projet 1 afin de rechercher des modèles 3D similaires à partir du contenu géométrique de leurs formes.

## Étapes de réalisation

### 1. Cadrage et vérification des sources
- Relire l'énoncé et l'article fourni par le professeur.
- Récupérer le benchmark indiqué : <https://www.ipet.gr/~akoutsou/benchmark/>.
- Examiner les formats, l'arborescence et les catégories réellement présentes.
- Choisir **5 à 7 sous-dossiers de modèles**, conformément à l'énoncé.
- Examiner le code du mini-projet 1 pour préparer l'intégration.

**Validation :** dataset disponible, sous-dossiers sélectionnés et documentés, formats identifiés, architecture existante comprise.

### 2. Préparation des modèles 3D
- Charger les modèles et vérifier qu'ils sont lisibles.
- Appliquer la normalisation nécessaire à la comparaison.
- Produire une représentation voxelisée.
- Réaliser la squelettisation 3D lorsque nécessaire, notamment pour le descripteur de graphe squelettique.
- Enregistrer les résultats intermédiaires et signaler les modèles qui échouent.

**Validation :** pipeline reproductible sur un échantillon puis sur les modèles retenus ; contrôles visuels et statistiques des sorties.

### 3. Implémentation des descripteurs
L'énoncé demande d'implémenter **au moins 3 des 4 descripteurs** étudiés dans l'article :
1. invariants de moments ;
2. paramètres géométriques ;
3. moments principaux ;
4. valeurs propres de la matrice d'adjacence du graphe squelettique.

- Implémenter les descripteurs retenus selon les définitions de l'article.
- Vérifier les dimensions, les valeurs non finies et les cas limites.
- Sauvegarder les vecteurs avec l'identifiant du modèle.

**Validation :** chaque modèle traité possède les vecteurs attendus ; tests ciblés des calculs et cas invalides.

### 4. Indexation et recherche par similarité
- Construire un index ou stockage persistant des descripteurs.
- Calculer la distance entre le modèle requête et les modèles indexés.
- Justifier la métrique et la normalisation des caractéristiques.
- Trier les résultats par distance croissante.
- Exclure le modèle requête de ses propres résultats.
- Prévoir une fusion afin de comparer la recherche combinée aux recherches individuelles.

**Validation :** une requête retourne une liste ordonnée et reproductible de modèles similaires.

### 5. Intégration dans l'application Web
- Réutiliser autant que possible l'architecture et les composants du mini-projet 1.
- Ajouter le chargement ou la sélection d'un modèle requête.
- Présenter les modèles retrouvés avec leur identifiant et, si le format le permet, un aperçu 3D.
- Gérer les erreurs de fichier, de calcul et d'indexation.
- Ne pas réécrire les fonctionnalités existantes sans nécessité.

**Validation :** parcours complet depuis l'interface jusqu'aux résultats, avec un jeu de données de test.

### 6. Évaluation expérimentale
- Définir les classes de pertinence à partir de l'organisation réelle du benchmark, si elle fournit des catégories exploitables.
- Calculer les métriques adaptées, notamment précision, rappel et moyenne de précision (AP/mAP), selon le protocole retenu.
- Comparer les descripteurs individuellement.
- Évaluer la combinaison/fusion des descripteurs.
- Présenter les résultats sous forme de tableaux et graphiques.
- Décrire les limites et les cas d'échec observés.

**Validation :** résultats reproductibles, protocole explicite et comparaison équitable.

### 7. Rapport et livraison

Préparer le rapport de **8 à 15 pages** demandé dans l'énoncé, avec les rubriques attendues : introduction, état de l'art, descripteurs, métriques d'évaluation, simulations/résultats comparant les descripteurs et leur fusion, conclusion et bibliographie/notes.

Livrer le rapport au format demandé (PDF/DOC selon l'énoncé) et le code source commenté.

## Ordre conseillé des priorités

1. Faire fonctionner le pipeline sur quelques modèles.
2. Valider les descripteurs un par un.
3. Construire la recherche et vérifier le classement.
4. Traiter les 5 à 7 sous-dossiers retenus.
5. Réaliser les expériences comparatives.
6. Finaliser l'interface et le rapport.

## Critères de fin

- [ ] 5 à 7 sous-dossiers du benchmark utilisés et identifiés.
- [ ] Prétraitement 3D documenté et reproductible.
- [ ] Au moins 3 des 4 descripteurs implémentés.
- [ ] Indexation et recherche par similarité fonctionnelles.
- [ ] Distance et fusion justifiées.
- [ ] Résultats individuels et combinés évalués.
- [ ] Application Web intégrée au mini-projet 1.
- [ ] Rapport et code commenté livrables.

## Points à ne pas inventer

Ne pas supposer le nombre exact de modèles, les noms des catégories, les extensions de fichiers ou les résultats expérimentaux avant d'avoir inspecté le dataset et exécuté les expériences. Les chiffres du papier sont les résultats publiés par ses auteurs, pas les résultats du projet étudiant.
