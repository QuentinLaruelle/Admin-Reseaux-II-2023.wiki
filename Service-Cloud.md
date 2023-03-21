# Analyse Service Cloud
## Identification des besoins fonctionnels pour l'hébergement des containers
- WoodyToys a besoin d'une délocalisation de ses services dans le Cloud.
## Identification des besoins techniques
- WoodyToys a besoin d'un hébergeur qui fournit un service stable.  
- WoodyToys a besoin d'héberger ses différents services chez le même hébergeur.  
- WoodyToys a besoin d'un hébergeur qui peut supporter le trafic de ses clients sur son site.  
- WoodyToys a besoin d'un hébergeur qui supporte le déploiement de conteneur.
## Choix architectural  
### schéma réseau
![Screenshot (8)](https://user-images.githubusercontent.com/71380161/226399226-0086e5c2-9029-4638-9c35-037a0a0567fc.png)

### Justification  
Nous avons choisi ce schéma réseau pour pouvoir répondre au mieux aux consignes du projet. Nous isolons l'espace de travail local et cloud d'Internet avec un pare-feu pour sécuriser au mieux l'environnement de travail des employés et l'entreprise WoodyToys. La base de données est isolée pour augmenter sa sécurisation et éviter le plus possible qu'elle ne soit victime d'une attaque. Le VPN est présent pour permettre à chaque pc client de se connecter aux containers. C'est une mesure de sécurité supplémentaire pour éviter une connexion non-souhaitée.
## Proposition et détail des solutions d'hébergement 
### Détermination des critères de choix en regard des besoins.  
- Il nous faut un service accessible en tant que particulier.  
- Il nous faut un service qui s'inscrit dans une démarche de développement durable.  
- Il nous faut un service bien documenté pour pouvoir apprendre et maîtriser notre outil de travail.  
- Il nous faut un service qui ne nous revient pas à trop cher.  
- Il nous faut un service qui permet de déployer des container.
### Identification des solutions possibles
Nous avons plusieurs solutions proposées sur le marché comme le cloud Azure et plus précisément sa partie dédiée à l'utilisation de container: ACI(azur container instances). Heroku et sa partie de déploiement de container, nous avons la possibilité d'utiliser une fonction de déploiement et de cloud avec Github et leur student developer pack. VPS OVHcloud est aussi disponible, c'était la solution qui nous était proposée l'année passée. Tous ces services proposent divers abonnements avec des contenus bien différents.
### Classification des solutions identifiées 
1. Azure container instances. 
2. Heroku container deployement.  
3. Github entreprise cloud. 
4. VPS OVHcloud.  
### Comparaison   
| Critères | Microsoft Azure | Heroku | github entreprise cloud | VPS OVHcloud |
| -------- | --------------- | ------ | ----------------------- | ------------ |
| Prix | + de 300€ |5€/mois => 250€/mois|gratuit compte étudiant|4,2€/mois => 38.09€/mois|
|Localisation des serveurs|Australia, Brazil, Canada, China, France, Germany, India, Norway, Singapore, South Africa, South Korea, Switzerland, United Arab Emirates, United Kingdom, United States| Europe et Etats-Unis| Europe, Asie, Afrique, Amérique Sud et Nord, Australie|Australia, Canada, France, Germany, Poland, Singapore, United Kingdom|
|Nombres de datacenters|42|pas communiqué|pas communiqué| 33|
|Hébergement mutualisé|✔|✔|✔|✔|
|Documentation| Abondante, facile d'accès, détaillée| Détaillée, suffisante, peu facile d'accès(complexité)| Abondante, facile d'acccès(nombreux tutos et mises en relation), détaillée| Détaillée, moins accessible(nombreux blogs mais pas de centralisation efficace), abondante|
|Volonté envers le développement durable|✔|✔|✔|✔|
|Plateforme de déploiement | Windows, Linux | Linux | Windows, Linux | Linux|
|Langages de programmation pris en charge | .NET, Java, Python, Ruby, Node.js, PHP, etc. | Node.js, Ruby, Java, Python, Scala, Clojure, etc. | Tous les langages de programmation | Tous les langages de programmation|
|Interface utilisateur | Portail web, interface en ligne de commande (CLI) | Interface web | Interface web, API RESTful, interface en ligne de commande (CLI) | Interface web|
|Fonctionnalités de mise en réseau | Options de mise en réseau avancées, intégration avec Azure Active Directory | Gestion des DNS personnalisés, accès SSH, SSL gratuit | IP failover, pare-feu, VPN | Gestion des réseaux VPC personnalisés|
|Options de stockage | Stockage de blocs, stockage de fichiers, stockage d'objets, etc. | Stockage de fichiers, stockage de bases de données | Stockage de blocs, stockage de fichiers, stockage d'objets, etc. | Stockage de fichiers, stockage de paquets, intégration avec d'autres services de stockage|
|Fonctionnalités de sécurité | Contrôle d'accès basé sur les rôles, chiffrement des données, pare-feu, etc. | Chiffrement des données, pare-feu, etc. | Protection anti-DDoS, pare-feu, sauvegarde automatique | Authentification unique (SSO), gestion des rôles et des autorisations|

## Choix effectué  
### Présentation du choix et justification de la solution sélectionnée  
Nous avons décidé d'utiliser github entreprise Cloud. Voici quelques points qui nous ont orienté vers ce choix là :  
- Ce service est extrêmement documenté et sa documentation est facile d'accès. C'est un gros plus dans le cadre de notre travail puisque l'environnement dans lequel nous évoluons est nouveau et il nous faudra toutes les ressources disponibles pour pouvoir utiliser au mieux notre outil de travail.  
- Le service que propose Github est un service gratuit pour les étudiants et c'est un facteur à prendre en compte pour des étudiants comme nous qui avons un budget limité.  
- Github entreprise cloud nous permettra de déployer et de stocker nos containers.  
- Github s'est engagé dans une démarche de développement durable.  
- La sécurité fournie par Github est amplement suffisante pour notre projet.  
- Github prend en charge tous les langages de programmation, il n'y aura donc aucun soucis avec nos conteneurs.  
- Github étant une grande société habituée au trafic, il n'y aura aucun problème avec le nombre de personnes qui pourraient passer sur le site.  


## Synthèse de la solution finale et de son architecture
Nous avons décidé d'utiliser Github Cloud Entreprise car c'est l'offre la plus avantageuse au niveau économique et aussi au niveau de la compatibilité avec les différents langages de programations. Sa documentation et notoriété ont aussi été des facteurs décisifs dans le choix de cette solution.

## Bibliographie
- Marina Borriello, https://news.microsoft.com/fr-fr/2022/03/10/microsoft-publie-son-bilan-developpement-durable-2021-et-presente-de-nouveaux-principes-de-collaboration-avec-le-secteur-de-lenergie/, le bilan de développement durable microsoft, consulté le 3/6/2023.  
- Docker, https://docs.docker.com/cloud/aci-integration/, starter pour l'utilisation de ACI, consulté le 6/03/2023.  
- Heroku, https://devcenter.heroku.com/articles/container-registry-and-runtime, Guide de démarrage Heroku, consulté le 6/03/2023.  
- Github, https://education.github.com/pack?sort=popularity&tag=Cloud, student developper pack Github, consulté le 6/03/2023.  
- Github, https://docs.github.com/fr/get-started/onboarding/getting-started-with-github-enterprise-cloud, guide de démarrage github entreprise cloud, consulté le 6/03/2023  
- OVHCloud, https://www.ovhcloud.com/fr/vps/compare/?at_medium=sl&at_platform=google&at_campaign=AdWords&at_creation=FR%20-%20OPL%20-%20S%20-%20VPS%20-%20Defensive%20-%20NEW(01-%20VPS)&at_variant=625087428151&at_network=search&at_term=vps%20ovh&gclid=CjwKCAiA3pugBhAwEiwAWFzwdezYCqYBnQ1XSxZzsNCQAGP5-rWoSNfw0rO57BKRkCOphlSjopbZUBoCWvEQAvD_BwE, comparatif des offres OVH, consulté le 6/03/2023  
- Mariana Clark, https://blog.back4app.com/heroku-vs-azure/, comparatif Heroku vs Azure, consulté le 7/03/2023  
- VPSBenchmark, https://www.vpsbenchmarks.com/compare/azure_vs_ovhcloud comparatif, azure vs ovhcloud consulté le 13/03/2023  
- OVHcloud, https://www.ovhcloud.com/fr/vps/?at_medium=sl&at_platform=google&at_campaign=AdWords&at_creation=FR%20-%20OPL%20-%20S%20-%20VPS%20-%20Defensive%20-%20NEW(01-%20VPS)&at_variant=625087428223&at_network=search&at_term=serveur%20vps%20ovh&gclid=Cj0KCQjwtsCgBhDEARIsAE7RYh2ue_ZnzVkYPhGmhp_Y1O82fmw_gH5PKryqiqt87Rm_FmTzF8CQJOYaAtlPEALw_wcB, pricing vps ovhCloud, consulté le 13/03/2023  
- Kim, https://www.openhost-network.com/blog/regions-azure-france-cloud-microsoft/#:~:text=Les%20Datacenters%20Azure%20Microsoft%20sont,42%20dans%20le%20monde%20entier, nombre de datacenter Azure, consulté le 13/03/2023  
- OVHCloud, https://www.ovhcloud.com/fr/datacenters-ovhcloud/, nbr datacenters vps ovhcloud, consulté le 13/03/2023  
- https://ka-generate-pdf.herokuapp.com/?slug=nest-fondation-collective&lang=fr&rating=ratings, engagements développement durable Heroku, consulté le 13/03/2023  
- Richard Hanna, https://github.com/supertanuki/numeriqueEcoResponsable, engagement développement durable github, consulté le 13/03/2023  
- OVHCloud, https://corporate.ovhcloud.com/fr/sustainability/environment/, engagement OVH sur le dévelopement durable, consulté le 13/03/2023  
- Microsoft, https://azure.microsoft.com/fr-fr/explore/security/, sécurité microsoft Azure, consulté le 13/03/2023