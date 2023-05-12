# Sécurisation du service DNS.  
## Identification des risques.  
Il existe plusieurs types d'attaques possibles contre un DNS public. En voici deux exemples :  
- Les attaques DDoS : ce genre d'attaque vise à saturer un serveur DNS de requêtes, le rendant inopérant pour traiter les requêtes utiles.  
- Cache poisonning : Le but de cette attaque est de stocker de mauvaises informations dans le cache du DNS public renvoyant ainsi de fausses informations aux clients du serveur. Par exemple : le nom du site youtube ne renvoie plus sur l'adresse IP de youtube mais renvoie plutôt vers un site pirate dans ale but de soutirer des informations au client par exemple.
## Contre-mesure pour les risques identifiés.  
### Pour contrer les attaques DDoS.  
- Il est possible de mettre en place une redondance au niveau du serveur DNS en utilisant un deuxième serveur qui prendrait la main lorsque le premier est inopérant.   
- Il faut une maintenance régulière des serveurs DNS pour s'assurer qu'il n'y ait pas de modification au niveau des configurations.  
- Il est aussi possible de réduire le TTL autrement dit le time to live des paquets pour éviter une accumulation de paquets trop anciens dans le cache du serveur.  
### Pour contrer les attaques d'empoisonnement du cache.  
- Réinitialiser le cache du serveur régulièrement.  
- Utiliser DNSSEC pour signer les paquets et les configurations avec des clefs KSK et ZSK.  
- Maintenir le serveur DNS pour vérifier qu'il n'y ai pas de mauvaise redirection.
## Choix des contre-mesures et justification.  
Nous utilisons ici de DNSSEC parce que c'est un système de sécurisation qui couvre un grand nombre de menaces et qui est le plus adapté à notre mise en service dans le cadre de ce projet. DNSSEC est aussi un système qui permet d'avoir un niveau de sécurité assez élevé tout en restant accessible à des étudiants comme nous.
## Identification des risques résiduels.  
Malheureusement DNSSEC ne couvre pas tous les risques liés aux attaques.  
- Bien que certaines failles soient comblées par DNSSEC. Sur un serveur mal configuré qui laisse le transfert de zones non-autorisés se faire. DNSSEC ne peut pas complètement empêcher du cache poisonning puisque toutes les données peuvent être accédées par le pirate.  
- DNSSEC ne protège pas contre les attaques de type "man-in-the-middle".   
- DNSSEC n'empêche pas entièrement les attaques d'empoisonnement de cache. Il les rend plus difficiles avec son système de clefs mais ça ne rend pas pour autant le système inviolable.  
  
| Menace | Probabilité | Impact | Estimation du risque | Contre-mesure |  
| ------ | ----------- | ------ | -------------------- | ------------- |  
| Attaque DDOS | élevée | élevé | élevé | diminuer le TTL des requêtes |  
| Cache Poisonning | moyenne | moyen | bas | régulièrement réinitialiser le cache du serveur |  
| DNS tunneling | basse | bas | bas | maintenance régulière du site et des requêtes qui y sont faites |  
| man-in-the-middle | moyenne | bas | bas | mettre en place DNSSEC |
 

















































































































