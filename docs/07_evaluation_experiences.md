# 07 — Protocole d'évaluation proposé

## Corpus et pertinence

Confirmer six dossiers après validation du dataset. Vérifier la correspondance entre fichiers, identifiants et métadonnées ; retenir la même classe comme règle de pertinence seulement après ce contrôle. Une catégorie de récipient est une approximation de similarité de forme, à discuter dans le rapport.

Figer un corpus commun de modèles possédant les trois familles valides avec la même configuration. Rapporter les fichiers de départ, doublons, échecs par étape, exclusions et effectifs finaux par classe. Ne pas améliorer artificiellement une méthode en modifiant son corpus ou ses requêtes.

## Requêtes et protocole

Proposition : chaque modèle du corpus commun devient une requête, recherchée dans ce même corpus privé de lui-même. L'index et ses statistiques sont figés selon le document 06 ; les identifiants/empreintes servent à éviter les doublons de requête. Définir une politique de déduplication avant expérience.

Une classe ayant moins de deux modèles valides ne fournit pas de requête évaluable pour rappel/AP. Signaler ce cas, ne pas diviser par zéro ni supprimer silencieusement la classe. Si cela compromet les 5 à 7 dossiers exploitables, revoir et documenter la sélection avant les mesures finales.

Les paramètres, catégories et poids sont fixés avant test. Toute optimisation utilise des requêtes de validation distinctes. L'évaluation ne comporte ni feedback utilisateur ni filtre sur la catégorie de la requête.

## Métriques

Pour une requête q, `R_q` est le nombre de modèles pertinents de la galerie après exclusion de q. `rel_q(r)` vaut 1 si le résultat au rang r est pertinent.

- `P@k = somme(r=1..k, rel_q(r)) / k`.
- `R@k = somme(r=1..k, rel_q(r)) / R_q`.
- `AP(q) = somme(r=1..N_q, P@r * rel_q(r)) / R_q`, avec classement de toute la galerie de `N_q` candidats.
- `mAP = moyenne des AP sur les requêtes évaluables`.

Proposer k = 5 et 10. Après contrôle des effectifs, ne conserver que les k inférieurs ou égaux au nombre de candidats de chaque requête. Si ce n'est pas possible, publier explicitement une métrique à taille effective, sans l'appeler P@k à dénominateur fixe. Calculer AP sur le classement complet ; une AP tronquée doit être nommée AP@k.

Présenter les moyennes par requête et par classe afin de rendre visible le déséquilibre des effectifs. Préciser la méthode d'agrégation des courbes précision-rappel si une courbe moyenne est produite.

## Comparaisons

| Expérience | Méthode | État |
|---|---|---|
| E1 | Moments invariants | À implémenter et mesurer |
| E2 | Paramètres géométriques | À implémenter et mesurer |
| E3 | Moments principaux | À implémenter et mesurer |
| E4 | Fusion à poids égaux des trois | À implémenter et mesurer |

Conserver pour chaque requête : identifiants classés, distances, pertinence, AP, P@k et R@k. Publier les effectifs et paramètres avec les tableaux agrégés. Les temps d'extraction et de recherche sont mesurés séparément en indiquant matériel et conditions de cache.

La fusion ne garantit pas d'amélioration. Les moments invariants et principaux proviennent des moments d'ordre 2 et peuvent être redondants ; analyser les distances, corrélations ou classements au lieu d'attribuer d'avance un gain à leur combinaison.

## Reproductibilité et figures

Chaque expérience référence le manifeste du corpus, la version de l'index, les statistiques de standardisation, la configuration des descripteurs, la version du code, les requêtes et l'environnement. Si une opération est aléatoire, fixer sa graine ; sinon ne pas en inventer une pour un calcul déterministe.

Figures à produire après exécution : représentations intermédiaires, exemples top-k réussis et échoués, comparaison E1–E4 et courbes pertinentes. Aucun chiffre du PDF ou du projet 1 ne remplit ces tableaux. Une recherche multi-étapes peut être une expérience complémentaire, clairement séparée du minimum demandé.
