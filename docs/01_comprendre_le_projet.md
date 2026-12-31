# 01 — Comprendre le mini-projet

## Le problème

La recherche classique retrouve un fichier par son nom ou ses mots-clés. La recherche par le contenu analyse l'objet lui-même. Ici, le contenu est la **forme 3D**.

Deux fichiers peuvent avoir des noms différents mais représenter des formes proches. Le système doit les rapprocher grâce à des caractéristiques calculées automatiquement.

## Entrée et sortie

**Entrée :** une collection de modèles 3D et un modèle choisi comme requête.

**Sortie :** une liste classée de modèles similaires, une distance ou un score pour chacun et une visualisation des résultats.

## Traduction des exigences

| Exigence du sujet | Travail pratique |
|---|---|
| Synthèse critique | Expliquer les quatre descripteurs, calculs, avantages et limites |
| Normalisation, voxelisation, squelettisation | Construire les représentations intermédiaires |
| Au moins 3 des 4 descripteurs | Implémenter trois méthodes de l'article |
| Calcul et stockage | Produire et conserver un vecteur par modèle |
| Indexation simple | Organiser les vecteurs pour les comparer |
| Recherche par contenu | Calculer les distances et trier |
| Comparaison expérimentale | Évaluer les descripteurs séparément et combinés |

## Ne pas confondre

- **Prétraitement** : transformation du modèle avant extraction.
- **Descripteur** : formule qui transforme la forme en vecteur numérique.
- **Indexation** : organisation et stockage des vecteurs.
- **Distance** : mesure de l'écart entre deux vecteurs.
- **Pertinence** : règle permettant de dire si un résultat est similaire pendant l'évaluation.

## Résultat minimal attendu

Pour une requête `objet_A`, le système calcule ses descripteurs, les compare aux vecteurs pré-calculés, trie les distances par ordre croissant et affiche les `k` premiers résultats.

Afficher seulement les objets de la même catégorie sans calculer les descripteurs et les distances ne répond pas à l'objectif du projet.
