# Besoins techniques

Traduction du CdC en besoins techniques.  

Notre client, Mr Cooper, souhaiterais pour son entreprise avoir 2 sites web:
* Un site vitrine présentant tous les produits (www.woodytoys.be)
* Un site de vente en ligne B2B réservé aux revendeurs (b2b.woodytoys.be)

Nous devons mettre en place:
- Un serveur contenant tous les fichiers pour les 2 sites web. Ils devront être joignable depuis toute l'entreprise et depuis l'extérieur. Une base de données devra aussi être connectée pour le site réservé aux revendeurs.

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
>- Peut gérer des des fonctionnalités supplémentaires telles que l'interprétation du langages (Perl, PHP, Python et Ruby), l'utilisation de serveur proxy, etc..
>- Plusieurs interfaces graphiques sont disponibles pour configurer le serveur
>- Prend en charge le contenu dynamique et statique

**_Nginx:_**
>- Mises à jour fréquentes
>- Très utilisé
>- MultiProcessing Module
>- Asynchrone
>- Gratuit
>- Axé Thread
>- Peut être un proxy inverse
>- Prend en charge le contenu statique mais requiert un processus externe pour gérer le dynamique (PHP)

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

* **SingleProcessing Modules**:  les applications et le système sont tous exécutés dans un seul processus, qui appartient à l'interface utilisateur système.
* **MultiProcessing Modules**:  permettent à l'utilisateur de choisir les fonctionnalités, les caractéristiques ou les modules qu'il souhaite inclure dans une demande de serveur. Les modules chargent ensuite ces requêtes au moment de la compilation ou de l'exécution.
## Choix, descriptif précis et justification de la solution

>### Apache

Nous avons choisi Apache comme server Web car celui-ci est open source, gratuit et très performant.

Pour le serveur web, il est préférable qu'il utilise un multiprocessing car cela nous permettra de créer plusieurs processus séparés. Nous pouvons donc supprimé : 

* Microsoft_IIS
* Lighttpd

Ensuite, il faut qu'on puisse se renseigner sur le sujet, c'est-à-dire qu'il soit assez utilisé pour qu'il y ait de la documentation en suffisance. Même si OpenResty et Litespeed sont souvent utilisés, ceux qui reviennent le plus sont Nginx et Apache. Nous avons donc décidé de retirer Openresty et Litespeed.

Il ne nous reste plus que Apache et Nginx, Nginx est plus axé thread c'est-à-dire qu'il va traiter plusieurs requêtes dans un seul thread et Apache est plus axé processus c'est-à-dire qu'il va allouer un thread pour chaque requête.

Nginx est plus performant pour gérer du contenu statique mais ne peut pas gérer du contenu dynamique tandis qu'Apache le fait mais est moins performant pour le contenu statique. Nous avons donc décidé de choisir Apache car il satisfait tous nos besoins.

## Eléments de configuration (à compléter)

Pour installer la solution, voici les étapes qu'il faudra suivre : 

- [x] Installer Apache2 sur le serveur
- [x] Configurer Apache2 pour faire fonctionner un des sites demandés 
- [x] Faire du virtual hosting pour mettre les 2 sites web sur le même serveur 
- [x] Faire attention que chaque site web a ses fichiers de logs (dans des répertoires différents) 
- [ ] Tester qu'un client interne à la société ait bien accès aux sites web 

