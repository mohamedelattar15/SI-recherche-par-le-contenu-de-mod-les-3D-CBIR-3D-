# Perceptra — extension de recherche de modèles 3D

Le mini-projet 2 ajoute la recherche par la forme 3D à **Perceptra**, l'application de recherche d'images du mini-projet 1. Le même frontend SvelteKit, le même backend Flask et la même base applicative accueilleront un module métier 3D distinct.

**État : conception documentée ; moteur 3D non implémenté.** Les fonctionnalités présentes dans `Perceptra/` concernent le projet 1. La remise indiquée par le professeur est le **16 janvier 2027**.

## Sources et exigences

- [Énoncé officiel](Mini-projet%20SI.md) : exigences et livrables.
- [Article fourni](Content-based_Three-dimensional_Engineering_Shape_.pdf) : définitions scientifiques.
- [Application existante](Perceptra/) : architecture et conventions.
- [Documentation de conception](docs/README.md) : analyse, choix, contrats et limites.
- [Plan de développement](PLAN_DE_DEVELOPPEMENT.md) : étapes et critères de validation.
- [Consignes des agents](AGENTS.md) : règles de contribution.

Le sujet demande 5 à 7 sous-dossiers du benchmark, normalisation, voxelisation et squelettisation, au moins 3 des 4 descripteurs calculés, stockés et affichés, une indexation simple, une distance justifiée et une comparaison individuelle et combinée. Le rapport de 8 à 15 pages accompagne le code commenté.

## Organisation du dépôt

```text
./
├── Mini-projet SI.md                  # énoncé conservé
├── Content-based_...pdf               # article conservé
├── README.md                         # entrée du dépôt
├── AGENTS.md                         # règles de contribution
├── PLAN_DE_DEVELOPPEMENT.md           # progression
├── docs/                             # conception du projet 2
├── Perceptra/                        # application et future extension
│   ├── src/                          # Flask : routes, modèles, services
│   ├── web/                          # SvelteKit
│   ├── migrations/                   # migrations SQLAlchemy
│   └── tests/                        # tests backend existants
└── 3DPotteryDataset_v_1/              # données locales ignorées par Git
```

Les futurs modules seront ajoutés dans `Perceptra/` selon [l'architecture cible](docs/08_architecture_plan.md). Aucun second backend ni frontend n'est prévu. Le dataset conserve son emplacement ; un manifeste référencera les catégories sélectionnées sans recopier les sources.

## Données disponibles

Inspection locale du 1er janvier 2027 : 37 dossiers dans `3D Models/`, dont `All Models` ; 1 012 OBJ répartis dans les 36 autres dossiers et 1 012 dans l'agrégateur. Les ensembles de noms concordent ; l'identité des contenus n'a pas été vérifiée. Ne pas compter ces deux représentations comme 2 024 modèles distincts.

Six dossiers sont proposés pour **337 fichiers avant validation géométrique** : Alabastron, Amphora, Kalathos, Modern-Glass, Native American - Bottle et Psykter. La sélection reste à confirmer après contrôle des modèles et des métadonnées. Voir [le dossier dataset](docs/03_dataset.md).

## Démarrer l'application existante

Ces commandes correspondent aux points d'entrée présents ; elles n'ont pas été exécutées pendant la révision documentaire. Consulter aussi [le README de Perceptra](Perceptra/README.md). Vérifier la disponibilité et la compatibilité des versions déclarées pendant la préparation de l'environnement.

Depuis `Perceptra/`, avec Python compatible avec `pyproject.toml` et uv :

```powershell
uv sync --locked
uv run flask --app src.app:create_app db upgrade
uv run dev
```

Dans un second terminal, depuis `Perceptra/web/`, avec Bun :

```powershell
bun install --frozen-lockfile
bun run dev
```

Flask utilise par défaut le port 7000 en développement. Il n'existe pas encore de commande d'ingestion ou d'évaluation **3D**. Les fichiers `uv.lock` et `bun.lock` existants restent les références des dépendances.

## Lecture conseillée

Commencer par [l'index documentaire](docs/README.md), puis le cadrage, l'architecture, les contrats et les décisions ouvertes. Les performances 3D restent à mesurer.
