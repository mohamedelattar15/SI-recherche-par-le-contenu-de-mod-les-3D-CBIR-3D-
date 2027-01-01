# 09 — Contrats de données et API proposés

Tous les noms de ce document décrivent une cible non implémentée. Les migrations seront additives dans la base SQLAlchemy de Perceptra ; aucune table image n'est renommée ou détournée.

## Entités minimales

| Entité cible | Champs et contraintes essentiels |
|---|---|
| `Model3D` / `models3d` | UUID, identifiant source, catégorie benchmark, clé de stockage, empreinte, format, taille, propriétaire éventuel, origine et date |
| `ProcessingRun3D` / `processing_runs3d` | UUID, modèle, signature de configuration, version de pipeline, statut, paramètres, clés des sorties, métriques de validation et erreur d'étape |
| `Descriptor3D` / `descriptors3d` | UUID, tentative de traitement, famille, version d'extracteur, dimension, valeurs et noms ordonnés des composantes |

Unicité d'un descripteur : tentative + famille + version. La tentative référence une source identifiée par empreinte et une configuration complète. Les anciennes tentatives ne sont pas remplacées silencieusement. Les dimensions attendues du trio sont 3, 5 et 3, sous réserve de convention géométrique finalisée.

```mermaid
erDiagram
    Model3D ||--o{ ProcessingRun3D : traitements
    ProcessingRun3D ||--o{ Descriptor3D : vecteurs
```

La catégorie benchmark constitue une étiquette de référence distincte de l'arborescence personnelle des catégories d'images. Le même utilisateur peut être référencé via la table `users` existante. Ne pas utiliser `Image`, `ImageFeature` ou `RetrievalResult` pour porter des modèles 3D.

## Index et expériences

L'index est un artefact numérique associé à un manifeste : `index_id`, liste ordonnée des modèles/tentatives, familles, dimensions, version, signature, moyennes/écarts types et masque des composantes. La base reste la source des vecteurs ; l'index peut être reconstruit.

Une expérience est un export reproductible contenant configuration, index, corpus, requêtes, résultats et métriques. Une table d'historique 3D n'est pas nécessaire au minimum ; si elle est ajoutée, elle référence `Model3D` et l'index, sans réutiliser les clés étrangères des recherches image.

## Cycle de traitement

`pending -> processing -> indexed` ou `failed`. Le statut appartient à la tentative. `indexed` signifie que toutes les familles requises sont valides et incluses dans un index actif compatible ; un simple calcul partiel ne suffit pas. Une reconstruction d'index échouée conserve le précédent index actif et signale l'erreur de publication. Avant publication, garder la tentative en traitement avec un détail d'étape explicite.

La fiche d'un modèle indique sa tentative active, les étapes disponibles et les erreurs. Une API ne doit pas exposer un chemin absolu de disque ni une trace technique complète à l'utilisateur.

## Endpoints minimaux

Routes proposées sous `/api/v1`, protégées selon les règles existantes de Perceptra :

| Méthode et chemin | Rôle |
|---|---|
| `GET /models3d` | Catalogue paginé ; filtre de catégorie pour la consultation |
| `GET /models3d/{id}` | Métadonnées, traitement actif et liens des représentations |
| `GET /models3d/{id}/descriptors` | Composantes, valeurs, dimensions, versions et configuration |
| `GET /models3d/{id}/representations/{kind}` | Représentation autorisée parmi les types explicitement acceptés |
| `GET /query3d/config` | Familles, méthodes et limites réellement disponibles |
| `POST /query3d/search` | Recherche depuis un identifiant de modèle indexé |

Le catalogue peut proposer un aperçu issu des thumbnails après vérification de leur correspondance aux modèles. Une représentation interne de voxels peut nécessiter un format d'affichage dérivé ; ne pas promettre de transmettre directement un tableau au navigateur sans définir ce format.

### Contrat de recherche

Entrée conceptuelle :

```json
{
  "model_id": "<identifiant existant>",
  "method": "fusion",
  "top_k": 10
}
```

Valeurs de `method` : `moment_invariants`, `geometric_parameters`, `principal_moments`, `fusion`, selon ce qui est disponible. Le backend fixe la configuration scientifique de l'index ; l'utilisateur ne choisit pas arbitrairement une normalisation incompatible. Les poids égaux sont retournés dans la configuration de fusion.

La réponse contient : `query_model_id`, `index_id`, méthode, paramètres effectifs, nombre de candidats après exclusion, résultats et temps réellement mesurés. Chaque résultat fournit `model_id`, rang, nom, catégorie, distance globale et distances par famille. Les exemples d'identifiants ci-dessus sont des placeholders et ne représentent pas une donnée réelle.

### Erreurs et contrôles

| Situation | Comportement proposé |
|---|---|
| JSON invalide, k non entier/non positif/hors limite, méthode inconnue | 400 et message explicite |
| Session absente ou invalide | 401 selon l'authentification existante |
| Modèle absent ou inaccessible | 404, sans révéler une ressource privée |
| Modèle non prêt ou incompatible avec l'index | 409 |
| Index actif indisponible | 503 |
| Aucun candidat après exclusion | 200 avec liste vide |

Ne pas faire de repli silencieux vers une autre méthode. La limite maximale de k sera définie et publiée lors de l'implémentation. Appliquer les mêmes contrôles d'accès aux fichiers, descripteurs et modèles. Valider le type de représentation via une liste autorisée et résoudre ses clés par le service de stockage existant.

L'import externe et le lancement de traitements par HTTP restent hors du contrat minimal ; ils demanderont une gestion des statuts, de la validation des fichiers et des limites de ressources.
