Ceci est l'analyse du DNS publique. Tout ce qui concerne les DNS privé, forwarder et resolver se trouve dans la section [Services internes](https://github.com/KeviinKeurvels/Admin2-Project/wiki/Analyse-services-internes).

# Besoins techniques
 
Nous devons mettre en place un name server qui réponds aux requêtes venant de l'extérieur, un soa publique. Celui-ci doit pouvoir indiquer les IP des machines suivantes : serveur web, serveur VoIP, serveur Mail.

# Identification et comparaison des solutions possibles


## Descriptif des solutions possibles
- A. BIND: authoritative + forwarder + cache
- B. PowerDNS: authoritative + forwarder + cache
- C. Google cloud DNS : DNS externe géré par Google
- D. Dnsmasq: serveur de cache DNS 
- E. djbdns: plusieurs types de serveurs différents (forwarder+cache, Authoritative, blacklist, ...)
- F. KnotDNS: authoritative
- G. Microsoft DNS: authoritative + forwarder + cache
- H. NSD: authoritative
- I. pdnsd: principalement utilisé pour le cache.
- J. MaraDNS: authoritative + forwarder + caching
- K. Posadis: authoritative + forwarder + caching
- L. Secure64: Secure64 DNS Authority (authoritative) + Secure64 DNS Cache (forwarder + caching)
- M. Unbound:  forwarder + caching
- N. Yadifa: authoritative


## Comparatif 

Nous voulons aussi mettre en place un service DNS interne (SOA privé, forwarder, resolver) et nous avons décidé d'utiliser le même type de serveur pour tous. Il nous faut donc un type de serveur qui puisse être serveur autoritaire, et servir de forwarder. Être cache est avantageux pour garder en mémoire des résultats de requêtes. Cela améliore la rapidité.

Google Cloud DNS est entièrement géré par Google. Nous ne pouvons donc pas prendre ce choix. On configure le DNS par une interface visuelle facilement accessible. De ce fait une personne n'y connaissant rien peut très facilement y avoir accès et bousiller la configuration. 

La présence de DNSSEC, DNS over HTTPS et TSIG permet plus de sécurité. Leur présence est du coup un grand plus.
Le principe de split horizon est très intéressant mais nous allons de toute manière séparer en deux le SOA en un SOA interne et un SOA externe. La présence de split horizon n'est donc pas obligatoire. L'utilisation de IPv6 est attirante pour les évolutions à venir.

La possibilité d'utiliser IPv6 est avantageuse dans le cas où notre client utilise IPv6 dans son réseau. L'avoir ou pas n'est pas forcément un élément qui va définir notre choix mais nous nous le notons quand même.

|   | Fonction | DNSSEC | TSIG | split horizon | DNS over HTTPS | IPv6 | Accessibilité |
|---|---|---|---|---|---|---|---|
| BIND | Authoritative/Forwarder/Cache | oui | oui | oui | oui | oui | gratuit |
| PowerDNS | Authoritative/Forwarder/Cache | oui | oui | oui | oui | oui | gratuit |
| Dnsmasq | Cache | oui | non | partiel | / | oui | gratuit |
| djbdns | Différents types (forwarder+cache, Authoritative, blacklist, ...) | partiel | non | oui | non | partiel/oui | gratuit|
| KnotDNS | Authoritative | oui | oui | oui | non | oui | gratuit |
| Microsoft DNS | Authoritative/Forwarder/Cache | oui | oui | oui | non | oui | payant |
| NSD | Authoritative | oui | oui | non | non | oui | gratuit |
| pdnsd | Principalement utilisé pour le cache | non | partiel | partiel | / | oui | gratuit |
| MaraDNS | Authoritative/Forwarder/Cache | non | non | non | / | partiel | gratuit |
| Posadis | Authoritative/Forwarder/Cache | non | non | non | / | oui | gratuit |
| Secure64 | Secure64 DNS Authority (authoritative) + Secure64 DNS Cache (forwarder + caching) | oui |  Authority oui, Cache non | oui | / | oui | payant |
| Unbound | Forwarder/Cache | oui | non | oui | oui | oui | gratuit |
| Yadifa | Authoritative | oui | oui | non | non | oui | gratuit |



**<ins>DNSSEC:</ins>**

Protocole de sécurité pour le DNS. Sécurise le canal de communication et les données de bout en bout. "DNSSEC signe cryptographiquement les enregistrements DNS et met cette signature dans le DNS."

**<ins>TSIG:</ins>**

"Utilisé par le DNS pour fournir une forme d'authentification pour les mises à jour dynamique des DB DNS." Il y a un hachage unidirectionnel.

**<ins>split horizon:</ins>**

Séparation physique ou logique des informations de DNS interne et DNS externe. On aura une paire d'adresses et en fonction de si la requête DNS vient de l'intranet ou de l'internet on répondra en donnant l'adresse IP privée ou publique. Similaire au principe d'utilisation d'un SOA interne et un SOA externe.

Ajoute de la sécurité et de la confidentialité.
- On sépare les informations privées et publiques
- Avec une adresse privée, une machine dans l'intranet ne doit pas passer par un routeur pour en rejoindre une autre qui se trouve dans ce même intranet. -> limite le transfert d'informations pouvant être utilisé par quelqu'un de mal intentionné.

**<ins>DNS over HTTPS:</ins>**

Protocole permettant d'effectuer une résolution DNS à distance via HTTPS. Augmente la sécurité et la confidentialité (empêché le ["man-in-the-middle"](https://fr.wikipedia.org/wiki/Attaque_de_l%27homme_du_milieu)), ainsi que les performances.

## Choix, descriptif précis et justification de la solution


Comme dit plus haut nous supprimons Google Cloud DNS des choix car tout est entièrement géré par Google.
En voulant prendre un serveur DNS pouvant servir supprime déjà Dnsmasq, KnotDNS, NSD, pdnsd, Unbound et Yadifa de notre liste.

On enlève également des choix:
- djbdns: **PAS** de DNS over HTTPS, gère IPv6 et DNSSEC partiellement
- MaraDNS: **PAS** de DNSSEC et gère partiellement IPv6
- Posadis: **PAS** de DNSSEC

Nous avons donc encore dans notre liste BIND, PowerDNS, Microsoft DNS et Secure64. Nous allons nous orienter vers une solution gratuite ce qui nous laisse le choix entre BIND9 et PowerDNS. Chacun a ses avantages et inconvénients mais nous avons décidé d'utiliser BIND9 .

>### BIND9
- IPv6
- load balancing
- DNSSEC
- update dynamique entre les serveurs
- split horizon
- DNS over HTTPS
- beaucoup de ressources en ligne




## Eléments de configuration (à compléter)

Pour installer la solution, voici les étapes qu'il faudra suivre : 

- [X] Installer bind9 sur le serveur.
- [X] Configurer le fichier named.conf.
- [X] Configurer le fichier de zone du réseau.
- [X] Vérifier que le soa publique réponds à des requêtes venant de l'extérieur (ex : dig www.woodytoys.be)


## Bibliographie 
| N°  | Auteur | Date | Titre | Lien | 
|---|---|---|---|---|
| 1 |La communauté mais validé par des administrateurs|5 Mai 2021| Asterisk (logiciel) - Wikipedia | https://fr.wikipedia.org/wiki/Asterisk_(logiciel) |
| 2 |Jim Van Meggelen|Août  2007| Asterisk: The Future of Telephony, 2nd Edition | https://www.oreilly.com/library/view/asterisk-the-future/9780596510480/ch08.html|
| 3 |Inconnu |23 Décembre 2020| Comparatifs des logiciels VoIP - Kamailio | https://open-source-guide.com/Solutions/Infrastructure/Voip-telephonie/Kamailio |
| 4 |Inconnu |Inconnu | Elastix Setup Guide | https://www.whichvoip.com/articles/elastix-setup-guide.htm |
| 5 |La communauté mais validé par des administrateurs|5 Avril 2022| Elastix - Wikipedia | https://en.wikipedia.org/wiki/Elastix |
| 6 |Inconnu |Inconnu | FreeSWITCH : Avis Clients, Tarif, Fonctionnalités & Alternatives| https://www.comparatif-logiciels.fr/logiciel/freeswitch/ | 
| 7 |La communauté mais validé par des administrateurs|20 Janvier 2022| FreeSWITCH - Wikipedia (Anglais)| https://en.wikipedia.org/wiki/FreeSWITCH|
| 8 |La communauté mais validé par des administrateurs|11 Mars 2022| FreeSWITCH- Wikipedia (Français)| https://fr.wikipedia.org/wiki/FreeSWITCH |
| 9 |Brian Segal|15 Février 2021| Guide to the Public Switched Telephone Network (PSTN)| https://telnyx.com/resources/what-is-pstn |
| 10 |joel (pseudo)|17 Octobre 2016| Installation et Configuration d’Elastix | https://www.tutos.atomit.fr/2016/10/installation-et-configuration-delastix/ | 
| 11 |La communauté mais validé par des administrateurs|1 Avril 2022| Linphone - Wikipedia| https://fr.wikipedia.org/wiki/Linphone | 
| 12 |Inconnu|14 Juin 2021| Liste des modules pour Elastix | https://elastix.lumc.nl/doxygen/modules.html |
| 13 |La communauté mais validé par des administrateurs|23 Août 2021| Kamailio - Wikipedia | https://en.wikipedia.org/wiki/Kamailio |
| 14 |Peter Dunkley|Inconnu| Modules Kamailio | http://www.kamailio.net/docs/modules/5.2.x/modules/websocket.html |
| 15 |Inconnu|Inconnu| Modules Linphone| https://download.linphone.org/releases/docs/liblinphone/4.5/c/modules.html |
| 16 |La communauté mais validé par des administrateurs|27 Mai 2013| OpenSIPS - Wikipedia | https://fr.wikipedia.org/wiki/OpenSIPS |
| 17 |Inconnu|2020| Site officiel de FreeSWITCH | https://freeswitch.com |
| 18|Inconnu|2020| Site officiel Linphone | https://linphone.org/ |
| 19 |Inconnu|23 Avril 2022| Site officiel OpenSIPS | https://www.opensips.org | 
| 20 |Inconnu|Inconnu| Site officiel de Yate | http://yate.ro | 
| 21 |Inconnu|Inconnu| Qu'est ce qu'un système PBX ? | https://voxsun.com/fr/news/quest-ce-quun-systeme-pbx/ | 
| 22 |Inconnu|3 Avril 2013| Yate documentation officielle | https://docs.yate.ro/wiki/VoIP_Client |
