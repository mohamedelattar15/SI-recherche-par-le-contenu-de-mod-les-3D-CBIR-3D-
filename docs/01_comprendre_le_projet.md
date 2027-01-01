# 01 — Cadrage et analyse de Perceptra

## Objectif et exigences

Étendre Perceptra afin qu'un utilisateur choisisse un modèle 3D et retrouve des formes proches à partir de vecteurs numériques. Comparer les descripteurs séparément et leur combinaison.

| Exigence officielle | Réponse de conception | Preuve attendue |
|---|---|---|
| Annexion au mini-projet 1 | Pages SvelteKit et routes Flask dans Perceptra | Parcours 3D dans le tableau de bord |
| Synthèse critique | Document 02 et rapport | Quatre familles, calculs et limites |
| 5 à 7 sous-dossiers | Six dossiers proposés dans le document 03 | Manifeste final, effectifs et exclusions |
| Normalisation, voxelisation, squelettisation | Pipeline du document 04 | Sorties contrôlées et paramètres |
| Calcul, stockage et affichage de 3 des 4 descripteurs | Documents 05 et 09, fiche modèle | Vecteurs persistés et visibles |
| Indexation simple et distance justifiée | Document 06 | Index cohérent, classement reproductible |
| Comparaison individuelle et combinée | Document 07 | Même corpus et protocole pour E1–E4 |
| Rapport de 8 à 15 pages et code commenté | Document 11 | Livrables exécutables et mesures réelles |

## Analyse du code existant

Constats sur fichiers présents, sans exécution de l'application. Les chemins ci-dessous sont relatifs à `Perceptra/`.

| Zone | Existant observé | Conséquence |
|---|---|---|
| `src/app.py` | Factory Flask, blueprints `/api/v1`, JWT, SQLAlchemy | Ajouter les blueprints dans cette application |
| `src/models/image.py` | Largeur/hauteur et métadonnées d'images | Créer une entité 3D dédiée |
| `src/models/image_feature.py` | Vecteurs JSON et version d'extracteur | Reprendre le principe avec modèle et configuration 3D |
| `src/models/retrieval.py` | Historique et résultats liés aux images | Ne pas enregistrer un modèle 3D comme une image |
| `src/services/storage.py` | Stockage par clé relative | Réutiliser pour sources et représentations |
| `src/services/descriptor_engine.py` | Couleur et texture | Développer des extracteurs 3D |
| `src/services/similarity_engine.py` | Normalisation de chaque vecteur, scores arrondis, familles couleur/texture | Définir une standardisation de corpus et garder la précision du classement 3D |
| `web/src/lib/query.ts` | Types image et scores couleur/texture | Ajouter un client et des contrats 3D |
| `web/src/routes/(dashboard)/` | Tableau de bord authentifié | Utiliser le même layout |

Les dépendances sont déclarées dans `pyproject.toml` et `web/package.json`, avec `uv.lock` et `web/bun.lock`. Les déclarations ne prouvent pas une installation compatible. Python >= 3.13 est demandé ; vérifier la compatibilité des futurs paquets 3D avant ajout.

## Périmètre minimal

Catalogue, détail des représentations et descripteurs, recherche depuis la base, classement top-k et expériences reproductibles. L'import externe est une suite du parcours, après validation sur la galerie.

L'aperçu interactif est proposé ; un aperçu statique identifié reste possible. La consultation des valeurs des descripteurs reste obligatoire. Le feedback FRE du projet 1, le clustering et les microservices ne sont pas nécessaires aux exigences du projet 2.

## État

L'application image existe ; le pipeline, les tables, API, pages et expériences 3D restent à développer. Aucun résultat 3D n'est encore mesuré.
