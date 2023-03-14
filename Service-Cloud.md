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
![schéma admin réseau](https://user-images.githubusercontent.com/71380161/225035605-c85d3155-1b68-4153-9855-8318540786b7.png)
### Justification  
Nous avons choisi ce schéma réseau pour pouvoir répondre au mieux aux consignes du projet. Nous avons prévu de mettre un pare-feu entre les services en local et les services sur le cloud et Internet pour sécuriser au mieux l'environnement de travail des employés et l'entreprise WoodyToys.
## Proposition et détail des solutions d'hébergement 
### Détermination des critères de choix en regard des besoins.  
- Il nous faut un service accessible en tant que particulier.  
- Il nous faut un service qui s'inscrit dans une démarche de développement durable.  
- Il nous faut un service bien documenté pour pouvoir apprendre et maîtriser notre outil de travail.  
- Il nous faut un service qui ne nous revient pas à trop cher.  
- Il nous faut un service qui permet de déployer des container.
### Identification des solutions possibles
Nous avons plusieurs solutions proposées sur le marché comme le cloud Azure et plus précisément sa partie dédiée à l'utilisation de container: ACI(azur container instances). Heroku et sa partie de déploiement de container, nous avons la possibilité d'utiliser une fonction de déploiement et de cloud avec Github et leur student developer pack. VPS OVHcloud est disponible aussi, c'était la solution qui nous était proposée l'année passée.
### Classification des solutions identifiées 
1. Azure container instances. 
2. Heroku container deployement.  
3. Github entreprise cloud. 
4. VPS OVHcloud.  
### Comparaison  
[X] : oui  
[] : non  
| Critères | Microsoft Azure | Heroku | github entreprise cloud | VPS OVHcloud |
| -------- | --------------- | ------ | ----------------------- | ------------ |
| Prix | + de 300€ |5€/mois => 250€/mois|gratuit compte étudiant|4,2€/mois => 38.09€/mois|
|Localisation des serveurs|Australia, Brazil, Canada, China, France, Germany, India, Norway, Singapore, South Africa, South Korea, Switzerland, United Arab Emirates, United Kingdom, United States| Europe et Etats-Unis| Europe, Asie, Afrique, Amérique Sud et Nord, Australie|Australia, Canada, France, Germany, Poland, Singapore, United Kingdom|
|DDOS protection|X|X|X|X|
|nombres de datacenters|42|pas communiqué|pas communiqué| 33|
|hébergement mutulisé|X|X|X|X|
|Documentation| Abondante, facile d'accès, détaillée| Détaillée, suffisante, peu facile d'accès(complexité)| Abondante, facile d'acccès(nombreux tutos et mises en relation), détaillée| Détaillée, moins accessible(nombreux blogs mais pas de centralisation efficace), abondante|
|Volonté envers le développement durable|X|X|X|X|


## Choix effectué  
### Présentation du choix et justification de la solution sélectionnée  
Nous avons décidé d'utiliser github entreprise Cloud. Voici quelques points qui nous ont orienté vers ce choix là :  
- Ce service est extrêmement documenté et sa documentation est facile d'accès. C'est un gros plus dans le cadre de notre travail puisque l'environnement dans lequel nous évoluons est nouveau et il nous faudra toutes les ressources disponibles pour pouvoir utiliser au mieux notre outil de travail.  
- Le service que propose GIthub est un service gratuit pour les étudiants et c'est un facteur à prendre en compte pour des étudiants comme nous qui avons un budget limité.  
- Github entreprise cloud nous permettra de déployer et de stocker nos containers.  
- Github s'est engagé dans une démarche de développement durable.  
-  


## Synthèse de la solution finale et de son architecture


## Bibliographie
- https://news.microsoft.com/fr-fr/2022/03/10/microsoft-publie-son-bilan-developpement-durable-2021-et-presente-de-nouveaux-principes-de-collaboration-avec-le-secteur-de-lenergie/ le bilan de développement, consulté le 3/6/2023.  
- https://docs.docker.com/cloud/aci-integration/ starter pour l'utilisation de ACI, consulté le 6/03/2023.  
- https://devcenter.heroku.com/articles/container-registry-and-runtime Guide de démarrage Heroku, consulté le 6/03/2023.  
- https://education.github.com/pack?sort=popularity&tag=Cloud student developper pack Github, consulté le 6/03/2023.  
- https://docs.github.com/fr/get-started/onboarding/getting-started-with-github-enterprise-cloud. guide de démarrage github entreprise cloud, consulté le 6/03/2023  
- https://www.ovhcloud.com/fr/vps/compare/?at_medium=sl&at_platform=google&at_campaign=AdWords&at_creation=FR%20-%20OPL%20-%20S%20-%20VPS%20-%20Defensive%20-%20NEW(01-%20VPS)&at_variant=625087428151&at_network=search&at_term=vps%20ovh&gclid=CjwKCAiA3pugBhAwEiwAWFzwdezYCqYBnQ1XSxZzsNCQAGP5-rWoSNfw0rO57BKRkCOphlSjopbZUBoCWvEQAvD_BwE comparatif des offres OVH, consulté le 6/03/2023  
https://blog.back4app.com/heroku-vs-azure/ comparatif Heroku vs Azure, consulté le 7/03/2023  
https://www.vpsbenchmarks.com/compare/azure_vs_ovhcloud comparatif azure vs ovhcloud consulté le 13/03/2023  
https://www.ovhcloud.com/fr/vps/?at_medium=sl&at_platform=google&at_campaign=AdWords&at_creation=FR%20-%20OPL%20-%20S%20-%20VPS%20-%20Defensive%20-%20NEW(01-%20VPS)&at_variant=625087428223&at_network=search&at_term=serveur%20vps%20ovh&gclid=Cj0KCQjwtsCgBhDEARIsAE7RYh2ue_ZnzVkYPhGmhp_Y1O82fmw_gH5PKryqiqt87Rm_FmTzF8CQJOYaAtlPEALw_wcB pricing vps ovhCloud consulté le 13/03/2023  
https://www.openhost-network.com/blog/regions-azure-france-cloud-microsoft/#:~:text=Les%20Datacenters%20Azure%20Microsoft%20sont,42%20dans%20le%20monde%20entier. nombre de datacenter Azure consulté le 13/03/2023  
https://www.ovhcloud.com/fr/datacenters-ovhcloud/ nbr datacenters vps ovhcloud consulté le 13/03/2023  
https://ka-generate-pdf.herokuapp.com/?slug=nest-fondation-collective&lang=fr&rating=ratings engagements développement durable Heroku consulté le 13/03/2023  
https://github.com/supertanuki/numeriqueEcoResponsable engagement développement durable github consulté le 13/03/2023  
https://corporate.ovhcloud.com/fr/sustainability/environment/ engagement OVH sur le dévelopement durable consulté le 13/03/2023