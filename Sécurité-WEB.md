# Biens à protéger

* Données des utilisateurs internes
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
Les injections XSS [1] se réalisent du côté client avec du code "frontend" et permettent l'injection de code malveillant dans d'autres sessions utilisateurs. Il est dès lors possible d'afficher de fausses pages ou de rediriger les entrées utilisateurs.
Les injectons SQL [2]se réalisent du côté client également mais celles-ci cherchent avant tout à impacter le serveur et pas directement les utilisateurs. L'attaquant va créer un script "SQL" et essayer de faire passer celui-ci dans un formulaire javascript par exemple. Le but de l'attaquant est souvent de récupérer des données utilisateurs ou de mettre une page d'administration cachée sur le serveur.

## Composants et services

A l'origine, ces attaques peuvent être de types "zero day" c'est-à-dire qu'une faille a été détectée dans un composant logiciel et que personne ne connait l'existence de cette faille. Il est également possible de trouver des composants logiciels non mis à jour (ce qui est plus couramment le cas de nos jours). Ces diverses failles ("0day" ou "outdated components") peuvent avoir un impact différent en fonction du composant ou service visé (ex : un serveur de base de données non mis à jour => injections SQL, un package "frontend" non mis à jour => injections XSS, un composant de l'ordinateur non mis à jour => RCE).

## Privilèges et configurations

Ici, ce n'est pas réellement une attaque au sens propre du terme dans la mesure où un service a été mal configuré ou qu'un utilisateur a reçu des privilèges qu'il n'est pas censé avoir. Il est donc possible pour un attaquant d'abuser des privilèges mal attribués ou d'une configuration mal faite (par exemple, en base de données, un utilisateur avec un privilège "delete" ou "drop").

# Menaces/failles et risques

Type de failles | Vulnérable | Probabilité | Impact | Risque | Implémentation de contre-mesures
--- | -------------| -------------- | --------------  | -------------- | -------------- 
[2] Injection SQL | OUI | 100% | élevé | élevé | Non
[1] Injection XSS | OUI | 100% | élevé | élevé| Non
Bruteforce  | OUI | 100% | modéré | modéré | Non
Composants et services | Non | 10% | élevé | faible | Oui
[3] MITM/Sniff | Non | 10% | élevé | élevé | faible| Oui
Privilèges et configurations | Non | 10% | très élévé  | faible | Oui

# Contre-mesures par menace & mise en place

## MITM/Sniff
Des certificats SSL (MITM/sniff de données) ont été mis en place sur les 2 sites externes. Certbot a été utilisé afin de pouvoir les créer dans les conteneurs et de les liés aux différents sites configurés avec le virtual hosting (certbot utilisant let's encrypt comme signataire des certificats).

![HTTPS_ADM](https://github.com/ThomasDeceuninck/Admin2bis/assets/71380301/744f7f98-dfa8-47a8-9fc3-96d06ac7847a)
<br>
![HTTPS_ADM_2png](https://github.com/ThomasDeceuninck/Admin2bis/assets/71380301/47fd19a4-ce22-4faa-bd62-04e0ba61b6c4)

## Injections

Beaucoup d'injections sont évitables dans la mesure où une vérification des caractères peut être mise en place de façon relativement simple. (ex: interdire/détecter les caractères '\' ou '/')

## Composants et services

Les composants et services ont été mis à jour. Concernant le hardening des serveurs, les conteneurs docker ne contiennent que les services et composants nécessaires au bon fonctionnement des sites (apache2 et extensions PHP).

![PROC_ADM](https://github.com/ThomasDeceuninck/Admin2bis/assets/71380301/1a54fd50-8f6a-4a8d-8d4a-53df8c7b870d)

## Privilèges et configurations

Une restriction de privilège a été appliqué dans la gestion des utilisateurs dans la base de données (Principe du moindre privilège). Seule les machines serveurs sont autorisées à faire des requêtes via leur adresse IP interne.
```
CREATE USER 'userb2b_select'@'%' IDENTIFIED BY 'Zh0qtDbBRiKsmX4V8dES';
CREATE USER 'userb2b_insert'@'%' IDENTIFIED BY 'Ah0qtDsoCK89S6dzv9sd';
GRANT SELECT ON b2b.* TO 'userb2b_select'@'172.20.2.4';
GRANT INSERT ON b2b.* TO 'userb2b_insert'@'172.20.2.4';
CREATE USER 'userinternal'@'%' IDENTIFIED BY '9Y8WlgYjPzZznK5SMn2Z';
GRANT SELECT ON internal.* TO 'userinternal'@'172.20.4.6';
```
# Risques résiduels

Il reste toujours des risques liés aux composants dans la mesure où ceux-ci peuvent être visés par une faille 0day. De même, il reste toujours des risques liés au bruteforce dans les champs de formulaires et aux injections (XSS et SQL) étant donné qu'aucune contre-mesure n'a été mise en place

Type de failles | Implémentation de contre-mesures
--- | -------------- 
[2] Injection SQL | Non
[1] Injection XSS | Non
Bruteforce  | Non
Composants et services | Oui
[3] MITM/Sniff  | Oui
Privilèges et configurations | Oui

# Monitoring et surveillance

Un backup de la base de données sur un site différent est à prévoir. De même, des vérifications fréquentes de mise à jour ainsi qu'une vérification et une analyse des logs (parefeu, base de données et requêtes liées aux différents sites webs) sont nécessaires. Des outils comme LibreNMS et Wireshark peuvent être utilisés pour surveiller le trafic réseau et l'état des services afin de détecter d'éventuelles attaques. Également, une politique des changements de mots passe régulière doit être appliquée. En dernier point, une vérification de l'état du disque doit être faite toutes les semaines afin de s'assurer de son état de santé.
# Bibliographie 

* [1] Riadh HAJJI, [apcpedagogie](https://apcpedagogie.com/les-injections-html-xss/), version du 28 octobre 2019
* [2] Shaumik Daityari, [kinsta](https://kinsta.com/fr/blog/injections-sql/), version du 18 juillet 2022
* [3] SamX, [wikipédia](https://en.wikipedia.org/wiki/Man-in-the-middle_attack), version du 25 mai 2023