08.04.2020
----------


07.04.2020
----------
* Merge de la fraiseuse, du MarchingCube, du GUI dans le même projet et dans la même scène. Mais n'interagissent pas encore entre eux.
* Il y a eu du travail pour résoudre des erreurs de merge en amont
	* Notamment
``` 
batch response: Git credentials for https://github.com/ninojeannet/Simulateur-Machine-Outils-M5.git/info/lfs not found 
```

	* ou encore 
```
smudge filter lfs failed
```

	* full OUTPUT :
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

