# 05 — Les quatre descripteurs de forme

Le sujet demande d'implémenter **au minimum trois des quatre** descripteurs de l'article.

## 1. Moments invariants

Les moments décrivent la distribution spatiale de la forme. Pour une densité `f(x,y,z)`, l'article utilise des moments de la forme :

\[
m_{lmn} = \iiint x^l y^m z^n f(x,y,z)\,dx\,dy\,dz
\]

Les moments centraux $\mu_{lmn}$ éliminent l'effet de la translation. La normalisation par le volume $\mu_{000}$ élimine l'effet de l'échelle :

\[
I_{lmn} = \frac{\mu_{lmn}}{\mu_{000}^{5/3}}
\]

L'article (p. 6, éq. 3.6 à 3.9) forme la matrice symétrique $I$ des moments normalisés d'ordre 2 et en extrait les trois invariants $F_1$, $F_2$, $F_3$ :

\[
F_1 = I_{200} + I_{020} + I_{002}
\]

\[
F_2 = I_{002}I_{200} + I_{002}I_{020} + I_{020}I_{200} - I_{101}^2 - I_{110}^2 - I_{011}^2
\]

\[
F_3 = I_{002}I_{200}I_{020} + 2I_{110}I_{011}I_{101} - I_{101}^2 I_{020} - I_{011}^2 I_{200} - I_{110}^2 I_{002}
\]

Ces quantités correspondent respectivement à la trace, la somme des mineurs principaux $2 \times 2$ et le déterminant de la matrice $I$.

**Vecteur :** `[F1, F2, F3]`.

Étapes :
1. centrer le modèle à l'origine et calculer les moments centraux $\mu_{lmn}$ ;
2. calculer le volume $\mu_{000}$ et normaliser par $\mu_{000}^{5/3}$ ;
3. construire la matrice symétrique $I$ des moments normalisés d'ordre 2 ;
4. calculer $F_1$, $F_2$, $F_3$.

Selon l'article (section 3.5.3), ces invariants ne nécessitent ni normalisation préalable d'échelle ni normalisation d'orientation (seul le centrage à l'origine est requis), ce qui évite les erreurs induites par le rééchelonnement. Tester l'invariance en translatant, tournant et redimensionnant un modèle.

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
