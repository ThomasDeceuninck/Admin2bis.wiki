## Marche à suivre 

Le conteneur web public a été crée depuis une image ubuntu contenant apache2, ensuite des services pour utiliser PHP avec apache ainsi que certains outils qui aident à la configuration (outils permettant de connaître l'ip, de pouvoir pinguer certaines machines...).

Fichier de configuration docker:

```
FROM ubuntu/apache2

ARG DEBIAN_FRONTEND=noninteractive
RUN apt-get update
RUN apt-get -y install systemd
RUN apt-get -y install apache2
RUN apt-get -y install apache2 apache2-utils
RUN apt-get -y install php
RUN apt-get -y install php-common php-mysql php-xml php-xmlrpc php-curl php-gd php-imagick php-cli php-dev php-imap php-mbstring php-opcache ph>RUN apt-get -y install libapache2-mod-php
RUN apt-get -y install vim nano
RUN apt-get -y install net-tools
RUN apt-get -y install iputils-ping

RUN mkdir /var/www/html/l2-6.ephec-ti.be
RUN mkdir /var/www/html/l2-6.ephec-ti.be/logs
RUN mkdir /var/www/html/l2-6.ephec-ti.be/public_html

RUN mkdir /var/www/html/b2b.l2-6.ephec-ti.be
RUN mkdir /var/www/html/b2b.l2-6.ephec-ti.be/logs
RUN mkdir /var/www/html/b2b.l2-6.ephec-ti.be/public_html

COPY main/index.html /var/www/html/l2-6.ephec-ti.be/public_html/
COPY b2b/index.html /var/www/html/b2b.l2-6.ephec-ti.be/public_html/
COPY b2b/b2b.php /var/www/html/b2b.l2-6.ephec-ti.be/public_html/

COPY l2-6.ephec-ti.be.conf /etc/apache2/sites-available/
COPY b2b.l2-6.ephec-ti.be.conf /etc/apache2/sites-available/

RUN a2ensite l2-6.ephec-ti.be
RUN a2ensite b2b.l2-6.ephec-ti.be

EXPOSE 80/tcp
```

## Explication de la configuation pour le déploiement

Les premières lignes du fichier de configuration docker commençant par 
```
RUN apt-get 'nom_du_package'
```
servent à installer les outils et les extensions manquants pour pouvoir lancer correctement le service apache.
Ensuite, afin de pouvoir faire du virtual hosting avec apache, il est nécessaire de créer les sous-dossiers correspondants aux hôtes utilisés (ici : l2-6.ephec-ti.be et b2b.l2-6.ephec-ti.be) : 
```
//création du répertoire principal des fichiers web lié au domaine "l2-6.ephec-ti.be"
RUN mkdir /var/www/html/l2-6.ephec-ti.be
//création des répertoires de logs liés au domaine "l2-6.ephec-ti.be"
RUN mkdir /var/www/html/l2-6.ephec-ti.be/logs
RUN mkdir /var/www/html/l2-6.ephec-ti.be/public_html

//création du répertoire principal des fichiers web lié au domaine "b2b.l2-6.ephec-ti.be"
RUN mkdir /var/www/html/b2b.l2-6.ephec-ti.be
//création des répertoires de logs liés au domaine "b2b.l2-6.ephec-ti.be"
RUN mkdir /var/www/html/b2b.l2-6.ephec-ti.be/logs
RUN mkdir /var/www/html/b2b.l2-6.ephec-ti.be/public_html
```
Il ne reste plus qu'à copier les fichiers de configuration et les fichiers Web liés aux hôtes respectifs dans le conteneur et d'annoncer à apache l'existence de ces deux domaines : 

```
//copie des fichiers web dans leurs répertoires respectifs
COPY main/index.html /var/www/html/l2-6.ephec-ti.be/public_html/
COPY b2b/index.html /var/www/html/b2b.l2-6.ephec-ti.be/public_html/
COPY b2b/b2b.php /var/www/html/b2b.l2-6.ephec-ti.be/public_html/

//copie des configurations des hôtes virtuels dans apache
COPY l2-6.ephec-ti.be.conf /etc/apache2/sites-available/
COPY b2b.l2-6.ephec-ti.be.conf /etc/apache2/sites-available/

//annonce à apache l'existence et la prise en compte des hôtes virtuels
RUN a2ensite l2-6.ephec-ti.be
RUN a2ensite b2b.l2-6.ephec-ti.be
```

Les fichiers de configuration des hôtes virtuels : 

b2b.l2-6.ephec-ti.be.conf : 
```
<VirtualHost *:80>
     ServerAdmin webmaster@b2b.l2-6.ephec-ti.be
     ServerName b2b.l2-6.ephec-ti.be
     ServerAlias www.b2b.l2-6.ephec-ti.be
     DocumentRoot /var/www/html/b2b.l2-6.ephec-ti.be/public_html/
     ErrorLog /var/www/html/b2b.l2-6.ephec-ti.be/logs/error.log
     CustomLog /var/www/html/b2b.l2-6.ephec-ti.be/logs/access.log combined
</VirtualHost>
```
l2-6.ephec-ti.be.conf : 

```
<VirtualHost *:80>
     ServerAdmin webmaster@l2-6.ephec-ti.be
     ServerName l2-6.ephec-ti.be
     ServerAlias www.l2-6.ephec-ti.be
     DocumentRoot /var/www/html/l2-6.ephec-ti.be/public_html/
     ErrorLog /var/www/html/l2-6.ephec-ti.be/logs/error.log
     CustomLog /var/www/html/l2-6.ephec-ti.be/logs/access.log combined
</VirtualHost>
```

## Debug des erreurs

Plusieurs erreurs peuvent se produire au cours du déploiement de ce service comme :
* Le service apache s'arrêtant à cause d'erreurs dans les fichiers de configurations 
* Une impossibilité de créer les dossiers contenant les fichiers Web et logs des hôtes virtuels 

Pour résoudre le premier type d'erreur, il faut que chaque fichier de configuration créé ou modifié soit vérifié à la main.
Pour résoudre le second type d'erreur, il faut changer les permissions des dossiers avec une commande similaire à 'chmod +'