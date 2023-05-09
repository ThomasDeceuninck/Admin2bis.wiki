# Biens à protéger

* Données utilisateurs internes
* Base de données

# Menaces/failles

* Voir tableau récapitulatif

# Contre-mesures

* Certificats SSL (MITM/sniff de données)
* Vérifications des caractères dans le code (injections SQL)
* Restriction d'IP sur la base de données (bruteforce + injections)
* Limitation de requêtes (DDOS + bruteforce)

# Tableau récapitulatif

Type de failles | Vulnérable ? | Contre-mesures en place ? | Probabilité
--- | ------------- | ---------- | -------------- 
Injection SQL | OUI | Pour le moment aucune | 100%
Injection XSS | OUI | Peut être effectuée à l'aide d'une injection SQL| 100%
Session Hijacking | OUI| Aucune | 100%
Brute force attack | OUI | Aucune | 100%
Drive-by Attacks | OUI | Aucune  | 100%
MITM | Oui | Mise en place de HTTPS mais pas de redirection forcée | 100%
Vulnerable and outdated components | Non | Garder à jour les dépendances | 100%
Monitoring | NaN | Aucun système de monitoring a été mis en place | 100%
Broken access control | Oui | Certains utilisateurs DB ont des privilèges qu'ils ne devraient pas avoir| 100%
Backup server + DB | OUI/NON | Effectué à la main| 100%