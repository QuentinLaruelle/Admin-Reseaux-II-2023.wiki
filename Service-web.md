# Analyse service web

## Identification des besoins fonctionnels pour les services web demander
- WoodyToys a besoin d'un service web interne pour gérer la gestion interne (ERP).
- WoodyToys a besoin d'un service web externe qui peut gérer deux pages web, l'un pour le mise en vue des produit en vente (www.woodytoys.be) et l'autre pour que les vendeurs puissent introduire leurs produit (b2b.woodytoys.be).

## Identification des besoins techniques

- le site vitrine (www.woodytoys.be) doit être en HTML/CSS.
- les sites dynamiques (b2b.woodytoys.be),(www.woodytoys.be) doit être en PHP/MySQL.
- le site interne (ERP) dois pouvoir supporter chaque technologie demandée.
- Une base de données (MariaDB) commune pour chaque service est demandée et elle doit supporter chaque technologie citée plus haut.
## Choix architectural

### schéma réseau

![image](https://user-images.githubusercontent.com/64018946/226399141-87f871fb-e1d8-4f90-855e-97d4af964acb.png)

### Nous avons choisi ce schéma réseau pour pouvoir répondre au mieux aux consignes du projet. Nous isolons l'espace de travail local et cloud d'Internet avec un pare-feu pour sécuriser au mieux l'environnement de travail des employés et l'entreprise WoodyToys. La base de données est isolée pour augmenter sa sécurisation et éviter le plus possible qu'elle ne soit victime d'une attaque. Nous avons aussi divisé en 2 partie le web pour bien faire la distinction entre le service interne et le service externe. Le VPN est présent pour permettre à chaque pc client de se connecter aux containers. C'est une mesure de sécurité supplémentaire pour éviter une connexion non-souhaitée.

## Proposition et détail des solution web

### Critère et besoin du client 

- Il nous faut un service interne (public).
- Il nous faut un service externe (interne).
- Il nous faut un SGBDR commun. 
- Il nous faut un site proof of concept composé de pages web très simples qui utilise les technologies citées plus haut. 

### Comparaison
- Le tableau si dessous vous permet de voir pourquoi nous avons choisi MySQL grâce à différente comparaison.
1.Le prix (un critère très important pour les société).
2.Vitesse de traitement (critère important pour une bonne réactivité du site pour les client)
3.Les technologies supporter (point très important selon les critère imposer) 
-Il permet aussi au client de pouvoir se faire sa propre idée sur les technologies que nous avons choisi

## Tableau

| Critères | Maria DB              | MySQL                 | Oracle   | MongoDB |
|----------|-----------------------|-----------------------|----------|---------|
| Prix     | Open source (gratuit) | Open source (gratuit) | Gratuit pour version standard puis payer pour plus de fonctions | Open source (gratuit) |
| Documentation | La documentation est organisée, Abondante, facile à comprendre | Documentation riche et détaillée, régulièrement mise à jour |La documentation d'Oracle est régulièrement mise à jour, la documentation est organisée, informations détaillées sur l'installation, la configuration et l'utilisation | La documentation est organisée, Abondante, facile à comprendre, bien structurée |
|Plateforme de déploiement | Sur site (machine physique), Cloud public (amazon web service), Conteneurs (docker) | Sur site (machine physique), Cloud public (amazon web service), Conteneurs (docker) | Sur site (machine physique), Cloud public (amazon web service), Conteneurs (docker) | Sur site (machine physique), Cloud public (amazon web service), Conteneurs (docker) |
| Langages de programmation pris en charge | SQL, PHP, Python, JS | SQL, PHP, Python, C, .NET, (utilise Node.js pour interagir avec le js) |SQL, PHP, Python, JavaScript |JavaScript, Python, PHP, (n'utilise pas SQL) |
|développement durable | ✔ | ✔ | ✔ | ✔ |
|Lien entre les services Web | ✔ | ✔ | ✔ | ✔ |
|type de base de données| relationnelle  | relationnelle  | relationnelle  | NoSQL |
|Vitesse de traitement | performances élevées en termes de vitesse de traitement des requêtes | offrir des performances élevées en termes de vitesse de traitement des requêtes | offrir des performances élevées en termes de vitesse de traitement des requêtes | offrir des performances élevées en termes de vitesse de traitement des requêtes |

## Choix effectué

### Présentation du choix et justification de la solution utilisé

Nous avons décidez d'utiliser MySQL et Docker.

- Une documentation riche et mise à jour régulièrement.
- Docker le client (dans le cadre du projet) nos oblige à utiliser cette technologie.
- MySQL compatible avec toutes nos technologies, open Source (gratuit), développement durable, suffisant pour notre projet.
- Le client n'as pas besoin d'un site pousser donc les technologies peuvent être très basiques tout comme le code demander.

## Bibliographie

- Différences entre MariaDB et MySQL : https://mariadb.com/kb/en/mariadb-vs-mysql-compatibility/
- Différences entre MariaDB et Apache : https://mariadb.com/kb/en/comparison-of-mariadb-and-apache-web-server/
- Exemples de SGBDR : https://www.softwaretestinghelp.com/types-of-database-management-systems/
- Prix de MariaDB : https://mariadb.com/products/mariadb-platform/
- Prix de MySQL : https://www.mysql.com/products/editions/
- Prix d'Oracle : https://www.oracle.com/ca-fr/cloud/price-list.html
- Prix de Microsoft SQL Server : https://www.microsoft.com/en-us/sql-server/sql-server-2019-pricing
- Prix de MongoDB : https://www.mongodb.com/cloud/pricing
- Documentation pour MariaDB : https://mariadb.com/kb/en/documentation/
- Documentation pour MySQL : https://dev.mysql.com/doc/
- Documentation pour Oracle : https://docs.oracle.com/en/database/
- Documentation pour Microsoft SQL Server : https://docs.microsoft.com/en-us/sql/sql-server/?view=sql-server-ver15
- Documentation pour MongoDB : https://docs.mongodb.com/
- Plateformes de déploiement pour MariaDB : https://mariadb.com/products/skysql/docs/skycluster/
- Plateformes de déploiement pour MySQL : https://dev.mysql.com/doc/mysql-installation-excerpt/5.7/en/
- Plateformes de déploiement pour Oracle : https://www.oracle.com/database/
- Plateformes de déploiement pour Microsoft SQL Server : https://www.microsoft.com/en-us/sql-server/sql-server-downloads
- Plateformes de déploiement pour MongoDB : https://www.mongodb.com/cloud/atlas
- Langages de programmation pris en charge par MariaDB : https://mariadb.com/kb/en/mariadb-supported-languages/
- Langages de programmation pris en charge par MySQL : https://dev.mysql.com/doc/connector-python/en/
- Langages de programmation pris en charge par Oracle : https://docs.oracle.com/en/database/oracle/oracle-database/19/lnoci/oracle-call-interface-programmer-s-guide.html
- Langages de programmation pris en charge par MongoDB : https://docs.mongodb.com/drivers/



