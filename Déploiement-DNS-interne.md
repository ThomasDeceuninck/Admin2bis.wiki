# resolver

### mise en place du container resolver

Pour conmmencer, nous avons créé notre container et l'avons lancé dans Docker grâce aux lignes suivantes 

```
docker build -t resolver .
docker run -d --name resolver resolver
```

Ensuite pour créer notre resolver, nous avons lancé notre image correspondante dans notre container. Cette image permet plusieurs choses à savoir:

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

### fichier de configuration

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

### lancement du container 