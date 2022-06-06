# Besoins techniques

Traduction du CdC en besoins techniques.  

Notre client, Mr Cooper, souhaiterais pour son réseau avoir un système de téléphonie IP qui:
1. doit être disponible depuis Internet grâce à l'adresse contact@woodytoys.be. Tout les appels de l'extérieur de la société seront dirigé vers le poste de la secrétaire.
2. doit garantir un échange entre plusieurs personnes dans et hors de la société. Par exemple:  
   - Dans le hangar et dans l'atelier, il y a un poste de téléphonie IP pour joindre les autres départements **INTERNES**.
   - La secrétaire doit pouvoir contacter n'importe qui (interne ou externe).
   - Pour le service comptable, un numéro unique qui joindra le premier comptable disponible et un numéro par poste. Ils pourront joindre les personnes à l'extérieur ainsi que ceux à l'intérieur de l'entreprise **SAUF le directeur**
   - Le bureau des commerciaux peuvent aussi joindre l'extérieur et l'intérieur de l'entreprise **SAUF le directeur** mais ils ont en plus des smartphones permettant de joindre l'entreprise et l'extérieur quand ils sont en déplacement.
   - La direction pourra appeler qui elle veut mais elle ne pourra pas être jointe directement car l'appel doit d'abord aller chez la secrétaire. 
3. disposant d'une boîte vocale.

La fusion entre le plan d'adressage de l'entreprise et d'une autre doit pouvoir être fusionnés facilement, dans le cas d'un rachat, sans devoir faire trop de changements.

Finalement les 2 serveurs de téléphonies devront être configurés pour que les 2 sites puissent utiliser le nouveau plan d'adresse (explique ci-dessus).

Dans une seconde partie, la visio-conférence, l'utilisation de passerelles SIP, etc sont des fonctionnalités qui intéresse fortement le client. 

Nous devons mettre en place un serveur de téléphonie VoIp configuré pour répondre au point expliqué ci-dessus

# Identification et comparaison des solutions possibles


## Descriptif des solutions possibles
- A. Asterisk: PBX (autocommutateur téléphonique privé) open source
- B. Freeswitch: serveur d'applications open source pour la communication en temps réel mais aussi pour de la vidéo et VoIP (Voice over Internet Protocol ). Il est sous licence Mozilla Public License (MPL), une licence de logiciel libre
- C. Yate: PBX extensible sous licence GPL
- D. Elastix: un logiciel de serveur de communications unifiées
- E. Kamailio (OpenSER): un logiciel serveur SIP (Session Initiation Protocol) sous licence GPL-2.0 ou ultérieure .
- F. OpenSIPs: Avec Kamailio, c'est l'un des deux embranchements de OpenSER, un serveur SIP libre sous licence GPL.
- G. Linphone: c'est un logiciel qui autorise la VoIP et la messagerie instantanée



## Comparatif 

|   | Documentation | Fonctionnalités | Mises à jour | Utilisation | Protocole(s) supporté(s) | Module(s) supporté(s) | License|
|---|---|---|---|---|---|---|---|
| **Asterisk** | Documentation abondante| Transfert d'appel, Blind Transfert (ne pas décrocher et directement transférer l'appel), Appel en attente, Blacklists, Messagerie vocale| fréquentes | Très utilisé| IAX, SIP, H.323, MGCP, Skinny/SCCP, UNISTIM | Peut avoir des scripts ou des modules en langage Perl, C, Python, PHP, et Ruby | Libre et propriétaire (publié sous double licence GPLv2 ou commerciale6)|
| **Freeswitch** | Documentation abondante| Partage de documents, Messagerie de groupe, Vidéo conférence, Partage de fichiers, Partage d’écran, Chat interne| fréquentes | Très utilisé| STUN, SCCP, Skype, PSTN , SIP , WebRTC et beaucoup d'autres | plusieurs modules peuvent être installés | Essai gratuit mais sinon payant|
| **Yate** | Documentation insuffisante| Peut gérer de la vidéo, de la voix et des messages instantanés, Interface graphique disponible| assez fréquentes | normale| H.323, SIP, IAXs | Peut gérer des scripts écrits en PHP, Unix shell, Python, Perl et même en C++ | Gratuit|
| **Elastix** | Documentation suffisante | Peut envoyer des mails, fax et des messages instantanés (certaines fonctionnalités sont basées sur projets open source tels qu'Asterisk , FreePBX , HylaFAX , Openfire et Postfix). Interface WEB disponible| Dernière il y a 6 ans | Très utilisé| SIP | plusieurs modules peuvent être installés | Open Source|
| **Kamailio** | Documentation suffisante | Peut fonctionner comme un registraire SIP, un proxy ou un serveur de redirection, Offre une sécurité de haut niveau, Peut faire de l'encryptage des communications via TLS| fréquentes | Difficile à adopté et administré (besoin de connaissance au protocole SIP) et est utilisé| SIP et MSRP | plusieurs modules peuvent être installés | Distribué sous licence GPL|
| **OpenSIPs** | Documentation presque insuffisante| C'est un fork de Kamailio donc il peut faire la même chose mais avec une sécurité plus facile à administrer mais aussi plus fragile. Supporte OpenLDAP, MySQL, PostgreSQL pour les bases de données. Une interface de programmation Perl est disponible| fréquentes | Difficile à adopté et administré (besoin de connaissance au protocole SIP) mais moins compliqué que Kamailio et est pas trop utilisé| SIP et MSRP | Architecture modulaire | Distribué sous licence GPL|
| **Linphone** | Documentation presque insuffisante| Statistiques en temps réel via une interface de ligne de commande, Notifications push, Peut organiser des discussions de groupe, Les utilisateurs peuvent avoir un statut de présence en temps réel, Authentification sécurisée avec TLS et autres | 2021| Facile à installer et est utilisé de façon moyenne | ZRTP et SRTP-DTLS | plusieurs modules peuvent être installés | Gratuit pour une utilisation du produit sous sa forme open source|



## Choix, descriptif précis et justification de la solution

>### Asterisk
Nous avons choisi Asterisk car c'est l'un des services VoIP les plus complets, ayant une bonne sécurité, n'étant pas trop dur à administrer et comprenant tout les points demandés par le client. De plus, vu sa documentation abondante, l'administrateur pourra facilement et **rapidement** régler un soucis lié au service.

Nous n'avons pas pris:
- Freeswitch car, bien que complet, est plus compliqué à administré pour un résultat similaire. Il dispose tout de mêmes d'outils puissants mais non demandés pour le moment par le client. Il est aussi payant pour une utilisation professionnelle.[6]
- Yate car il n'a pas une documentation suffisante pour facilement administré le tout
- Elastix car aucun appel ne peut être passer (seulement les messages ou fichiers)[5]
- Kamailio et OpenSIPs  car, même si le niveau de sécurité proposée est intéressante, ils sont trop complexes à administrer pour un résultat similaire d'un point de vue service. De plus, ils est payant.[13]
- Linphone car il ne sera plus gratuit si jamais le client souhaite changer des aspects du service pour son utilisation professionnelle[19]. 
## Schéma du réseau
Voici un schéma de ce à quoi va ressembler le réseau pour la partie VoIP:
![voip](https://user-images.githubusercontent.com/93135833/164914829-14be4ea1-ffe5-4ea9-954f-fc0b182c54fb.png)

**Légende:**  
1 - Poste du directeur  
2 - Poste de la secrétaire  
3 - Poste du hangar  
4 - Poste de l'atelier  
5 - Service comptable  
6 - Bureau des commerciaux  
7 - Téléphones des commerciaux externes  
8 - Téléphones des clients  
9 - Firewall  
10 - Serveur VoIP  

**Explication:**  
Tout les postes internes à l'entreprise sont reliés dans un grand LAN qui est relié au serveur. Pour tout les contact extérieurs qui veulent joindre l'entreprise, les appels passeront par Internet pour joindre le serveur VoIP. Un firewall devra être mis entre Internet et le serveur pour plus de sécurité.  
Pour le plan de numérotation, nous avons décidé de prendre des codes à 3 chiffres pour garantir que, même si l'entreprise s'agrandi, nous ne devrons pas changer tout les numéros.

Pour le schéma complet, [cliquez-ici](https://github.com/KeviinKeurvels/Admin2-Project/wiki/Sch%C3%A9ma-WoodyToys)

**Plan de numérotation:**  
| Poste | Numérotation | Justification |
|---|---|---|
| Poste de la direction| 001 | Nous avons mis le numéro 001 pour la direction car c'est l'un des numéros prioritaires qui doivent, du coup, être les premiers numéros |
| Poste de la secrétaire| 002 |  Nous avons mis le numéro 002 pour la secrétaire car c'est l'un des numéros prioritaires qui doivent, du coup, être les premiers numéros  | 
| Poste du hangar | 040 | Nous avons mis le numéro 040 pour le hangar pour laisser les numéros entre 002 et 040 pour les numéros/postes importants| 
| Poste de l'atelier  | 041 | Nous avons mis le numéro 041 pour l'atelier car il est fréquemment en contact avec le hangar. Cela facilite la mémorisation des numéros| 
| Service comptable (joindre le premier comptable disponible) | 100 | Nous avons mis le numéro 100 pour joindre le premier comptable car le service comptable occupe tout les numéros de 100 à 199. Vu que c'est le premier numéro dans la liste, cela sera plus simple pour la numérotation |
| Service comptable (postes) | 101-199| Nous avons mis les numéros 101 à 199 pour les postes du service comptable car le service comptable occupe tout les numéros de la première centaine mais que le premier est pris par le numéro pour joindre rapidement le premier comptable disponible|
| Bureau des commerciaux (postes) | 200-299| Nous avons mis les numéros 200 à 299 pour les postes du bureau des commerciaux car, de cette façon, ils peuvent occuper toute la deuxième centaine et c'est plus facile pour la mémorisation | 

## Eléments de configuration (à compléter)

Pour installer la solution, voici les étapes qu'il faudra suivre : 

- [ ]  Installer Asterisk sur le serveur
- [ ]  Créer les utilisateurs
- [ ]  Configurer les utilisateurs en leurs donnant leurs droits.
- [ ]  Tester avec plusieurs appels
- [ ]  Configurer une boîte vocale un poste
- [ ]  Tester avec plusieurs messages sur le répondeur
- [ ]  Configurer une boîte vocale par poste
- [ ]  Configurer la possibilité d'avoir des appels de groupe pour 3 personnes
- [ ]  Configurer la possibilité d'avoir des appels de groupe pour plusieurs personnes
- [ ]  Configurer les appels venant de l'extérieur pour un poste de l'entreprise
- [ ]  Configurer les appels venant de l'intérieur de l'entreprise vers un numéro hors de l'entreprise
- [ ]  Sécuriser le tout avec du TLS
- [ ]  **Optionnel:** Configurer pour les appels en visio-conférences entre deux postes internes
- [ ]  **Optionnel:** Configurer pour les appels en visio-conférences entre un poste interne et un poste externe

## Bibliographie 
| N°  | Auteur | Date de la dernière modification | Date de la dernière consultation | Titre | Lien | 
|---|---|---|---|---|---|
| 1 |La communauté mais validé par des administrateurs|5 Mai 2021| 3 mai 2022 | Asterisk (logiciel) - Wikipedia | https://fr.wikipedia.org/wiki/Asterisk_(logiciel) |
| 2 |Jim Van Meggelen|Août  2007| 3 mai 2022 | Asterisk: The Future of Telephony, 2nd Edition | https://www.oreilly.com/library/view/asterisk-the-future/9780596510480/ch08.html|
| 3 |Inconnu |23 Décembre 2020| 3 mai 2022 | Comparatifs des logiciels VoIP - Kamailio | https://open-source-guide.com/Solutions/Infrastructure/Voip-telephonie/Kamailio |
| 4 |Inconnu |Inconnu | 3 mai 2022 | Elastix Setup Guide | https://www.whichvoip.com/articles/elastix-setup-guide.htm |
| 5 |La communauté mais validé par des administrateurs|5 Avril 2022| 3 mai 2022 | Elastix - Wikipedia | https://en.wikipedia.org/wiki/Elastix |
| 6 |Inconnu |Inconnu | 3 mai 2022 | FreeSWITCH : Avis Clients, Tarif, Fonctionnalités & Alternatives| https://www.comparatif-logiciels.fr/logiciel/freeswitch/ | 
| 7 |La communauté mais validé par des administrateurs|20 Janvier 2022| 3 mai 2022 | FreeSWITCH - Wikipedia (Anglais)| https://en.wikipedia.org/wiki/FreeSWITCH|
| 8 |La communauté mais validé par des administrateurs|11 Mars 2022| 3 mai 2022 | FreeSWITCH- Wikipedia (Français)| https://fr.wikipedia.org/wiki/FreeSWITCH |
| 9 |Brian Segal|15 Février 2021| 3 mai 2022 | Guide to the Public Switched Telephone Network (PSTN)| https://telnyx.com/resources/what-is-pstn |
| 10 |joel (pseudo)|17 Octobre 2016| 3 mai 2022 | Installation et Configuration d’Elastix | https://www.tutos.atomit.fr/2016/10/installation-et-configuration-delastix/ | 
| 11 |La communauté mais validé par des administrateurs|1 Avril 2022| 3 mai 2022 | Linphone - Wikipedia| https://fr.wikipedia.org/wiki/Linphone | 
| 12 |Inconnu|14 Juin 2021| 3 mai 2022 | Liste des modules pour Elastix | https://elastix.lumc.nl/doxygen/modules.html |
| 13 |La communauté mais validé par des administrateurs|23 Août 2021| 3 mai 2022 | Kamailio - Wikipedia | https://en.wikipedia.org/wiki/Kamailio |
| 14 |Peter Dunkley|Inconnu| 3 mai 2022 | Modules Kamailio | http://www.kamailio.net/docs/modules/5.2.x/modules/websocket.html |
| 15 |Inconnu|Inconnu| 3 mai 2022 | Modules Linphone| https://download.linphone.org/releases/docs/liblinphone/4.5/c/modules.html |
| 16 |La communauté mais validé par des administrateurs|27 Mai 2013| 3 mai 2022 | OpenSIPS - Wikipedia | https://fr.wikipedia.org/wiki/OpenSIPS |
| 17 |Inconnu|2020| 3 mai 2022 | Site officiel de FreeSWITCH | https://freeswitch.com |
| 18 |Inconnu|2020| 3 mai 2022 | Site officiel Linphone | https://linphone.org/ |
| 19 |Inconnu|23 Avril 2022| 3 mai 2022 | Site officiel OpenSIPS | https://www.opensips.org | 
| 20 |Inconnu|Inconnu| 3 mai 2022 | Site officiel de Yate | http://yate.ro | 
| 21 |Inconnu|Inconnu| 3 mai 2022 | Qu'est ce qu'un système PBX ? | https://voxsun.com/fr/news/quest-ce-quun-systeme-pbx/ | 
| 22 |Inconnu|3 Avril 2013| 3 mai 2022 | Yate documentation officielle | https://docs.yate.ro/wiki/VoIP_Client |








