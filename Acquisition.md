Le principe de l'acquisition est de réussir à récupérer les données du Lidar pour créer une représentation 3D en nuage de points de la scène.

Les données à utiliser sont : l'angle et la distance du Lidar ainsi que l'angle de commande du servomoteur.

On a fait le choix d'utiliser le logiciel Unity3D car il permet l'utilisation des codes C# et sa communauté est importante.

Le première chose faite était de chercher s'il existe déjà une application sous unity3D répondant au problème. 
Malheureusement, les seuls programmes préexistants étaient l'affichage d'un nuage de point via un fichier.
Notre but étant de l'affichage en temps réel, il nous fallait un programme différent.

En utilisant le tutoriel [(clic)](http://catlikecoding.com/unity/tutorials/basics/mathematical-surfaces/) permettant la création d'objet mathématique dynamique, on peut afficher des mesh pour les considérer comme des points en temps réel (fonction vector3).

Maintenant, il faut afficher les points du Lidar. Pour ce faire, il faut utiliser le driver fait par M.Gies (\Tim5xx\SickLidar.cs). Le logiciel Unity3D n'est pas directement compatible avec ce driver (problème de gestion d'événement). L’acquisition des données se fait via le programme contenant la commande du servo puis il y a une connexion par socket (TCP/IP) pour lire les données sous Unity3D.

Le programme tel qu'il existe actuellement (fin du projet) permet uniquement d'afficher le dernier point de la liste des données du lidar (problème de gestion de liste).


