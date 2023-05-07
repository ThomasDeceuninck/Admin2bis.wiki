# SOA publique

## Création du SOA publique

### Fichiers de configurations

Le SOA publique se préoccupera de géré les requêtes qui sont reçu sur le port 53 de notre adresse ip publique. Il devra résoudre les noms de domaines pour notre nom de domaine "l2-6.ephec-ti.be". Pour cela nous avons crée une zone "l2-6.ephec-ti.be" et le fichier de zone correspondant s'appellera "woodytoys.public.forward".

```
options {
        directory "/var/cache/bind";

        allow-query {
                any;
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

zone "l2-6.ephec-ti.be" IN {
        type master;
        file "/etc/bind/woodytoys.public.forward";
        allow-update { none;};
        notify no;
};

zone "128.95.13.in-addr.arpa" IN {
        type master;
        file "/etc/bind/woodytoys.public.reverse";
        allow-update {none;};
        notify no;

};
```

Dans le fichier de zone du domaine "l2-6.ephec-ti.be", on a spécifiez nos 3 services qui sont dans la partie public. C'est à dire le serveur web, mail et le dns. Ils auront tout les 3 la même adresse ip, car c'est l'adresse ip public de notre domaine, mais ils communiquent sur des ports différents.

```
$ORIGIN l2-6.ephec-ti.be.
$TTL 86400
@    IN     SOA    ns.l2-6.ephec-ti.be.     hostmaster.l2-6.ephec-ti.be. (
                    2001062501 ; serial
                    21600      ; refresh after 6 hours
                    3600       ; retry after 1 hour
                    604800     ; expire after 1 week
                    86400 )    ; minimum TTL of 1 day

      IN     NS     ns.l2-6.ephec-ti.be.

      IN     MX     10     mail.l2-6.ephec-ti.be.

ns              IN     A       13.95.128.214
www             IN     A       13.95.128.214
mail            IN     A       13.95.128.214
```

Même chose pour notre fichier de zone reverse : 

```
$ORIGIN 128.95.13.in-addr.arpa.
$TTL 86400
@     IN     SOA    ns.l2-6.ephec-ti.be.     hostmaster.l2-6.ephec-ti.be. (
                    2001062501 ; serial
                    21600      ; refresh after 6 hours
                    3600       ; retry after 1 hour
                    604800     ; expire after 1 week
                    86400 )    ; minimum TTL of 1 day

        IN      NS      ns.l2-6.ephec-ti.be.

214       IN      PTR     ns.l2-6.ephec-ti.be.
214       IN      PTR     www.l2-6.ephec-ti.be.
214       IN      PTR     mail.l2-6.ephec-ti.be.
```

Après on s'occupe de notre Dockerfile, pour ça on va utiliser l'image bind9 qui existe déjà et on va simplement ajouté ce qu'on a besoin par dessus. On va copier nos 2 fichiers de zone et le fichier de configuration dans '/etc/bind', on va exposer le port 53 en udp et tcp et lancer le service 'named -g'.

```
#Image bind9
FROM ubuntu/bind9

#Récupéré et mettre à jour les fichers de configurations
RUN apt-get update && apt-get install -y bind9

#Copier les fichier dns dans etc/bind
COPY named.conf /etc/bind/
COPY woodytoys.public.forward /etc/bind/
COPY woodytoys.public.reverse /etc/bind/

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

Une fois crée, il faudra build notre image et lancer le conteneur en publiant les ports 53 udp et tcp sur l'adresse ip privée de la machine : 

```
docker build -t soa .
docker run -d -p 172.20.2.4:53:53/tcp -p 172.20.2.4:53:53/udp --name soa soa
```

## Débuggé les erreurs

Si votre conteneur ne veux pas ce lancer, vous pouvez utiliser la commande : 
```
docker logs 'le nom de votre conteneur'
```
Cela peut vous permettre de potentiellement comprendre d'où vient votre erreur. \

Une autre erreur fréquente c'est que le port est bloquer par azure, on vous conseille alors d'aller dans la partie 'mise en réseau' de votre machine virtuelle (il se peut que même en ayant ajouter votre port sur azure le port soit toujours bloqué nous vous conseillons d'attendre, parce que cela peut prendre du temps avant que le port ne soit vraiment ouvert).
![image](https://user-images.githubusercontent.com/115076071/236695264-bc44d65a-f867-4855-bbc5-07fe0b7ef729.png)

Pour ce qui est des erreur de zone les commandes 'checkconf' et 'checkzone' peuvent aider également : 
- named-checkzone : vérifie l'encodage des zones (si la zone existe) [Linux DIE Man](https://linux.die.net/man/8/named-checkzone)
- named-checkconf : vérifie le fichier de configuration [Linux DIE Man](https://linux.die.net/man/8/named-checkconf)

