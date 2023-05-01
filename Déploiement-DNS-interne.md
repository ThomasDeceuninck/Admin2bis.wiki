# resolver

## mise en place du container resolver

Pour commencer, nous avons créé notre container à partir de l'image correspondante et l'avons lancé dans Docker grâce aux lignes suivantes:

```
docker build -t resolver .
docker run -d --name resolver resolver
```

Cette image nous permet de faire plusieurs choses à savoir:

- mettre à jour/installer les outils (Bind9, nano, vi) et créer le fichier nécessaire afin d'accueillir notre fichier de configuration personnalisé.
- copier le fichier de configuration personnalisé décrit ci-dessous et le mettre à la place de celui par défaut.
- ouvrir les ports 53 du container afin de faire passer les packets udp et tcp.
- lancer Bind9 afin de mettre en service notre container.



```
#Image de bind9
FROM ubuntu/bind9

#Récupéré et mettre à jour les fichers de configurations
RUN apt-get update && apt-get install -y bind9

#Copier les fichier dns dans etc/bind/
COPY named.conf /etc/bind/

#Crée le dossier /var/log/named
RUN mkdir /var/log/named

#Intaller nano et vim
RUN apt-get install vim nano -y

#Ouvrir le port 53 avec tcp et udp
EXPOSE 53/tcp
EXPOSE 53/udp

#Lancer le service bind9
CMD ["/usr/sbin/named","-g"]
```

## fichier de configuration

Le fichier de configuration personnalisé named.conf à pour objectif de rediriger les requêtes des différents acteurs vers les bons services. Nous avons déclaré plusieurs zones différentes en plus de celles présentes par défaut à savoir:
- la zone "woodytoys.lab" qu'il redirige vers l'adresse IP correspondante à notre container soa correspondant.
- la zone "0.17.172.in-addr.arpa" qui à la même redirection que la précédente zone mais avec du reverse.

Nous avons également défini quelques options comme par exemple le fait qu'on récupère les requêtes sur le port 53 du container ou même de quelles addresses ip nous écoutons les requêtes avec l'allow-recursion.

```
options {
        directory "/var/cache/bind";

        allow-recursion {
                172.17.0.0/16;
                127.0.0.1/32;
        };

        // Configure the IPs to listen on here.
        listen-on port 53 {any;};
        listen-on-v6 { none; };
        pid-file "/var/run/named/named.pid";
        allow-transfer { none; };

        dnssec-validation no;

};

zone "." IN {
        type hint;
        file "/usr/share/dns/root.hints";
};

zone "localhost" IN {
        type master;
        file "db.local";
        allow-update { none; };
        notify no;
};

zone "127.in-addr.arpa" IN {
        type master;
        file "db.127";
        allow-update { none; };
        notify no;
};

zone "woodytoys.lab" IN {
        type forward;
        forwarders{172.17.0.3;};
        forward only;
};

zone "0.17.172.in-addr.arpa" IN {
        type forward;
        forwarders{172.17.0.3;};
        forward only;
};
``` 

# SOA

## lancement du container soa

comme pour le resolver nous créons le container basé sur l'image soa et le lançons grâce à ces commandes:

```
docker build -t soa .
docker run -d --name soa soa
```

Ce dockerfile fort similaire à celui du resolver (car utilisation du même service) permet:

- mettre à jour/installer les outils (Bind9, nano, vi) et créer le fichier nécessaire afin d'accueillir nos fichiers de configurations personnalisés.
- copier les fichiers de configurations personnalisés décrit ci-dessous et les mettre à la place de ceux par défaut.
- ouvrir les ports 53 du container afin de faire passer les packets udp et tcp.
- lancer Bind9 afin de mettre en service notre container.

```
#Image bind9
FROM ubuntu/bind9

#Récupéré et mettre à jour les fichers de configurations
RUN apt-get update && apt-get install -y bind9

#Copier les fichier dns dans etc/bind
COPY named.conf /etc/bind/
COPY woodytoys.lab /etc/bind/
COPY reverse.lab /etc/bind/

#Crée le dossier /var/log/named
RUN mkdir /var/log/named

#Installer nano et vim
RUN apt-get install vim nano -y
#RUN apt install dig -y

#Ouvrir le port 53 avec tcp et udp
EXPOSE 53/tcp
EXPOSE 53/udp

#Lancer le service bind9
CMD ["/usr/sbin/named","-g"]

```

## fichiers de configurations

nous avons 3 fichiers de configurations:
- named.conf qui renvoie les requêtes vers les bons fichiers comme le faisait le resolver sauf que ce sont des fichiers internes.
- woodytoys.lab qui possède toutes les redirections des noms de domaines vers les bonnes adresses IP.
- reverse.lab qui fait l inverse du fichier woodytoys.lab à savoir donner les adresses vers les noms de domaines appropriés.

### named.conf

Nous avons rajouté 2 zones à ce script à savoir:
- la zone "woodytoys.lab" qui renvoie vers le fichier soa normal.
- la zone "reverse.lab" qui renvoie vers le fichier soa reverse.

Nous n'autorisons pas les récursions parce que ce n'est pas un resolver en revanche nous acceptons les requêtes simples venant du réseau. Nous ouvrons la communication via le port 53 tcp/udp.

```
options {
        directory "/var/cache/bind";

        allow-query {
                172.17.0.0/16;
                127.0.0.1;
        };

        allow-recursion {
                none;
        };
        recursion no;

        // Configure the IPs to listen on here.
        listen-on port 53 { any; };
        listen-on-v6 { none; };

        pid-file "/var/run/named/named.pid";
        allow-transfer { none;};

};

zone "." IN {
        type hint;
        file "/usr/share/dns/root.hints";
};

zone "localhost" IN {
        type master;
        file "db.local";
        allow-update { none; };
        notify no;
};

zone "127.in-addr.arpa" IN {
        type master;
        file "db.127";
        allow-update { none; };
        notify no;
};

zone "woodytoys.lab" IN {
        type master;
        file "/etc/bind/woodytoys.lab";
        allow-update { none;};
        notify no;
};

zone "0.17.172.in-addr.arpa" IN {
        type master;
        file "/etc/bind/reverse.lab";
        allow-update {none;};

};
```

### woodytoys.lab

Ici nous détaillons les différentes adresses liées aux noms de domaines contenus dans les requêtes pouvant être consulté et permettant de rediriger les requêtes vers les bonnes adresses IP (A) en fonction du nom du sous-domaine entré. On spécifie aussi le Name Server (NS) final de chute du service (soa.woodytoys.lab.) ainsi que le mail (MX) (mail.woodytoys.lab.).

```
$ORIGIN woodytoys.lab.
$TTL 86400
@     IN     SOA    soa.woodytoys.lab.     hostmaster.woodytoys.lab. (
                    2001062501 ; serial
                    21600      ; refresh after 6 hours
                    3600       ; retry after 1 hour
                    604800     ; expire after 1 week
                    86400 )    ; minimum TTL of 1 day

      IN     NS     soa.woodytoys.lab.

      IN     MX     10     mail.woodytoys.lab.

resolv          IN     A       172.17.0.2
soa             IN     A       172.17.0.3
www             IN     A       172.17.0.4
mail            IN     A       172.17.0.5
db              IN     A       172.17.0.6
```
### reverse.lab

Ici se situe le même fichier que ci-dessus à l'exception qu'on s'occupe des requêtes reverses (PTR).

```
$ORIGIN 0.17.172.in-addr.arpa.
$TTL 86400
@     IN     SOA    soa.woodytoys.lab.     hostmaster.woodytoys.lab. (
                    2001062501 ; serial
                    21600      ; refresh after 6 hours
                    3600       ; retry after 1 hour
                    604800     ; expire after 1 week
                    86400 )    ; minimum TTL of 1 day

        IN      NS      soa.woodytoys.lab.

2       IN      PTR     resolv.woodytoys.lab.
3       IN      PTR     soa.woodytoys.lab.
4       IN      PTR     www.woodytoys.lab.
5       IN      PTR     mail.woodytoys.lab.
6       IN      PTR     db.woodytoys.lab.

```

# Maintenances

## ajout d'un Ressource Record 

Dans le cas où un service supplémentaire est créé (autre site dans une autre langue, nouvelle db,...), il faut mettre un Ressource Record dans les 2 fichiers SOA woodytoys.lab et reverse.lab. 
```
nano /etc/bind/woodytoys.lab
```
ensuite rajouter la ligne composée de l'extension (sous-domaine), IN, A, et l'adresse IP du nouveau container. 
```
extension          IN     A       172.17.0.IP
```
faire pareil avec le fichier reverse.lab
```
nano /etc/bind/reverse.lab
```
ensuite rajouter la ligne composée de l'adresse IP, IN, PTR, et l'extension suivi du domaine. 
```
IP       IN      PTR     extension.woodytoys.lab.
```

si on a besoin d'ajouter une nouvelle zone, il va falloir ajouter cela dans le fichier "named.conf" du SOA et du DNS : 

```
SOA :
zone "la nouvelle zone" IN {
    type master;
    file "le chemin de votre fichier";
    allow-update { none;};
    notify no;
};

RESOLVER :
zone "la nouvelle zone" IN {
    type forward;
    forwarders{l'adresse ip de votre conteneur SOA};
    forward only;
};
```

## erreurs fréquentes et solutions (troubleshooting)

Une erreur fréquente est qu'un "dig" vers un nom de domaine n'aboutit pas (aucune réponse renvoyée). Dès lors, il faut aller vérifier le fichier de configuration et le fichier de zone avec les outils suivants :

* named-checkzone : vérifie l'encodage des zones (si la zone existe) [Linux DIE Man](https://linux.die.net/man/8/named-checkzone)
* named-checkconf : vérifie le fichier de configuration [Linux DIE Man](https://linux.die.net/man/8/named-checkconf)

Une bonne aide pour le troubleshooting est d'aller vérifier le fichier de logs des conteneurs en tapant la commande suivante : 
* docker logs <le nom du conteneur>
