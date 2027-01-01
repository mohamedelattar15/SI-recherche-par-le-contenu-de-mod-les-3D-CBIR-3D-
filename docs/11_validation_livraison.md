# 11 — Validation, reproductibilité et livraison

## Validation par responsabilité

| Zone | Cas nominaux et invalides à vérifier |
|---|---|
| Chargement | OBJ lisible, espaces dans le nom, fichier corrompu, sommets/faces absents, valeurs non finies |
| Prétraitement | Centrage et échelle connus, étendue/volume nuls, surface ouverte, symétries, plusieurs composants |
| Voxels/squelette | Dimensions et pas, occupation non vide, sortie squelette, méthodes explicitement 3D |
| Descripteurs | Dimensions 3/5/3, composantes ordonnées, valeurs finies, cas synthétiques et invariances attendues |
| Persistance | Unicité, versions, erreurs par étape et absence de statut indexé après échec |
| Index | Ordre des identifiants, scaler commun, composantes constantes, incompatibilités et reconstruction |
| Recherche | Distances finies/non négatives, auto-distance nulle, exclusion, égalités, petit corpus, k invalide |
| API | Authentification, accès aux ressources, absence d'index, modèle non prêt et erreurs lisibles |
| Interface | Catalogue -> détail des vecteurs -> requête -> résultats ; affichage sans données et erreurs |
| Évaluation | Exemple à classement connu, AP sur toute la galerie, classe sans autre pertinent, protocole commun |
| Non-régression | Authentification, galerie, catégories, recherche et fonctionnalités image existantes |

Ne pas imposer au descripteur GP une invariance d'échelle de toutes ses composantes : volume original et facteur d'échelle peuvent intentionnellement porter cette information. Comparer les invariances prévues pour chaque définition avec des tolérances adaptées à la discrétisation.

## Commandes disponibles dans le projet 1

Depuis `Perceptra/`, après préparation de l'environnement :

```powershell
uv run pytest
```

Depuis `Perceptra/web/`, après installation des dépendances verrouillées :

```powershell
bun run check
bun run test
bun run build
```

Ces commandes sont issues des configurations existantes ; **elles n'ont pas été lancées pendant la présente révision documentaire**. Les commandes futures d'ingestion, indexation et évaluation 3D devront être ajoutées seulement une fois implémentées, avec leurs arguments réels et leurs sorties attendues.

Pour une modification uniquement documentaire, vérifier UTF-8, liens relatifs, cohérence des chemins, effectifs et distinction existant/cible. Les tests applicatifs deviennent nécessaires lors des changements de code ; ne pas en déclarer le succès par déduction.

## Expérience reproductible

Conserver configuration et manifeste de sélection dans Git, sans fichiers lourds. Chaque exécution d'expérience enregistre versions de dépendances, version du code, identifiants/empreintes, exclusions, paramètres de prétraitement/descripteurs, index et statistiques de mise à l'échelle, requêtes, classements et métriques.

Les sorties lourdes se trouvent dans le stockage local ignoré. Exporter explicitement les figures et tableaux réellement utilisés dans le rapport. Un changement de résolution, densité, normalisation ou corpus crée une nouvelle expérience.

## Rapport de 8 à 15 pages

Proposition de répartition sur 12 pages, à ajuster en tenant compte de la mise en page finale :

| Partie | Pages indicatives |
|---|---:|
| Introduction et objectifs | 1 |
| État de l'art et synthèse critique | 2 |
| Dataset, architecture et prétraitement | 2 |
| Calcul et affichage des descripteurs | 2 |
| Métriques et protocole | 1 |
| Simulations et résultats individuels/combinés | 2 |
| Conclusion et limites | 1 |
| Bibliographie contextualisée et notes de fin | 1 |

Les rubriques officielles doivent rester identifiables. Séparer les informations de l'article, les choix du groupe et les mesures effectivement obtenues. Aucun tableau « à mesurer » ne doit être remplacé par une estimation inventée.

## Définition de terminé

Le corpus final couvre 5 à 7 sous-dossiers ; les trois prétraitements sont réalisés ; trois descripteurs au minimum sont calculés, stockés et affichés ; la recherche et sa fusion sont définies, testées et intégrées ; E1–E4 sont exécutées selon un protocole commun ; les commandes de reconstruction sont documentées ; le rapport et le code commenté sont livrables.
