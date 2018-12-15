## Bugs

Une erreur apparait dans la console du client lorsqu'il n'arrive pas à se connecter au serveur. Le jeu ne gère ensuite pas ce problème. En effet le joueur peut créer une partie sans problème.
Il faudrait donc empêcher le joueur de pouvoir commencer à jouer et tenter une reconnection au serveur et en avertir le client.

## TODO

* Prise en compte du mot de passe lors de la création d'une partie (actuellement le champ est sans effet)
* Implémentation d'un grappin permettant d'attraper les objets
* Implémentation du carburant du vaisseau
* Ajouts de plus de cartes, éventuellement d'autre modes de jeu
* Ajout d'une minimap permettant de connaître la position des autres joueurs
* Améliorations ergonomie/UI/visuelles
* Suppression des parties niveau serveur lorsque tous les joueurs l'ont quitté