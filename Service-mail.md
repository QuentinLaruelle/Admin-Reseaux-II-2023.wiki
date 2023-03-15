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

Critère | Mailu | Postfix | Zimbra | OpenSMTPD | iRedMail
-- | -- | -- | -- | -- | --
Format d'adresse e-mail | Oui | Oui | Oui | Oui | Oui
Adresses e-mail génériques | Oui | Oui | Oui | Oui | Oui
Client de messagerie lourd | Oui | Oui | Oui | Oui | Oui
Consulter e-mails à distance | Oui | Oui | Oui | Oui | Oui
Envoyer e-mails à distance | Oui | Oui | Oui | Oui | Oui
Stockage | Stockage intégré | Stockage externe | Stockage intégré | Stockage intégré | Stockage intégré


































