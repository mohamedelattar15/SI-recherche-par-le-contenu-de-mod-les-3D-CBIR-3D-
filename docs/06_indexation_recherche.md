# 06 — Indexation et recherche par similarité

## 1. Que stocker ?

Chaque modèle reçoit un identifiant stable et des vecteurs :

```text
model_id: model_001
moment_invariants: [F1, F2, F3]
geometric_parameters: [g1, g2, g3, g4, g5]
principal_moments: [lambda1, lambda2, lambda3]
```

Ce sont des variables illustratives, pas des résultats.

## 2. Stockage

SQLite suffit pour un premier prototype :
- table `models` : identifiant, chemin, catégorie, statut ;
- table `descriptors` : identifiant, type, vecteur, version de calcul.

Conserver aussi les paramètres de prétraitement et la version du code.

## 3. Recherche exhaustive

Comparer la requête à tous les vecteurs stockés. C'est une référence simple, vérifiable et adaptée à une première version.

1. calculer une distance ;
2. trier par ordre croissant ;
3. exclure la requête elle-même si elle est dans la base ;
4. retourner les `k` premiers résultats.

## 4. Distance euclidienne pondérée

L'article présente une distance pondérée :

\[
d(q,x)=\sqrt{\sum_{i=1}^{n}w_i(q_i-x_i)^2}
\]

`q` est le vecteur requête, `x` le vecteur candidat et `w_i` le poids de la composante.

## 5. Combinaison des descripteurs

Les descripteurs ont des dimensions et des échelles différentes. Ne pas fusionner directement leurs valeurs brutes sans étude.

Une approche consiste à calculer une distance par descripteur, normaliser chaque distance, puis les combiner :

\[
D(q,x)=\alpha D_{MI}+\beta D_{GP}+\gamma D_{PM}
\]

avec `alpha + beta + gamma = 1`.

Commencer par des poids égaux et fixer les poids avant l'évaluation finale. Ne pas régler les poids à partir des requêtes du test final.

## 6. Score de similarité

Le classement par distance croissante suffit pour une recherche top-k. Si l'interface affiche un score entre 0 et 1, définir et justifier une transformation monotone, par exemple :

\[
s(q,x)=\frac{1}{1+d(q,x)}
\]

Cette transformation est une convention d'application, pas nécessairement la formule de similarité de l'article.

## 7. Indexation simple

Un tableau NumPy de vecteurs et une recherche exhaustive constituent une première indexation reproductible. Documenter la structure, le nombre de modèles, le temps de construction et le temps de recherche.

Ne pas comparer des vecteurs de dimensions ou versions différentes. Appliquer exactement le même prétraitement à la requête.
