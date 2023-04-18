
### Groupe ressource

Pour commencer nous avons créer un groupe ressource dans lequel nous allons mettre l'entièreté de nos composants et services à savoir:
- Images
- Réseau et zones 
- Firewalls
- Containers

Dans ce groupe de ressource, nous avons créé un registre de container visible ci dessous dans lequel nous avons télécharger les différentes images de nos services.

![](https://cdn.discordapp.com/attachments/1075016570541195325/1097117623961002125/image.png)

### Types d'accès

Ensuite nous avons créé un utilisateur admin lié à notre registre et donné les permissions afin de pouvoir nous connecter et modifier nos containers

![](https://cdn.discordapp.com/attachments/1075016570541195325/1097117799073185942/image.png)

### Renommer les images

![](https://cdn.discordapp.com/attachments/1075016570541195325/1097117671755091968/image.png)

### Réseau virtuel privé

Ici nous avons créer notre réseau virtuel privé. Nous avons donné dans un premier temp un subnet large (/16) sous le 172.20.0.0 afin de se laisser une très large manœuvre. Azure possède un système d'attribution automatique d'adresse donc une fois le réseau créé nous nous devons plus nous en occuper.

Lorsque nous nous attaquerons aux zones nous créerons alors des sous-réseaux de la même manière avec les adresses désirées.

![](https://cdn.discordapp.com/attachments/1075016570541195325/1097118334899732550/image.png)

![](https://cdn.discordapp.com/attachments/1075016570541195325/1097118666451075082/image.png)

### Création instance de container

Nous avons créé nos containers à partir de nos images. Pour cela il faut sélectionner Azure container registry, sélectionner le bon groupe, l'image dédiée et lui donner le nom désiré. Pour terminer, il faut sélectionner le réseau dans lequel on veut qu'il apparaisse en spécifiant qu'il se situe dans les réseaux privé, ainsi que les ports du container qu'on désire exposé. 

![](https://cdn.discordapp.com/attachments/1075016570541195325/1097119636736200764/image.png)

![](https://cdn.discordapp.com/attachments/1075016570541195325/1097119670324166676/image.png)


