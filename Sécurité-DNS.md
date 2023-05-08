# Menaces à contrecarrer

**ID Spoofing** : L'objectif de l'ID Spoofing se base sur l'usurpation d'information d'identification pour pouvoir s'insérer entre le client et le resolver afin d'envoyer des paquets réseaux falsifier au client. Cela pour le rediriger vers de mauvais sites. Pour se prémunir de ce genre d'attaque, il faut un moyen de pouvoir vérifier avec certitude de la provenance du paquet.

**Cache Poisonning** : Dans la même lignée que l'ID Spoofing, le cache poisonning se base aussi sur de l'usurpation d'information sauf que au lieu de s'attaquer à une "route" entre un client et le resolver, c'est une attaque qui consiste à falsifier les informations venant directement du "carrefour" (à savoir le resolver). Le resolver possède un cache dans lequel il stocke les informations récurrente afin d'économiser du temp et réduire son nombre de requêtes aux soa. C'est ce cache qui est attaqué afin d'y changer les informations pour qu'il renvoie tout ces clients sur de mauvaises adresses. Pour s'en prémunir il est nécessaire de pouvoir authentifier que les requêtes viennent bien d'un utilisateur interne de l'entreprise et donc mettre en place un contrôle des requêtes. 

**DDos** : Le déni de service est une attaque visant le resolver ou un soa en l'inondant de requête afin de le mettre hors service toute la durée de l'attaque le ralentissant dans le meilleur des cas, le forçant à l'arrêt dans le pire. Pour s'en prémunir il est important de pouvoir détecter les requêtes abusives venant d'une machine et de pouvoir les mettre automatiquement en quarantaine ou même de fonctionner avec une black/white liste des machines pour lesquelles les requêtes sont rejetées ou non.

**Tunneling DNS** : Il s'agit d'une attaque, ne s'appliquant pas forcément au DNS mais à tout les autres services disponible, visant à contourner le Firewall au travers du DNS souvent moins controlé que les autres requêtes. Pour contrer cela il faut plus les contrôler afin de pouvoir détecter des paquets suspect et les mettre en quarantaine. 

# Solutions existantes


Voici une analyse des différentes options de sécurité pour le DNS, avec leurs avantages et inconvénients :

**DNSSEC (DNS Security Extensions)** : DNSSEC est un ensemble de protocoles qui permettent de garantir l'authenticité et l'intégrité des données de DNS en utilisant des signatures numériques. L'avantage de DNSSEC est qu'il protège contre les attaques de type cache poisoning et man-in-the-middle (MITM), qui sont courantes sur le DNS non sécurisé. Cependant, DNSSEC peut être complexe à implémenter et à maintenir, et il peut également causer des problèmes de compatibilité avec certains équipements et applications.

**DNSSec-aware resolvers** : Les résolveurs DNSSec-aware sont des résolveurs DNS qui sont capables de valider les signatures numériques fournies par les serveurs DNS qui utilisent DNSSEC. Ces résolveurs protègent les utilisateurs contre les attaques de type cache poisoning et MITM, en vérifiant l'authenticité des données de DNS. Cependant, comme pour DNSSEC, l'implémentation et la maintenance des résolveurs DNSSec-aware peuvent être complexes.

**DNS over TLS (DoT)** : DNS over TLS est un protocole qui permet de chiffrer les communications entre les résolveurs DNS et les serveurs DNS. DoT protège contre les attaques de type interception et surveillance, en chiffrant les requêtes DNS et les réponses DNS. Cependant, DoT peut être difficile à mettre en œuvre sur les réseaux existants, et il peut causer des problèmes de performance et de compatibilité avec certains équipements et applications.

**DNS over HTTPS (DoH)** : DNS over HTTPS est un protocole similaire à DoT, qui permet de chiffrer les communications entre les résolveurs DNS et les serveurs DNS, mais utilise le protocole HTTPS pour ce faire. DoH protège également contre les attaques de type interception et surveillance, et peut être plus facile à mettre en œuvre que DoT. Cependant, DoH peut être plus difficile à surveiller et à contrôler, car il utilise le même canal que les autres communications Web.

**DNS filtering** : Le filtrage DNS est une technique qui permet de bloquer ou de rediriger des noms de domaine indésirables, tels que des sites malveillants ou des contenus inappropriés. Le filtrage DNS peut être mis en place à différents niveaux, tels que les résolveurs DNS, les pare-feu ou les routeurs. Le filtrage DNS peut être efficace pour protéger les utilisateurs contre les menaces en ligne, mais il peut également causer des problèmes de censure et de liberté d'expression.

En résumé, chaque option de sécurité pour le DNS a ses avantages et inconvénients. DNSSEC et les résolveurs DNSSec-aware offrent une protection contre les attaques de type cache poisoning et MITM, tandis que DoT et DoH offrent une protection contre l'interception.


# Comparatif des solutions

solutions | Cache Poisoning | Man-in-the-middle (ID Spoofing)| Interception/surveillance | Déni de service | facilité/remarque implémentation 
---       |     ---         |             ---                |         ---               |    ---          | -------
**DNSSEC (DNS Security Extensions)** |oui|oui|/|/|Difficile mais court
**DNSSec-aware resolvers**|oui|oui|/|/|Difficile
**DNS over TLS (DoT)**|/|/|oui|/|Difficile et problèmes de compatibilités
**DNS over HTTPS (DoH)**|/|/|oui|/|facile
**DNS filtering**|moyen|moyen|/|moyen|/


# solution retenue

# Implémentation

# bibliographie

[1][ID Spoofing wikipedia](https://en.wikipedia.org/wiki/Spoofing_attack)

[2][DNSSec-aware resolver](https://csrc.nist.gov/glossary/term/dnssec_aware_resolver#:~:text=An%20entity%20acting%20in%20the,is%20incapable%20of%20performing%20validation.)

[3][DNS over TLS vs. DNS over HTTPS | Secure DNS](https://www.cloudflare.com/fr-fr/learning/dns/dns-over-tls/)

[4][What is DNS filtering? | Secure DNS servers](https://www.cloudflare.com/fr-fr/learning/access-management/what-is-dns-filtering/)

[5]Chat GPT avec "cite moi les différentes solutions existante pour de la sécurisation DNS"

