# Schéma des services WoodyToys

![schema woodytoys drawio](https://user-images.githubusercontent.com/73338107/224989336-dc631873-81f7-4d77-99e4-efb916484456.png)

## explication


### DMZ 1

dans la DMZ 1 se trouve les services exposés à internet et qui doivent être accessible depuis l'extérieur. Ces services comprennent le site vitrine, le mail, le site pour les fournisseurs, et le soa externe pour trouver nos services. 

### DMZ 2

La base de donnée ne se trouve pas dans la Trusted Zone parce qu'elle peut être atteinte par saut indirect via le service web b2b des fournisseurs. Elle ne se trouve pas non plus dans la DMZ 1 parce qu'elle ne doit pas être exposée à internet. Elle sera donc placée dans une DMZ à part connectée au 2 ème firewall pour ainsi communiquer de manière sécurisée avec le web interne, et également avec le web externe mais via 2 firewalls.

### Firewall

Nous allons partir sur le choix de mettre 2 firewalls dans l'objectif de protéger les services internes et la Lan de l'extérieur et ainsi éviter de faire passer les requêtes par le firewall exposé à internet. 

### Trusted Zone

Dans la trusted zone nous mettrons les services qui ne sont utiles que depuis l'intérieur de l'entreprise. Ils sont composés de l'intranet, du SOA interne ainsi que du resolver pour permettre aux employés de trouver les services qu'ils recherchent.
***

# Infrastructure et hébergement

<img width="808" alt="Capture d’écran 2023-03-13 à 12 19 23" src="https://user-images.githubusercontent.com/115076071/224687304-ff6dc684-2886-49d2-9a67-bb8d15257abd.png">

## Explication

### Les réseaux

On peut trouvé 4 réseaux différent dans ce schéma :

- Le premier réseau est le réseau Intranet qui est composé de la LAN et de la SECURED ZONE. Ceux ci sont connecté a un premier firewall qui protège les accès vers l’Intranet.
- Nous avons ensuite le réseau de la DMZ interne, ce réseau contient la base de donnée et un volume docker qui contiendra les données de la base de donnée. Elle est connecté au firewall qui protège les accès vers l’intranet.
- Ensuite nous avons le réseau de la DMZ externe qui est connecté au routeur.
- Ensuite nous avons le réseau qui se trouve entre le routeur et le firewall qui protège les accès vers l’extérieur.


### Les zones

Dans notre schéma 4 zone sont représenter.

- Nous avons la LAN qui possède de 2 ordinateur, celui du Directeur et de l’Atelier.
- Nous avons la SECURED ZONE qui possède le serveur web de l’intranet et le serveur DNS de l’intranet.
- Nous avons la DMZ Interne qui possède la db et le volume docker.
- Nous avons la DMZ Externe qui possède le serveur web www, le serveur web b2b, un serveur mail et un SOA.

### Justification

Docker nous permet de faire des séparations de réseaux pour nos différents conteneurs. Il faut donc qu'on fasse la séparation de réseaux de nos 4 zones, mais la LAN et la SECURED ZONE doivent avoir un réseau sur lequel ils puissent communiquer entre eux, car ces 2 zones font partie de l'intranet et que elles seront toutes les 2 protégées par le même pare-feu. Ainsi, on peu faire communiquer ces 2 zones entre elles directement. Un volume sera créé dans la zone de notre conteneur car si le conteneur s'arrête, alors toutes les données seront perdues. Il nous faut donc de la persistance de données.

