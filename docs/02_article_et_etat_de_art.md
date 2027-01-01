# 02 — Article et synthèse critique

## Rôle de l'article

L'article *Content-based Three-dimensional Engineering Shape Search* présente un système de recherche de formes d'ingénierie 3D. Les objets sont représentés par plusieurs vecteurs de caractéristiques, comparés puis classés selon leur similarité.

Le processus général est : transformation du modèle, calcul des caractéristiques, stockage des vecteurs, extraction des caractéristiques de la requête, calcul des distances et restitution des formes proches.

## Les quatre familles de descripteurs

1. Moments invariants (*moment invariants*).
2. Paramètres géométriques (*geometric parameters*).
3. Moments principaux (*principal moments*).
4. Valeurs propres de la matrice d'adjacence du graphe squelettique.

Les détails de calcul figurent dans `05_descripteurs.md`.

## Représentations intermédiaires

L'article décrit la normalisation, la voxelisation, la squelettisation et la construction d'un graphe squelettique. Ces transformations n'ont pas toutes le même rôle : les moments et paramètres géométriques s'appuient sur les représentations géométriques appropriées ; le descripteur spectral dépend du squelette et du graphe.

## Protocole de l'article

L'article rapporte une base de **113 formes d'ingénierie** : 86 formes classées manuellement en 26 groupes et 27 formes dites bruitées, non affectées à ces groupes.

**Ne pas confondre cette base avec le dataset proposé dans le sujet du cours.** Si vous utilisez le benchmark indiqué par l'enseignant, vos expériences constituent une adaptation sur un autre jeu de données.

## Résultats rapportés

Les auteurs concluent que les moments principaux, les moments invariants et les paramètres géométriques sont plus utiles pour la recherche générale que le descripteur spectral du graphe utilisé seul. Ils indiquent aussi qu'une stratégie multi-étapes améliore le rappel dans leurs expériences.

L'article rapporte une amélioration de 51 % pour sa stratégie multi-étapes par rapport à la meilleure recherche individuelle de son protocole (*principal moments*). La section 4.2 (p. 10) parle de précision et la conclusion (p. 11) de rappel moyen ; dans le protocole où $|R| = |A|$ (nombre de résultats égal à la taille du groupe), précision et rappel sont identiques. Ce chiffre appartient à l'article : ne le présentez pas comme un résultat de votre application.

## Synthèse critique

### Points forts
- Comparaison de plusieurs représentations complémentaires.
- Description des étapes de prétraitement et d'extraction.
- Évaluation avec des mesures de recherche d'information.
- Discussion de la combinaison des caractéristiques et de la recherche multi-étapes.

### Limites
- Le descripteur du graphe squelettique seul est moins performant dans les expériences rapportées.
- Les moments invariants sont plus difficiles à interpréter géométriquement.
- Les moments principaux dépendent de la normalisation d'échelle.
- Une représentation compacte ne capture pas nécessairement tous les détails locaux.
- Les résultats obtenus sur des formes d'ingénierie ne garantissent pas les mêmes performances sur des objets de poterie.

## Questions à discuter

- Les descripteurs sont-ils invariants à la translation, rotation et échelle ?
- Quelles informations chaque descripteur conserve-t-il ?
- Quelles différences de forme risque-t-il de perdre ?
- Pourquoi les valeurs propres du graphe peuvent-elles être peu discriminantes ?
- Pourquoi les résultats peuvent-ils varier sur le dataset du cours ?

## Référence bibliographique

Auteurs et affiliation figurant sur la première page du PDF fourni : K. Lou, S. Prabhakar et K. Ramani, *Content-based Three-dimensional Engineering Shape Search*, Purdue University (PRECISE, School of Mechanical Engineering & Department of Computer Science), West Lafayette, IN 47907, 12 pages. L'année et le support de publication ne sont pas imprimés sur la première page du PDF (les références [6] et [8] datent de 2003) : vérifier le support exact dans les métadonnées officielles avant de le compléter.

## Vérification pour la conception intégrée

Les sections 2 à 5 du PDF ont été consultées par extraction textuelle lors de la révision du 1er janvier 2027. La séparation interface/serveur/base décrite dans l'article est compatible avec les couches déjà présentes dans Perceptra ; les choix technologiques de l'article ne doivent pas être reproduits automatiquement.

La synthèse distingue désormais la fusion linéaire proposée pour E4 de la recherche multi-étapes de la section 4.2. Le feedback est désactivé dans les tests rapportés par les auteurs ; il n'est pas une exigence supplémentaire de notre projet. Voir les documents 04 à 07 pour les conventions à résoudre et le protocole adapté au benchmark local.
