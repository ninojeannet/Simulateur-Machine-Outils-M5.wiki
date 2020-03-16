# Simulateur Machine-Outil M5
## Cahier des charges
Davide Faga, Kevin Laipe & Nino Jeannet

Cahier des charges du projet simulateur machine outils M5.
Ce projet est un projet d'infographie et d'IA.
Ce projet est séparé en 3 mini-projets individuels.
Ce cahier des charges décrit la partie infographie du projet.

Ce projet est un simulateur pour la machine micro5. C'est une machine qui sert à usiner de la matière.
Le simulateur est composé d'une fraise qui vient usiner les voxels d'un voxel space. Les voxels usinés sont détruits pour former l'objet usiné.

Les objectifs 'a' sont des objectifs prioritaires, les 'b' secondaires.

## Modélisation géométrique
élève : Kevin Laipe
### Objectifs: 
#### 1a. Générer un voxel space. 
* Permettre de choisir la taille du voxel space au démarrage afin d'observer les performances.
* Utilisation d'objets pour la modélisation d'un voxel.
* Le voxel space doit simuler la matière à usiner et l'approche naïve doit nous montrer les limites de cette technique et nous pousser vers l'utilisation de DOTS ou d'un Octree
#### 1b(exploratoire). utiliser DOTS pour améliorer les performances et utiliser un plus grand voxel space.
#### 1b'(exploratoire). utiliser un Octree pour améliorer les performances et utiliser un plus grand voxel space. 

## Rendu graphique
élève : Nino Jeannet
### Objectifs : 
#### 2a. Effectuer le rendu graphique
* Une texture pour les parties de la pièce non-usinée (texture mate).
* Une texture pour les parties de la pièce usinée (texture brillante).
* changer la texture lorsque la pièce est usinée.

#### 2b(exploratoire). Surface implicite afin d'améliorer le rendu graphique
* Utilisation de l'algorithme du Marching cube
#### 2b'(exploratoire). Effet d'usinage
* ajouter du bruit sur la pièce lorsque la fraise tourne.

## UI & animation
élève : Davide Faga
### Objectifs : 
#### 3a. UI & animation, gestion du projet
* Une fraiseuse avec une possibilité de la manipuler sur 3axes avec le clavier par exemple.
* Une scène, qui contiendra l'ensemble du projet.
* La partie UI, c'est-à-dire de proposer un menu avec des possibilités de settings (grandeur du voxel space).
* Un mini-rapport ou un article de blog à rendre.
#### 3b'(exploratoire). State of the Art (GIT - Unity collab)
* Recherche sur Unity Collab, son fonctionnement.
* Avantages/inconvénients entre GIT et Unity collab.

## Rendu minimum souhaité
Une simulation d'usinage de pièce métallique. La pièce à usiner est un voxel space. Lorsque la fraise touche un voxel, celui-ci disparaît et la texture des faces des voxels adjacents change de couleur afin de montrer les parties usinées. La fraise sera dirigeable avec les touches directionnelles.
Des tests de performances devront aussi être réalisés.

## Rendu avancé souhaité
Une simulation d'usinage de pièce métallique. La pièce a usiner est un voxel space optimisé afin d'améliorer les performances (octree/dots). Lorsque la fraise touche une partie d'un voxel, celle-ci est effacée (pas le voxel complet) en utilisant les surfaces implicites afin de montrer l'usinage de la pièce. La texture de la partie usinée ne sera pas la même que celle de base. De plus, un bruit d'usinage sur la texture est ajoutée afin de simulé la rotation de la fraise.
