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
- B. Freeswitch: serveur d'applications open source pour la communication en temps réel mais aussi pour de la vidéo et VoIP (Voice over Internet Protocol )
- C. Yate: PBX extensible sous licence GPL
- D. Elastix: un logiciel de serveur de communications unifiées
- E. Kamailio (OpenSER): un logiciel serveur SIP (Session Initiation Protocol) sous licence GPL-2.0 ou ultérieure .
- F. OpenSIPs: Avec Kamailio, c'est l'un des deux embranchements de OpenSER, un serveur SIP libre sous licence GPL.
- G. Linphone: c'est un logiciel qui autorise la VoIP et la messagerie instantanée



## Comparatif 

**_Asterisk:_**
>- Transfert d'appel  et Blind Transfert (ne pas décrocher et directement transférer l'appel)
>- Appel en attente
>- Blacklists
>- Prends en charge plusieurs protocoles
>- Mises à jour récentes
>- Peut avoir des scripts ou des modules en langage Perl, C, Python, PHP, et Ruby.
>- Gratuit

**_Freeswitch:_**
>- DNSSEC
>- TSIG
>- gère IPv6
>- DNS over HTTPS
>- gratuit

**_Yate:_**
>- géré par Google !
>- payant, [prix](https://cloud.google.com/dns/pricing)

**_Elastix:_**
>- DNSSEC
>- gère IPv6
>- gratuit

**_Kamailio:_**
>- split horizon
>- gratuit 
>- gère partiellement IPv6
>- **PAS** de TSIG, ni DNS over HTTPS
>- DNSSEC partiel
> dbndns, un fork de djbdns, gère complètement IPv6

**_OpenSIPs:_**
>- DNSSEC
>- TSIG
>- gère IPv6
>- split horizon
>- **PAS** de DNS over HTTPS
>- gratuit

**_Linphone:_**
>- DNSSEC
>- TSIG
>- gère IPv6
>- split horizon
>- DNS over HTTPS
>- payant, [prix](https://azure.microsoft.com/en-us/pricing/details/dns/)


## Choix, descriptif précis et justification de la solution

>### BIND9

Nous avons besoins de serveurs authoritative et resolver. Nous pensons qu'il est mieux que ces deux serveur aient le même software/ soient de même type. Cela supprime déjà Dnsmasq, KnotDNS, NSD, pdnsd, Unbound et Yadifa de notre liste.

DNSSEC et DNS over HTTPS permettent plus de sécurité. Leur présence est du coup un grand plus.
Le principe de split horizon est très intéressant mais nous allons de toute manière séparer en deux le SOA en un SOA interne et un SOA externe. La présence de split horizon n'est donc pas obligatoire. L'utilisation de IPv6 est attirante pour les évolutions à venir.
On enlève donc de notre liste:
- djbdns: **PAS** de DNS over HTTPS, gère IPv6 et DNSSEC partiellement
- MaraDNS: **PAS** de DNSSEC et gère partiellement IPv6
- Posadis: **PAS** de DNSSEC

Nous avons décidé d'éliminer Google cloud DNS de nos choix car payant et aussi dû au fait que beaucoup de choses sont gérés par Google. On configure le DNS par une interface visuelle facilement accessible. De ce fait une personne n'y connaissant rien peut très facilement y avoir accès et bousiller la configuration. 

Nous avons donc encore dans notre liste BIND, PowerDNS, Microsoft DNS et Secure64. Nous allons nous orienter vers une solution gratuite ce qui nous laisse le choix entre BIND9 et PowerDNS. Chacun a ses avantages et inconvénients mais nous avons décidé d'utiliser BIND9 .
- IPv6
- load balancing
- DNSSEC
- update dynamique entre les serveurs
- split horizon
- DNS over HTTPS
- beaucoup de ressources en ligne




Malgré le choix que nous avons fait (que nous recommandons) pour implémenter le DNS, la décision finale reviendra au client.


## Eléments de configuration (à compléter)

Pour installer la solution, voici les étapes qu'il faudra suivre : 

- [x]  
- [x]  
- [ ] 
- [ ] ... 
- [ ] ... 

