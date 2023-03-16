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
### Service utilisant SMTP

Service| Base de Données | Mise à jour | Linux/Unix | Windows | SSL/TLS
-- | -- | -- | -- | -- | --
[Postfix](https://fr.wikipedia.org/wiki/Postfix) | Oui | 21/01/2023 | Oui | Non | Oui
[Exim](https://fr.wikipedia.org/wiki/Exim) | Non | 08/10/2021 | Oui | Non | Oui
[Zimbra](https://fr.wikipedia.org/wiki/Zimbra) | Non | 21/09/2022 | Oui | Oui | Oui
[Mailu](https://github.com/Mailu/Mailu/blob/master/README.md) | N/A | 29/12/2021 | Oui | Non | Oui

Il existe bien évidemment beaucoup plus de service utilisant SMTP mais seul ses 4 services ont été retenu en fonction des demandes du cliens.

-Postfix a un système de sécurité avancées pour prévenir les spams et les virus, ainsi que de nombreuses options de configuration en fonction des besoins de l'utilisateur

-Exim peut être difficile à prendre en main pour les nouveaux utilisateurs et il ne se comporte pas particulièrement avec uen file d'attente longue

-Zimbra est un suite collaborative de projet open source incluant Postfix

-Mailu est un logiciel gratuit qui peut être comparé à Postfix, de plus il est facile d'utilisation avec docker 

### Service utilisant POP et IMAP

Service| IMAP | POP | Linux/Unix | Windows | SSL/TLS
-- | -- | -- | -- | -- | --
[Doveco](https://fr.wikipedia.org/wiki/Dovecot#cite_note-3) | Oui | Oui | Oui | Non | Oui
[Fetchmail](https://fr.wikipedia.org/wiki/Fetchmail) | Oui | Oui | Oui | Non | Oui
[Mutt](https://fr.wikipedia.org/wiki/Mutt) | Oui | Oui | Oui | Non | Oui
[Cyrus IMAP](https://www.cyrusimap.org/) | Oui | Oui | Oui | Non | Oui

-Dovecot, ["Dovecot était le leader mondial des serveurs IMAP avec près de trois millions de machines, soit 57,16 % du marché"](https://fr.wikipedia.org/wiki/Dovecot#cite_note-3) et il prend en charge l'IPv6

-Fetchmail[⁷](https://www.fetchmail.info/fetchmail-features.html) est capable de supporter l'IPv6, POP et IMAP supportent [STARTTLS](https://www.ionos.fr/digitalguide/email/aspects-techniques/starttls)

-Mutt propose des mise à jour asser régulière poster sur [ce-lien](http://www.mutt.org/) de plus il offre des possibilités de configuration très étendues  

-Cyrus IMAP ["utilisé essentiellement pour gérer de très grandes quantités de comptes de courrier électronique."](https://fr.wikipedia.org/wiki/Cyrus_(logiciel))

## Choix du logiciel répondant au besoin client 

### Pour le service utilisant IMAP et POP

Sur base du tableau Zimba et Exim sont deux piste à écarter car ces deux logiciels sont difficile à prendre en main pour des utilisateurs qui ne sont pas familiarisé avec des serveurs messagerie. De plus la version gratuit de Zimba est asser mince et que pour débloquer toutes les options il faudra débourser 5 euro par utilisateur et par mois. J'ai pu lire que beaucoup d'utilisateurs se plaignaient du temps de réponse lorsqu'ils accèdent à leurs messagerie[*](https://www.capterra.be/software/60349/zimbra-collaboration-suite). En ce qui concerne Exim 



 












