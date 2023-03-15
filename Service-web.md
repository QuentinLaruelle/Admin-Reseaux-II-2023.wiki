# Analyse service web

## Identification des besoins fonctionnels pour les services web demander
 - WoodyToys a besoin d'un service web interne pour gérer la gestion interne (ERP)
 - WoodyToys a besoin d'un service web externe qui peut gérer deux pages web l'un pour le mise en vue des produit en vente (www.woodytoys.be) et l'autre pour que les vendeurs puissent introduire leurs produit (b2b.woodytoys.be)

## Identification des besoins techniques

 - le site vitrine (www.woodytoys.be) doit être en HTML/CSS
 - les site dynamiques (b2b.woodytoys.be),(www.woodytoys.be) doit être en PHP/MySQL
 - le site interne dois pouvoir supporter chaque technologies demander 
### Fonctionnels

Le client a besoin de 3 services Web
1.	[www.woodytoys.be](http://www.woodytoys.be/) : site publique avec tout les produit mise en vente.
2.	b2b.woodytoys.be : site dédier au revendeur.
3.	Site internet dédier à la gestion ERP.
## Techniques

Serveur pour stocker et faire tourner les 3 code sources de ces trois sites 
Serveur compatible avec HTML/CSS et PHP/MySQL
[www.woodytoys.be](http://www.woodytoys.be/) doit être en HTML/CSS pour le bon fonctionnement du site vitrine
b2b.woodytoys.be et le site de gestions doivent tout les deux être en PHP/MySQL
Utilisation d’une base de données : cette base de données est une base de données commune pour tout les services web demandée

## Choix de l’architecture
![image](https://user-images.githubusercontent.com/64018946/223447348-4fbf5b17-3abb-4f01-bdd1-c6bdbec14c85.png)

## Choix du logiciel
1.	Base de données maria DB : connues, documenté, très grande compatibilité, base de données fiable pour tout stockage
2.	Docker : pour la création de conteneur, seule technologie vue en cours et obliger par les consignes 
3.	Utilisation de proxy pour protéger l’utilisateur du site et évite que l’utilisateur soi en relation directe avec le server

## Critère de choix 
1.	Open source
2.	Très grande documentation et communauté (facilite l’aide en cas de problèmes)
3.	Compatibilité presque infinie avec les technologies 
4.	Protection des utilisateurs 