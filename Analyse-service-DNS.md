# Besoins techniques

Traduction du CdC en besoins techniques.  

Notre client, Mr Cooper, souhaiterait pour son réseau trois fonctionnalités principales:
1. Un accès à internet pour tous les utilisateur sdu réseau interne.
2. Un accès à l'intranet (services internes) pour tous les utilisateurs du réseau interne.
3. Un accès au site web de l'entreprise, www.woodytoys.be, par toute personne externe au réseau.

Nous devons mettre en place:
- Un resolver : Effectue des requêtes vers le SOA interne pour l'accès intranet + vers des SOA en dehors du domaine pour l'accès internet

- Un serveur responsable pour la zone du domaine woodytoys.be (SOA privé). Il n'y a pas de sous-domaines, il ne faut donc pas d'autres name servers responsable pour des sous-domaines.

- Un serveur responsable de la zone qui répond aux requêtes venant de l'extérieur (SOA publique).


Il est également envisageable d'utiliser un Forwarder ainsi qu'un Proxy HTTP pour augmenter la sécurité. Cet aspect sera vu plus tard pour la sécurisation du DNS.

"L’entreprise souhaite ne pas dépendre de fournisseurs de services extérieurs pour la résolution de noms." [1](https://github.com/KeviinKeurvels/Admin2-Project/wiki/Bibliographie)


# Identification et comparaison des solutions possibles


## Descriptif des solutions possibles
- A. BIND: authoritative + resolver + cache
- B. PowerDNS: authoritative + resolver + cache
- C. Google cloud DNS : DNS externe géré par Google
- D. Dnsmasq: serveur de cache DNS 
- E. djbdns: plusieurs types de serveurs différents (revolver+cache, Authoritative, blacklist, ...)
- F. KnotDNS: authoritative
- G. Microsoft DNS: authoritative + resolver + cache
- H. NSD: authoritative
- I. pdnsd: principalement utilisé pour le cache.
- J. MaraDNS: authoritative + resolver + caching
- K. Posadis: authoritative + resolver + caching
- L. Secure64: Secure64 DNS Authority (authoritative) + Secure64 DNS Cache (resolver + caching)
- M. Unbound:  resolver + caching
- N. Yadifa: authoritative


## Comparatif 

**_BIND9:_**
>- DNSSEC 
>- TSIG
>- gère IPv6
>- split horizon
>- DNS over HTTPS
>- gratuit

**_PowerDNS:_**
>- DNSSEC
>- TSIG
>- gère IPv6
>- DNS over HTTPS
>- gratuit

**_Google Cloud DNS:_**
>- géré par Google !
>- payant, [prix](https://cloud.google.com/dns/pricing)

**_Dnsmasq:_**
>- DNSSEC
>- gère IPv6
>- gratuit

**_djbdns:_**
>- split horizon
>- gratuit 
>- gère partiellement IPv6
>- **PAS** de TSIG, ni DNS over HTTPS
>- DNSSEC partiel
> dbndns, un fork de djbdns, gère complètement IPv6

**_KnotDNS:_**
>- DNSSEC
>- TSIG
>- gère IPv6
>- split horizon
>- **PAS** de DNS over HTTPS
>- gratuit

**_Microsoft DNS:_**
>- DNSSEC
>- TSIG
>- gère IPv6
>- split horizon
>- DNS over HTTPS
>- payant, [prix](https://azure.microsoft.com/en-us/pricing/details/dns/)

**_NSD:_**
>- DNSSEC
>- TSIG
>- gère IPv6
>- **PAS** de split horizon, ni DNS over HTTPS
>- gratuit

**_pdnsd:_**
>- gère IPv6
>- TSIG partiel
>- **PAS** de DNSSEC
>- split horizon partiel
>- gratuit

**_MaraDNS:_**
>- IPv6 partiel
>- **PAS** de DNSSEC, TSIG et split horizon
>- gratuit

**_Posadis:_**
>- gère IPv6
>- **PAS** de DNSSEC, TSIG et split horizon
>- gratuit

**_Secure64 DNS:_**
>- DNSSEC
>- TSIG pour Authority mais **PAS** pour Cache
>- IPv6
>- split horizon
>- payant

**_Unbound:_**
>- DNSSEC
>- IPv6
>- split horizon
>- DNS over HTTPS
>- **PAS** de TSIG

**_YADIFA:_**
>- DNSSEC
>- IPv6
>- TSIG
>- **PAS** de split horizon, ni DNS over HTTPS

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

>### BIND9

Nous avons besoin de serveurs authoritative et resolver. Nous pensons qu'il est mieux que ces deux serveurs aient le même software/ soient de même type. Cela supprime déjà Dnsmasq, KnotDNS, NSD, pdnsd, Unbound et Yadifa de notre liste.

DNSSEC et DNS over HTTPS permettent plus de sécurité. Leur présence est du coup un grand plus.
Le principe de split horizon est très intéressant mais nous allons de toute manière séparer en deux le SOA en un SOA interne et un SOA externe. La présence de split horizon n'est donc pas obligatoire. L'utilisation de IPv6 est attirante pour les évolutions à venir.
On enlève donc de notre liste:
- djbdns: **PAS** de DNS over HTTPS, gère IPv6 et DNSSEC partiellement
- MaraDNS: **PAS** de DNSSEC et gère partiellement IPv6
- Posadis: **PAS** de DNSSEC

Nous avons décidé d'éliminer Google cloud DNS de nos choix car payant et aussi dû au fait que beaucoup de choses sont gérées par Google. On configure le DNS par une interface visuelle facilement accessible. De ce fait une personne n'y connaissant rien peut très facilement y avoir accès et bousiller la configuration. 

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

- [ ] Créer trois containers docker bind9.
- [ ] Configurer le fichier named.conf du soa publique.
- [ ] Configurer le fichier named.conf du soa privé.
- [ ] Configurer le fichier named.conf du forwarder (pour l'accès internet).
- [ ] Configurer le fichier de zone du réseau pour le soa publique.
- [ ] Configurer le fichier de zone du réseau pour le soa privé.
- [ ] Vérifier que le soa publique et privé répondent aux requêtes DNS.
- [ ] Vérifier que le forwarder transmets bien les requêtes à d'autres serveurs DNS de plus haut niveau (et qu'on reçoit une réponse de ceux-ci). 

