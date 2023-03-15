# Analyse service web

## Identification des besoins fonctionnels pour les services web demander
- WoodyToys a besoin d'un service web interne pour gérer la gestion interne (ERP).
- WoodyToys a besoin d'un service web externe qui peut gérer deux pages web l'un pour le mise en vue des produit en vente (www.woodytoys.be) et l'autre pour que les vendeurs puissent introduire leurs produit (b2b.woodytoys.be).

## Identification des besoins techniques

- le site vitrine (www.woodytoys.be) doit être en HTML/CSS.
- les site dynamiques (b2b.woodytoys.be),(www.woodytoys.be) doit être en PHP/MySQL.
- le site interne (ERP) dois pouvoir supporter chaque technologies demander.
- Une base de donner (MariaDB) commune pour chaque services est demander et qui peut supporter chaque technologies site plus haut.

## Choix architectural

### schéma réseau

![image](https://user-images.githubusercontent.com/64018946/225296685-8ea0c6bf-e8bc-4cd0-a604-a033ae2a0dc5.png)

### Nous avons choisi ce schéma réseau pour pouvoir répondre au mieux aux consignes du projet. Nous isolons l'espace de travail local et cloud d'Internet avec un pare-feu pour sécuriser au mieux l'environnement de travail des employés et l'entreprise WoodyToys. La base de données est isolée pour augmenter sa sécurisation et éviter le plus possible qu'elle ne soit victime d'une attaque. Nous avons aussi divisé en 2 partie le web pour bien faire la distinction entre le service interne et le service externe.

## Proposition et détail des solution web

### Critère et besoin du client 

- Il nous faut un service interne (public).
- Il nous faut un service externe (interne).
- Il nous faut un SGBDR commun. 
- Il nous faut un site proof of concept composé de pages web très simples qui utilise les technologies dit plus haut. 

### Comparaison


| Critères | Maria DB              | MySQL                 | Oracle                                                          | Microsoft SQL | MongoDB |
|----------|-----------------------|-----------------------|-----------------------------------------------------------------|---------------|---------|
| Prix     | Open source (gratuit) | Open source (gratuit) | Gratuit pour version standard puis payer pour plus de fonctions | édition Express gratuite ensuite payant pour plus de fonctionnalités| Open source (gratuit) |
| Documentation | La documentation est organisée, Abondante, facile à comprendre |

