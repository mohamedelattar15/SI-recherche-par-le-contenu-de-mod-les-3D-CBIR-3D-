# 05 — Descripteurs et contrats scientifiques

Le sujet exige au moins trois des quatre familles de l'article. La cible propose moments invariants (MI), paramètres géométriques (GP) et moments principaux (PM). Ce choix reste soumis à la résolution des conventions ci-dessous ; aucune famille n'est implémentée dans cette révision.

## Références et représentation

Les sections 3.1 à 3.5 du PDF définissent les moments et représentations. Leurs textes ont été extraits lors de l'analyse ; contrôler visuellement les formules avant codage, en particulier les indices et puissances. La densité f et la méthode d'intégration/discrétisation devront être documentées et cohérentes entre modèles.

Le moment général est `m_lmn = intégrale(x^l y^m z^n f(x,y,z) dx dy dz)`. Les moments centraux utilisent les coordonnées relatives au centroïde. Une moyenne des sommets d'un maillage n'est pas une intégrale de volume.

## 1 — Moments invariants : trois composantes

Pour les moments centraux **d'ordre 2**, définir `I_lmn = mu_lmn / mu_000^(5/3)` ; `mu_000` représente le volume dans le modèle de densité retenu. L'exposant 5/3 ici ne doit pas être généralisé à des ordres quelconques.

```text
I = [ I200  I110  I101 ]
    [ I110  I020  I011 ]
    [ I101  I011  I002 ]

F1 = I200 + I020 + I002
F2 = I200*I020 + I200*I002 + I020*I002 - I110² - I101² - I011²
F3 = I200*I020*I002 + 2*I110*I011*I101
     - I200*I011² - I020*I101² - I002*I110²
```

Le vecteur est `[F1, F2, F3]` : trace, somme des mineurs principaux d'ordre 2 et déterminant (équations 3.6 à 3.9). L'article décrit leur invariance à la translation, à l'échelle et à l'orientation. Le centrage est nécessaire ; un rééchelonnement ou alignement préalable n'est pas indispensable à cette construction.

Contrôles : volume positif, matrice symétrique, valeurs finies, cohérence entre calcul direct et propriétés de la matrice ; translations/rotations/changements d'échelle de cas connus avec tolérance de discrétisation.

## 2 — Paramètres géométriques : cinq composantes prévues

La section 3.5.2 cite deux aspect ratios, le rapport surface totale/volume, le facteur utilisé pour normaliser l'échelle et le volume global. Ces paramètres proviennent du modèle original et du modèle normalisé.

Le paragraphe ne spécifie pas explicitement les deux rapports ni l'état exact de chaque quantité. **Avant codage**, fixer l'ordre des composantes, les dimensions employées, l'orientation de la boîte éventuelle et la représentation originale/normalisée de chaque mesure, après vérification des sources méthodologiques disponibles. Si une convention reste absente, présenter le choix comme une adaptation du groupe et le consigner dans le document 10.

Ne pas substituer au volume physique un nombre de voxels sans prendre en compte leur volume élémentaire. Ne pas remplacer silencieusement une surface volumique par celle d'une enveloppe ou d'un maillage réparé. Conserver le facteur d'échelle et les quantités originales lors du prétraitement.

Contrôles : cinq composantes dans un ordre fixé, unités documentées, volume non nul, absence de division par zéro. Le rapport A/V, le volume original et le facteur d'échelle n'ont pas tous une invariance d'échelle intrinsèque.

## 3 — Moments principaux : trois composantes

La section 3.5.3 et l'équation 3.10 utilisent les valeurs propres de la matrice des moments d'ordre 2 centrés :

```text
M = [ mu200  mu110  mu101 ]
    [ mu110  mu020  mu011 ]
    [ mu101  mu011  mu002 ]
```

Le vecteur proposé est constitué des trois valeurs propres triées par ordre décroissant. Utiliser la matrice symétrique appropriée ; ne pas la remplacer implicitement par le tenseur mécanique d'inertie ou une covariance des sommets. Les moments du modèle normalisé réduisent l'effet d'échelle, selon l'article.

Contrôles : matrice symétrique, spectre réel, valeurs non négatives à la tolérance numérique près et invariance à la translation/orientation attendue. Une petite valeur négative due à l'arrondi doit être distinguée d'une matrice incorrecte, avec seuil documenté.

## 4 — Spectre du graphe squelettique : famille non retenue dans le minimum

La section 3.5.4 décrit les valeurs propres d'une matrice d'adjacence pondérée. Les poids dépendent des relations entre types de nœuds ; ils ne doivent pas être inventés comme une reproduction de l'article. Résoudre construction du graphe, poids, ordre et dimension avant toute implémentation éventuelle.

La squelettisation reste réalisée et affichable dans le projet minimal, même sans cette famille. L'article signale une faible sélectivité du spectre seul dans ses expériences ; cela n'est pas un résultat mesuré sur notre benchmark.

## Contrat commun et interprétation

Chaque résultat fournit famille, vecteur 1D, noms ordonnés, dimension, version et tentative/configuration de prétraitement. Refuser NaN/infini, source invalide ou convention incompatible. Les dimensions attendues du trio sont **3 / 5 / 3**.

MI et PM proviennent de moments d'ordre 2 : les invariants sont liés aux fonctions symétriques des valeurs propres de la matrice normalisée. Leurs informations peuvent être redondantes. Évaluer leur fusion est requis par le projet, mais son amélioration n'est pas garantie.
