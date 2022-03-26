# Besoins techniques

Traduction du CdC en besoins techniques.  

Notre client, Mr Cooper, souhaiterais pour son réseau trois fonctionnalités principales:
1. Un accès à internet pour tous les utilisateur du réseau interne.
2. Un accès à l'intranet (services internes) pour tous les utilisateur du réseau interne.
3. Un accès au site web de l'entreprise, www.woodytoys.be, par toute personne externe au réseau.

Nous devons mettre en place:
- Un resolver : Effectue des requêtes vers le SOA interne pour l'accès intranet + vers des SOA en dehors du domaine pour l'accès internet

- Un serveur responsable pour la zone du domaine woodytoys.be. Il n'y a pas de sous-domaines, il ne faut donc pas d'autres name servers responsable.


Il est également envisageable d'utiliser un Forwarder ainsi qu'un Proxy HTTP pour augmenter la sécurité. Cet aspect sera vu plus tard pour la sécurisation du DNS.

"L’entreprise souhaite ne pas dépendre de fournisseurs de services extérieurs pour la résolution de noms." [1](https://github.com/KeviinKeurvels/Admin2-Project/wiki/Bibliographie)


# Identification et comparaison des solutions possibles

-> Type de serveur DNS ? Type d'hébergement (NAS, Container sur un NAS, ....) ?

Par ex : 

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


## Comparatif (non finalisé)

| Solution |Prix par an  	|Taille	|  Backup 	|   Autre	|
|---   |---	|---	|---	|---	|
| A     |   	|   	|   	|   	|
| B  	|   	|   	|   	|   	|
| C  	|   	|   	|   	|   	|
| D  	|   	|   	|   	|   	|


**_BIND9:_**

**_PowerDNS:_**

**_Google Cloud DNS:_**

**_Dnsmasq:_**

**_djbdns:_**

**_KnotDNS:_**

**_Microsoft DNS:_**

**_NSD:_**

**_pdnsd:_**

**_MaraDNS:_**

**_Posadis:_**

**_Secure64 DNS:_**

**_Unbound:_**

**_YADIFA:_**

## Choix, descriptif précis et justification de la solution

Suite à l'analyse, nous préconisons la solution du NAS parce que <argument 1> et <argument 2>.  Le modèle XX avec des disques durs YY paraît particulièrement adapté au client parce que <argument 3> et <argument 4>.  Le NAS possède en plus un serveur web permettant de consulter les photos depuis l'extérieur du réseau domestique du client.  (etc.) 


## Eléments de configuration

Pour installer la solution, voici les étapes qu'il faudra suivre : 

- [x] Installer les disques durs dans les slots prévus. 
- [x] Connecter le NAS au réseau local et le démarrer.  Y accéder depuis le navigateur d'un autre poste via l'adresse xx.xx.xx.xx, et suivre la procédure d'installation. 
- [ ] Sur le PC du client, installer le logiciel ZZZZ pour permettre l'intégration du NAS à l'explorateur de fichiers
- [ ] ... 
- [ ] ... 

