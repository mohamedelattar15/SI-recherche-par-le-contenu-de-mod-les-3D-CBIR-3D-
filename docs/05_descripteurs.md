# 05 — Les quatre descripteurs de forme

Le sujet demande d'implémenter **au minimum trois des quatre** descripteurs de l'article.

## 1. Moments invariants

Les moments décrivent la distribution spatiale de la forme. Pour une densité `f(x,y,z)`, l'article utilise des moments de la forme :

\[
m_{lmn} = \iiint x^l y^m z^n f(x,y,z)\,dx\,dy\,dz
\]

Les moments centraux réduisent l'effet de la translation. Une normalisation par le volume réduit l'effet de l'échelle. L'article forme ensuite une matrice de moments normalisés et en extrait des invariants.

Les équations (3.6) à (3.9) du PDF définissent les trois composantes `F1`, `F2`, `F3`.

**Vecteur :** `[F1, F2, F3]`.

Étapes :
1. calculer les moments ;
2. calculer les moments centraux ;
3. normaliser par une puissance du volume ;
4. construire la matrice de moments ;
5. calculer les invariants du polynôme caractéristique.

Vérifier soigneusement les indices et exposants dans le PDF. Tester l'invariance en translatant, tournant et redimensionnant un modèle.

## 2. Paramètres géométriques

L'article cite cinq caractéristiques :
- deux rapports de dimensions (*aspect ratios*) ;
- le rapport surface totale / volume ;
- le facteur d'échelle utilisé pour normaliser le modèle ;
- le volume global.

Le rapport surface/volume est :

\[
r_{SV} = \frac{A}{V}
\]

où `A` est la surface et `V` le volume.

L'article ne doit pas être paraphrasé avec une définition arbitraire des deux rapports de dimensions. Confirmer leur convention exacte dans le PDF ou les références méthodologiques avant le codage.

Attention : le volume est généralement problématique pour un maillage ouvert. Certaines valeurs dépendent de l'échelle ; normaliser les caractéristiques avant fusion.

## 3. Moments principaux

Ils décrivent la répartition spatiale de la forme selon ses axes principaux.

\[
M =
\begin{bmatrix}
\mu_{200} & \mu_{110} & \mu_{101}\\
\mu_{110} & \mu_{020} & \mu_{011}\\
\mu_{101} & \mu_{011} & \mu_{002}
\end{bmatrix}
\]

Les valeurs propres de cette matrice sont les moments principaux :

\[
D_{PM} = [\lambda_1,\lambda_2,\lambda_3]
\]

Trier les valeurs propres de manière constante, par exemple décroissante. Documenter la densité utilisée et la normalisation. Selon l'article, ces moments sont invariants à la translation et à l'orientation, mais dépendent de l'échelle.

## 4. Valeurs propres du graphe squelettique

Construire un graphe depuis le squelette, puis une matrice d'adjacence pondérée. Les poids peuvent dépendre du type de relation entre nœuds. Calculer ensuite les valeurs propres.

Difficultés :
- détecter les types de nœuds ;
- définir les poids ;
- obtenir une représentation de taille constante ;
- gérer les valeurs propres complexes et leur ordre ;
- reproduire les conventions de l'article.

L'article indique que ce descripteur, utilisé seul, est moins satisfaisant dans ses expériences.

## 5. Trois descripteurs conseillés

Commencer par :
1. moments invariants ;
2. paramètres géométriques ;
3. moments principaux.

Ce choix suit la conclusion comparative de l'article et évite de commencer par la partie graphe, plus délicate.

## 6. Contrat logiciel

Chaque module devrait fournir un vecteur numérique 1D, fini et reproductible :

```python
def compute_descriptor(mesh, preprocessing_result=None):
    # Retourner un vecteur numérique documenté.
    ...
```

Vérifier dimension fixe, absence de NaN/infini, ordre documenté des composantes et application du même calcul aux modèles indexés et à la requête.
