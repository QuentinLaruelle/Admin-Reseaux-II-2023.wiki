# Analyse de Sécurité 
## Les biens a protéger dans la boite
* La crédibilé de l'entreprise et celle de ses employés qui sont des choses essentiel pour la fruictifacation de l'entreprise.
* Eviter que des personnes malveillantes aient accès au compte administateur 
* Sécuriser les données sensibles qui peuvent transiter au sein de l'entreprise
* Filtrer toutes les données qui peuvent venir de l'extérieur tel que les mails
* Les securités physique sont elles aussi très importantes  
* Le bon fonctionnement des différents services utilisé par l'entreprise
* Au niveau des postes client de l'émetteur et du destinataire
* Au niveau de la (ou les) boîtes aux lettres (mailbox) stockant les messages
* Au niveau des serveurs intermédiaires (MSA, MTA, MDA, MRA, ...). 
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

L'autres moyen souvent utilisé est de s'en prendre directement à la faille qui est la plus susceptible d'être un danger pour l'entreprise qui est tout simplement l'humain. Plusieurs méthodes sont utilisées qu'elles soient physique ou par le billet de mail tel que : 
* **Attaque par spam** qui consistent a envoyer de façon massif des courriels indésirables de le but de d'avoir un impact important sur la bande passante mais aussi sur la mémoire des serveurs et sur la taille des mailboxes. Pour se faire l'intru va recourir à plusieurs méthodes pour se procurrer un grand nombre de mail comme **Le spoofing** qui a pour but d'utilisé des boites mail piraté pour éviter d'être détecté par les logiciels qui filtre les spams
* **Le phishing** très répandu de nos jours et qui fais de nombreuses victimes, En 2022 l'US-based IC3 a reçu plus de 300 497 plaintes et pour un total de 2.7 milliards d'euro. Il a pour but de soutirer des informations sensibles (mot de passe,numéro banquaire,etc) en se faisant passer pour des mails officiel (livraison de colis,facture,reçu banquaire,etc)
* **Disponnibilité du service**, tout comme la plupart des services Internet, est vulnérable à deux types d'attaques: la compromission des serveurs et les attaques par déni de service comme mentionné plus haut.
* **Attaque par malware** peut être ravageur pour l'entreprise car l'attaquant possèdera le total controle d'un ordinnateur de l'entreprise. Pour le mettre en place l'attaquant va insérer des fichiers malveillant tel que des fichiers exécutable directement dans un mail et lorsque que le clien va le recevoir et cliquer dessus son pc sera infecté.
* **Intercepter les mails entre l'émeteur et le destinataire**, si un attaquant parvient à recupérer des mails envoyé par l'expéditeur et le recepteur et si ceux-ci ne sont pas chiffré cela peut être très dérangeant pour l'entreprise car le malfaiteur pourrait alors lire des informations sensible.

Menace | Probabilité | Impact | Estimation du risque | Contre-mesure
-- | -- | -- | -- | -- 
Attaque par spam | Fort | Fort | Elevé | Mettre en place DMARC qui permet de s'assurer de l'authenticité de l'expéditeur
Le phishing | Fort | Fort | Elevé | Comme pour les attaques spam  
Disponnibilité du service | Faible | Fort | Fort | Se renseigner sur le service utilisé et ses manière de se sécuriser
Attaque par malware | Moyenne | Fort | Fort | Mettre en place des filtres sur différents niveaux (MUA,MTA,MDA,etc)
Intercepter des mails | Moyenne | Moyenne | Fort | Mettre en place des chiffrements bout à bout tel que (S-MIME et PGP)

## Les menaces à prendre en compte impérativement
En résumé les menaces a prendre absolument en compte sont **Attaque par spam**, **Le phishing**, **Attaque DDoS** et **La Disponnibilité du service**.
Pour contrer le spam et le phishing il faut mettre en place **DMARC** qui utilise lui même le protocole **SPF** qui sert à vérifier si l'e-mail est envoyé par un expéditeur autorisé. Il utilise aussi le protocol **DKIM** qui permet de vérifier les si l'e-mail a été signé par le même domaine qui celui d'où il a été envoyé.  
  
Pour les attaques DDoS il en existe deux type **volumétriques** (envoi d'une énorme quantité de données sur votre réseau) et **non volumétriques** (attaques de systèmes ou d'applications spécifiques) à savoir qu'il est beaucoup plus difficile de se protéger de l'attaque DDoS que de l'attaque DoS. Deux solutions possible pour le contrer: 
* Avoir une architecture composée de plusieurs serveurs offrant le même service au client afin de répartir les points d’accès aux services et offres. En cas d’attaque, les clients subissent un ralentissement, plus acceptable qu’un arrêt de service
* Mettre en place un serveur tampon, appelé « cleaning center » pour filtrer et nettoyer le trafic de manière à ce que les menaces n’affectent pas le serveur
  
Pour finir avec **la Disponnibilité du service** il faudra vérifier auprès du service si celui-ci a connu de gros problème dans le passé comme des indisponnibilités ou de grosse failles de sécurité. 