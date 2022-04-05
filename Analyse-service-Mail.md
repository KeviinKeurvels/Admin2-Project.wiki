# Besoins techniques

Traduction du CdC en besoins techniques.  

Notre client, Mr Cooper, souhaiterait:
* que chacun de ses employés aient une adresses email au format **nom.prenom@woodytoys.be**
* avoir deux adresses mails fixes: **contact@woodytoys.be** redirigée vers la secrétaire et **b2b@woodytoys.be** redirigée vers les commerciaux
*  que ses employés puissent consulter leurs mail via un client mail classique de type lourd et à distance.

Nous devons mettre en place:
1. un système d'envoi de mails à distance
2. un système de lecture de mails à distance
3. un système de stockage de mails (mailbox)
4. chiffrer l'envoi et la lecture de mails


Il est également envisageable d'utiliser un filtrage de spams tel que **SpamAssassin** pour ne pas réduire la possibilité d'avoir un afflux de spams dans le réseau.

# Identification et comparaison des solutions possibles


## Descriptif des solutions possibles
- A. mail: MUA qui peut envoyer des mails mais ne peut pas en récupérer (indisponibilité de faire de l'IMAP ou du POP)
- B. mutt: MUA qui peut envoyer des mails et peut en récupérer facilement
- C. Alpine: MUA écrit par l'Université de Washington qui est basé sur Pine et qui est libre.
- D. Fetchmail :  MRA que l'on retrouve sur beaucoup de systèmes d'exploitation de type UNIX.
- E. Dovecot: serveur POP et IMAP (MAA) permettant aussi de faire du MDA 
- F. procmail: MDA permettant de filtrer les courriels entrants (filtrer les spams, expéditeurs) 
- G. Sendmail: MTA descendant du logiciel ARPANET Delivermail et par défaut sur les systèmes Unix
- H. Postfix: MTA comme une alternative plus rapide, plus facile à administrer et plus sécurisée que l'historique Sendmail.
- I. Roundcube: Webmail écrit en PHP et Javascript

**_Légende_**
* **MUA: logiciel client en console interne**
* **MAA: logiciel client permettant l'accés aux mails à distances**
* **MRA: logiciel client permettant la consultation de mails à distance**
* **MTA: connexion entre 2 MUAs**
* **MSA: authentification d'un client**
* **MDA: stockage de mails**


## Comparatif 

**_mail:_**
>- fonctionne avec du SMTP
>- indisponibilité de faire de l'IMAP
>- indisponibilité de faire du POP
>- mode console uniquement
>- gratuit

**_mutt:_**
>- fonctionne avec du SMTP
>- fonctionne avec de l'IMAP et/ou du POP
>- facile à mettre en place et à utiliser
>- mode console uniquement
>- gratuit

**_Alpine:_**
>- fonctionne avec du SMTP
>- fonctionne avec de l'IMAP et/ou du POP
>- mode console uniquement
>- très puissant
>- gratuit

**_Fetchmail:_**
>- fonctionne avec de l'IMAP et/ou du POP
>- ne fonctionne pas avec du SMTP
>- gère IPv6
>- gratuit

**_Dovecot:_**
>- fait des requêtes POP ou IMAP
>- gère IPv6, SSl et TLS
>- peut aussi stocker des mails
>- gratuit 

**_procmail:_**
>- distributeur de mails
>- filtrage pour éliminer le spam
>- plus de mise à jour depuis 2001
>- gratuit

**_Sendmail:_**
>- fait des requêtes SMTP
>- mis par défaut sur les systèmes Unix
>- pas trop sécurisé
>- gratuit

**_Postfix:_**
>- fait des requêtes SMTP
>- beaucoup plus sécurisé que Sendmail
>- plus rapide que Sendmail
>- plus facile à administrer que Sendmail
>- prend en charge IPv6
>- gratuit

**_Roundcube:_**
>- Webmail
>- fait des requêtes IMAP uniquement
>- écrit en PHP et en Javascript
>- gratuit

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

