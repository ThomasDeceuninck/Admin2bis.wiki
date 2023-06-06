# Biens à protéger

## possessions physiques à protéger

Nous possédons dans le projet 2 biens concernant le DNS à protéger.

- En premier, nous avons un SOA externe qui est exposé à internet afin de permettre aux resolvers externes au projet de le consulter pour avoir accès à nos différents serveurs publics (mail, site b2b, site interne). Dans sa situation il faut tenter de le sécuriser au maximum contre tout types d'attaques venant directement d'internet.

- nous avons également un container resolver + SOA interne à l'entreprise donc accessible uniquement par les utilisateurs de la lan. Dans ce cas ci il faut sécuriser le resolver contre différentes menaces pouvant venir de l'intérieur de l'entreprise car seul eux peuvent lui faire des requêtes.

## Ce contre quoi il faut se protéger [7]

**ID Spoofing** : L'objectif de l'ID Spoofing se base sur l'usurpation d'information d'identification pour pouvoir s'insérer entre le client et le resolver afin d'envoyer des paquets réseaux falsifier au client. Cela pour le rediriger vers de mauvais sites. Pour se prémunir de ce genre d'attaque, il faut un moyen de pouvoir vérifier avec certitude de la provenance du paquet. [1]

**Cache Poisonning** : Dans la même lignée que l'ID Spoofing, le cache poisonning se base aussi sur de l'usurpation d'information sauf que au lieu de s'attaquer à une "route" entre un client et le resolver, c'est une attaque qui consiste à falsifier les informations venant directement du "carrefour" (à savoir le resolver). Le resolver possède un cache dans lequel il stocke les informations récurrente afin d'économiser du temp et réduire son nombre de requêtes aux soa. C'est ce cache qui est attaqué afin d'y changer les informations pour qu'il renvoie tout ces clients sur de mauvaises adresses. Pour s'en prémunir il est nécessaire de pouvoir authentifier que les requêtes viennent bien d'un utilisateur interne de l'entreprise et donc mettre en place un contrôle des requêtes. [2]

**DDos** : Le déni de service est une attaque visant le resolver ou un soa en l'inondant de requête afin de le mettre hors service toute la durée de l'attaque le ralentissant dans le meilleur des cas, le forçant à l'arrêt dans le pire. Pour s'en prémunir il est important de pouvoir détecter les requêtes abusives venant d'une machine et de pouvoir les mettre automatiquement en quarantaine ou même de fonctionner avec une black/white liste des machines pour lesquelles les requêtes sont rejetées ou non.

**Tunneling DNS** : Il s'agit d'une attaque, ne s'appliquant pas forcément au DNS mais à tout les autres services disponible, visant à contourner le Firewall au travers du DNS souvent moins contrôlé que les autres requêtes. Pour contrer cela il faut plus les contrôler afin de pouvoir détecter des paquets suspect et les mettre en quarantaine. 

## tableau comparatif des risques par attaque [8]

attaque|probabilité d'occurence|impact sur le service|estimation du risque|contre mesures
---|----|----|----|----
ID spoofing|faible|variable|faible|DNSSec-aware resolvers, DNSSec
cache poisonning|moyen|élevé|moyen|DNSSec-aware resolvers, DNSSec
DDos|moyen-élevé|élevé|élevé|DNS filtering
Tunneling DNS|faible-moyen|élevé|moyen-élevé|DoT, DoH

Il faut de noter que la probabilité, l'impact et l'estimation du risque peuvent varier en fonction de la configuration du serveur DNS, des mesures de sécurité mises en place et de l'environnement spécifique.

# Solutions existantes [5]


Voici une analyse des différentes options de sécurité pour le DNS, avec leurs avantages et inconvénients :

**DNSSEC (DNS Security Extensions)** : DNSSEC est un ensemble de protocoles qui permettent de garantir l'authenticité et l'intégrité des données de DNS en utilisant des signatures numériques. L'avantage de DNSSEC est qu'il protège contre les attaques de type cache poisoning et man-in-the-middle (MITM), qui sont courantes sur le DNS non sécurisé. Cependant, DNSSEC peut être complexe à implémenter et à maintenir, et il peut également causer des problèmes de compatibilité avec certains équipements et applications.

**DNSSec-aware resolvers** : Les résolveurs DNSSec-aware sont des résolveurs DNS qui sont capables de valider les signatures numériques fournies par les serveurs DNS qui utilisent DNSSEC. Ces résolveurs protègent les utilisateurs contre les attaques de type cache poisoning et MITM, en vérifiant l'authenticité des données de DNS. Cependant, comme pour DNSSEC, l'implémentation et la maintenance des résolveurs DNSSec-aware peuvent être complexes. [2]

**DNS over TLS (DoT)** : DNS over TLS est un protocole qui permet de chiffrer les communications entre les résolveurs DNS et les serveurs DNS. DoT protège contre les attaques de type interception et surveillance, en chiffrant les requêtes DNS et les réponses DNS. Cependant, DoT peut être difficile à mettre en œuvre sur les réseaux existants, et il peut causer des problèmes de performance et de compatibilité avec certains équipements et applications. [3]

**DNS over HTTPS (DoH)** : DNS over HTTPS est un protocole similaire à DoT, qui permet de chiffrer les communications entre les résolveurs DNS et les serveurs DNS, mais utilise le protocole HTTPS pour ce faire. DoH protège également contre les attaques de type interception et surveillance, et peut être plus facile à mettre en œuvre que DoT. Cependant, DoH peut être plus difficile à surveiller et à contrôler, car il utilise le même canal que les autres communications Web. [3]

**DNS filtering** : Le filtrage DNS est une technique qui permet de bloquer ou de rediriger des noms de domaine indésirables, tels que des sites malveillants ou des contenus inappropriés. Le filtrage DNS peut être mis en place à différents niveaux, tels que les résolveurs DNS, les pare-feu ou les routeurs. Le filtrage DNS peut être efficace pour protéger les utilisateurs contre les menaces en ligne, mais il peut également causer des problèmes de censure et de liberté d'expression. [4]

En résumé, chaque option de sécurité pour le DNS a ses avantages et inconvénients. DNSSEC et les résolveurs DNSSec-aware offrent une protection contre les attaques de type cache poisoning et MITM, tandis que DoT et DoH offrent une protection contre l'interception.


# Couverture des solutions

solutions | Cache Poisoning | Man-in-the-middle (ID Spoofing)| Interception/surveillance | Déni de service | facilité/remarque implémentation 
---       |     ---         |             ---                |         ---               |    ---          | -------
**DNSSEC (DNS Security Extensions)** |oui|oui|/|/|Difficile mais court
**DNSSec-aware resolvers**|oui|oui|/|/|Difficile
**DNS over TLS (DoT)**|/|/|oui|/|Difficile et problèmes de compatibilités
**DNS over HTTPS (DoH)**|/|/|oui|/|facile
**DNS filtering**|moyen|moyen|/|moyen|/


# solution retenue

Nous allons partir sur une solution de DNSSec classique car c'est la solution la plus complète proposée car le DNS over TLS et HTTPS sont un peu hors de notre champ d'action. La documentation est également conséquente et ajouter le DNSSec s'applique bien à notre configuration en place. 

Il existe cependant quelques risques résiduels avec le service une fois implémenté.

- Adoption limitée : L'adoption de DNSSec par les opérateurs de noms de domaine et les fournisseurs de services DNS est encore limitée, ce qui peut entraîner une couverture incomplète et des vulnérabilités persistantes.

- Risques de clés compromises : Comme avec tout système basé sur des clés de chiffrement, il existe un risque de compromission des clés utilisées dans DNSSec. Si une clé est compromise, cela pourrait permettre à un attaquant de générer de fausses signatures et de compromettre l'intégrité des données DNS.

- Surcharge de trafic : L'utilisation de DNSSec implique l'ajout de données supplémentaires dans les réponses DNS, ce qui peut entraîner une augmentation de la taille des paquets DNS et potentiellement une surcharge de trafic sur les réseaux. Ce problèmes reste cependant fort minime au vue de l'appliation qu'on en fait.

- Pas de couverture totale (DDOS) : Au vue de la seule implémentation du DNSSec, certaines attaques ne sont pas couvertes comme vérifiable sur le tableau ci-dessus. C'est notamment le cas des attaques DDOS contre lesquelles la sécurité DNSSec ne protège pas. Cela touche au principe d'accessibilité nécessaire au bon fonctionnement de notre service. En revanche, ce n'est pas une attaque dangereuse pour l'intégrité de notre service. C'est également une attaque qui peut être également contrée par le Firewall (à prendre en compte dans l'analyse de sécurité d'hébergement).

- Pas de couverture totale (Interception/surveillance) : Sur ce point là il y a un risque qu'un tiers malveillant puisse intercepter les messages provenant de notre DNS en réponse à une requête extérieur car seules les requêtes entrantes utilisent une combinaison de clés pour être décryptées. Néanmoins cette attaque ne touche pas à l'accessibilité, l'intégrité ni au bon fonctionnement de notre service. Le risque se trouve au niveau de la protection à la vie privée.

# Implémentation [6]

dans le Dockerfile il faut commencer par télécharger les bind9-utils en plus
```
RUN apt install bind9-utils
```
ensuite les 2 lignes suivantes pour afin de créer une double paire de clés
```
#RUN dnssec-keygen -a RSASHA256 -b 4096 -n ZONE l2-6.ephec-ti.be
#RUN dnssec-keygen -f KSK -a RSASHA256 -b 4096 -n ZONE l2-6.ephec-ti.be
```
ensuite supprimer l'image existante, le container également et les recréer via 
```
docker rm soa
docker rmi soa 
docker build -t soa .
docker run -d -p 172.20.2.4:53:53/tcp -p 172.20.2.4:53:53/udp --name soa soa
```
rentrer dans le container car nous devons exécuter un script (bash.sh) qui ne fonctionne pas dans le dockerfile.
```
for key in `ls Kl2-6.ephec-ti.be*.key`
do
echo "\$INCLUDE /etc/bind/$key">> woodytoys.be
done
```
avec
```
bash bash.sh
```
ensuite signer avec 
```
dnssec-signzone -A -3 $(head -c 1000 /dev/random | sha1sum | cut -b 1-16) -N INCREMENT -o l2-6.ephec-ti.be
```
il faut également modifier le named.conf pour qu'il reconnaisse la sécurité en ajoutant
```
options {
    dnssec-enable yes;
    dnssec-validation yes;
    dnssec-lookaside auto;
};

zone "l2-6.ephec-ti.be" {
 type master;
 file "/etc/bind/woodytoys.be.signed";
 notify yes;
};
```
pour finir il faut enregistrer dans le registrar (auprès du professeur) afin qu'il reconnaisse le DNSSec.


# Monitoring et maintenance

### Monitoring

Une fois que le service fonctionne, il est important de pouvoir le maintenir fonctionnel. Voici une liste de bons réflexes à faire régulièrement pour vérifier que le service ne possède pas de problèmes.

- Vérifiez les performances : Utilisez des outils de benchmarking comme DNSPerf ou DNSBench pour mesurer les performances de votre service DNSSEC. Vous pouvez effectuer des tests de charge pour évaluer les temps de réponse et identifier les éventuels goulots d'étranglement. cela peut permettre d'optimiser la configuration de votre serveur DNSSEC en fonction des résultats des tests.

- Effectuez des mises à jour régulières : Assurez-vous de suivre les mises à jour du logiciel DNSSEC que vous utilisez en l'occurence BIND9. Consultez les documentations et les sites web des fournisseurs pour obtenir les dernières versions et correctifs de sécurité. Utilisez des outils de gestion de packages tels que yum, apt ou pkg pour mettre à jour les logiciels de manière régulière.

- Effectuez des tests de validation : Utilisez des outils tels que dnssec-check, DNSViz ou Verisignlabs DNSSEC Debugger pour effectuer des tests de validation DNSSEC. Ces outils permettent de vérifier si les signatures DNS sont correctement générées et vérifiées. Ils peuvent également vous aider à identifier les problèmes de configuration et les erreurs potentielles.

- Gardez les clés à jour : Utilisez des outils de gestion de clés DNSSEC tels que OpenDNSSEC ou Knot DNS pour gérer les clés de signature (KSK) et les clés de zone (ZSK). Ces outils facilitent la rotation et la mise à jour régulière des clés DNSSEC, ainsi que la propagation des changements aux serveurs DNS. Assurez-vous de suivre les bonnes pratiques de gestion des clés recommandées par les fournisseurs de logiciels.

### Maintenance

Le seul point de maintenance nécessaire serait dans le cas où on désirerait changer/supprimer/ajouter un ressource record. 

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

Ces étapes étaient déjà présentes dans la documentation DNS sauf que il est désormais nécessaire de resigner la zone via la commande:

```
dnssec-signzone -A -3 $(head -c 1000 /dev/random | sha1sum | cut -b 1-16) -N INCREMENT -o l2-6.ephec-ti.be
```


# bibliographie

[1] [ID Spoofing wikipedia](https://en.wikipedia.org/wiki/Spoofing_attack) consulté le 9/5/23

[2] [DNSSec-aware resolver](https://csrc.nist.gov/glossary/term/dnssec_aware_resolver#:~:text=An%20entity%20acting%20in%20the,is%20incapable%20of%20performing%20validation.) consulté le 9/5/23

[3] [DNS over TLS vs. DNS over HTTPS | Secure DNS](https://www.cloudflare.com/fr-fr/learning/dns/dns-over-tls/) consulté le 9/5/23

[4] [What is DNS filtering? | Secure DNS servers](https://www.cloudflare.com/fr-fr/learning/access-management/what-is-dns-filtering/) consulté le 9/5/23

[5] Chat GPT avec "cite moi les différentes solutions existante pour de la sécurisation DNS" consulté le 9/5/23

[6] [tuto DNSSec](https://www.skyminds.net/serveur-dedie-mettre-en-place-dnssec/) consulté le 9/5/23

[7] [moodle du cours](https://moodle.ephec.be/mod/book/view.php?id=335557&chapterid=76304) consulté le 9/5/23

[8] Chat GPT avec "cite moi les différentes attaques possibles contre un serveur DNS en spécifiant: leur probabilité d occurence, si l impact des dégats sur le serveur est élevé ou non, l'estimation du risque, et les contre mesures possibles" consulté le 24/5/23

