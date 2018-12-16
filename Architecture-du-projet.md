### Dossier de travail

Le code est décomposé en quatre parties principales :

* **client:**  
  Contient le code relatif au client. C'est ici que l'on trouve la classe principale "Game" qui gère les états du jeu, et le fichier de configuration des paramètres.

* **network**  
  Ce package contient toutes les classes permettant le passage par le réseau entre le client et le serveur. Les classes "datagrams" sont les modèles des données circulant en UDP tandis que les classes "segments" les modèles des données circulant en TCP.

* **ressources(et tout les sous-packages)**  
  Toute les ressources du projet, organisées selon type et usage

* **server**  
  Le serveur, qui gère les parties, les joueurs, les bonus et communique avec les clients

### Package client

* **client.Gestionnaire**  
  Gestionnaires de différents aspects du jeu, les noms sont représentatifs.

* **client.IHM**  
  L'interface homme-machine du jeu. Contient toute les pages/états du jeu, ainsi que le gestionnaire d'images qui gère l'importation de toute les ressources graphiques du jeu, sauf la carte. WindowJoinGame était la première façon d’accéder aux parties, sans liste, en entrant directement son ID. Inutile désormais, mais toujours fonctionnel.

* **client.Model**  
  Gère les instances des différents éléments en jeu (bonus, missiles, joueurs, drapeaux)

### Explications des différentes classes

La javadoc est présente pour chaque classes et chaque méthodes.
Voici le diagramme UML complet : 

![uml](https://nsa39.casimages.com/img/2018/12/16/181216112517254650.png)
![uml](https://nsa39.casimages.com/img/2018/12/16/181216112944192112.png)

### Organisation d'une partie

![](https://nsa39.casimages.com/img/2018/12/15/181215063217895371.png)

Au début de chaque partie une instance de gestionnairePartie est créée et utilise les classes listées sur l'image ci-dessous. Ainsi nous n'avons pas besoin de créer chaque instance nécessaire à notre partie à chaque fois. Chaque gestionnaire va s'occuper de la création de ces derniers et de leurs utilisations (mise à jour, affichage etc).
Par exemple pour l'affichage nous appelons la méthode render de notre GestionnairePartie qui va ensuite appelé la méthode render de chaque gestionnaire qui vont à leurs tour appeler les méthodes render de chaque objet. Ainsi une modification sur l'affichage d'un objet se répercute tout en haut de l'arborescence.
Il en est de même avec la mise à jour grâce à la méthode update.

### Organisation IHM

![](https://nsa39.casimages.com/img/2018/12/16/181216095907794477.png)