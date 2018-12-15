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

### Organisation d'une partie

![](https://nsa39.casimages.com/img/2018/12/15/181215063217895371.png)

Au début de chaque partie une instance de gestionnairePartie est créée et utilise les classes listées sur l'image ci-dessous.