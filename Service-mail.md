# **Admin II : Analyse d’un service mail**

## Identification dans le cahier des charges des fonctionnalités et demandes liée au service

- l’entreprise, en concertation avec ses employés, s’est engagée dans une démarche de transition et a instauré le développement durable comme valeur forte

- L’entreprise souhaite fournir une adresse mail à chacun de ses employés, au format nom.prenom@woodytoys.be. Elle dispose également d’adresses mail génériques, dont actuellement contact@woodytoys.be redirigée chez la secrétaire et b2b@woodytoys.be redirigée sur les commerciaux

- Les employés doivent pouvoir consulter leur courrier électronique et en envoyer à l’aide d’un client mail classique (lourd) (pas de webmail) depuis les postes de l’entreprise

- Ils doivent également être en mesure d’utiliser leur mail en déplacement ou à domicile 


## Identification des besoins technique découlant des demandes ci-dessus

- Mettre en place un serveur de messagerie pour gérer les adresses mail de l'entreprise, avec des fonctionnalités pour la création et la gestion des adresses mail des employés.

- Configurer des redirections d'emails pour les adresses génériques de l'entreprise (contact@woodytoys.be et [b2b@woodytoys.be](mailto:b2b@woodytoys.be))

- Installer un client mail lourd sur les ordinateurs de l'entreprise pour permettre aux employés de consulter et d'envoyer des e-mails

- Configurer un serveur de messagerie sortant pour permettre aux employés d'envoyer des e-mails depuis leur domicile ou en déplacement

- Configurer la sécurité du serveur de messagerie pour empêcher l'accès non autorisé aux courriers électroniques de l'entreprise

## Identification des choix architecturaux
### Discussion des altérnatives possibles

### Justification du choix posé
### Traduction du choix d'architecture en schéma réseau
## Choix des solutions logicielles
### Détermination des critères de choix en regard de la demande du client

En vu des demandes du clients pour que les services soient sur des serveurs différents, nous avons décidé de séparer les services utilisant SMTP (gestion) et les service utilisant IMAP/POP (consultation) en deux conteneurs différent.

Voici quelque critère basés sur les demandes de l'entreprise : 

- L'utilisation de TLS par le service est à privilégier pour une meilleur sécurité
- L'open source peut être intéressant à envisager pour la gratuité du service et sa flexibilité (innovation)
- La fiabilité du service vérifier qu'il fasse des mise à jour fréquemment pour patcher des éventuelles failles de sécurité
- Un logiciel à consommation réduite sera une piste à favoriser car le développement durable est valeur forte pour l'entreprise
- La vitesse de traitement des données pour améliorer l'efficacité de l'entreprise
- la notoriété du service peut être aussi prise en compte pour une plus grande variété d'information comparé à un service moins connu 

### En ce qui concerne le service utilisant POP et IMAP

- D'un point de vu compatibilité, s'assurer que le service de messagerie prend en charge POP et IMAP pour avoir différentes manière de réception en fonction des demandes des employés

- La prise en charge de l'ipv6 peut être aussi aborder dans le cas où l'entreprise souhaite utiliser ce dernier

## Identifications des solutions possible et tableau comparatif
### Service utilisant SMTP¹

Service| Base de Données | Mise à jour | Linux/Unix | Windows | SSL/TLS
-- | -- | -- | -- | -- | --
[Postfix](https://fr.wikipedia.org/wiki/Postfix) | Oui | 21/01/2023 | Oui | Non | Oui
[Exim](https://fr.wikipedia.org/wiki/Exim) | Non | 08/10/2021 | Oui | Non | Oui
[Zimbra](https://fr.wikipedia.org/wiki/Zimbra) | Non | 21/09/2022 | Oui | Oui | Oui
[Mailu](https://github.com/Mailu/Mailu/blob/master/README.md) | N/A | 29/12/2021 | Oui | Non | Oui

Il existe bien évidemment beaucoup plus de services utilisant SMTP mais seuls ces 4 services ont été retenus en fonction des demandes du client.

-Postfix² a un système de sécurité avancées pour prévenir les spams et les virus, ainsi que de nombreuses options de configuration en fonction des besoins de l'utilisateur

-Exim³ peut être difficile à prendre en main pour les nouveaux utilisateurs et il ne se comporte pas particulièrement bien avec une file d'attente long

-Zimbra⁴ est un suite collaborative de projet open source incluant Postfix

-Mailu⁴ est un logiciel gratuit qui peut être comparé à Postfix, de plus il est connu pour être utilisé dans l'environnement docker

### Service utilisant POP et IMAP⁵

Service| IMAP | POP | Linux/Unix | Windows | SSL/TLS
-- | -- | -- | -- | -- | --
[Doveco](https://fr.wikipedia.org/wiki/Dovecot#cite_note-3) | Oui | Oui | Oui | Non | Oui
[Fetchmail](https://fr.wikipedia.org/wiki/Fetchmail) | Oui | Oui | Oui | Non | Oui
[Mutt](https://fr.wikipedia.org/wiki/Mutt) | Oui | Oui | Oui | Non | Oui
[Cyrus IMAP](https://www.cyrusimap.org/) | Oui | Oui | Oui | Non | Oui

-Dovecot⁶, ["Dovecot était le leader mondial des serveurs IMAP avec près de trois millions de machines, soit 57,16 % du marché"](https://fr.wikipedia.org/wiki/Dovecot#cite_note-3) et il prend en charge l'IPv6

-Fetchmail⁷ est capable de supporter l'IPv6, POP et IMAP supportent STARTTLS¹¹

-Mutt⁸ propose des mise à jour assez régulière poster sur [ce-lien¹²](http://www.mutt.org/) de plus il offre des possibilités de configuration très étendues  

-Cyrus IMAP⁹ ["utilisé essentiellement pour gérer de très grandes quantités de comptes de courrier électronique."](https://fr.wikipedia.org/wiki/Cyrus_(logiciel))

## Choix du logiciel répondant au besoin client 

### Pour le service utilisant IMAP et POP
Les deux logiciels retenus du tableau ci-dessus sont Dovecot et Fetchmail car ils répondent tous les deux aux critères de l'entreprise

**Pour Dovecot :**

- Minimiser les coûts en ressource
- Grand notoriété donc beaucoup d'information à son sujet
- Utilisation de techniques d'optimisation pour améliorer le débit de messages
- Utilisation d'un grand nombre de protocole de sécurité tels que [TLS](https://fr.wikipedia.org/wiki/Transport_Layer_Security), [SASL](https://fr.wikipedia.org/wiki/Simple_Authentication_and_Security_Layer), etc

**Pour Fetchmail :**

- Fetchmail permet de récupérer les e-mails de plusieurs comptes de messagerie électronique externes et de les consolider sur un seul serveur de messagerie local, ce qui simplifie la gestion des e-mails pour les utilisateurs.
- Il a un faible impact sur les ressources système
- Mise à jour très régulièrement sachant que la dernière remonte au 26/02/2023

Ils offrent tous les deux beaucoup d'avantage mais la forte notoriété et la masse d'information que fournit Dovecot ne sont pas négligeable car cela facile l'utilisation du logiciel. Fetchmail pouvait être un bon service pour ses options et le fait qu'il support l'IPv6 mais le gros problème c'est qu'il a de grosse faille de sécurité et qu'il passe assez fréquemment en "mode maintenance" ce qui bloque absolument tout.

### Pour le service utilisant SMTP

Sur base du tableau Zimba et Exim sont deux pistes à écarter car ces deux logiciels sont difficiles à prendre en main pour des utilisateurs qui ne sont pas familiarisé avec des serveurs messagerie. De plus, la version gratuite de Zimba est assez mince et que pour débloquer toutes les options il faudra débourser 5 euros par utilisateur et par mois. J'ai pu lire que beaucoup d'utilisateurs se plaignaient du temps de réponse lorsqu'ils accèdent à leurs messagerie[*](https://www.capterra.be/software/60349/zimbra-collaboration-suite). En ce qui concerne Exim, il a du mal à générer un grand volume de mail ce qui peut provoquer des interruptions ou des ralentissements du système. 

**Il ne nous reste donc plus que 2 logiciels Postfix et Mailu¹⁰**

**D'un coter nous avons Postfix qui est un logiciel très complet et qui offre bon nombre d'avantages tel que :**

- Mise à jour régulière (plusieurs pendant l'année voir lien [ci-joint¹³](http://cdn.postfix.johnriley.me/mirrors/postfix-release/index.html))
- Utilisation de plusieurs protocoles de sécurité tels que [TLS¹⁴](https://fr.wikipedia.org/wiki/Transport_Layer_Security), [SPF](https://fr.wikipedia.org/wiki/Sender_Policy_Framework), [DKIM¹⁵](https://fr.wikipedia.org/wiki/DomainKeys_Identified_Mail), etc. Il possède aussi un filtrage de messages indésirables
- Il possède un très bonne gestion de ses ressources
- Une très grande variété d'information car le logiciel est open source
- D'un point de vue éco responsable, Postfix est conçu pour minimiser la consommation de ressources système et améliorer les performances celles-ci peuvent être retrouvées dans les informations de mise à jour. 
- Permet de déléguer le contrôle d'un courriel à un programme externe, ce qui va allèger le poids que doit gérer le MTA[*](https://fr.wikipedia.org/wiki/R%C3%A8gles_de_d%C3%A9l%C3%A9gation_de_Postfix)

**Mais il a aussi des inconvénients tel que :** 

- Il est très difficile à configurer pour des utilisateurs qui n'ont pas l'habitude d'utiliser ce genre d'outils

**En ce qui concerne les avantages à Mailu :**

- Il offre des fonctionnalités de sécurité TLS/SSL et des outils anti-spam
- Un possibilité de gérer les utilisateurs et les permissions pour contrôler l'accès
- Mailu prend en charge les environnements Docker Compose
- Plusieurs millions de téléchargements sur dockerhub ce qui veut dire qu'il y a beaucoup d'information à son sujet

**Ses inconvénients sont :** 

- Mailu peut être complexe à configurer et à gérer 

Les deux logiciels proposent énormément de fonctionnalités et possèdent une grande notoriété dans le milieu des services de messagerie. Mailu possède un gros avantage qui est sa familiarisation dans l'environnement docker et de son côté Postfix a une meilleure gestion des ressources ce qui est un plus en ce qui concerne les demandes de l'entreprise au sujet du développement durable. Le fait qu'il puisse déléguer le contrôle d'un courriel à un programme externe lui permettant d'alléger le poids que doit gérer le MTA lui donne un sacré avantage sur l'optimisation des ressources.

## Conclusion

En ce qui concerne le logiciel utilisé pour la gestion et l'envoi et la gestion des mails (SMTP) dans le but de répondre aux besoins de l'entreprise WoodyToys sera Postfix pour son optimisation des ressource avec comme exemple la délégation d'un courriel à un programme externe ce qui fait de lui un outils à faible consommation donc moins impactant pour l'écologie. Il est aussi réputé pour ses nombreux avantages d'un point de vue sécurité ce qui est indispensable dans le cadre d'une utilisation pour une entreprise. Il possède aussi un grand nombre d'anti-spam ce qui est un plus pour la sécurité des employés qui pourraient recevoir des mails indésirables.

Pour le logiciel de réception POP/IMAP se sera Dovecot pour ses nombreuses options de sécurité avec SSL/TLS et son utilisation de l'IPv6. Il possède aussi de nombreux outils de migration des serveurs IMAP, Uw-POP3, Linuxconf, VIMAP, etc. En 2020, Dovecot disposait d'au moins 2,9 millions de serveurs IMAP soit près de 77% du marché du serveur IMAP[¹⁶](https://openemailsurvey.org/).

## Bibliographie

1.Wikipedia, https://en.wikipedia.org/wiki/Comparison_of_mail_servers, 22 avril 2022, consulté le 03/03/2023

2.Wikipedia, https://fr.wikipedia.org/wiki/Postfix, 22 avril 2022, consulté le 3/03/2023

2.Développeurs Postfix, https://www.postfix.org/announcements.html, 21 janvier 2023, consulté le 03/03/2023

3.Wikipedia, https://fr.wikipedia.org/wiki/Exim, 9 avril 2022, consulté le 03/03/2023

3.Développeurs Exim, https://www.exim.org/docs.html, 28 septembre 2021, consulté le 05/03/2023

4.https://mailu.io/1.9/,2018, consulté le 05/03/2023

5.Wikipedia, https://fr.wikipedia.org/wiki/Liste_de_serveurs_de_mail#POP/IMAP, 17 mai 2020, consulté le 05/03/2023

6.Wikipedia, https://fr.wikipedia.org/wiki/Dovecot, 26 janvier 2021, consulté le 05/03/2023

7.Développeurs Fetchmail, https://www.fetchmail.info/index.html, 26 février 2023, consulté le 05/03/2023

8.Wikipedia, https://fr.wikipedia.org/wiki/Mutt, 6 mai 2021, consulté le 08/03/2023

9.Wikipedia, https://fr.wikipedia.org/wiki/Cyrus_(logiciel), 29 août 2019, consulté le 08/03/2023

10.bors[bot] et Diman0, https://github.com/mailu/mailu, mars 2023, consulté le 08/03/2023

11.https://www.ionos.fr/digitalguide/email/aspects-techniques/starttls, 03 mars 2022, consulté le 08/03/2023

12.kevin8t8, http://www.mutt.org/, 12 novembre 2022, consulté le 08/03/2023

13.http://cdn.postfix.johnriley.me/mirrors/postfix-release/index.html, consulté le 08/03/2023

14.Wikipedia, https://fr.wikipedia.org/wiki/Transport_Layer_Security, 16 mars 2023, consulté le 09/03/2023

15.Wikipedia, https://fr.wikipedia.org/wiki/DomainKeys_Identified_Mail, 26 juillet 2022, consulté le 09/03/2023

16.https://openemailsurvey.org/, 2020, consulté le 09/03/2023







 

























 












