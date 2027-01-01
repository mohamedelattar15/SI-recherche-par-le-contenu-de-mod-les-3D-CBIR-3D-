# Documentation du mini-projet 2

Cette documentation relie les exigences scientifiques à l'application Perceptra. Les éléments **proposés** décrivent la cible et ne constituent pas des fonctionnalités déjà développées.

| Document | Rôle |
|---|---|
| [01 — Cadrage](01_comprendre_le_projet.md) | Exigences, périmètre et analyse de l'existant |
| [02 — Article](02_article_et_etat_de_art.md) | Synthèse critique et distinction avec notre expérience |
| [03 — Dataset](03_dataset.md) | Inspection réelle et proposition de six dossiers |
| [04 — Prétraitement](04_pretraitement_3d.md) | Représentations, normalisation et cas difficiles |
| [05 — Descripteurs](05_descripteurs.md) | Formules, dimensions et conventions |
| [06 — Recherche](06_indexation_recherche.md) | Indexation, standardisation, distances et fusion |
| [07 — Évaluation](07_evaluation_experiences.md) | Protocole commun et métriques |
| [08 — Architecture](08_architecture_plan.md) | Intégration, modules et écrans |
| [09 — Données et API](09_contrats_donnees_api.md) | Entités, endpoints et erreurs proposés |
| [10 — Décisions](10_decisions_et_limites.md) | Choix de conception et décisions ouvertes |
| [11 — Validation et livraison](11_validation_livraison.md) | Tests futurs, reproductibilité et rapport |
| [Inventaire local](inventaire_dataset.csv) | Comptages par dossier, sans validation géométrique |

## Autorité et état

L'énoncé et le PDF originaux restent à la racine. Les rapports de `Perceptra/` concernent le projet 1 ; leurs chiffres ne mesurent pas le moteur 3D.

La révision du 1er janvier 2027 repose sur la lecture du code, l'inspection locale et l'extraction textuelle des sections 2 à 5 de l'article. Contrôler visuellement les expressions PDF avant codage : l'extraction peut altérer indices et symboles.

Le [plan racine](../PLAN_DE_DEVELOPPEMENT.md) est l'unique feuille de route. Les autres documents détaillent ses décisions et validations.
