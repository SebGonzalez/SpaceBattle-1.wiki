# Précisions et conseils techniques

Avant de lire ce qui suit il est conseillé d'aller voir la partie Architecture du wiki afin de mieux comprendre.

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