# Schéma des services WoodyToys

![schema woodytoys drawio](https://user-images.githubusercontent.com/73338107/223411369-0b2be61b-1270-449f-a531-5f6bc814415e.png)

## explication

### DMZ 1

dans la DMZ 1 se trouve les services exposé à internet et qui doivent être accessible depuis l'extérieur. Ces services comprennent le site vitrine, le mail, le site pour les fournisseurs, et le soa externe pour trouver nos services. 

### DMZ 2

La base de donnée ne se trouve pas dans la Trusted Zone parce que elle peut être atteinte par saut indirect via le service web b2b des fournisseurs. Elle ne se trouve pas non plus dans la DMZ 1 parce qu'elle ne doit pas être exposée à internet. Elle sera donc placée dans une DMZ à part connectée au 2 ème firewall pour ainsi communiqué de manière sécurisée avec le web interne, et également avec le web externe mais via 2 firewalls.

### Firewall

Nous allons partir sur le choix de mettre 2 firewalls dans l'objectif de protéger les services internes et la Lan de l'extérieur et éviter de faire passer les requêtes par le firewall exposé à internet. 

### Trusted Zone

Dans la trusted zone nous mettrons les services qui ne sont utiles que depuis l'intérieur de l'entreprise. Ils sont composés de l'intranet et du SOA interne ainsi que du resolver pour permettre aux employés de trouver les services qu'ils recherchent.

# Infrastructure et hébergement

<img width="693" alt="Capture d’écran 2023-03-09 à 17 08 51" src="https://user-images.githubusercontent.com/115076071/224091173-17873650-b2bd-4713-a886-204598057e77.png">

## Explication

### Les réseaux

On peut trouvé 2 réseaux différent dans ce schéma :

- Le premier réseau est le réseau global qui va nous permettre de connecter les services a Internet. Un routeur nous permettra de connecté les 3 sous-réseau entre eux et ensuite une route sera fais vers un firewall qui va s’occuper de faire la NAT depuis l’intérieur vers l’extérieur et de sécurisé les accès à l’interne.

- Le seconde réseau est un réseau qui nous permettra de connecter les différent serveur web ayant besoin d’utiliser une base de données à une base de donnée. Un fire-wall est connecté entre la base de donnée et les serveurs web il va sécurisé les accès a la base de données. 

### Les zones

Dans notre schéma 4 zone sont représenter.

- La première zone est la LAN, dans la LAN se trouve 2 conteneur qui représente des ordinateurs, ces 2 ordinateurs sont connecté a un sous réseau du réseau global.
- La deuxième zone est la SECURED ZONE, dans cette zone se retrouve 2 services conteneurisé, le premier est le serveur web interne et le service DNS. Le service DNS et le serveur web interne son également connecté a un second sous réseau du réseau global, et le serveur web interne et aussi connecté a réseau de la base de donnée.
- On retrouve ensuite la DMZ Externe qui possède 4 services conteneuriser. 2 serveur web qui son connecté a un sous réseau du réseau global mais également au réseau de la base de donnée. On a aussi le service mail et le SOA qui eux son seulement connecté a sous réseau du réseau global.
