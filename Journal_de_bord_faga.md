11.06.2020
----------
Gestion de projet 

08-12.06.2020
-------------
Rapport

06.06.2020
----------
* scriptDrillChoice
* scriptSimulatorSaveSettings
	* handleDropDownList
* scriptUpdateData
* SimulationWorld
	* Ajout de la lecture des settings

01.06.2020 au 04.06.2020
------------------------
Rendre cohérent mon GUI. 
Mise en place d'un choix basique de fraise dans une liste déroulante, il suffira d'enrichir cette liste.
Mise en place d'un choix pour la grandeur du cube et des chunks.


Faire des essais comme jouer avec la grandeur du cube et des chunks. Par exemple chez moi entre un cube de 512 et chunk à 16, ma carte graphique ou mon OS ne supporte pas en fournissant un écran général noir sans possibilité de revenir à un état normal, je dois reboot la machine. Une valeurs plus grande que 32 pour les chunks ne fonctionne pas. 



29.05.2020
----------
Trouver un moyen de garder les settings entre les deux scènes et pouvoir les manipuler à tout moment 
-> PlayerPrefs, très facile d'utilisation.

28.05.2020
----------
J'ai essayé de modifier l'algo pour réussir obtenir un effet arrondi, mais c'est pas terrible.
Il y a aussi un problème qui survient, si on souhaite construire une fraise avec un grand scale pour avoir un ratio plus petit sur le résultat visuel des parties rognées, on est obligé d'adapter les trois boucles imbriquées (coordonnées xyz) avec des bornes multipliées par les coefficients des scales, ce qui détruit les performances.

Je pense que mon perfectionnisme risque de me décourager et me ralentir, je m'oblige à que ce soit la dernière fois que je passe du temps là dessus. Il y a un chose qui me turlupine, c'est que si je fais une sphère j'aurai toujours un effet carré, vu que tout est triangle (n'est-elle pas belle cette phrase?). C'est un point que je dois accepté.

27.05.2020
----------
J'ai fait une fraise à rayon convexe.
Je fais remarquer ici dans mon JdB, qu'il faut toujours des scales paires et entier, ceci permet d'avoir un tracé sans un petit décalage sur les cotés. Ceci est du au fait que l'on travail en int sur des valeurs comprise entre [-x;x] et le 0 est le point central

26.05.2020
----------
J'ai fait une fraise en T inversé. Là une question se pause, est ce que je peux faire un script unique pour toutes les fraises, ou dois-je en faire un spécial par gameobject spécifique de fraise. Pour l'instant j'en fait un par fraise spécifique.
De plus, un autre point à gérer, la gestion des déformations au niveau du rang et de la vitesse pour apporter un confort pour la simulation, ceci pourrait enrichir le fait de simulé un matériau différent et valoriser la rotation de la fraise.
Ce deux derniers points seraient bien dans le menu à mettre par défaut et de trouver un moyen ergonomique de le paramétrer.
 
25.05.2020
----------
J'ai fait une fraise de base, dite par défaut et fait un prefab.

23.05.2020
----------
Il y a quelques options que je voudrai mettre en place dans le menu:
* rognage, pour simuler différentes matières.
	* la vitesse de rognage du terrain.
	* jusqu'où il se rogne.
Pour simuler différent type de travaux comme, usiner une surface plane, faire un alésage, du rainurage ou un trou lamé, il faut différent type de fraiseuse:
	* faiseuse à surface.
	* fraise en T.
	* fraise à rayon convexe.
	* ... et plein d'autre encore.

20.05.2020
----------
Peu productive à nouveau, j'ai passé pas mal de temps a comprendre le fonctionnement de la création du terrain et de sa mise à jour à chaque cycle pour sa réédition. En parallèle, je regarde des formations vidéos sur le fonctionnement d'une fraiseuse, ça peut paraitre ridicule, mais je souhaite donner 1-2 choix possible en type de fraiseuse. C'est pourquoi il me faut acquérir ce savoir. De plus, il faudra donc 1-2 algo pour le rendu de la forme de la fraise à l'usinage.

19.05.2020
----------
Main dans le cambouis, journée peu productive. J'ai pu refaire une branche avec celle de Nino comme départ. Il y a pas mal de soucis avec le merge car on a pas les mêmes hiérarchies de dossier. Mais j'ai réussi a mettre/merge la scène d'accueil dans cette nouvelle branche. 

18.05.2020
----------
Reprise du projet. Il y a eu une grande avancé dans le travail de Nino. C'est propre et épuré. Les principes sont les mêmes, mais il faut reprendre la fusion du projet à 0. Communication avec lui pour se remettre dans le bain. Il y a maintenant un tableau pour faire la création du terrain (abus de langage ce mot vient du projet d'origine) et non plus une image qui joue avec les niveaux de gris. 


07.04.2020
----------
* Merge de la fraiseuse, du MarchingCube, du GUI dans le même projet et dans la même scène. Mais n'interagissent pas encore entre eux.
* Il y a eu du travail pour résoudre des erreurs de merge en amont
	* Notamment
``` 
batch response: Git credentials for https://github.com/ninojeannet/Simulateur-Machine-Outils-M5.git/info/lfs not found 
```
```
smudge filter lfs failed
```

* full OUTPUT
```
davidera.faga@INF16-FAGAD MINGW64 /c/dev/Infographie/Simulateur-Machine-Outils-M5 (davideMergeCLEAN)
$ git checkout davide1
Downloading Labo3/Library/PackageCache/com.unity.test-framework@1.1.11/Documentation~/images/editmode-create-test-script.png (17 KB)
Error downloading object: Labo3/Library/PackageCache/com.unity.test-framework@1.1.11/Documentation~/images/editmode-create-test-script.png (0ad24a7): Smudge error: Error downloading Labo3/Library/PackageCache/com.unity.test-framework@1.1.11/Documentation~/images/editmode-create-test-script.png (0ad24a7e6d31ab509b8e6917fdcdbb679636d2933105de7a488b151ebb2b4fbe): batch response: Git credentials for https://github.com/ninojeannet/Simulateur-Machine-Outils-M5.git/info/lfs not found.

Errors logged to C:\dev\Infographie\Simulateur-Machine-Outils-M5\.git\lfs\objects\logs\20200407T200058.2083518.log
Use `git lfs logs last` to view the log.
error: external filter 'git-lfs filter-process' failed
fatal: Labo3/Library/PackageCache/com.unity.test-framework@1.1.11/Documentation~/images/editmode-create-test-script.png: smudge filter lfs failed
```

* Solution: 
```
git config --global credential.helper wincred
```
ceci permet de remettre les credentials à 0 puis lors du changement de branche, va recréé les filtres (source https://github.com/git-lfs/git-lfs/issues/1485)
 
06.04.2020
----------
* Discussion avec Nino concernant sa partie. Comprendre dans les grandes lignes comment elle fonctionne.
* Début du merge entre la fraiseuse, le Gui, le MarchingCube.
	* Gros problème avec git pour merge, erreur incompréhensible lfs soupçonné.
	* S’interroger sur une alternative de UnityCollab fortement ressentie.

/!\ à partir ce cette date, perturbation du projet par le COVID-19 /!\

05.04.2020
----------
L'objectif c'est de proposer une scène de menu au départ avant la scène avec le simulateur afin de paramétrer cette dernière avant le chargement des GO. Pour se faire:
* Création d'une scène Menu avec 3 boutons START OPTION EXIT.
	* Lorsqu'on click sur OPTION une autre menu->OPTION est affiché.
	* Un slider pour le cube size et un bouton BACK.
	* il y a un prefab bouton.
	* il y a un prefab couleur Framboise Écrasée.
	* il y a un prefab pour tout le menu.

* Création D'un GO avec juste un script SimulatorSettings. Il a pour objectif de garder les paramètres entrés par l'utilisateur avec un dontdestroyonload.
 
/!\ j'utilise des TextMeshPro, à ajouter dans le projet via assetStor /!\

18.03.2020
----------
* Merge davide1 to master.
* Merge voxelSpace to master.
* Modification du script CreateVoxelSpace pour que les cubes aient un BoxCollider avec isTrigger à true et Transform avec tag sur VoxcelTag. 
* Création d'un tag DemoV1 pour facilité une presentation à nos responsables.
* Réflexion sur l'Interface Utilisateur.

09.03.2020
----------
* Création de la fraise (millingCutter)
	* Un simple cylindre
	* un capsule collider
	* un rigide body sans physique
	* ajout d'une petite texture pour faire une effet perceuse, pas jolie, mais l'idée y est.

* Mise en place d'un script de contrôle pour afin de piloter la fraise avec WASD et click droite/gauche pour axe Y. Il y a deux modes, le normal et le DrillMachineStyle qui est simplement l'axe Y qui est non plus gérer par la souris, mais par la bar d'espace.
* Mise en place d'un script de contrôle pour afin de piloter la caméra, principalement le zoom pour l'instant.
* Mise en place d'un script afin de calculer les FPS, c'est dans l'optique d'avoir au moins une valeur sur lequel s'accrocher au départ pour l'optimisation. Là, avec un cube, un cylindre, une caméra, une lumière, je suis entre 110 et 130 FPS.

06.03.2020
----------
* Finalisation du cahier des charges avec mes deux camarades.
* Création du projet avec lfs.

02.03.2020
----------
* Création du cahier des charges avec mes deux camarades.
* J'aurai la partie 3 : Gestion de projet, UI & Animation.
* Réflexion et fragmentations de ma partie.
	* Une scène, qui contiendra l'ensemble du projet (cette tache sera de façon continue).
	* Une fraiseuse avec une possibilité de la manipuler sur 3axes avec le clavier par exemple.
	* La partie UI, c'est-à-dire de proposer une menu avec des possibilités de settings.
	* Recherche sur Unity Collab.

