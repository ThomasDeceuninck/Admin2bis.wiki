# Analyse du besoin

 On doit fournir un service web qui contient 3 sites fournis par l'entreprise : 
   - un site vitrine statique en HTML/CSS qui a pour URL "www.woodytoys.be"
   - un site de vente réservée aux revendeurs en PHP, avec une base de données MySQL et dont l'URL est "b2b.woodytoys.be"
   - un site interne également en PHP et avec une db MySQL

Pour cela nous aurons à créer 4 containers:
- 2 containers pouvant faire tourner 1 sites php
- 1 container pouvant faire tourner et exposer un site en html
- 1 container contenant la base de donnée relatives aux 2 sites php

En résumé, l'architecture proposée consiste à héberger le site vitrine en HTML dans un conteneur, le site de vente réservée aux revendeurs en PHP dans un autre et la base de données MySQL pour le site de vente réservée aux revendeurs en PHP dans un troisième conteneur. Un reverse proxy ou un serveur frontal peut être utilisé pour gérer le routage des requêtes HTTP vers les sites appropriés.  Le reverse proxy peut être configuré pour rediriger les requêtes en fonction de l'URL ou du nom d'hôte vers les conteneurs appropriés. Cette architecture offre une isolation des applications rendant le servie plus flexible en cas (par exemple) de migration ou de mise en quarantaine d'une partie sans impacter l'autre site. Elle permet également de meilleures performances dû à leur isolation de 1 site/container car d'expérience, mettre plusieurs sites sur 1 container peut vite atteindre le seuil de performanc de ce dernier.

# Site web

## critères de comparaisons


- **support de PHP**. ayant un site imposé en PHP, il est nécessaire que le service soit capable de le supporter. Cette condition est sine qua non.
- **supporte les certificats TLS et https**. Dans le cadre de ce travail nous serons amenés à sécuriser nos sites. Ils est donc nécessaire de choisir des technologies qui s'incluent dans cette démarche et que nous puissions avoir la main sur le processus.
- **prix/accessibilité**. Est ce que le service est il couteux et quelle est sa politique de partage (opensource, propriétaire, location...).
- **documentation**. Est ce que le service possède une grande communauté active pouvant fournir des informations, tuto, astuces ou marche à suivre. Cela prend aussi en compte les guides d'utilisations fournis par l'entreprise elle même.
- **personnalisable**. Est ce que le service est un bloc "tout fait" ou est ce qu'il y a la possibilité de le modifier selon nos envies. La facilité de personnalisation est aussi prise en compte.
- **Développement durable**. Est ce que le service ou bien l'entreprise qui le propose fait preuve ou est engagé dans une politique de développement durable.


## solutions sur le marché 

1. IIS : service web de Microsoft, disponible uniquement sur des serveurs Windows. [8]

2. Apache : service web très populaire (59% des sites francais tournent dessus). Il existe depuis 1995. Il est open source et sa dernière version date du 17 janvier 2023. [1]

3. Nginx : service web également populaire. Il existe depuis 2004. Il est open source et sa dernière version date du 25 octobre 2022. [6][7]

4. Google web service : service web de Google qui découle d'Apache et qui comprend l'hébergement en plus.

## tableau comparatif entre critères et solutions

service |support PHP|https| prix/accessibilité | documentation | personnalisable | Développement durable | autre
-|-|-|-|-|-|-|-
IIS|non|oui mais le prend en charge (pas de personnalisation)|essai gratuit puis sur demande[1]|faible[2]|faible|pas d'engagement sur l'avenir et service dérivé non opensource|/
Apache|oui|oui|gratuit et opensource[3]|élevée[4]|élevé|/|expérience acquise sur ce service[5]
Nginx|oui|oui|gratuit et opensource[3]|élevée[6]|moyen|/|permet le multithread par rapport à son concurrent direct[4]
Google web service|oui par contournement|oui|payant inclut dans un forfait cloud[7]|faible[7]|faible|engagements promis sur l'avenir mais service dérivé de Apache et non opensource|il est disponible dans un pack de services d'hébergement proposé par google[7]




## Développement durable

![image](https://user-images.githubusercontent.com/73338107/221298207-402fd87f-cc1f-4eb1-a68a-447e052bf71a.png)

le développement durable est la combinaison de 3 états qui arrivent à cohabiter dans un même projet. L'entreprise désireuse d'améliorer ces aspects nous allons nous y pencher également point par point.

### 1. L'aspect social:

Ce que nous pouvons faire c'est améliorer l'utilisation des sites internet en améliorant la qualité des sites ainsi que l'expérience utilisateur. Nous ne pouvons pas beaucoup plus faire sur ce point la car nous n'avons pas de contrôle sur les chartes de notre client à part nous engager à travailler dans la bonne entente et le respect entre nous. Il est à noter que l'entreprise Nginx n'est pas très transparente sur ses engagements.

### 3. L'aspect économique: 

Cela ne nécessite pas forcément que cela revienne le moins cher possible, mais que le rendement qualité prix s'inscrive dans un contexte cohérent. Par chance nos choix sont pour la plupart gratuit et opensource, mais on peut se poser la question de la propriété. Par exemple le Google web service est un dérivé non open source de Apache qui à pour seul intérêt de faciliter le processus et de proposer un hébergement à moindre frais. Nous pouvons également accuser IIS du même problème. Microsoft n'étant pas non plus opensource, ils ont à coeur de cloisonner au maximum les technologies qui le sont afin de s'approprier des parts de marché et tenter de se créer un monopole (source venant de la conférence d'admin2 de 2022).

### 4. L'aspect écologique: 

Sur ce point nous pourront parler de consommation pour tenter de choisir la moins élevée. Le numérique est à ce jour la ressource la plus polluante dans le monde avec ces 1500 TWh/an. Parmi des solutions que nous n'avons pas citée se trouve GWAN qui consommerait 15x moins que Apache selon le site greenIT, mais en poussant un peu plus les recherche il est tout simplement introuvable [4]. Sur cet aspect google s'est fortement engagé sur son développement durable avec des objectifs ambitieux pour 2030 [ici](https://sustainability.google/intl/fr/commitments/) [3]. Microsoft ne s'est pas engagé comme son homologue, mais à un rapport annuel disponible [ici](https://www.microsoft.com/fr-fr/sustainability) [5]. 


## Solutions à implémenter

### Choix et justifications


Nous avons choisi de partir sur le service web Apache. Plusieurs éléments ont motivé ce choix :

- Support du PHP : Apache est compatible avec le langage de programmation PHP, ce qui est essentiel pour notre site web qui utilise PHP comme technologie de développement.

- Mise à jour régulière : Apache est régulièrement mis à jour, ce qui garantit que nous bénéficierons des dernières fonctionnalités et des correctifs de sécurité importants.

- Open source et valeurs de développement durable : Apache étant open source, nous n'avons pas besoin de payer une licence, ce qui correspond à nos valeurs de développement durable. De plus, en étant open source, nous avons la possibilité de personnaliser et d'adapter le service selon nos besoins spécifiques.

- Compatibilité avec UNIX (Linux) : Apache est compatible avec les systèmes d'exploitation basés sur UNIX, ce qui signifie qu'il fonctionnera parfaitement sur notre VPS (Virtual Private Server) qui utilise Linux.

- Support et documentation : Apache bénéficie d'un support actif de la communauté et d'une documentation abondante. Cela facilitera la résolution des problèmes éventuels et nous permettra de tirer pleinement parti des fonctionnalités offertes par Apache.

De plus, il est important de souligner que la sécurité est un critère essentiel pour notre choix de service web. Apache offre des fonctionnalités de sécurité avancées, telles que la prise en charge d'HTTPS pour assurer la confidentialité des données et les patchs de sécurité réguliers pour protéger notre site web contre les vulnérabilités connues.

### critères de refus

Nous listons également ci-dessous quelques raisons de pourquoi les autres solutions envisagées ont été écarté:

* IIS : il ne supporte pas PHP, de plus ce service est propriétaire et ne tourne pas sur Linux et ne correspond pas aux principes de développements durable que nous défendons.
* Nginx : il n'est pas possible d'intégrer de module PHP directement et nécessite d'utiliser l'aspect reverse proxy du service pour cela, ce qui complique la configuration en général. 
* Google web service : ce service est propriétaire et ne correspond pas aux principes de développements durable que nous défendons.

## Explication de la solution

* Site vitrine : 
  - URL : www.ephec-ti.be (représente www.woodytoys.be)
  - Ecoute les requêtes HTTP (port TCP 80)
  - Si HTTPS, rediriger les requêtes du port 80 sur le port TCP 443 
  - Les fichiers partagés se trouvent dans /ver/www/html/vitrineWoody

* Site B2B : 
  - URL : b2b.ephec-ti.be (représente b2b.woodytoys.be)
  - Ecoute les requêtes HTTP (port TCP 80)
  - Si HTTPS, rediriger les requêtes du port 80 sur le port TCP 443 
  - Configurer pour supporter le PHP (activer le module dédié)
  - Les fichiers partagés se trouvent dans /ver/www/html/b2b
  - Communique avec la DB sur un autre container situé dans la DMZ2 via son port 3306 à travers le FW1 et FW2


* Site interne 

  - URL : www.local.ephec-ti.be
  - Ecoute les requêtes HTTP (port TCP 80)
  - Si HTTPS, rediriger les requêtes du port 80 sur le port TCP 443 
  - Configurer pour supporter le PHP (activer le module dédié)
  - Les fichiers partagés se trouvent dans /ver/www/html/interneWoody
  - Communique avec la DB sur un autre container situé dans la DMZ2 via son port 3306 à travers le FW2

# Bases de données

nous sommes forcé d'utilisé mysql. Utilisant docker, nous n'avons pas énormément de choix d'implémentation différentes. une solution à été trouvée [ici ](https://hub.docker.com/_/mysql) [2] 

# bibliographie

[1] Wikipedia. "Apache HTTP Server." Consulté le 24/02/2023. [En ligne] Disponible sur : https://fr.wikipedia.org/wiki/Apache_HTTP_Server.

[2] Docker Hub. "MySQL." Consulté le 24/02/2023. [En ligne] Disponible sur : https://hub.docker.com/_/mysql.

[3] Google. "Google Sustainability." Consulté le 24/02/2023. [En ligne] Disponible sur : https://sustainability.google/intl/fr/commitments/.

[4] Green IT. "G-WAN consomme 15x moins de ressources qu'Apache." Consulté le 24/02/2023. [En ligne] Disponible sur : https://www.greenit.fr/2009/09/09/g-wan-consomme-15x-moins-de-ressources-qu-apache/.

[5] Microsoft. "Microsoft Sustainability." Consulté le 24/02/2023. [En ligne] Disponible sur : https://www.microsoft.com/fr-fr/sustainability.

[6] Busutill, Quentin. "Tuto Optimisation Nginx." Consulté le 24/02/2023. [En ligne] Disponible sur : https://buzut.developpez.com/tutoriels/optimisation-nginx/.

[7] Wikipedia. "NGINX." Consulté le 24/02/2023. [En ligne] Disponible sur : https://fr.wikipedia.org/wiki/NGINX.

[8] RDR-IT. "Windows 10 : installer un serveur web IIS." Consulté le 24/02/2023. [En ligne] Disponible sur : https://rdr-it.com/windows-10-installer-un-serveur-web-iis/.



