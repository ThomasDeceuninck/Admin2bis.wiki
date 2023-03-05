# Analyse du besoin

## Besoin fonctionnels

Dans le cadre de ce projet on doit pouvoir crée plusieurs services qui seront transformer en contenaire Docker. L'entreprise Woodytoys veut délocaliser ces services sur des cloud, le but sera donc de trouver un hébergeur cloud qui pourrait répondre a nos besoins pour crée cette infrastructure.
De quoi sera composé cette infrastructure : 
- zone interne, cette zone sera accessible uniquement aux employés. Il faut donc pour ceci configurer une passerelle VPN pour que les employés de l'entreprise puisse accéder a cette zone interne qui se trouvera dans un serveur cloud.
- DMZ, cette zone sera accessible depuis l'extérieur par les clients et par les employés depuis l'intérieur de l'entreprise. Pour cela il faut configurer une adresse IP publique a la DMZ et configurer une règle pare-feu, ce service se trouvera également sur le serveur cloud.

## Architecture

Pour réaliser ce travail, plusieurs services cloud sont a notre disposition pour répondre a nos besoin :

- Commençons avec une architecture cloud type IaaS. Si nous utilisons ce type d'architecture nous allons alors nous opterons pour des serveur virtuels privés, c'est un moyen rapide et efficace a mettre en place car nous allons alors simplement installer une machine virtuels sur le serveur et ensuite nous devrons installer le service docker dessus et monter notre infrastructure avec la zone interne, la DMZ et les différent pare-feu, pour finir il n'y aura plus qu'a configurer une passerelle VPN pour les employés et configurer une adresse IP publique pour la DMZ.

- Une seconde solution serait d'utiliser une architecture cloud type PaaS. Dans ce cas nous n'auront plus besoin d'installer de machine virtuelle ou même docker, il faudra juste qu'on monte nos images docker sur le cloud et qu'on utilise un services de réseaux virtuelle pour séparer nos différentes zone. Pour terminer même chose sur un VPS, il va falloir configurer une passerelle VPN et un adresse IP publique pour la DMZ.

---------------------------------------------------------------------------------------------------------------------------------------------------------

# Comparaisons

## - Les serveurs privées virtuels :

1. OVHcloud : "La société affirme desservir plus d’un million et demi de clients, en s’appuyant sur un réseau de 32 datacenters, répartis entre l’Europe, l’Amérique du Nord et l’Asie Pacifique."[1] OVH est un bonne hébergeur dans la généralité Bonne performance dans l'ensemble, il est très utilisé et on peut facilement trouvé des infos sur internet pour la maintenance du serveur privé virtuels. C'est une assez grand entreprise elle possède 2700 employés.

2. Ionos : "Elle revendique plus de 13 millions de clients à travers le monde et plus de 19 millions de noms de domaines enregistrés."[2] Dans une majorité d'avis on dis que Ionos est bien moins performant que d'autre hébergeur. Ils ont une grande capacité d'hébergement et sont très gros sur le marché ils possèdent 9000 employés, historiquement ils font parti des premiers organisme d'hébergement cloud.

3. Hostinger : Fondée en 2004, cette entreprise est très apprécié de ses utilisateurs. Les utilisateurs possède un accès root complet sur leur VPS et les serveur supportent l'adressage IPV4 et IPV6. Considéré comme très rapide par rapport a d'autre hébergeur, Hostinger est beaucoup plus petit que les 2 autres entreprise présenté au dessus, Ils possèdent plus de 1000 employés.

4. InMotion Hosting : C'est un hébergeur qui se veut être éco-responsable, donc en adéquation avec les idées de développement durable de l'entreprise Woodytoys. L'entreprise est classée 20ème en 2015 dans le market share U.S. C'est l'entreprise la plus petite présenté ici, ils possèdent envieront 50 employés.

### Les tarifs des différents hébergeur évoquer ci-dessus :

- OVHcloud : Starter --> 3.50€, 1vCore, 2Go Ram, 20Go SSD, 100Mbit/s \
             Essential --> 11,50€, 2vCore, 4Go Ram, 80Go SSD, 500Mbit/s

- Ionos : VPS M --> 4€, 2vCore, 2Go Ram, 80Go SSD, BP ? \
	  VPS L --> 8€, 2vCore, 5Go Ram, 120Go SSD, BP ?

- Hostinger : VPS 2 --> 4.99€, Core ?, 2Go Ram, 40Go SSD, 2To BP \
	      VPS 4 --> 15.95€, Core ?, 4Go Ram, 80Go SSD, 4To BP

- Inmotion hosting : VPS 4Go Ram --> 9.99$, 2vCore, 4Go Ram, 90Go SSD, 2TB BP

## - Les autres services cloud :

1. Microsoft Azure : L'un des services les plus populaire pour les services cloud. 2ème plus gros service cloud sur le marché après AWS, Microsoft azure possède une multitude de services pour du cloud, c'est l'un des géants sur le marché. Dans le cadre du projet on utilisera Azure Container Instance qui est l'un des services proposé par l'hébergeur. C'est un service PaaS qui nous permettra de directement mettre nos container docker sur le cloud. Il y'a énormément de documentation pour les diffèrent services proposé par Azure.

2. Amazon Web Services : Le plus gros service cloud sur le marché. AWS propose également une multitude de services cloud, mais dans le cadre du projet on utilisera AWS EC2 qui est un de services qui nous permettra de stocker nos containers sur le cloud.

3. Heroku : Par rapport au autres entreprise Heroku est plus petite et plus nouvelle. Mais ils ont de bons avis sur internet dans l'ensemble les clients sont satisfait de leur services. Du fait que l'hébergeur possède une toute petite part du marché il y'a beaucoup moins de documentation sur eux que les 2 précédemment cité.

### Les tarifs des differents hébergeur évoquer ci-dessus :

- Microsoft Azure : 100 $ de crédits gratuit grâce a github student developper pack
- Amazon Web Services : 750h par mois gratuitement pendant 12 mois
- Heroku : 13 $ par mois pendant 12 mois gratuitement avec github student developper pack

[1] : https://fr.wikipedia.org/wiki/OVHcloud \
[2] : https://fr.wikipedia.org/wiki/IONOS_by_1%261

---------------------------------------------------------------------------------------------------------------------------------------------------------

# Choix et justifications

Pour la réalisation du projet nous allons choisir de prendre les services de Microsoft Azure. La multitude de services proposé par Azure nous permet de pouvoir géré, crée et organiser se projet comme souhaité. Azure est une plateforme énormément utiliser donc une documentation conséquente existe pour cette hébergeur. Dans le cadre de ce projet nous allons utiliser le service ACI pour stocker nos contenaires docker sur le cloud et on utilisera le service VNet pour séparer notre infrastructure en sous-réseaux, on pourra ainsi sécuriser au mieux l'infrastructure.

---------------------------------------------------------------------------------------------------------------------------------------------------------

# Bibliographie

Organisation : Wikipedia. Titre de la page d'accueil : "OVHcloud". Disponible sur : https://fr.wikipedia.org/wiki/OVHcloud. Date de consultation : 04/03/2023

Organisation : Wikipédia. Titre de la page d'accueil : "IONOS by 1&1". Disponible sur : https://fr.wikipedia.org/wiki/IONOS_by_1%261. Date de consultation : 04/03/2023

Organisation : Wikipédia. Titre de la page d'accueil : "Hostinger". Disponible sur : https://en.wikipedia.org/wiki/Hostinger. Date de consultation : 04/03/2023

Organisation : ICANNWiki. Titre de la page d'accueil : "InMotion Hosting". Disponible sur : https://icannwiki.org/InMotion_Hosting. Date de consultation : 04/03/2023

Auteur : Felicien Rouleau. Titre de la page d'accueil :" Les 7 meilleurs vps 2023 - vps test & comparatif". Disponible sur : 
https://www.ouest-france.fr/shopping/comparateur/comparatif-des-meilleurs-vps/#:~:text=Quel%20est%20le%20meilleur%20h%C3%A9bergeur,serveur%20priv%C3%A9%20virtuel%20du%20march%C3%A9. Date de consultation : 04/03/2023

Auteur : Maxime Aulne. Titre de la page d'accueil : "Meilleur hébergeur web, le comparatif - Mars 2023". Disponible sur : https://www.clubic.com/pro/it-business/hebergement-site-web/hebergement-dedie-internet/article-850064-1-comparatif-meilleur-hebergeur.html . Date de consultation : 04/03/2023

Auteur : Tristan Gaudiaut. Titre de la page d'accueil : "Cloud : les géants de la tech se partagent le marché mondiale". Disponible sur : https://fr.statista.com/infographie/17825/parts-de-marche-cloud-infrastructure-par-fournisseur/#:~:text=Selon%20les%20estimations%20du%20Synergy,et%20Google%20Cloud%20(11%20%25). Date de consultation : 04/03/2023

Organisation : Acronis. Titre de la page d'acceuil : "What is Azure ? A complete guide". Disponible sur : https://www.acronis.com/en-us/blog/posts/what-is-microsoft-azure/. Date de consultation : 04/03/2023

Organisation : Capterra. Titre de la page d'acceuil : "Heroku". Disponible sur : https://fr.capterra.be/software/158191/heroku. Date de consultation : 04/03/2023

Organisation : Microsoft. Titre de la page d'accueil : "Base de référence de sécurité Azure pour Container Instances".  Disponible sur : https://learn.microsoft.com/fr-fr/security/benchmark/azure/baselines/container-instances-security-baseline. Date de consultation : 04/03/2023

---------------------------------------------------------------------------------------------------------------------------------------------------------

L'utilisation d'un outil d'intelligence artificielle a été utilisé pour l'aide a la rédaction de cette analyse. C'est l'IA "ChatGPT" qui a été utiliser pour posé des question sur comment pouvoir géré l'infrastructure sur le service Azure et quels sont les différent moyen utilisé.

Question 1 : "j'ai besoin de crée une infrastructure réseaux avec des images docker, exemple :
j'ai une zone privé dans laquel j'ai un service bind qui fera le rôle de SOA et de résolveur, en plus de ça j'ai un service apache qui sera mon site web interne et j'aurais un service de base de donnée connecter a mon site web interne.
ensuite j'ai une DMZ dans laquel se trouve un service web externe et un service bind qui fera le rôle de SOA.
j'ai donc besoin de sécurisé tout ça avec des firewall et de séparer mes different contenaires dans des réseaux different, avec un réseaux privé et un réseaux public. Est-ce que je peux monter toute cette infrastructure avec "azure containers instance" ?"
L'IA m'a donc répondue que cela n'était pas possible en utilisant ACI et que le service AKS ou Service Fabric du même hébergeur réponderais mieux a mes besoin.

Question 2 : "cette infrastructure réseaux sera crée pour une entreprise, et la zone privé devra être accessible uniquement aux employé de l'entreprise personne d'autre ne dois pouvoir acceder a cette zone, est ce que c'est possible de crée cette infrastructure sur le cloud pour que mes employé puisse acceder au service web de la zone privé et que mes clients puissent acceder uniquement au service web de la DMZ"
L'IA m'a répondue que cela était également possible avec le service VNet de Azure, et que je devais configurer une passerelle VPN pour les employés et un adresse IP publique pour la DMZ.

Question 3 : "est ce que je peux combiné le service Vnet de azure avec leur service ACI pour monter cette infrastructure ?"
L'IA m'a répondue que effectivement si je combinais le service ACI et VNet de Azure je pourrais monter mon infrastructure et que je devais configurer une passerelle VPN et une adresse IP publique.
