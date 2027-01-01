# 04 — Prétraitement et représentations 3D

## Contrat du pipeline

Le même modèle et la même configuration doivent produire les mêmes représentations et vecteurs, dans la base comme pour une requête externe. Conserver les sources, les paramètres et les transformations inversibles. Les bibliothèques choisies ne remplacent pas la définition scientifique.

```text
OBJ source -> validation -> représentations géométriques documentées
                         -> centrage / échelle / orientation selon la famille
                         -> voxelisation -> squelettisation 3D
                         -> descripteurs sur leurs représentations appropriées
```

Ne pas calculer automatiquement tous les descripteurs sur le squelette. L'article (section 3.5) les extrait de représentations différentes. L'énoncé impose les étapes de prétraitement : produire et rendre consultable la squelettisation même si le descripteur spectral n'est pas retenu.

## Normalisation

La section 3.1 du PDF impose un centroïde à l'origine, un volume constant et l'alignement des axes principaux. Les équations 3.2, 3.3 et 3.4 correspondent respectivement au centrage, à l'échelle et à l'orientation ; la phrase qui les énumère dans le texte présente un ordre différent. Suivre le sens des équations et signaler cette ambiguïté dans la synthèse.

Définir la densité avant le centroïde et les moments : un barycentre des sommets n'est pas un centroïde volumique. Pour un volume positif V, le facteur isotrope vers le volume cible C est `(C / V)^(1/3)`. Enregistrer C et le facteur ; préserver aussi les quantités originales requises pour les paramètres géométriques.

Les moments invariants demandent le centrage mais n'exigent pas le rééchelonnement préalable ; les moments principaux peuvent être calculés sur le modèle normalisé pour réduire l'effet d'échelle. Les détails sont dans le document 05. Éviter une normalisation globale qui effacerait silencieusement le volume original ou le facteur d'échelle.

Pour l'orientation, utiliser la matrice de moments appropriée, fixer l'ordre des axes et une convention déterministe de signes. Documenter les valeurs propres proches et les symétries ; ne pas annoncer une orientation unique dans les cas dégénérés.

## Modèles ouverts et définition du volume

La présence de récipients ne prouve pas que leurs surfaces sont ouvertes ou fermées. Inspecter les maillages réels. Un volume signé invalide ne peut pas être utilisé dans un dénominateur ou une racine.

Le choix entre rejet documenté, réparation contrôlée ou représentation volumique adaptée doit être arrêté sur échantillon, puis appliqué uniformément. Toute réparation conserve l'original et trace les modifications. Remplacer la normalisation par volume par une boîte englobante constitue une adaptation scientifique à justifier ; ce n'est pas un repli automatique.

## Voxelisation

La section 3.2 définit une grille et une occupation par intersection avec le modèle. Avant implémentation, préciser si l'on conserve l'occupation d'intersection ou si un remplissage est nécessaire aux intégrales de volume ; ne pas assimiler ces représentations sans explication.

Fixer résolution, origine, pas physique, marges, convention des cellules et règle d'occupation. Les résolutions 32³ et 64³ sont seulement des candidats de validation, pas des choix déjà validés. Tenir compte de l'anisotropie éventuelle des pas dans les volumes et moments : un indice de grille seul n'est pas une coordonnée physique.

Comparer visuellement original, normalisé et voxels sur plusieurs classes. Rejeter un volume vide, garder le nombre de cellules occupées et mesurer les coûts seulement lors des exécutions réelles.

## Squelettisation

Employer une méthode prenant explicitement en charge les volumes 3D, vérifier sa disponibilité dans la version choisie et enregistrer sa configuration. L'article utilise un thinning préservant la topologie sans garantir toutes les invariances (section 3.3).

Conserver le squelette, signaler une sortie vide et contrôler les composants. Une démonstration visuelle n'est pas une preuve générale de préservation topologique. La construction du graphe et ses conventions ne sont nécessaires que si le quatrième descripteur est ajouté.

## État et sorties

Pour chaque tentative, enregistrer modèle, empreinte de la source, signature de configuration, version, représentations produites et erreur par étape. Un échec ne doit pas laisser un modèle marqué indexé. Un changement de configuration crée une nouvelle tentative et invalide les vecteurs/index dépendants.

Tests futurs : modèle vide, coordonnées non finies, étendue nulle, volume nul, surface ouverte, plusieurs composants, formes symétriques, transformations connues et contrôle de résolution.
