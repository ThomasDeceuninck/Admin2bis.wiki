# B2B

## création du service

Tout d'abord nous commençons par créer un container à partir de notre image dockerfile pour lequel nous allons exposer son port 80 au port 8080 de sa machine hôte et finir par le lancer.

```
docker build -t web_b2b .
docker run -d --name web_b2b -p 8080:80 web_b2b
```
Ce dockerfile ci-dessous permet plusieurs choses:

- D'installer tout les packages nécessaires au bon fonctionnement du service à savoir le plus important Apache2.
- Copier notre fichier de configuration personnalisé à la place de celui par défaut ainsi que notre page web en php.
- ainsi que exposer le container au port 80 pour récupérer les requêtes par TCP.

```
FROM ubuntu/apache2

ARG DEBIAN_FRONTEND=noninteractive
RUN apt-get update
RUN apt-get -y install systemd
RUN apt-get -y install apache2 
RUN apt-get -y install apache2 apache2-utils 
RUN apt-get -y install php
RUN apt-get -y install php-common php-mysql php-xml php-xmlrpc php-curl php-gd php-imagick php-cli php-dev php-imap php-mbstring php-opcache php-soap php-zip php-redis php-intl
RUN apt-get -y install libapache2-mod-php
RUN apt-get -y install vim nano
RUN apt-get -y install net-tools
RUN apt-get -y install iputils-ping

COPY apache2.conf /etc/apache2/
COPY ping.php /var/www/html/
COPY b2b_index.php /var/www/html/

EXPOSE 80/tcp
```
Ceci est le fichier de configuration par défaut que nous n'avons pas modifié.

```
Listen 80
ServerName www.woodytoys.lab

IncludeOptional mods-enabled/*.load
IncludeOptional mods-enabled/*.conf

ErrorLog /var/log/apache2/error.log
LogFormat "%h %l %u %t \"%r\" %>s %O \"%{Referer}i\" \"%{User-Agent}i\"" combin>
CustomLog /var/log/apache2/access.log combined
LogLevel debug
```

## Web internal and external

le processus est exactement le même à la différence du nom des pages web et du nom du container.

# Base de données

Tout d'abord nous commençons par créer un container à partir de notre image dockerfile avec les commandes ci-dessous.
```
docker build -t db .
docker run -d --mount source=v_db,target=/var/mysql --name db db
docker exec -ti db /bin/bash
```
Le dockerfile ci-dessous permet plusieurs choses:

- Utiliser l'image de base de mysql.
- Lancer la base de données.
- Passer les variable d'environement en argument pour la ligne de commande.
- Crée une variable d'environement pour le mot de passe de la db.
- copier notre script de création de la base de donnée.



```
#Utiliser l'image de base de mysql
FROM mysql:latest

#Lancer la base de données
RUN chown -R mysql:root /var/lib/mysql/

#Passer les variable d'environement en argument pour la ligne de commande
#ARG MYSQL_DATABASE
#ARG MYSQL_USER
#ARG MYSQL_PASSWORD
#ARG MYSQL_ROOT_PASSWORD

#Crée une variable d'environement pour le mot de passe de la db
ENV MYSQL_DATABASE=****
ENV MYSQL_USER=****
ENV MYSQL_PASSWORD=****
ENV MYSQL_ROOT_PASSWORD=****

COPY setup.sql /mysql/setup.sql
```
Cependant nous n'avons pas réussi à créer notre base de donnée via notre dockerfile, c'est pourquoi nous avons fini de le faire nous même en suivant ces lignes de commandes en dessous qui vont prendre notre script sql et l'exécuter.
```
cd /mysql
mysql -u root -p 
source setup.sql
```
Ce fichier setup.sql est le script qui permet de créer la base de donnée selon ce à quoi elle doit ressembler en prenant en compte la création des tables, des utilisateurs et leurs permissions.
```
-- MySQL dump 10.13  Distrib 8.0.26, for Linux (x86_64)
-- DROP TABLE IF EXISTS `Customers`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!50503 SET character_set_client = utf8mb4 */;
CREATE DATABASE b2b;
USE b2b;
CREATE TABLE `inventory` (`id` INT AUTO_INCREMENT PRIMARY KEY,`name` varchar(255) DEFAULT NULL,`price` FLOAT(10) DEFAULT NULL);

INSERT INTO `inventory` VALUES (NULL, 'buzz' , 11.50);
INSERT INTO `inventory` VALUES (NULL, 'woody' , 5.36);
INSERT INTO `inventory` VALUES (NULL, 'playmobil' , 9.99);

CREATE USER 'userb2b'@'%' IDENTIFIED BY '****';
 
GRANT ALL PRIVILEGES ON b2b.* TO 'userb2b'@'%';

CREATE DATABASE internal;
USE internal;
CREATE TABLE `employee` (`id` INT AUTO_INCREMENT PRIMARY KEY,`name` varchar(255) DEFAULT NULL,`surname` varchar(255) DEFAULT NULL, `email` varchar(255) DEFAULT NULL);

INSERT INTO `employee` VALUES (NULL, 'Jepson' , 'Noham', 'aa@gmail.com');
INSERT INTO `employee` VALUES (NULL, 'Jerome' , 'Liam', 'bb@gmail.com');
INSERT INTO `employee` VALUES (NULL,  'Jarrett' , 'Den', 'cc@gmail.com');

CREATE USER 'userinternal'@'%' IDENTIFIED BY '****';
 
GRANT ALL PRIVILEGES ON internal.* TO 'userinternal'@'%';
```

# Maintenance

## ajout d'une table ou d'un utilisateur

Dans le cas où on veux rajouter un utilisateur ou modifier la base de donnée, il faut au préalable créer un script qui appliquera les changements. On ferra ca via les commandes
```
cd /mysql
mysql -u root -p 
source changement.sql
```
avec notre script changement.sql qui par exemple peux rajouter un utilisateur comme ici plus bas en prenant soin de commencer par USE b2b
```
USE b2b;
CREATE TABLE `ajout` (`id` INT AUTO_INCREMENT PRIMARY KEY,`ajout` varchar(255) DEFAULT NULL);
INSERT INTO `employee` VALUES (NULL, 'Ajout1');

```

## troubleshooting

### détection d'erreur de configuration

Il existe plusieurs outils qui permettent de faciliter le troubleshooting et la détection d'erreur. Apache en à mis au point plusieurs dont config test sur linux.
```
apachectl –configtest
```
avec cette commande il détectera les erreurs et potentielles fautes de frappes dans les fichiers de configuration.

### mettre à jour

Un autre moyen simple d'éviter les erreurs est de garder le service à jour via la commande ci dessous à lancer dans le container voulu.
```
apt-get update
```
### gestion des erreurs

dans le fichier "error_log", se trouvant à la racine d'Apache, sont consignées toutes les erreurs passées lors des lancements, arrêts involontaires, ou autre lorsque le service est up. Un bon réflexe est d'y jeter un coup d'oeil afin d'aider à cerner un éventuel problème avec notre service.

### erreurs liées aux requêtes 

Il est possible d'activé une fonctionnalité qui permet de d'archiver les requêtes faites à notre service web et de les trié par ID. Cela permet de détecter directement si certaines requêtes posent problème. Ont peux l'activer via les commandes ci-dessous

```
LoadModule log_forensic_module modules/mod_log_forensic.so
LoadModule unique_id_module modules/mod_unique_id.so
ForensicLog logs/forensic_log
```
et l'utiliser grace à 
```
check_forensic <log_file>
```

### en cas de panne 

En cas de panne du serveur, il est possible de consigner toutes les infos liées à ces dernières ainsi que la requête à l'origine via le module mod_whatkilledus

