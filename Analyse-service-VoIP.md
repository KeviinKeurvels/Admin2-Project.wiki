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
| **Kamailio** | Documentation suffisante | Peut envoyer des mails, fax et des messages instantanés (certaines fonctionnalités sont basées sur projets open source tels qu'Asterisk , FreePBX , HylaFAX , Openfire et Postfix). Interface WEB disponible| Dernière il y a 6 ans | Très utilisé| SIP | plusieurs modules peuvent être installés | Open Source|

**:_**
>- A une passerelle SIP IPv4-IPv6
>- Offre une sécurité de haut niveau
>- Peut fonctionner comme un registraire SIP, un proxy ou un serveur de redirection
>- Peut gérer du TLS
>- Est asynchrone en TCP et en UDP
>- Difficile à adopté et administré (besoin de connaissance au protocole SIP)
>- Gratuit 

**_OpenSIPs:_**
>- Sécurité de bon niveau
>- Est utilisé par les professionnels des serveurs SIP
>- Gère IPv4 et IPv6
>- Peut gérer du TLS
>- Supporte OpenLDAP, MySQL, PostgreSQL pour les bases de données
>- Architecture modulaire
>- Une interface de programmation Perl est disponible
>- Gratuit

**_Linphone:_**
>- Facile à installer
>- Statistiques en temps réel via une interface de ligne de commande
>- Notifications push
>- Peut organiser des discussions de groupe 
>- Les utilisateurs peuvent avoir un statut de présence en temps réel
>- Gratuit pour une utilisation du produit sous sa forme open source


## Choix, descriptif précis et justification de la solution

>### Asterisk
Nous avons choisi Asterisk car c'est l'un des services VoIP les plus complets, ayant une bonne sécurité, n'étant pas trop dur à administrer et comprenant tout les points demandés par le client. De plus, vu sa documentation abondante, l'administrateur pourra facilement et **rapidement** régler un soucis lié au service.

Nous n'avons pas pris:
- Freeswitch car, bien que complet, est plus compliqué à administré pour un résultat similaire. Il dispose tout de mêmes d'outils puissants mais non demandés pour le moment par le client.
- Yate car il n'a pas une documentation suffisante pour facilement administré le tout
- Elastix car aucun appel ne peut être passer (seulement les messages ou fichiers)
- Kamailio et OpenSIPs  car, même si le niveau de sécurité proposée est intéressante, ils sont trop complexes à administrer pour un résultat similaire d'un point de vue service
- Linphone car il ne sera plus gratuit si jamais le client souhaite changer des aspects du service pour son utilisation professionnelle. 

## Eléments de configuration (à compléter)

Pour installer la solution, voici les étapes qu'il faudra suivre : 

- [ ]  Installer Asterisk sur le serveur
- [ ]  Créer les utilisateurs
- [ ]  Configurer les utilisateurs en leurs donnant leurs droits.
- [ ]  Tester avec plusieurs appels
- [ ]  Sécuriser le tout avec du TLS

## Bibliographie 
| N°  | Titre | Lien | 
|---|---|---|
| 1 | Asterisk (logiciel) - Wikipedia | https://fr.wikipedia.org/wiki/Asterisk_(logiciel) |
| 2 | Asterisk: The Future of Telephony, 2nd Edition | https://www.oreilly.com/library/view/asterisk-the-future/9780596510480/ch08.html| 
| 3 | FreeSWITCH- Wikipedia (Français)| https://fr.wikipedia.org/wiki/FreeSWITCH |
| 4 | Site officiel de FreeSWITCH | https://freeswitch.com |
| 5 | FreeSWITCH - Wikipedia (Anglais)| https://en.wikipedia.org/wiki/FreeSWITCH |
| 6 | FreeSWITCH : Avis Clients, Tarif, Fonctionnalités & Alternatives| https://www.comparatif-logiciels.fr/logiciel/freeswitch/ |
| 7 | Yate documentation officielle | https://docs.yate.ro/wiki/VoIP_Client |
| 8 | Site officiel de Yate | http://yate.ro | 
| 9 | Elastix - Wikipedia | https://en.wikipedia.org/wiki/Elastix |
| 10 | Elastix Setup Guide | https://www.whichvoip.com/articles/elastix-setup-guide.htm |
| 11 | Installation et Configuration d’Elastix | https://www.tutos.atomit.fr/2016/10/installation-et-configuration-delastix/ |  
| 12 | Liste des modules pour Elastix | https://elastix.lumc.nl/doxygen/modules.html |

| 13 | Postfix - Wikipedia | https://fr.wikipedia.org/wiki/Postfix |
| 14 | procmail - Wikipedia | https://fr.wikipedia.org/wiki/Procmail |
| 15 | Roundcube - Wikipedia | https://fr.wikipedia.org/wiki/Roundcube |
| 16 | Sendmail - Wikipedia | https://fr.wikipedia.org/wiki/Sendmail |
| 17 | TP9 : Configuration Apache | https://moodle.ephec.be/mod/book/view.php?id=220478&chapterid=44118 | 
| 18 | Updating Apache to the Latest Version in Linux | https://docs.rackspace.com/support/how-to/updating-apache-to-the-latest-version-in-linux/ | 

