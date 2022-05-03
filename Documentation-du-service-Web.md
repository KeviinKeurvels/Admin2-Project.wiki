# Organisation des configurations 

Les fichiers de configuration du service Web se trouvent [ici](https://github.com/KeviinKeurvels/Admin2-Project/tree/176.96.231.159/configuration_web). 

Ils sont organisés de la manière suivante : 

- Les fichier html des 2 sites sont dans leurs répertoires respectifs dans le dossier **_.var.www.html_** (Exemple: pour le site _**b2b.woodytoys.be**_, il a son répertoire _**b2b**_)
- Le fichier de configuration du service Apache se trouve dans le répertoire _**/etc/apache2**_ et se nomme **_apache2.conf_**
- Les fichiers de configuration pour le virtual hosting (méthode pour mettre 2 sites web sur un même serveur) se trouve dans le répertoire _**/etc/apache2**_ et dans le sous répertoire **_sites-available_**
- Un exemple des fichiers de logs sont disponible pour bien montrer que chaque service doit avoir son répertoire avec ses logs propres. Ils se trouvent dans le dossier _**/var/log/apache2**_ et puis dans le sous répertoire correspondant au site voulu.

# Maintenance

## Procédure pour mettre à jour le logiciel serveur

* Tout d'abord, il faut faire un backup du fichier de configuration. Cela peut-être réalisé avec la commande suivante:   
**$ sudo cp /etc/apache2/apache2.conf /etc/apache2/apache2-backup.conf**  
* Ensuite il faut installer certains prérequis qui vont fournir des scripts utiles pour ajouter et supprimer des PPA (ajouter et de supprimer automatiquement des référentiels). Cela peut-être réalisé avec la commande suivante:   
**$ sudo apt-get install software-properties-common**
* Cette étape est la suite de la précédente. Il faut créer un répertoire pour les PPA d'Apache. Cela peut-être réalisé avec la commande suivante:   
**$ sudo add-apt-repository ppa:ondrej/apache2**
* Enfin, il faut mettre à jour le service Apache. Cela peut-être réalisé avec la commande suivante:   
**$ sudo apt-get upgrade apache2**
* Finalement, nous pouvons voir qu'Apache s'est bien mis à jour avec la commande suivante:   
**$ sudo apache2 -v**

## Procédure en cas d'ajout d'un nouvel utilisateur

Aucune commande ne devra être encodée car l'arrivé d'un nouvel utilisateur ne change rien au service.

## Procédure en cas de départ d'un employé

Aucune commande ne devra être encodée car le départ d'un employé ne change rien au service.

## Procédure en cas d'ajout d'une nouvelle page web

* La première chose à faire est de se rendre dans le répertoire **_/var/www/html_**
* Ensuite, il faudra aller dans le répertoire du site où l'on veut que la page soit ajoutée. Dans la configuration du début du réseau de l'entreprise, 2 dossiers sont disponibles: **_www_** (pour www.woodytoys.be) et **_b2b_** (pour b2b.woodytoys.be)
* Pour finir, la page pourra être déposée dans l'un des répertoires choisi à l'instruction précédente.
* **_ATTENTION_**: le service Apache devra être relancé via la commande suivante:  
**$ sudo apache2ctl restart**

## Procédure en cas d'ajout d'un nouveau site web

* La première chose à faire est de créer un répertoire dans le chemin **_/var/www/html_** qui aura le même nom que la première partie de l'intitulé du site web (par exemple, pour le site _**"test.woodytoys.be"**_, le répertoire s'appellera **test**)
* Après cela, vous pouvez mettre les fichiers HTML dans le répertoire créer à l'étape précédente  
* Ensuite, il faudra aller ajouter la configuration pour ce nouveau site web. Pour cela, rendez vous dans le répertoire qui a le chemin **_/etc/apache2/sites-available_** et créez un fichier portant le nom: **<la première partie de l'intitulé du site web>-woodytoys.conf** (par exemple, pour le site _**"test.woodytoys.be"**_, le fichier s'appellera **test-woodytoys.conf**
* Pour la configuration de ce fichier, il faudra copier la configuration présente dans le fichier par défaut s'intitulant **_000-default.conf_**. Vous devrez changer la configuration en fonction du besoin.  
Par exemple, voici une configuration pour l'exemple susmentionné d'un site s'appelant test.woodytoys.be:  

>         _**<VirtualHost *:80>**_
>                 _**# The ServerName directive sets the request scheme, hostname and port that**_
>                 _**# the server uses to identify itself. This is used when creating**_
>                 _**# redirection URLs. In the context of virtual hosts, the ServerName**_
>                 _**# specifies what hostname must appear in the request's Host: header to**_
>                 _**# match this virtual host. For the default virtual host (this file) this**_
>                 _**# value is not decisive as it is used as a last resort host regardless.**_
>                 _**# However, you must set it for any further virtual host explicitly.**_
>                 _**ServerName  test.woodytoys.be**_
>                 _**ServerAdmin webmaster@localhost**_
>                 _**DocumentRoot /var/www/html/b2b**_
>                 _**# Available loglevels: trace8, ..., trace1, debug, info, notice, warn,**_
>                 _**# error, crit, alert, emerg.**_
>                 _**# It is also possible to configure the loglevel for particular**_
>                 _**# modules, e.g.**_
>                 _**#LogLevel info ssl:warn**_
>                 _**ErrorLog ${APACHE_LOG_DIR}/test/error.log**_
>                 _**CustomLog ${APACHE_LOG_DIR}/test/access.log combined**_
>                 _**# For most configuration files from conf-available/, which are**_
>                 _**# enabled or disabled at a global level, it is possible to**_
>                 _**# include a line for only one particular virtual host. For example the**_
>                 _**# following line enables the CGI configuration for this host only**_
>                 _**# after it has been globally disabled with "a2disconf".**_
>                 _**#Include conf-available/serve-cgi-bin.conf**_
>         _**</VirtualHost>**_
>         _**# vim: syntax=apache ts=4 sw=4 sts=4 sr noe**_t

* Pour finir, dans le répertoire au chemin _**/var/log/apache2**_, un répertoire qui aura le même nom que la première partie de l'intitulé du site web (par exemple, pour le site _**"test.woodytoys.be"**_, le répertoire s'appellera **test**) devra être créé.
* Il ne reste plus qu'à copier les fichiers **_access.log_** et **_error.log_** dans le répertoire créé à l'étape juste avant.
* La dernière étape est de mettre la commande  **$ aendir <le nom du fichier de configuration>** pour activer la configuration sur le serveur.  
L'exemple, avec notre page test citée plus haut, la commande serait **$ aendir test-woodytoys.conf**
* **_ATTENTION_**: le service Apache devra être relancé via la commande suivante:  
**$ sudo apache2ctl restart**
# Troubleshooting

## Procédures et collecte d'information

En cas de dysfonctionnement, voici les éléments à observer pour trouver des informations de debug : 

- Vérifier les logs: les logs sont disponibles dans le répertoire du site web qui pose problème.  
Par exemple, pour le site web **_www.woodytoys.be_**, les logs se trouveront dans les fichiers **_/var/log/apache2/www_**.  
**_ATTENTION_**: 2 fichiers sont disponibles:
* _**access.log**_ pour voir toutes les tentatives d'accès au site web
* _**error.log**_ pour voir toutes les autres erreurs qui auraient pu arriver
- Procédure de test 1 : Taper la commande "ping www.l1-3.ephec-ti.be" et puis taper la commande "ping b2b.l1-3.ephec-ti.be" pour tester la joignabilité du service.  Si on n'arrive pas à le joindre l'un mais qu'on sait joindre l'autre: Le problème vient de la configuration du site qu'on arrive pas à joindre sinon, le problème vient d'ailleurs.  
- Procédure de test 2 : Taper la commande "netstat -nltpu" pour voir si le serveur écoute sur le port 80 en TCP.  Si il n'écoute pas: Le problème vient du fait que l'écoute sur les ports a été mal configuré pour le serveur Apache. 
- Procédure de test 3 : Taper la commande "apachectl configtest" pour voir si toutes les configurations ont bien été écrites et qu'il n'y a pas de problème de syntaxe.  Si cela vous renvoi "Syntax error" avec un message expliquant l'erreur: Le problème vient du fait que un des fichiers de configuration a été mal écrit.  

## Erreurs fréquentes

- Oubli d'activer la configuration des sites pour qu'elles soient actives =>  La page demandée ne s'affiche pas
- Oubli de créer des fichiers de logs pour chacun des sites => le serveur Apache ne veut pas se lancer
- Oubli de préciser le dossier dans lequel se trouve les fichiers HTML d'un site en particulier => affiche la page HTML par défaut qui n'est pas celle que l'on désire
- Ajout, en fin de chemin de la spécification des documents HTML, de **index.html** => le serveur Apache ne veut pas se lancer






