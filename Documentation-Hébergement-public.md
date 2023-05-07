
### Groupe ressource

Pour l'hébergement de notre partie public nous avons crée une machine virtuelle dans le même groupe de ressource que notre partie interne.

Comment nous avons procédé : 
Tout d'abord nous avons crée une machine virtuelle sur notre groupe de ressource. Et nous avons mis notre machine virtuelle sur le réseau déjà existant, sur lequel nous avons nos conteneur ACI. Ensuite on a crée un sous réseau pour la machine virtuelle Elle se trouve donc en 172.20.2.0/24 du réseau 172.20.0.0/16. 

![image](https://user-images.githubusercontent.com/115076071/236689625-72b42da9-9f88-48b9-bb70-1ef7604e8ed4.png)

Lors de la création de la machine virtuelle vous devrez pour effectuez une connexion ssh entre la machine virtuelle et votre machine a vous. Pour ceci vous pouvez généré une nouvelles paires de clé ssh et à la création de la machine virtuelle la clé publique se téléchargera sur votre bureau.
![image](https://user-images.githubusercontent.com/115076071/236691804-7bfc90a5-fe09-4c6d-acb2-a3d845ef81bd.png)


### Connexion à la machine virtuelle

Une fois cette la machine virtuelle crée vous pouvez clique sur le bouton "connecter" en haut a droite, et ensuite une petite fiche d'instruction vous est affiché et vous devrez à la fin exécuter en tant qu'administrateur la commande de la deuxième image.

![image](https://user-images.githubusercontent.com/115076071/236691928-ea1a9827-a4ae-4e2f-b37f-c8429ed25a41.png)
![image](https://user-images.githubusercontent.com/115076071/236691980-729f0719-f768-4d71-a3ab-a6124e231824.png)

### Installer Docker

Une fois connecter vous devrez installer docker sur votre machine virtuelle. Pour l'installation de Docker sur ubuntu un tuto à été crée par docker sur [ce lien](https://docs.docker.com/engine/install/ubuntu/)

Pour terminé vous avez plus qu'a utilisé docker comme vous le faites d'habitude sur votre machine.



