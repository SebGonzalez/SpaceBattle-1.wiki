# Installation: Développeur

Ce projet est codé en Java, à l'aide de la bibliothèque Slick2D.

### Prérequis
Vous avez besoin d'avoir un IDE Java, les étapes suivantes seront réalisées avec Eclipse.

### Installation

Cloner le dépôt ou télécharger les sources.

`git clone https://github.com/SebGonzalez/SpaceBattle-1 .`

Télécharger les archives des libraires et natifs.

`https://drive.google.com/drive/folders/1B6r9rlw-1isVJJF9cq5zlvwJhc3gsrnH?usp=sharing`

Extraire l'archive, puis copier les dossiers "lib" et "native" dans le répertoire du projet.

Ouvrir le projet avec Eclipse. Clic droit -> Properties -> Java Build Path -> Libraries -> Add External JARs.
    Sélectionnez tout les JARs contenus dans le dossier "lib".
    
![capture d ecran 21](https://user-images.githubusercontent.com/43208062/47381708-f24e7500-d700-11e8-887a-da26980828c0.png)

![capture d ecran 22](https://user-images.githubusercontent.com/43208062/47382211-0777d380-d702-11e8-9bf0-e155288a9cd7.png)

Dans la même fenêtre, allez dans l'onglet Source, développez SpaceBattle/src, et cliquez sur la ligne "Native library location, puis sur le bouton Edit
    Spécifiez l'emplacement du dossier natives

![eclipse_2018-12-11_23-38-05](https://user-images.githubusercontent.com/25391036/49835433-763aea00-fd9f-11e8-8058-ad8d8419bd6a.png)

La classe principale du client se trouve dans client/Game.java
La classe principale du serveur se trouve dans serveur/Serveur.java

Erreur courante au lancement du client : 

`Exception in thread "main" java.lang.UnsatisfiedLinkError: no lwjgl64 in java.library.path`

Cela signifie que les native ne sont pas bien configurer.


    Quelques liens ci-dessous pour apprendre à utiliser la librairie Slick2D
    
`http://www.shionn.org/tutoriels-slick-2d`
`http://slick.ninjacave.com/javadoc/`
