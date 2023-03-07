# Schéma des services WoodyToys

![schema woodytoys drawio](https://user-images.githubusercontent.com/73338107/223411369-0b2be61b-1270-449f-a531-5f6bc814415e.png)

## explication

### DMZ 1

dans la DMZ 1 se trouve les services exposé à internet et qui doivent être accessible depuis l'extérieur. Ces services comprennent le site vitrine, le mail, le site pour les fournisseurs, et le soa externe pour trouver nos services. 

### DMZ 2

La base de donnée ne se trouve pas dans la Trusted Zone parce que elle peut être atteinte par saut indirect via le service web b2b des fournisseurs. Elle ne se trouve pas non plus dans la DMZ 1 parce qu'elle ne doit pas être exposée à internet. Elle sera donc placée dans une DMZ à part connectée au 2 ème firewall pour ainsi communiqué de manière sécurisée avec le web interne, et également avec le web externe mais via 2 firewalls.

### Firewall

Nous allons partir sur le choix de mettre 2 firewalls dans l'objectif de protéger les services internes et la Lan de l'extérieur et éviter de faire passer les requêtes par le firewall exposé à internet. 

### Trusted Zone

Dans la trusted zone nous mettrons les services qui ne sont utiles que depuis l'intérieur de l'entreprise. Ils sont composés de l'intranet et du soa interne ainsi que du resolver pour permettre aux employés de trouver les services qu'ils recherchent.

## justification
# Infrastructure et hébergement
## explication 
## justification
