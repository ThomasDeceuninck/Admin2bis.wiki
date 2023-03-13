# Analyse du besoin

## Besoins fonctionnels

Dans le cadre de ce projet on doit pouvoir créer plusieurs services qui seront transformés en conteneurs Docker. L'entreprise Woodytoys veut délocaliser ces services sur des clouds, le but sera donc de trouver un hébergeur cloud qui pourrait répondre à nos besoins pour créer cette infrastructure.

De quoi sera composée cette infrastructure : 

- zone interne, cette zone sera accessible uniquement aux employés. Il faut donc pour ceci configurer une passerelle VPN pour que les employés de l'entreprise puissent accéder à cette zone interne qui se trouvera dans un serveur cloud.
- DMZ, cette zone sera accessible depuis l'extérieur par les clients et par les employés depuis l'intérieur de l'entreprise. Pour cela il faut configurer une adresse IP publique à la DMZ et configurer une règle pare-feu. Ce service se trouvera également sur le serveur cloud.
***Partie a corrigé
- Le client nous demande également une base de données pour ces sites web. Il faudrait donc pouvoir isolé cette base de donnée de la zone interne et de la DMZ, pour cela on créera une seconde DMZ auxquels seuls les serveur web auront accès.
- Afin de faire communiquer nos différents réseaux entre eux il faudrait pouvoir configuré un routeur qui ferait le pont entre la DMZ et la zone interne.
- Pour sécuriser toute cette infrastructures on doit pouvoir sécurisé tout ça avec des pare-feu, il en faudrait au minimum 3. Le premier sera utilisé pour sécurisé l'ensemble de l'infrastructure, c'est dans ce premier que ce fera la publication de port. Le second pare-feu protègera les accès a la zone interne et le dernier protègera uniquement la seconde DMZ dans laquelle se trouvera donc la base de données.
***Fin

## Architecture

Pour réaliser ce travail, plusieurs services cloud sont à notre disposition pour répondre à nos besoin :

- Commençons avec une architecture cloud type IaaS. Si nous utilisons ce type d'architecture, nous opterons pour des serveurs virtuels privés. C'est un moyen rapide et efficace à mettre en place car nous allons alors simplement installer une machine virtuel sur le serveur et ensuite nous devrons installer le service docker dessus et monter notre infrastructure avec la zone interne, les 2 DMZ et les différent pare-feu.

***Partie a corrigé
Il faudra également pensé au routages des différents conteneur. Pour cela 2 possibilité s'offre a nous, soit on conteneurise un routeur qui fera ce travail soit on utilise le service de routage de Docker.
***Fin

Pour finir il n'y aura plus qu'à configurer une passerelle VPN pour les employés et configurer une adresse IP publique pour la DMZ.

- Une seconde solution serait d'utiliser une architecture cloud type PaaS. Dans ce cas nous n'aurons plus besoin d'installer de machine virtuelle ou même docker, il faudra juste qu'on monte nos images docker sur le cloud et qu'on utilise un service de réseaux virtuel pour séparer nos différentes zones. 

***Partie a corrigé
Pour faire le routage de nos conteneur, on peut utilisé la même technique que sur les services VPS, soit conteneurisé un routeur soit utilisé un le routage des service de réseaux virtuels.
***Fin

Pour terminer même chose sur un VPS, il va falloir configurer une passerelle VPN et une adresse IP publique pour la DMZ.

----

# Critères pour le choix de l'hébergeur

- Il faut que je puisse facilement trouver de la documentation sur mon hébergeur, si je perd trop de temps a régler mon soucis ou si je ne trouve pas de solution a un problème rencontré pendant la mise en place de mon infrastructure, dans le cas contraire je perdrais beaucoup de temps ce qui impactera l'entreprise Woodytoys également.
- Il faut aussi que je puisse trouvé plusieurs services en adéquation pour l'infrastructure, si je peux combiner plusieurs services entre eux cela améliorera la qualité du service et la mise en place pourra se faire plus facilement.
- Il faut que le prix de leurs services ne soit pas exorbitant, en tant qu'étudiant je ne peux pas mettre beaucoup d'argent dans des services d'hébergement cloud.
- Il faut que leurs services ne soit pas trop complexe, si le service est trop complexe a mettre en place cela me fera perdre du temps et à l'entreprise également. 

----

# Comparaisons

## - Les serveurs privées virtuels :

1. OVHcloud : "La société affirme desservir plus d’un million et demi de clients, en s’appuyant sur un réseau de 32 datacenters, répartis entre l’Europe, l’Amérique du Nord et l’Asie Pacifique."[1]\
Pour jugé la qualité des services des entreprise le plus pertinent serait de regardé les avis sur eux comme ci-dessous : \
[Avis des services OVH](https://fr-be.trustpilot.com/review/ovhcloud.com)

2. Ionos : "Elle revendique plus de 13 millions de clients à travers le monde et plus de 19 millions de noms de domaines enregistrés."[2] \
Voici des avis sur Ionos : \
[Avis des services Ionos](https://fr-be.trustpilot.com/review/ionos.fr)


3. Hostinger : Fondée en 2004, cette entreprise est très appréciée de ses utilisateurs. Les utilisateurs possèdent un accès root complet sur leur VPS et les serveurs supportent l'adressage IPV4 et IPV6. \
Voici des avis sur Hostinger : \
[Avis des services Hostinger](https://fr-be.trustpilot.com/review/hostinger.com)

4. InMotion Hosting : C'est un hébergeur qui se veut être éco-responsable, donc en adéquation avec les idées de développement durable de l'entreprise Woodytoys. L'entreprise est classée 20ème en 2015 dans le market share U.S. \
Voici des avis sur InMotion Hosting : \
[Avis des services InMotion Hosting](https://fr-be.trustpilot.com/review/www.inmotionhosting.com)

### Les tarifs mensuels des différents hébergeurs évoqués ci-dessus :

| Nom des hébergeur | Nom des VPS | Prix   | Processeur virutel | Mémoire Vive | Stockage  | Vitesse de connexion |
|-------------------|-------------|--------|--------------------|--------------|-----------|----------------------|
| OVHcloud          | Starter     | 3.50€  | 1vCore             | 2Go Ram      | 20Go SSD  | 100Mbit/s            |
|                   | Essential   | 11.50€ | 2vCore             | 4Go Ram      | 80Go SSD  | 500Mbit/s            |
| Ionos             | VPS M       | 4€     | 2vCore             | 2Go Ram      | 80Go SSD  | Non défini           |
|                   | VPS L       | 8€     | 2vCore             | 5Go Ram      | 120Go SSD | Non défini           |
| Hostinger         | VPS 2       | 4.99€  | Non défini         | 2Go Ram      | 40Go SSD  | 2To BP               |
|                   | VPS 4       | 15.95€ | Non défini         | 4Go Ram      | 80Go SSD  | 4To BP               |
| Inmotion Hosting  | VPS 4Go Ram | 9.99$  | 2vCore             | 4Go Ram      | 90Go SSD  | 2To BP               |

(Ce ne sont pas les seuls machine proposé par les fournisseurs, d'autres sont disponible mais celle listé ci-dessus sont suffisante pour le projet)

[1] : https://fr.wikipedia.org/wiki/OVHcloud \
[2] : https://fr.wikipedia.org/wiki/IONOS_by_1%261

## - D'autres solutions :

1. Microsoft Azure : L'un des services les plus populaire pour les services clouds. 2ème plus gros service cloud sur le marché après AWS.[1] Microsoft Azure est très complet sur les services qu'il propose. On peut trouver des services pour pleins de besoins différents, la popularité de l'hébergeur fait que pleins de documentations existent pour tous les services qu'il propose.

***Partie à corriger
Pour notre besoin 4 services peuvent nous être utiles : 
- Virtual Machine : Une machine virtuelle Linux nous est proposé, il ne nous restera plus qu'a installer docker et faire la mise en place de nos services.
- Azure Kubernetes Services : Ou alors utiliser Azure Kubernetes Services qui est la meilleur des solutions pour les besoins actuels du projet, mais c'est également la solution la plus difficile à mettre en place.
- Azure Containers Instance : Azure Container Instance avec leurs outils VNet pour séparer les réseaux entre eux. On peut également utiliser le déploiement d'une machine virtuelle pour ensuite héberger nos conteneurs dessus, ce serait la solution la plus simple à réaliser.
- Cluster Service Fabric : Est a l'image de Kubernetes Services, très complexe mais répond à tout nos besoin.
***Fin

2. Amazon Web Services : Le plus gros service cloud sur le marché.[1] A l'image de Azure, AWS propose également pleins de services cloud différents, pour pleins de besoins différents. Du fait que ce soit le service cloud le plus utilisé au monde, une grande quantité de documentation est également disponible pour eux.

***Partie à corriger
Pour nos besoins 2 services sont possible avec AWS:
- Amazon lightsail : dans ce cas on l'utilisera comme le service de machines virtuelle de Azure.
- Amazon EC2 : dans ce cas on l'utilisera comme le service ACI.
***Fin

3. Heroku : Par rapport aux autres entreprises, Heroku est plus petite et plus récente. Mais ils ont de bons avis sur internet et dans l'ensemble les clients sont satisfaits de leurs services. Du fait que l'hébergeur possède une toute petite part du marché il y a beaucoup moins de documentation sur eux que les 2 précédemment cités.

## Prix des différent hébergeur

Azure : 
- Machine virtuelle : 35$/mois, 1vCore - 2Go Ram - 10Go SSD - 700 heures.
- ACI : 1.08$/mois, 1 groupe de conteneur d'une durée de calculs d'une journée avec 1vCore et 1Go Ram.
- AKS : 147.20$/mois,  1 cluster - 1vCore - 4Go Ram - 32Go HDD - 700 heures.
- Service Fabric: 15.40$/mois , 1vCore - 0.75Go Ram - 20Go SSD - 1 Machine Virtuelle - 700 heures.

AWS : 
- Lightsail : 3.50$/mois, 1vCore, 512Mo Ram, 20Go SSD, 1To BP
- EC2 : 0.0047$/heures, 2vCore, 0.5Go Ram, pas de stockage défini, 5Gbit/s

Heroku : 
- ECO : 5$/mois, 2vCOre, 512Go Ram, pas de stockage défini, pas de rapidité de connexion défini, 1000 heures.

[1]https://fr.statista.com/infographie/17825/parts-de-marche-cloud-infrastructure-par-fournisseur/#:~:text=Selon%20les%20estimations%20du%20Synergy,et%20Google%20Cloud%20(11%20%25).%20Date%20de%20consultation%20:%2004/03/2023

----

# Choix et justifications

## Le type de service qu'on utilisera : 

Pour notre projet on utilisera un service CaaS tel que ACI ou EC2. Ce sont des services qui sont directement adapté pour l'hébergement de conteneurs.
"Le CaaS aide surtout les développeurs à créer des applications conteneurisées plus sécurisées et évolutives. Les utilisateurs peuvent acheter uniquement les ressources nécessaires (capacités de planification, équilibrage de charge, etc.), et ainsi économiser et gagner en efficacité." [1]
Comme dis plutôt, je base mes choix d'hébergement sur l'efficacité et la rapidité de mise en place de l'infrastructure, le CaaS répond bien mieux a ces besoin qu'un IaaS.

## Choix de l'hébergeur : 

Pour la réalisation du projet nous allons choisir de prendre les services de Microsoft Azure. La multitude de services proposés par Azure nous permet de pouvoir gérer, créer et organiser ce projet comme souhaité. Dans le cadre de ce projet il y a plusieurs moyens d'héberger nos conteneurs sur le cloud.
La raison pour laquelle on choisi Azure est parce que c'est la solution la moins couteuse avec AWS et Heroku, grâce à "Github student developer pack" on a droit à 100$ de crédits gratuit sur Azure. Une autre raison est le fait que le service est très utilisé donc si un on rencontre un problème dans le déploiement des conteneurs on trouvera une solution sur internet. Et pour finir nous préférons utiliser Azure plutôt que AWS car beaucoup plus de services sont proposés par Azure pour le besoin du projet.

***Partie à corriger
Pour 


[1] https://www.redhat.com/fr/topics/cloud-computing/what-is-caas

----

# Bibliographie

Organisation : Wikipedia. Titre de la page d'accueil : "OVHcloud". Disponible sur : https://fr.wikipedia.org/wiki/OVHcloud. Date de consultation : 04/03/2023

Organisation : Wikipédia. Titre de la page d'accueil : "IONOS by 1&1". Disponible sur : https://fr.wikipedia.org/wiki/IONOS_by_1%261. Date de consultation : 04/03/2023

Organisation : Wikipédia. Titre de la page d'accueil : "Hostinger". Disponible sur : https://en.wikipedia.org/wiki/Hostinger. Date de consultation : 04/03/2023

Organisation : ICANNWiki. Titre de la page d'accueil : "InMotion Hosting". Disponible sur : https://icannwiki.org/InMotion_Hosting. Date de consultation : 04/03/2023

Auteur : Felicien Rouleau. Titre de la page d'accueil :" Les 7 meilleurs vps 2023 - vps test & comparatif". Disponible sur : 
https://www.ouest-france.fr/shopping/comparateur/comparatif-des-meilleurs-vps/#:~:text=Quel%20est%20le%20meilleur%20h%C3%A9bergeur,serveur%20priv%C3%A9%20virtuel%20du%20march%C3%A9. Date de consultation : 04/03/2023

Auteur : Maxime Aulne. Titre de la page d'accueil : "Meilleur hébergeur web, le comparatif - Mars 2023". Disponible sur : https://www.clubic.com/pro/it-business/hebergement-site-web/hebergement-dedie-internet/article-850064-1-comparatif-meilleur-hebergeur.html . Date de consultation : 04/03/2023

Auteur : Tristan Gaudiaut. Titre de la page d'accueil : "Cloud : les géants de la tech se partagent le marché mondiale". Disponible sur : https://fr.statista.com/infographie/17825/parts-de-marche-cloud-infrastructure-par-fournisseur/#:~:text=Selon%20les%20estimations%20du%20Synergy,et%20Google%20Cloud%20(11%20%25). Date de consultation : 04/03/2023

Organisation : Acronis. Titre de la page d'accueil : "What is Azure ? A complete guide". Disponible sur : https://www.acronis.com/en-us/blog/posts/what-is-microsoft-azure/. Date de consultation : 04/03/2023

Organisation : Capterra. Titre de la page d'accueil : "Heroku". Disponible sur : https://fr.capterra.be/software/158191/heroku. Date de consultation : 04/03/2023

Organisation : Microsoft. Titre de la page d'accueil : "Base de référence de sécurité Azure pour Container Instances".  Disponible sur : https://learn.microsoft.com/fr-fr/security/benchmark/azure/baselines/container-instances-security-baseline. Date de consultation : 04/03/2023

----

L'utilisation d'un outil d'intelligence artificielle a été utilisé pour l'aide à la rédaction de cette analyse. C'est l'IA "ChatGPT" qui a été utilisée pour poser des questions sur comment pouvoir gérer l'infrastructure sur le service Azure et quels sont les différents moyens utilisés.

Question 1 : "J'ai besoin de créer une infrastructure réseaux avec des images docker, exemple :
j'ai une zone privé dans laquelle j'ai un service bind qui fera le rôle de SOA et de résolveur, en plus de ça j'ai un service apache qui sera mon site web interne et j'aurai un service de base de donnée connecté à mon site web interne.
Ensuite j'ai une DMZ dans laquelle se trouve un service web externe et un service bind qui fera le rôle de SOA.
J'ai donc besoin de sécuriser tout ça avec des firewalls et de séparer mes different conteneurs dans des réseaux différents, avec un réseau privé et un réseau public. Est-ce que je peux monter toute cette infrastructure avec "azure containers instance" ?"
L'IA m'a donc répondue que cela n'était pas possible en utilisant ACI et que le service AKS ou Service Fabric du même hébergeur répondrait mieux à mes besoins.

Question 2 : "cette infrastructure réseaux sera créée pour une entreprise, et la zone privée devra être accessible uniquement aux employés de l'entreprise, personne d'autre ne doit pouvoir accéder à cette zone, est ce que c'est possible de créer cette infrastructure sur le cloud pour que mes employés puissent accéder au service web de la zone privée et que mes clients puissent accéder uniquement au service web de la DMZ"
L'IA m'a répondue que cela était également possible avec le service VNet de Azure, et que je devais configurer une passerelle VPN pour les employés et une adresse IP publique pour la DMZ.

Question 3 : "est ce que je peux combiner le service Vnet de azure avec leur service ACI pour monter cette infrastructure ?"
L'IA m'a répondue que effectivement si je combinais le service ACI et VNet de Azure je pourrais monter mon infrastructure et que je devais configurer une passerelle VPN et une adresse IP publique.

----
Alex Apostolidis 2TL2-6