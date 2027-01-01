# 06 — Indexation, distances et fusion

## Index simple intégré

La base SQLAlchemy de Perceptra conserve les modèles et descripteurs. Un index numérique reconstruit à partir des vecteurs validés contient, pour chaque famille, une matrice de lignes dans le même ordre que la liste des identifiants. Une comparaison exhaustive constitue la référence initiale ; aucun moteur vectoriel externe n'est prévu.

Un manifeste d'index enregistre identifiants, corpus, dimensions, versions, signature de prétraitement, normalisation et empreinte des paramètres. Ne pas comparer des versions ou conventions différentes. Construire l'index dans un emplacement temporaire et le rendre actif après contrôle complet.

## Mise à l'échelle par composante

Choix proposé pour le projet : standardiser chaque composante j sur le corpus de référence de l'index, avec `z_j = (x_j - moyenne_j) / ecart_type_j`. Enregistrer ces statistiques et les appliquer telles quelles aux requêtes ; ne pas recalculer une normalisation séparée pour chaque vecteur comme dans le moteur image actuel.

Une composante constante sur le corpus est masquée pour tous les modèles et requêtes de cet index ; conserver ce masque et un seuil numérique explicite. Rejeter les vecteurs non finis. Si toute une famille est constante, elle ne distingue pas les candidats : le signaler et revoir l'expérience avant de publier une fusion.

Pour l'expérience de recherche dans une base fixe, ajuster ces statistiques sur la galerie entière sans utiliser les étiquettes est une convention transductive proposée : les requêtes internes appartiennent au corpus. La déclarer dans le rapport. Si une évaluation avec séparation entraînement/test est retenue, ajuster les statistiques uniquement sur la référence d'entraînement, puis les figer. Ne pas mélanger les protocoles.

## Distance individuelle

Après standardisation, proposer pour la famille f de dimension active p :

`d_f(q, x) = sqrt(sum_j((z_qj - z_xj)^2) / p)`.

La division par p réduit l'effet du nombre de composantes lors de la fusion des familles 3/5/3. Cette distance correspond à une euclidienne avec pondération uniforme des composantes actives ; la standardisation ajoute une pondération liée à leur dispersion. C'est un choix applicatif justifié par les échelles différentes, à distinguer des paramètres précis de l'article.

La section 4.1 et l'équation 4.3 du PDF présentent une distance euclidienne pondérée. Vérifier visuellement les symboles avant de transcrire la formule. La valeur d'une distance n'est pas une probabilité de pertinence.

## Fusion

Comparer E1 = MI, E2 = GP, E3 = PM et E4 = fusion. Proposition initiale figée avant test :

`D(q, x) = (d_MI(q, x) + d_GP(q, x) + d_PM(q, x)) / 3`.

Les composantes sont standardisées et les distances ajustées par leur dimension active. Il n'est pas prévu de min-max recalculé sur les résultats de chaque requête. Garder les mêmes poids pour tous les candidats ; exclure du corpus commun un modèle auquel manque une famille, plutôt que renormaliser ses poids et fausser la comparaison.

La recherche multi-étapes de l'article (section 4.2) filtre puis réordonne un sous-ensemble. Cette méthode est différente de notre fusion linéaire et pourra être étudiée après les quatre expériences minimales. Ne pas présenter la fusion comme une reproduction de sa stratégie multi-étapes.

## Classement et réponses

1. Vérifier que l'index et les familles demandées sont disponibles et compatibles.
2. Contrôler l'accès à la requête et charger ses vecteurs.
3. Calculer les distances sur les candidats du périmètre autorisé.
4. Exclure son identifiant ; appliquer aussi la politique figée de doublons.
5. Trier par distance croissante, puis par identifiant pour les égalités.
6. Retourner au plus k résultats avec distances individuelles et globale.

Conserver la précision des nombres jusqu'au classement ; arrondir seulement pour l'affichage. L'interface présente une distance, sans inventer de pourcentage de similarité. Un futur score monotone devra être défini et nommé séparément.

## Cas invalides

Refuser k non entier ou non positif, type inconnu, index absent/périmé, vecteur manquant, dimension incompatible et valeur non finie. Pour une requête seule dans le corpus, une liste vide est valide. Ne pas utiliser la catégorie vraie pour sélectionner les candidats de l'expérience principale.
