Ceci est l'analyse du DNS publique. Tout ce qui concerne les DNS privé, forwarder et resolver se trouve dans la section [Services internes](https://github.com/KeviinKeurvels/Admin2-Project/wiki/Analyse-services-internes).

# Besoins techniques
 
Nous devons mettre en place un name server qui réponds aux requêtes venant de l'extérieur, un soa publique. Celui-ci doit pouvoir indiquer les IP des machines suivantes : serveur web, serveur VoIP, serveur Mail. [1]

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

[2]


## Comparatif 

Nous voulons aussi mettre en place un service DNS interne (SOA privé, forwarder, resolver) et nous avons décidé d'utiliser le même type de serveur pour tous. Il nous faut donc un type de serveur qui puisse être serveur autoritaire, et servir de forwarder. Être cache est avantageux pour garder en mémoire des résultats de requêtes. Cela améliore la rapidité.

Google Cloud DNS est entièrement géré par Google. Nous ne pouvons donc pas prendre ce choix. On configure le DNS par une interface visuelle facilement accessible. De ce fait une personne n'y connaissant rien peut très facilement y avoir accès et bousiller la configuration. 

La présence de DNSSEC, DNS over HTTPS et TSIG permet plus de sécurité. Leur présence est du coup un grand plus.
Le principe de split horizon est très intéressant mais nous allons de toute manière séparer en deux le SOA en un SOA interne et un SOA externe. La présence de split horizon n'est donc pas obligatoire. L'utilisation de IPv6 est attirante pour les évolutions à venir.

La possibilité d'utiliser IPv6 est avantageuse dans le cas où notre client utilise IPv6 dans son réseau. L'avoir ou pas n'est pas forcément un élément qui va définir notre choix mais nous nous le notons quand même.

|   | Fonction | DNSSEC | TSIG | split horizon | DNS over HTTPS | IPv6 | Accessibilité |
|---|---|---|---|---|---|---|---|
| BIND [20][21][22] | Authoritative/Forwarder/Cache | oui | oui | oui | oui | oui | gratuit |
| PowerDNS [11][12] | Authoritative/Forwarder/Cache | oui | oui | oui | oui | oui | gratuit |
| Dnsmasq [3] | Cache | oui | non | partiel | / | oui | gratuit | 
| djbdns [4] | Différents types (forwarder+cache, Authoritative, blacklist, ...) | partiel | non | oui | non | partiel/oui | gratuit|
| KnotDNS [5] | Authoritative | oui | oui | oui | non | oui | gratuit |
| Microsoft DNS [7] | Authoritative/Forwarder/Cache | oui | oui | oui | non | oui | payant |
| NSD [8] | Authoritative | oui | oui | non | non | oui | gratuit |
| pdnsd [9] | Principalement utilisé pour le cache | non | partiel | partiel | / | oui | gratuit |
| MaraDNS [6][15] | Authoritative/Forwarder/Cache | non | non | non | / | partiel | gratuit |
| Posadis [10] | Authoritative/Forwarder/Cache | non | non | non | / | oui | gratuit |
| Secure64 [13][14][16]| Secure64 DNS Authority (authoritative) + Secure64 DNS Cache (forwarder + caching) | oui |  Authority oui, Cache non | oui | / | oui | payant |
| Unbound [17]| Forwarder/Cache | oui | non | oui | oui | oui | gratuit |
| Yadifa [18][19]| Authoritative | oui | oui | non | non | oui | gratuit |

[2]


**<ins>DNSSEC:</ins>**

Protocole de sécurité pour le DNS. Sécurise le canal de communication et les données de bout en bout. "DNSSEC signe cryptographiquement les enregistrements DNS et met cette signature dans le DNS." [23]

**<ins>TSIG:</ins>**

"Utilisé par le DNS pour fournir une forme d'authentification pour les mises à jour dynamique des DB DNS." Il y a un hachage unidirectionnel. [24]

**<ins>split horizon:</ins>**

Séparation physique ou logique des informations de DNS interne et DNS externe. On aura une paire d'adresses et en fonction de si la requête DNS vient de l'intranet ou de l'internet on répondra en donnant l'adresse IP privée ou publique. Similaire au principe d'utilisation d'un SOA interne et un SOA externe. [25]

Ajoute de la sécurité et de la confidentialité.
- On sépare les informations privées et publiques
- Avec une adresse privée, une machine dans l'intranet ne doit pas passer par un routeur pour en rejoindre une autre qui se trouve dans ce même intranet. -> limite le transfert d'informations pouvant être utilisé par quelqu'un de mal intentionné.

[25]

**<ins>DNS over HTTPS:</ins>**

Protocole permettant d'effectuer une résolution DNS à distance via HTTPS. Augmente la sécurité et la confidentialité (empêché le ["man-in-the-middle"](https://fr.wikipedia.org/wiki/Attaque_de_l%27homme_du_milieu)), ainsi que les performances. [26]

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

[20][21][22]

## Schéma

![schéma_DNS_pub](https://user-images.githubusercontent.com/94830560/166077490-6e7a0630-33f5-4fdc-b255-73ffb4e854af.png)

Schéma reprenant uniquement le DNS publique. Pour voir le Schéma entier du réseau cliquer [ici](https://github.com/KeviinKeurvels/Admin2-Project/wiki/Schéma-WoodyToys).

Le serveur SOA publique, ns.woodytoys.be, se trouve en DMZ car il est directement en contact avec l'extérieur du réseau. 

Quand une machine de l'extérieur du réseau (ex: ordinateur) veut atteindre une machine à l'intérieur du réseau il va envoyer une requête au SOA publique pour obtenir l'adresse IP de la machine qu'il souhaite atteindre. Il aura reçu l'IP du SOA publique d'un name server responsable de la zone supérieure.

On mets en place un pare-feu à l'entrée du réseau woodytoys.be pour le protéger de l'extérieur et filtrer les communications indésirables. Un deuxième pare-feu à l'entrée de la DMZ est mis en place pour la protéger de l'intérieur du réseau.



## Eléments de configuration 

Pour installer la solution, voici les étapes qu'il faudra suivre : 

- [X] Installer bind9 sur le serveur.
- [X] Configurer le fichier named.conf.
- [X] Configurer le fichier de zone du réseau.
- [X] Vérifier que le soa publique réponds à des requêtes venant de l'extérieur (ex : dig www.woodytoys.be)


## Bibliographie 
| N°  | Auteur | Date de rédaction | Date de consultation | Titre | Lien | 
|---|---|---|---|---|---|
| 1 |Virginie Van den Schrieck|22 février 2022| 7 Avril 2022 | Administration système et réseaux II Cahier des charges du projet | https://moodle.ephec.be/pluginfile.php/367381/mod_resource/content/0/Admin-II-Cdc-projet.pdf |
| 2 |La communauté mais validé par des administrateurs| 6 Avril 2022| 7 Avril 2022 | Comparison of DNS server software - Wikipedia | https://en.wikipedia.org/w/index.php?title=Comparison_of_DNS_server_software&oldid=1081208399|
| 3 |La communauté mais validé par des administrateurs |14 Janvier 2022| 7 Avril 2022 | dnsmasq - Wikipedia | https://en.wikipedia.org/w/index.php?title=Dnsmasq&oldid=1065606968 |
| 4 |La communauté mais validé par des administrateurs |25 Juin 2021 | 7 Avril 2022 | Djbdns - Wikipedia | https://en.wikipedia.org/w/index.php?title=Djbdns&oldid=1030416013 |
| 5 |La communauté mais validé par des administrateurs|30 Mars 2022| 7 Avril 2022 | Knot DNS - Wikipedia | https://en.wikipedia.org/w/index.php?title=Knot_DNS&oldid=1080091963 |
| 6 |La communauté mais validé par des administrateurs | 5 Décembre 2021 | 7 Avril 2022 | MaraDNS - Wikipedia| https://en.wikipedia.org/w/index.php?title=MaraDNS&oldid=1058687661 | 
| 7 |La communauté mais validé par des administrateurs| 15 Juin 2021| 7 Avril 2022 | Microsoft DNS - Wikipedia| https://en.wikipedia.org/w/index.php?title=Microsoft_DNS&oldid=1028660058|
| 8 |La communauté mais validé par des administrateurs| 31 Janvier 2022| 7 Avril 2022 | NSD - Wikipedia| https://en.wikipedia.org/w/index.php?title=NSD&oldid=1069130815 |
| 9 |La communauté mais validé par des administrateurs| 17 Aout 2020| 7 Avril 2022 | pdnsd - Wikipedia| hhttps://en.wikipedia.org/w/index.php?title=Pdnsd&oldid=973515175 |
| 10 |La communauté mais validé par des administrateurs|17 September 2021‎| 7 Avril 2022 | Posadis - Wikipedia | https://en.wikipedia.org/w/index.php?title=Posadis&oldid=1044830380 | 
| 11 |La communauté mais validé par des administrateurs|4 Avril 2022| 7 Avril 2022 | PowerDNS - Wikipedia| https://en.wikipedia.org/w/index.php?title=PowerDNS&oldid=1080951485 | 
| 12 |Inconnu|Inconnu| Site officiel PowerDNS | Site officiel PowerDNS | https://www.powerdns.com | 
| 13 |La communauté mais validé par des administrateurs|10 Février 2021 | 7 Avril 2022 | Secure64 Software - Wikipedia | https://en.wikipedia.org/w/index.php?title=Secure64_Software&oldid=1006074499 |
| 14 |Inconnu|Inconnu| 7 Avril 2022 | Secure64 DNS Cache - site officiel Secure64 | https://secure64.com/products/secure64-dns-cache/ |
| 15 |Inconnu|Inconnu| 7 Avril 2022 | Site officiel MaraDNS | https://maradns.samiam.org |
| 16 |Inconnu|Inconnu| 7 Avril 2022 | Secure64 DNS Authority - site officiel Secure64 | https://secure64.com/products/secure64-dns-authority/ |
| 17 |La communauté mais validé par des administrateurs|15 Décembre 2021| 7 Avril 2022 | Unbound (DNS server) - Wikipedia | https://en.wikipedia.org/w/index.php?title=Unbound_(DNS_server)&oldid=1085821613 |
| 18 |La communauté mais validé par des administrateurs|2 Mai 2022| 7 Avril 2022 | YADIFA - Wikipedia | https://en.wikipedia.org/wiki/YADIFA|
| 19 |Inconnu|Inconnu| 7 Avril 2022 | Site officiel yadifa | https://www.yadifa.eu | 
| 20 |Walter Parker, Richard Watson, Matt Muller, Yohannn Lepage, ... | 23 Avril 2022 | 7 Avril 2022 | Domain Name System (DNS): Which is better, Bind or PowerDNS? - Quora| https://www.quora.com/Domain-Name-System-DNS-Which-is-better-Bind-or-PowerDNS | 
| 21 |Inconnu|Inconnu| 7 Avril 2022 | BIND DNS: Pros, Cons and Alternatives | https://ns1.com/resources/bind-dns-pros-cons-and-alternatives| 
| 22 |Chris Buxton|14 Janvier 2020| 7 Avril 2022 | All About BIND DNS: Who, How, & Why | https://acloudguru.com/blog/engineering/all-about-bind-dns-who-how-why | 
| 23 |La communauté mais validé par des administrateurs|28 Mars 2022| 7 Avril 2022 | Domain Name System Security Extensions - Wikipedia | https://en.wikipedia.org/w/index.php?title=Domain_Name_System_Security_Extensions&oldid=1079728537 |
| 24 |La communauté mais validé par des administrateurs|31 Mars 2022| 7 Avril 2022 | TSIG - Wikipedia | https://fr.wikipedia.org/w/index.php?title=TSIG&oldid=192453829|
| 25 |La communauté mais validé par des administrateurs|27 Aout 2020| 7 Avril 2022 | Split-horizon DNS - Wikipedia | https://en.wikipedia.org/w/index.php?title=Split-horizon_DNS&oldid=975294102 |
| 26 |La communauté mais validé par des administrateurs|28 Novembre 2019| 7 Avril 2022 | DNS over HTTPS - Wikipedia | https://fr.wikipedia.org/w/index.php?title=DNS_over_HTTPS&oldid=164940964 |
