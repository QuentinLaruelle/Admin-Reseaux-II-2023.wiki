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
-- | -- | -- | -- | -- 
Attaque DoS | Moyenne | Élevé | Les pare-feux et les répartiteurs de charge peuvent contribuer à absorber certaines attaques DDoS
[Exim](https://fr.wikipedia.org/wiki/Exim) | Non | 08/10/2021 | Oui | Non | Oui | Non
[Zimbra](https://fr.wikipedia.org/wiki/Zimbra) | Non | 21/09/2022 | Oui | Oui | Oui | Non
[Mailu](https://github.com/Mailu/Mailu/blob/master/README.md) | N/A | 29/12/2021 | Oui | Non | Oui | Oui

