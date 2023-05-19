# Biens à protéger

* Données utilisateurs internes
* Base de données

# Vulnérabilités & menaces concernant les biens

## DDOS
L'attaquant peut inonder les ressources du système afin que celui-ci soit hors-ligne et donc inaccessible par des utilisateurs et/ou administrateurs. Il peut aussi mettre en place un réseau de machines infectées afin d'envoyer une grande quantité de paqutes vers le serveur.


## MITM/Sniff

L'attaquant, lorsqu'il a infecté le réseau via une attaque par exemple sur le serveur DNS peut rediriger le trafic vers sa machine afin d'analyser ce qu'il s'y passe et recueillir des informations importantes et même renvoyer/falsifier des informations.

# Bruteforce 

# Menaces/failles et risques

Type de failles | Vulnérable ? | Contre-mesures en place ? | Probabilité
--- | ------------- | ---------- | -------------- 
Injection SQL | OUI | Aucune | 100%
Injection XSS | OUI | Aucune | 100%
Session Hijacking | OUI| Aucune | 100%
Brute force attack | OUI | Aucune | 100%
Drive-by Attacks | OUI | Aucune  | 100%
MITM | Oui | Aucune  | 100%
Vulnerable and outdated components | Non | Garder à jour les dépendances | 100%
Monitoring | NaN | Aucun système de monitoring a été mis en place | 100%
Broken access control | Oui | Certains utilisateurs DB ont des privilèges qu'ils ne devraient pas avoir| 100%
Backup server + DB | OUI| Effectué à la main| 100%

# Contre-mesures par menace

* Certificats SSL (MITM/sniff de données)
* Vérifications des caractères dans le code (injections SQL)
* Restriction d'IP sur la base de données (bruteforce + injections)
* Limitation de requêtes (DDOS + bruteforce)

# Risques résiduels
