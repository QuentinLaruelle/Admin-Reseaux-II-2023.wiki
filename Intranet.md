# Décomposition de l'architecture de l'intranet
Nous avons décomposé notre structure interne comme ceci : 
* 📁 [zone utilisateur1](https://github.com/QuentinLaruelle/Admin-Reseaux-II-2023/wiki/Intranet#zone-utilisateur1-et-utilisateur2)
     * 🐋 Dockerfile
* 📁 [zone utilisateur2](https://github.com/QuentinLaruelle/Admin-Reseaux-II-2023/wiki/Intranet#zone-utilisateur1-et-utilisateur2)
     * 🐋 Dockerfile
* 📁 [zone resolver](https://github.com/QuentinLaruelle/Admin-Reseaux-II-2023/wiki/Intranet#zone-resolver)
     * 🐋 Dockerfile
     * 📄 named.conf
     * 📄 woodytoys.lab
     * 📄 woodytoys.lab.reverse 
* 📁 [zone web](https://github.com/QuentinLaruelle/Admin-Reseaux-II-2023/wiki/Intranet#zone-web)
     * 📁 html
          * 📄 index.php
     * 🐋 Dockerfile
     * 📄 php.ini
* 🐋 docker-compose.yml

## Description des différentes zones

### Zone utilisateur1 et utilisateur2

Ils vont servir à interpréter les différents utilisateurs qui pourraient être sur le réseau interne de l'entreprise. Ils possèdent le nom toto pour utilisateur1 et tutu pour l'utilisateur2. Ils sont tout les deux des machines Ubuntu possèdant différents utilitaires comme links, telnet, ping, etc

**Comment ajouter des utilisateurs et Pourquoi ?**

Dans le cas du mail par exemple il est important d'avoir une facilité à pouvoir ajouter et retirer des utilisateurs car dans le cas où un employé venait à quitter l'entreprise il est de nécessaire que ce dernier n'est plus accès aux mails de l'entreprise pour éviter un faille potentielle de sécurité car il pourrait utiliser l'email de l'entreprise à des fins maveillantes.

Pour ce faire il faut ajouter un utilisateur à l'aide de la commande `adduser` et il faut bien évidemment y mettre un mot de passe avec `passwd`


### Zone resolver

C'est tout simplement le résolveur de l'entreprise contenant un fichier named.conf qui sert de configuration, il possède aussi le fichier de zone et le reverse de woodytoys.lab et bien évidemment son Dockerfile qui permet de d'avoir  les instructions nécessaires à la création d'une image de conteneur. 

### Zone web 

Il fonction en apache2 ainsi qu'avec un peu de php pour communiquer avec la base de données. La racine du site web se trouve dans le fichier html.


 

    