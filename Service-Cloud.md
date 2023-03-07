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
![Capture d’écran (38)](https://user-images.githubusercontent.com/71380161/223446029-0e581d31-a029-4968-beda-df1bad32ac03.png)
### Justification  
Nous avons choisi ce schéma réseau pour pouvoir répondre au mieux aux consignes du projet. Nous avons prévu de mettre un pare-feu entre les services en local et les services sur le cloud et Internet pour sécuriser au mieux l'environnement de travail des employés et l'entreprise WoodyToys.
## Choix des solutions d'hébergement 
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
4. VPS OVHcloud
### Présentation du choix et justification de la solution sélectionnée
Nous avons choisi la technologie Azur container instances après analyse des différentes options proposées.  
- En effet ce service propose une compatibilité native avec docker, logiciel que nous utilisons pour la conteneurisation de nos services.  
- Ce service est extrêmement populaire et grâce à cela, une documentation importante et qualitative est facilement accessible à toute personne qui serait amenée à mettre ses mains sur le projet.  
- La suite Microsoft Azure est un ensemble de services fortement employé dans le monde professionnel. Nous avons jugé intéressant de nous familiariser et d'utiliser des services que nous pourrions, très probablement, croiser dans notre vie active une fois sorti de l'EPHEC.  
- D'un point de vue plus pratique: Azure nous propose une offre de départ avec 200$ d'offert. En tant qu'étudiants nos moyens sont limités et il est toujours préférable de pouvoir bénéficier d'un service complet et puissant gratuitement.  
- Un autre critère qui est aussi important est le fait que tous les services Azure sont la propriété de Microsoft, un entreprise qui s'inscrit dans une démarche de développement durable. Voici [le bilan de développement durable de microsoft.](https://news.microsoft.com/fr-fr/2022/03/10/microsoft-publie-son-bilan-developpement-durable-2021-et-presente-de-nouveaux-principes-de-collaboration-avec-le-secteur-de-lenergie/) .

## Synthèse de la solution finale et de son architecture
Finalement, nous avons choisi d'utiliser la suite Microsoft Azure pour sa documentation, sa compatibilité avec nos services, sa gratuité et l'implication de l'entreprise Microsoft dans le développement durable. 

## Bibliographie
- https://news.microsoft.com/fr-fr/2022/03/10/microsoft-publie-son-bilan-developpement-durable-2021-et-presente-de-nouveaux-principes-de-collaboration-avec-le-secteur-de-lenergie/ le bilan de développement, consulté le 3/6/2023.  
- https://docs.docker.com/cloud/aci-integration/ starter pour l'utilisation de ACI, consulté le 6/03/2023.  
- https://devcenter.heroku.com/articles/container-registry-and-runtime Guide de démarrage Heroku, consulté le 6/03/2023.  
- https://education.github.com/pack?sort=popularity&tag=Cloud student developper pack Github, consulté le 6/03/2023.  
- https://docs.github.com/fr/get-started/onboarding/getting-started-with-github-enterprise-cloud. guide de démarrage github entreprise cloud, consulté le 6/03/2023  
- https://www.ovhcloud.com/fr/vps/compare/?at_medium=sl&at_platform=google&at_campaign=AdWords&at_creation=FR%20-%20OPL%20-%20S%20-%20VPS%20-%20Defensive%20-%20NEW(01-%20VPS)&at_variant=625087428151&at_network=search&at_term=vps%20ovh&gclid=CjwKCAiA3pugBhAwEiwAWFzwdezYCqYBnQ1XSxZzsNCQAGP5-rWoSNfw0rO57BKRkCOphlSjopbZUBoCWvEQAvD_BwE comparatif des offres OVH, consulté le 6/03/2023  
https://blog.back4app.com/heroku-vs-azure/ comparatif Heroku vs Azure, consulté le 7/03/2023