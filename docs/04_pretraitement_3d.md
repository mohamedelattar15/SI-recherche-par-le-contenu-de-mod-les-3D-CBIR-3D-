# 04 — Prétraitement des modèles 3D

## Pipeline

```text
Maillage 3D -> validation -> normalisation -> voxelisation
            -> squelettisation -> graphe (si descripteur 4)
```

## 1. Normalisation

Elle vise à réduire les différences de position, taille et orientation.

### Translation

Centrer le modèle autour de l'origine :

```python
vertices_centered = vertices - centroid
```

Préciser si le centroïde est calculé sur les sommets, la surface ou le volume : ces définitions ne sont pas équivalentes.

### Échelle

Une option d'implémentation consiste à ramener la plus grande dimension de la boîte englobante à une valeur fixe :

```python
scale = target_size / max_extent
vertices_normalized = vertices_centered * scale
```

**Écart avec l'article à documenter :** l'article (section 3.1, éq. 3.3) normalise l'échelle en imposant un volume constant ($m_{000} = \text{constante}$). Le redimensionnement par `max_extent` est une alternative pratique lorsque certains maillages `.obj` sont ouverts (volume signé mal défini), mais cette différence doit être explicitement signalée dans le rapport.

### Orientation

Les axes principaux peuvent être estimés à partir d'une matrice de covariance ou de moments d'ordre 2. Les vecteurs propres définissent les directions principales.

Attention aux signes ambigus des vecteurs propres et aux formes symétriques dont les axes principaux sont proches.

## 2. Voxelisation

La voxelisation convertit le volume en grille 3D régulière. Une grille de résolution `N` contient `N × N × N` cellules, marquées occupées ou vides.

Décisions à documenter :
- résolution, par exemple 32³ ou 64³ ;
- règle de remplissage ;
- traitement des maillages ouverts ;
- convention d'alignement ;
- temps et mémoire.

Visualiser quelques grilles voxelisées pour vérifier le résultat.

## 3. Squelettisation

La squelettisation réduit le volume binaire à une structure fine qui vise à préserver sa topologie.

L'article décrit une méthode de *thinning*. Il précise que le squelette n'est pas nécessairement invariant à la translation, rotation et échelle ; il sert principalement à construire le graphe squelettique.

Attention : un algorithme de squelette 2D ne convient pas automatiquement à un volume 3D. Vérifier que la méthode choisie prend en charge les données 3D.

Remarque vis-à-vis de l'énoncé : même si les 3 premiers descripteurs (*moment invariants*, *geometric parameters*, *principal moments*) n'utilisent pas directement le squelette, l'étape de squelettisation 3D reste à implémenter et à visualiser pour répondre à la consigne du professeur (et reste indispensable si le 4ᵉ descripteur est ajouté).

## 4. Graphe squelettique

Le graphe est noté `G = (V, E)` :
- `V` : nœuds ;
- `E` : connexions.

L'article distingue des types de nœuds (ligne, boucle, courbe) et des relations. Une implémentation fidèle doit expliquer comment ces entités sont détectées.

## 5. Contrôles

Conserver le maillage original, le maillage normalisé, le volume voxelisé, le squelette, les paramètres et les erreurs éventuelles.

Tester des modèles vides, ouverts, symétriques, très petits/grands et multi-composants.
