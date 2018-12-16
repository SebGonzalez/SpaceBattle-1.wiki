# Précisions et conseils techniques

Avant de lire ce qui suit il est conseillé d'aller voir la partie Architecture du wiki afin de mieux comprendre.

## Création de nouveaux menus

Pour créer une nouvelle fenêtre et plus précisément un nouveau menu, créez une nouvelle classe héritant de BasicGameState, un constructeur vide prenant en paramètre int state (son id d'état) et modifiez int getID() pour retourner l'état correspondant à la nouvelle fenêtre. Il faut ensuite créer une nouvelle variable dans Game correspondant à l'état, et ajouter cet état dans la fonction initStatesList.  
Pour les ressources de la nouvelle fenêtre, créer un tableau correspondant, ainsi que sa fonction correspondante dans le GestionnaireImagesIHM (voir ceux déjà existants) et appeler dans init la fonction de load des ressources de la fenêtre.

Les fenêtres déjà existantes devraient donner un bon exemple pour en créer de nouvelles. 

**Conseils supplémentaires:**  
* Utiliser la variable delta dans update pour limiter le nombre d'interactions avec un bouton, sans cela un simple clic à vitesse humaine peut correspondre à une dizaine de clics reçu, étant donné qu'il enregistre chaque tick avec le bouton de la souris enfoncé.  
* Mettre à jour resX et resY dans render pour l'adaptabilité de l'interface aux changements de résolution (couplé au fait de toujours utiliser des fractions de resX et resY pour toute les coordonnées des éléments du menu).  
* Pour garder les éléments du menu de façon ordonnée (ne pas se chevaucher par exemple) lors du changement de résolution, pour des éléments arrangés verticalement par exemple, garder la même fraction de resY pour chaque élément, et incrémenter juste cette dernière (par exemple: resY/3 + 70 pour le premier élément, resY/3 + 130 pour le deuxième, resY/3 + 190 pour le troisième...etc).  

## Ajout de nouveaux mode de jeu

Pour ajouter un nouveau mode de jeu ayant des fonctionnalités différentes il suffit de créer une nouvelle classe héritant de "GestionnairePartie". Celle-ci définit déjà les méthode "render" permettant d'afficher les éléments et la méthode update permettant de les mettre à jour.
Deux exemples sont présent avec la classe "GestionnairePartieCapture" pour le mode capture de drapeau et la classe "GestionnairePartieCourse" pour le mode grand-prix.

## Erreur courante niveau réseau

A chaque fois qu'une classe est sérialisé puis envoyé entre le serveur et le client il faut enregistrer cette classe.
Pour cela dans la classe Serveur il faut ajouté : 
server.getKryo().register(VotreClass.class);
Et dans la classe ConnectionClient : 
client.getKryo().register(VotreClass.class);
A la suite de ceux déjà existant.

## Créer de nouvelles maps

Les maps sont créées avec le logiciel Tiled (gratuit).  
Choisir taille de la carte. Pour une compatibilité optimale laisser la taille des tiles en 32x32 pixels. Enregistrer le fichier .tmx dans “src/ressources/map”.  
AVANT TOUTE MODIFICATION : “Cartes → Propriétés de la carte”, sur la colonne de gauche, modifier “Format de calque de tile” en Base64 (compressé par gzip). Sinon le jeu ne chargera pas la carte et plantera au démarrage.  
Pour la réalisation de la carte, nous vous donnons le lien d’un tutoriel complet sur le sujet :  
http://www.shionn.org/category/slick2d-part1   

ATTENTION : la bibliothèque Slick2D n’étant plus mise à jour depuis 2014, il est possible qu’avec les dernières versions de Tiled, certains passages du tutoriel soient devenus obsolètes.  

Une fois la carte faite, modifier dans “src/client/IHM/WindowGame.java” les lignes correspondant au pré-chargement des cartes pour les différents modes de jeu :  
Map = new TiledMap(“ressources/map/VotreMap.tmx”);