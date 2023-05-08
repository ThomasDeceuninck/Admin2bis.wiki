# Sécurisation du service mail

## Identification des biens à protégé

### La connexion sur le serveur mail

Notre serveur de messagerie a été créé pour permettre l'utilisation d'un MTA (Mail Transfer Agent) et d'un MDA (Mail Delivery Agent). Ces agents de messagerie sont gérés sur notre serveur à l'aide des services Postfix et Dovecot. Cependant, un MTA tel que Postfix n'exige pas d'authentification pour être utilisé. Cela signifie que toute personne se connectant via Telnet à l'adresse IP publique sur le port 25 pourrait potentiellement envoyer des e-mails en utilisant le nom de domaine de l'entreprise.
Cette vulnérabilité est très importante à gérer, car cela veut dire que tout le monde pourrait y accéder comme il le souhaite et cela pourrait nuire à la réputation de l’entreprise si une personne malveillante se mettait à envoyer des messages au nom de l’entreprise.
Afin de sécuriser l'accès au MTA, il serait recommandé de configurer un MSA (Mail Submission Agent) qui vérifierait les connexions entrantes sur le serveur de messagerie, généralement sur le port 587, et qui exigerait une authentification pour envoyer des e-mails. 

### Confidentialité des mails

Lorsque les clients ont besoin d'utiliser des protocoles de messagerie tels que SMTP, POP3 et IMAP, ces protocoles transmettent les informations en clair, sans aucune sécurité. Cela signifie qu'il est possible d'intercepter la communication entre la machine de l'employé et le serveur de messagerie, permettant ainsi la lecture de toutes les données échangées entre eux.
Afin de garantir la confidentialité des données, il est nécessaire de chiffrer la communication entre l'émetteur et le récepteur. Dans ce cas, on peut utiliser le protocole TLS pour chiffrer un message lorsqu'il est envoyé. Cependant le message doit être déchiffré à chaque agent de messagerie. Par conséquent, il est recommandé d'utiliser une solution de chiffrement de bout en bout par-dessus TLS, telle que S/MIME ou PGP, pour assurer une protection des données tout au long de la transmission du message.

### L’usurpation d’identité

Plus haut, nous avons déjà évoqué la possibilité qu'une personne malveillante se fasse passer pour un employé et envoie des messages visant à nuire à l'identité de l'entreprise. Cependant, la simple création d'un MSA ne peut pas protéger totalement l'entreprise des personnes cherchant à usurper son identité. Il est possible qu'une personne disposant d'un serveur de messagerie utilise le nom de domaine de l'entreprise pour envoyer des e-mails en se faisant passer pour elle.
Quelques solutions existent pour essayer d’assuré un maximum l’usurpation d’identité de l’entreprise, voici quelques exemple :
SPF (Sender Policy Framework), Ce protocole permet d'authentifier les adresses IP qui envoient des e-mails avec votre nom de domaine. Si une personne envoie un e-mail depuis une adresse IP qui n'appartient pas à la liste des adresses IP autorisées, ce courrier sera ignoré.
DKIM (DomainKeys Identified Mail), Ce protocole permet de signer numériquement les e-mails afin de garantir leur authenticité.

### Le spam

Si un employé envoie un e-mail, il est essentiel que ce courrier parvienne à la boîte de réception du destinataire. Pour garantir cela, il est important que notre e-mail ne soit pas considéré comme du spam. Dans le cas contraire, notre message risque d'être ignoré par le serveur de messagerie du destinataire ou placé dans la boîte de spam, ce qui pourrait entraîner le fait que le destinataire ne le voie jamais.

Pour éviter que les e-mails de l'entreprise soient considérés comme du spam, il est nécessaire de passer les tests des filtres anti-spam. Pour cela, plusieurs éléments doivent être mis en place. Voici quelques-uns d'entre eux :
Premièrement il faut que la liste d’adresse ip qui envoie les mails se trouve dans la white-lists dns et à l’inverse ne pas se retrouver dans la black-lists dns. La white-lists dns sont les adresse ip qui sont considéré comme légitimes contrairement à la black-lists dns qui elles sont considéré comme génératrice de spam.
Deuxièmement il faudrait enregistré un RR de type PTR dans le serveur DNS et que le nom de domaine de ce RR soit le même que celui du mail envoyées.
Pour finir mettre des mécanisme de protection contre le spoofing tel que SPF et DKIM, permet au serveur de messagerie d’être considéré comme légitime et donc de permettre aux messages d’être délivrée sans soucis.

### La sauvegarde des mails

Le serveur de messagerie à été conteneurisée afin de permettre la légèreté du service de messagerie et sa portabilité, le serveur de messagerie est hébergé sur un service cloud tel que Azure. Ici le point étant que tout les mails doivent être sauvegarder et de manière permanente et sur. Le problème de la conteneurisation est que le stockage n’est pas permanent, cela veut dire qu’a chaque redémarrage du conteneur ou arrêt de celui-ci les mails seront perdues. Il faudrait donc trouver un moyen de sauvegarder ces données autre part que sur le conteneur. Pour ceci une solution existe ce sont les volumes. Les volumes permettent d'enregistrer toute les fichiers qui se trouvent dans un dossier en particulier. Donc afin de pouvoir garder une trace de tout les mails il faudrait mettre en place sur notre hébergeur cloud un volume qui pourrait enregistrer toutes nos données.

## Tableau récapitulatif

| Menace | Probabilité | Impact | Estimation du risque | Contre mesure |
|--------|-------------|--------|----------------------|---------------|
|Connexion au serveur | Forte | Fort | Elevée (nuire à l'image) | MSA |
| Sauvegarde | Faible | Fort | Fort | Volumes |
| Confidentialité | Moyenne | Moyen | Elevée (document confidentiel) | TLS, S-MIME, PGP |
| Usurpation d'identité | Moyenne | Moyen | Elevée | SPF, DKIM |
| SPAM | Moyenne | Faible | Moyen | Filtres anti-spam |

## Bibliographie 

[1] Virginie Van Den Schrieck, [Synthèse et références pour la théorie](https://moodle.ephec.be/mod/book/view.php?id=335557&chapterid=77107), Date de consultation : 08/05/2023 \
[2] Guardia School, [Qu'est ce que le spoofing](https://guardia.school/le-lab/quest-ce-que-le-spoofing.html#:~:text=Le%20spoofing%20par%20usurpation%20d'alias,'adresse%20%C3%A9lectronique%20elle%2Dm%C3%AAme.), Date de consultation : 08/05/2023 \
[3] Wikipedia, [Transport Layer Security](https://fr.wikipedia.org/wiki/Transport_Layer_Security), Date de consultation : 08/05/2023 \
[4] Syuzanna Papazyan, [Comment améliorer vos défenses contre le phishing et le spoofing ?](https://powerdmarc.com/fr/defend-domain-against-phishing-and-spoofing/), Date de consultation : 08/05/2023

----
Auteur : Apostolidis Alex 08/05/2023