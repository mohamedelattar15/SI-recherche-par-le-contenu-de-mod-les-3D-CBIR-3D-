# 07 — Évaluation et simulations

## 1. Vérité terrain

Pour mesurer la recherche, définir les modèles pertinents pour chaque requête.

Si les sous-dossiers représentent des catégories, une règle possible est de considérer pertinents les modèles de la même catégorie que la requête. Vérifier cette règle dans les métadonnées et discuter sa limite : même catégorie ne signifie pas nécessairement forme identique.

Exclure la requête elle-même de l'évaluation.

## 2. Precision@k

\[
P@k=\frac{\text{résultats pertinents parmi les }k}{k}
\]

Proportion de résultats pertinents dans les `k` premiers.

## 3. Recall@k

\[
R@k=\frac{\text{résultats pertinents parmi les }k}
{\text{nombre total de modèles pertinents pour la requête}}
\]

Part des modèles pertinents retrouvés.

## 4. Average Precision

\[
AP(q)=\frac{1}{R_q}\sum_{k=1}^{N}P@k\cdot rel(k)
\]

`rel(k)=1` si le résultat au rang `k` est pertinent, sinon `0`. `R_q` est le nombre total de modèles pertinents pour la requête. Préciser la convention si le nombre de résultats retournés est limité.

## 5. Mean Average Precision

\[
mAP=\frac{1}{Q}\sum_{q=1}^{Q}AP(q)
\]

Moyenne des AP sur `Q` requêtes.

## 6. Expériences demandées

| Expérience | Méthode |
|---|---|
| E1 | Moments invariants seuls |
| E2 | Paramètres géométriques seuls |
| E3 | Moments principaux seuls |
| E4 | Combinaison des trois |

Comparer au minimum Precision@k, Recall@k et mAP. Ajouter le temps de calcul et de recherche si possible.

## 7. Protocole reproductible

- sélectionner 5 à 7 sous-dossiers ;
- fixer `k` ;
- fixer la règle de pertinence ;
- fixer les paramètres de prétraitement ;
- fixer les poids de fusion avant le test final ;
- utiliser les mêmes requêtes et conditions pour chaque méthode ;
- indiquer le nombre réel de modèles et de requêtes.

Si des paramètres sont ajustés, utiliser un ensemble de validation distinct du test final.

## 8. Tableau à compléter

| Méthode | Precision@k | Recall@k | mAP | Temps moyen |
|---|---:|---:|---:|---:|
| Moments invariants | À mesurer | À mesurer | À mesurer | À mesurer |
| Paramètres géométriques | À mesurer | À mesurer | À mesurer | À mesurer |
| Moments principaux | À mesurer | À mesurer | À mesurer | À mesurer |
| Fusion | À mesurer | À mesurer | À mesurer | À mesurer |

Ne jamais remplir ce tableau avec des chiffres estimés.

## 9. Figures utiles

- modèles représentatifs par catégorie ;
- original, normalisé, voxelisé et squelettisé ;
- courbes précision-rappel ;
- comparaison P@k, R@k et mAP ;
- exemples de résultats top-k.

Analyser les confusions, l'effet de la résolution voxel, les échelles des caractéristiques, les limites de la vérité terrain et le coût de calcul.
