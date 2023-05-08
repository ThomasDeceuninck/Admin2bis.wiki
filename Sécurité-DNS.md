# Menaces à contrecarrer

**ID Spoofing**

**Cache Poisonning**

**DDos**

**Tunneling DNS**

# Solutions existantes


Voici une analyse des différentes options de sécurité pour le DNS, avec leurs avantages et inconvénients :

**DNSSEC (DNS Security Extensions)** : DNSSEC est un ensemble de protocoles qui permettent de garantir l'authenticité et l'intégrité des données de DNS en utilisant des signatures numériques. L'avantage de DNSSEC est qu'il protège contre les attaques de type cache poisoning et man-in-the-middle (MITM), qui sont courantes sur le DNS non sécurisé. Cependant, DNSSEC peut être complexe à implémenter et à maintenir, et il peut également causer des problèmes de compatibilité avec certains équipements et applications.

**DNSSec-aware resolvers** : Les résolveurs DNSSec-aware sont des résolveurs DNS qui sont capables de valider les signatures numériques fournies par les serveurs DNS qui utilisent DNSSEC. Ces résolveurs protègent les utilisateurs contre les attaques de type cache poisoning et MITM, en vérifiant l'authenticité des données de DNS. Cependant, comme pour DNSSEC, l'implémentation et la maintenance des résolveurs DNSSec-aware peuvent être complexes.

**DNS over TLS (DoT)** : DNS over TLS est un protocole qui permet de chiffrer les communications entre les résolveurs DNS et les serveurs DNS. DoT protège contre les attaques de type interception et surveillance, en chiffrant les requêtes DNS et les réponses DNS. Cependant, DoT peut être difficile à mettre en œuvre sur les réseaux existants, et il peut causer des problèmes de performance et de compatibilité avec certains équipements et applications.

**DNS over HTTPS (DoH)** : DNS over HTTPS est un protocole similaire à DoT, qui permet de chiffrer les communications entre les résolveurs DNS et les serveurs DNS, mais utilise le protocole HTTPS pour ce faire. DoH protège également contre les attaques de type interception et surveillance, et peut être plus facile à mettre en œuvre que DoT. Cependant, DoH peut être plus difficile à surveiller et à contrôler, car il utilise le même canal que les autres communications Web.

**DNS filtering** : Le filtrage DNS est une technique qui permet de bloquer ou de rediriger des noms de domaine indésirables, tels que des sites malveillants ou des contenus inappropriés. Le filtrage DNS peut être mis en place à différents niveaux, tels que les résolveurs DNS, les pare-feu ou les routeurs. Le filtrage DNS peut être efficace pour protéger les utilisateurs contre les menaces en ligne, mais il peut également causer des problèmes de censure et de liberté d'expression.

En résumé, chaque option de sécurité pour le DNS a ses avantages et inconvénients. DNSSEC et les résolveurs DNSSec-aware offrent une protection contre les attaques de type cache poisoning et MITM, tandis que DoT et DoH offrent une protection contre l'interception.


# Comparatif des solutions

# solution retenue

# Implémentation

# bibliographie