# Maintenance

## Mise en place d'une connexion SSH
(Explication générale + comment faire)

## Installation de Docker

## Mise à jour des packets

## Organisation des fichiers
(Github, organisation des Dockerfiles et dossier/fichiers, pour la plupart on utilise des volumes)

## Gestion des utilisateurs
(Voir les utilisateurs utilisés pour chaque service. Sont ils communs ?)

## Maintenance des différents services
(Petit résumé + lien vers les documentations)

# Guide de déploiement

## Récupération des fichiers
(git clone, git switch, ...)

## Lancements des containers

## Modifications des configurations
(Pour correspondre au réseau qu'on a, on doit possiblement modifier: fichiers DNS, samba(Les répertoires partagés existants), mail, ...)
-> Petite explication + Lien vers les documentations

## Etapes supplémentaires
(Mount Samba, création de nouveaux utilisateurs, ...)


# Bibliographie
| N°  | Auteur | Date de rédaction | Date de consultation | Titre | Lien | 
|---|---|---|---|---|---|
| 1 |Hostinger - Ismail|19 Mai 2022| 13 Juillet 2022 | Comment installer et configurer Docker sur Ubuntu 18.04 | https://www.hostinger.fr/tutoriels/installer-docker-sur-ubuntu |
| 2 |Borislav Tonev| 17 Février 2022| 13 Juillet 2022 | What is Docker and How To Install it on a VPS? | https://www.scalahosting.com/blog/what-is-docker-and-how-to-install-it-on-a-vps/|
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