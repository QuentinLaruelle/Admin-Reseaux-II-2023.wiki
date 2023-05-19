# Analyse de Sécurité 
## Les biens a protéger dans la boite
* La crédibilé de l'entreprise et celle de ses employés qui sont des choses essentiel pour la fruictifacation de l'entreprise.
* Eviter que des personnes malveillantes aient accès au compte administateur 
* Sécuriser les données sensibles qui peuvent transiter au sein de l'entreprise
* Filtrer toutes les données qui peuvent venir de l'extérieur tel que les mails
* Les securités physique sont elles aussi très importantes  
* Le bon fonctionnement des différents services utilisé par l'entreprise
## Identification des risques
Il y a plusieurs mode d'opération possible utilisé par des personnes malveillantes pour s'attaquer à l'entreprise, soit en s'en prenant directement aux différents services utilisé tel que: 
 * **Attaque DoS** qui va saturer un serveur dns avec un grand nombre de requête dans le but de le rendre inaccessible
 * **Attaque de spoofing DNS**  qui va manipuler le système de noms de domaine afin de rediriger le trafic vers un serveur malveillant en usurpant les informations de réponse DNS pour rediriger vers une adresse IP différente.
* **Attaque par cache poisoning** qui une technique permettant de leurrer les serveurs DNS afin de leur faire croire qu'ils reçoivent une réponse valide à une requête qu'ils effectuent
* **Vulnérabilités du service d'exploitation** même si celles-ci sont rare il est parfois possible que certains OS possèdent des failles de sécurité 
Menace| Probabilité | Impact | Estimation du risque | Contre-mesure 
* **Attaque DDoS** : même principe que pour l'attaque DoS mais avec plusieurs machines souvent des machines infectées ditent Zombies

Menace | Probabilité | Impact | Estimation du risque | Contre-mesure
-- | -- | -- | -- | -- 
Attaque DoS | Moyenne | Fort | Elevé | Les pare-feux et les répartiteurs de charge peuvent contribuer à absorber certaines attaques DoS
Attaque de spoofing DNS | Faible-Moyenne | Fort | Moyen | Configurer le serveur DNS pour qu'il ne résolve directement que les noms des machines du domaine sur lequel il a autorité
Attaque par cache poisoning | Faible-Moyenne | Moyen | Moyen | Utilisation d'un DNSSEC
Vulnérabilités du service d'exploitation | Faible | Moyen | Moyen | Mise à jour de l'OS
Attaque DDoS | Elevé | Fort | Elevé | identique à l'attaque DoS 


