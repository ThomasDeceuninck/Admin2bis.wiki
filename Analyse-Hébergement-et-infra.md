# Analyse du besoin

L'entreprise Woodytoys souhaite héberger les différents services crée sur le cloud. En conséquence on doit pouvoir trouver un hébergeur qui puisse répondre a nos besoin, c'est-à-dire que l'hébergeur doit pouvoir stocker nos différent container avec nos différents services dessus. Pour cela nous devons trouver un hébergeur cloud IaaS, CaaS ou PaaS. Les serveur privé virtuels sont une bonne solution IaaS qui peuvent répondre a nos besoin.

---------------------------------------------------------------------------------------------------------------------------------------------------------

# Comparaisons

## - Les serveurs privées virtuels :

1. OVHcloud : "La société affirme desservir plus d’un million et demi de clients, en s’appuyant sur un réseau de 32 datacenters, répartis entre l’Europe, l’Amérique du Nord et l’Asie Pacifique."[^1] OVH est un bonne hébergeur dans la généralité Bonne performance dans l'ensemble, il est très utilisé et on peut facilement trouvé des infos sur internet pour la maintenance du serveur privé virtuels. C'est une assez grand entreprise elle possède 2700 employés.

2. Ionos : "Elle revendique plus de 13 millions de clients à travers le monde et plus de 19 millions de noms de domaines enregistrés." [^2] Dans une majorité d'avis on dis que Ionos est bien moins performant que d'autre hébergeur. Ils ont une grande capacité d'hébergement et sont très gros sur le marché ils possèdent 9000 employés, historiquement ils font parti des premiers organisme d'hébergement cloud.

3. Hostinger : Fondée en 2004, cette entreprise est très apprécié de ses utilisateurs. Les utilisateurs possède un accès root complet sur leur VPS et les serveur supportent l'adressage IPV4 et IPV6. Considéré comme très rapide par rapport a d'autre hébergeur, Hostinger est beaucoup plus petit que les 2 autres entreprise présenté au dessus, Ils possèdent plus de 1000 employés.

4. InMotion Hosting : C'est un hébergeur qui se veut être éco-responsable, donc en adéquation avec les idées de développement durable de l'entreprise Woodytoys. L'entreprise est classée 20ème en 2015 dans le market share U.S. C'est l'entreprise la plus petite présenté ici, ils possèdent envieront 50 employés.

### Les tarifs des différents hébergeur évoquer ci-dessus :

- OVHcloud : Starter --> 3.50€, 1vCore, 2Go Ram, 20Go SSD, 100Mbit/s
             Essential --> 11,50€, 2vCore, 4Go Ram, 80Go SSD, 500Mbit/s

- Ionos : VPS M --> 4€, 2vCore, 2Go Ram, 80Go SSD, BP ?
	  VPS L --> 8€, 2vCore, 5Go Ram, 120Go SSD, BP ?

- Hostinger : VPS 2 --> 4.99€, Core ?, 2Go Ram, 40Go SSD, 2To BP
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

[^1] : https://fr.wikipedia.org/wiki/OVHcloud
[^2] : https://fr.wikipedia.org/wiki/IONOS_by_1%261

---------------------------------------------------------------------------------------------------------------------------------------------------------

# Choix et justifications

Dans le cadre du projet on utilisera Azure. L'hébergeur est le 2ème plus populaire sur le marché la documentation est donc conséquente,
la documentation officiel de Microsoft est beaucoup plus grande que les autres hébergeur, on peut aussi facilement trouvé sur leur
documentation générale une base de référence de sécurisation pour le service ACI. Sur la documentation officiel de docker on trouve 
aussi de l'aide pour réussir a déployer nos container sur ACI.
Une autre raison de ce choix est que par rapport aux vps ici avec le github student developer pack on a 100$ de crédits gratuit pour
Microsoft azure, alors que les vps sont payant.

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
