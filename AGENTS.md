# AGENTS.md — Consignes pour les agents de développement

## 1. Mission et état

Étendre **Perceptra**, application Web du mini-projet 1, avec un module de recherche de modèles 3D. Au 1er janvier 2027, le dépôt contient une conception révisée ; la présence de contrats et d'arborescences cibles ne signifie pas que le module est implémenté.

Respecter le périmètre demandé par l'utilisateur à chaque intervention : une demande de conception/documentation n'autorise pas à implémenter le moteur ou à installer des dépendances sans nécessité.

## 2. Sources de vérité

1. `Mini-projet SI.md` : exigences, livrables et contraintes du professeur.
2. `Content-based_Three-dimensional_Engineering_Shape_.pdf` : définitions scientifiques.
3. Code de `Perceptra/` : conventions et intégration.
4. `README.md`, `PLAN_DE_DEVELOPPEMENT.md` et `docs/` : choix du groupe.

Signaler une contradiction et demander une décision avant le travail concerné ; continuer les tâches indépendantes. Distinguer exigence officielle, information de l'article, choix d'implémentation et résultat mesuré. Ne jamais attribuer une hypothèse au professeur.

## 3. Lecture avant modification

Lire ce fichier, le plan et `docs/README.md`, puis les documents de la zone concernée. Lire `docs/08_architecture_plan.md`, `docs/09_contrats_donnees_api.md` et `docs/10_decisions_et_limites.md` avant d'implémenter le module 3D. Examiner le code existant et d'éventuelles consignes plus locales.

Ne pas présenter une extraction textuelle PDF comme une vérification visuelle des formules. Contrôler indices, puissances et matrices avant codage.

## 4. Périmètre obligatoire

- Utiliser le benchmark de l'énoncé et documenter 5 à 7 sous-dossiers.
- Réaliser normalisation, voxelisation **et squelettisation 3D**, même sans descripteur spectral ; calculer chaque descripteur sur la représentation appropriée.
- Calculer, stocker **et afficher** au moins 3 des 4 familles de l'article.
- Définir et justifier indexation, distance et combinaison.
- Intégrer les parcours dans Perceptra et comparer familles seules et combinées.
- Préparer rapport de 8 à 15 pages et code commenté selon l'énoncé.

Ne pas étendre le périmètre avec clustering, nouveau feedback, microservices ou fonctionnalités sans lien nécessaire avec ces objectifs.

## 5. Organisation du dépôt

- `Perceptra/` reste l'application unique : backend `src/`, frontend `web/`, migrations et tests existants.
- Ajouter routes, entités et services 3D dédiés selon la conception ; ne pas détourner `Image`, `ImageFeature` ou les clés étrangères de l'historique image.
- Réutiliser authentification, connexion SQLAlchemy, stockage et composants visuels.
- Garder `3DPotteryDataset_v_1/` à son emplacement ; ne pas le recopier ni le déplacer sans raison démontrée.
- Référencer les sources par manifeste ; ne pas indexer `All Models` en plus des catégories.
- Stocker les futures configurations dans `Perceptra/configs/cbir3d/` et les sorties lourdes sous le stockage configuré, espace `cbir3d/`.
- Ne pas créer de deuxième application à la racine, ni réorganiser le projet 1 sans nécessité démontrée.

Conserver énoncé et article originaux. Utiliser des fonctions courtes, noms explicites et modules séparés pour chargement, prétraitement, descripteurs, indexation, recherche et évaluation. Commenter les choix mathématiques non évidents ; éviter les architectures complexes sans besoin.

## 6. Données, dépendances et calcul scientifique

Inspecter les données réelles avant de fixer chemins, extensions, classes ou volumes. Les six dossiers et 337 fichiers du document 03 sont une proposition avant validation géométrique. Vérifier fermeture, unités, correspondances de métadonnées et doublons par contenu.

Vérifier `Perceptra/pyproject.toml`, `Perceptra/uv.lock`, `Perceptra/web/package.json` et `Perceptra/web/bun.lock` avant tout ajout. Ne pas réécrire les versions sur supposition ; vérifier la compatibilité, notamment avec Python >= 3.13. Aucun chemin absolu propre à un poste ne doit entrer dans le code/configuration versionnée.

Appliquer les formules du PDF ; consigner les ambiguïtés et adaptations dans le registre des décisions. Définir densité, volume, surface, échelle, orientation et pas voxel. Ne pas remplacer silencieusement une intégrale volumique par une covariance des sommets, ni une normalisation par volume par une boîte englobante.

Traiter modèles vides, volume nul, matrices dégénérées et NaN/infini. Préserver les sources et tracer les réparations. Les paramètres originaux nécessaires à GP ne doivent pas être effacés par la normalisation.

## 7. Index et recherche

Associer tout vecteur à source, tentative, configuration et version d'extracteur. Ne pas mélanger les conventions ou dimensions. Standardiser les composantes avec des statistiques communes enregistrées dans l'index et appliquées aux requêtes ; gérer les composantes constantes explicitement.

Le moteur image actuel normalise chaque vecteur séparément et arrondit ses scores : ne pas reprendre ce comportement automatiquement pour la 3D. Classer les distances à pleine précision ; arrondir uniquement à l'affichage. Exclure la requête et appliquer la politique documentée de doublons.

Utiliser un corpus commun pour comparer les méthodes ; ne pas renormaliser les poids candidat par candidat quand une famille manque. Publier un nouvel index seulement après validation. La fusion linéaire proposée n'est pas la recherche multi-étapes de l'article.

## 8. Tests et vérifications

Pour une étape de code, ajouter/mettre à jour des tests ciblés : cas nominal et cas invalides pertinents, dimensions des vecteurs, valeurs/distances finies et non négatives, tri, exclusion de la requête, cohérence des métriques et parcours Web. Vérifier les fonctionnalités image existantes après intégration.

Pour une étape uniquement documentaire, vérifier liens, chemins, encodage et cohérence des exigences/états ; ne pas imposer l'exécution de l'application si aucun code n'a changé.

Ne déclarer un test réussi que s'il a été exécuté. Indiquer commandes, résultats et blocages réels. Voir `docs/11_validation_livraison.md` pour les vérifications prévues.

## 9. Reproductibilité et rapport

Documenter installation, versions importantes, commandes réellement disponibles et paramètres d'expérience. Séparer sources, sorties intermédiaires et index ; ne pas versionner de gros fichiers ou résultats générés sauf demande explicite. Conserver les mêmes requêtes, candidats et règles de pertinence entre E1–E4 ; régler les paramètres hors du test final.

Ne pas inventer résultats, captures ou références. Les mesures du papier et du projet 1 ne sont pas des résultats 3D du groupe. Discuter la redondance possible entre moments invariants et principaux ; ne pas garantir une amélioration de fusion.

Maintenir les rubriques et la longueur officielles du rapport, avec bibliographie contextualisée et notes de fin. `PLAN_DE_DEVELOPPEMENT.md` reste l'unique feuille de route.

## 10. Fin d'intervention

Une tâche est terminée quand son périmètre autorisé est traité, la documentation cohérente, les contrôles pertinents exécutés et les limites explicites. Fournir un bilan bref : objectif, fichiers modifiés, décisions, vérifications réellement exécutées et points restants. Ne pas confondre une conception terminée avec une implémentation terminée.
