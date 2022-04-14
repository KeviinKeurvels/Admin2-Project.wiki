# Besoins techniques

Traduction du CdC en besoins techniques.  

Notre client, Mr Cooper, souhaiterais pour son entreprise avoir 2 sites web:
* Un site vitrine présentant tous les produits (www.woodytoys.be)
* Un site de vente en ligne B2B réservé aux revendeurs (b2b.woodytoys.be)

Nous devons mettre en place:
- Un serveur contenant tous les fichiers pour les 2 sites web. Ils devront être joignable depuis tout l'entreprise et depuis l'extérieur. Une base de données devra aussi être connectée pour le site réservé aux revendeurs.

# Identification et comparaison des solutions possibles


## Descriptif des solutions possibles
- A. Apache – HTTPS + CGI & FCGI
- B. Nginx –  HTTPS + FCGI
- C. Lighttpd – HTTPS + CGI & FCGI
- D. Microsoft-IIS – HTTPS + FCGI
- E. LiteSpeed – HTTPS + CGI & FCGI
- F. OpenResty - HTTP


## Comparatif 

**_Apache:_**
>- Mises à jour fréquentes
>- Très utilisé
>- MultiProcessing Module
>- Asynchrone
>- Gratuit
>- Axé requêtes

**_Nginx:_**
>- Mises à jour fréquentes
>- Très utilisé
>- MultiProcessing Module
>- Asynchrone
>- Gratuit
>- Axé Thread

**_Lighttpd:_**
>- Asynchrone
>- SingleProcessing Module
>- Gratuit

**_Microsoft-IIS:_**
>- Asynchrone
>- SingleProcessing Module
>- Gratuit

**_Litespeed:_**
>- Mises à jour fréquentes
>- Très utilisé
>- MultiProcessing Module
>- Asynchrone
>- Gratuit

**_OpenResty:_**
>- Mises à jour fréquentes
>- Très utilisé
>- Asynchrone
>- Gratuit
>- utilise NginX

## Choix, descriptif précis et justification de la solution

>### Apache

Nous avons choisi Apache comme server Web car celui-ci est open source, gratuit et très performant.



Malgré le choix que nous avons fait (que nous recommandons) pour implémenter le DNS, la décision finale reviendra au client.


## Eléments de configuration (à compléter)

Pour installer la solution, voici les étapes qu'il faudra suivre : 

- [x] Installer Apache2 sur le serveur
- [x] Configurer Apache2 pour faire fonctionner un des sites demandés 
- [x] Faire du virtual hosting pour mettre les 2 sites web sur le même serveur 
- [x] Faire attention que chaque site web a ses fichiers de logs (dans des répertoires différents) 
- [ ] Tester qu'un client interne a la société ait bien accès aux sites web 

