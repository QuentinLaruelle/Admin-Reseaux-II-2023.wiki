# Décomposition de l'architecture de l'intranet
Nous avons décomposé notre structure interne comme ceci : 
* 📁 zone utilisateur1
     * 🐋 Dockerfile
* 📁 zone utilisateur2
     * 🐋 Dockerfile
* 📁 zone resolver
     * 🐋 Dockerfile
     * 📄 named.conf
     * 📄 woodytoys.lab
     * 📄 woodytoys.lab.reverse 
* 📁 zone web
     * 📁 html
          * 📄 index.php
     * 🐋 Dockerfile
     * 📄 php.ini
* 🐋 docker-compose.yml
 

    