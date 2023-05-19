# Biens à protéger

* Données utilisateurs internes
* Base de données

# Vulnérabilités & menaces concernant les biens

## DDOS

L'attaquant peut inonder les ressources du système afin que celui-ci soit hors-ligne et donc inaccessible par des utilisateurs et/ou administrateurs. Il peut aussi mettre en place un réseau de machines infectées afin d'envoyer une grande quantité de paqutes vers le serveur.

## MITM/Sniff

L'attaquant, lorsqu'il a infecté le réseau via une attaque par exemple sur le serveur DNS peut rediriger le trafic vers sa machine afin d'analyser ce qu'il s'y passe et recueillir des informations importantes et même renvoyer/falsifier des informations.

## Bruteforce 

L'attaquant utilise un dictionnaire de mots de passe courants ou noms d'utilisateurs sur des données récupérées sur un serveur (souvent à l'aide d'une injection "SQL") et va chercher à faire correspondre une signature ("HASH") d'un mot de passe récupéré (ou nom d'utilisateur) avec celle provenant de son dictionnaire. 

## Injections

Il existe plusieurs types d'injections liées à une attaque sur un site Web. Seules les plus importantes vont être abordées : XSS et SQL.
Les injections XSS se réalisent du côté client avec du code "frontend" et permettent l'injection de code malveillant dans d'autres sessions utilisateurs. Il est dès lors possible d'afficher de fausses pages ou de rediriger les entrées utilisateurs.
Les injectons SQL se réalisent du côté client également mais celles-ci cherchent avant tout à impacter le serveur et pas directement les utilisateurs. L'attaquant va créer un script "SQL" et essayer de faire passer celui-ci dans un formulaire javascript par exemple. Le but de l'attaquant est souvent de récupérer des données utilisateurs ou de mettre une page d'administration cachée sur le serveur.

## Composants et services

A l'origine, ces attaques peuvent être de types "zero day" c'est-à-dire qu'une faille a été détectée dans un composant logiciel et que personne ne connait l'existence de cette faille. Il est également possible de trouver des composants logiciels non mis à jour (ce qui est plus couramment le cas de nos jours). Ces diverses failles ("0day" ou "outdated components") peuvent avoir un impact différent en fonction du composant ou service visé (ex : un serveur de base de données non mis à jour => injections SQL, un package "frontend" non mis à jour => injections XSS, un composant de l'ordinateur non mis à jour => RCE).

## Privilèges et configurations

Ici, ce n'est pas réellement une attaque au sens propre du terme dans la mesure où un service a été mal configuré ou qu'un utilisateur a reçu des privilèges qu'il n'est pas censé avoir. Il est donc possible pour un attaquant d'abuser des privilèges mal attribués ou d'une configuration mal faite (par exemple, en base de données, un utilisateur avec un privilège "delete").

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
