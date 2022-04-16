# Organisation des configurations 

Les fichiers de configuration du service Web se trouvent [ici](https://github.com/KeviinKeurvels/Admin2-Project/tree/176.96.231.159/configuration_web). 

Ils sont organisés de la manière suivante : 

- Les fichier html des 2 sites sont dans leurs répertoire respectif dans le dossier **_.var.www.html_** (Exemple: pour le site b2b.woodytoys.be, il a son répertoire b2b)
- Le fichier de configuration du service Apache se trouve dans le répertoire _**.etc.apache2**_ et se nomme **_apache2.conf_**
- Les fichiers de configuration pour le virtual hosting (méthode pour mettre 2 sites web sur un même serveur) se trouve dans le répertoire _**.etc.apache2**_ et dans le sous répertoire **_sites-available_**
- Un exemple des fichiers logs sont disponible pour bien montrer que chaque service doit avoir son répertoire avec ses logs propres. Ils se trouvent dans le dossier _**.var.log.apache2**_ et puis dans le sous répertoire correspondant au site voulu.

# Maintenance

## Procédure pour mettre à jour le(s) logiciel(s) serveur

* Tout d'abord, il faut faire un backup du fichier de configuration. Cela peut-être réalisé avec la commande suivante:   
**$ sudo cp /etc/apache2/apache2.conf /etc/apache2/apache2-backup.conf**  
* Ensuite il faut installer certains prérequis qui vont fournir des scripts utiles pour ajouter et supprimer des PPA (ajouter et de supprimer automatiquement des référentiels). Cela peut-être réalisé avec la commande suivante:   
**$ sudo apt-get install software-properties-common**
* Cette étape est la suite de la précédente. Il faut créer un répertoire pour les PPA d'Apache. Cela peut-être réalisé avec la commande suivante:   
**$ sudo add-apt-repository ppa:ondrej/apache2**
* Enfin, il faut mettre à jour le service Apache. Cela peut-être réalisé avec la commande suivante:   
**$ sudo apt-get upgrade**
* Finalement, nous pouvons voir qu'Apache s'est bien mis à jour avec la commande suivante:   
**$ sudo apache2 -v**

## Procédure en cas d'ajout d'un nouvel utilisateur

Aucune commande ne devra être encodée car l'arrivé d'un nouvel utilisateur ne change rien au service.

## Procédure en cas de départ d'un employé

Aucune commande ne devra être encodée car le départ d'un employé ne change rien au service.

## Procédure en cas d'ajout d'une nouvelle page web

<Liste des commandes avec explication de chaque étape>

# Troubleshooting

## Procédures et collecte d'information

En cas de dysfonctionnement, voici les éléments à observer pour trouver des informations de debug : 

- Logs : Fichiers /X/Y/logs.log
- Procédure de test 1 : Taper la commande "...." pour tester la joignabilité du service.  Si résultat XXX : Le problème vient de <...>, sinon, le problème ailleurs.  
- Procédure de test 2 : Taper la commande "...." pour tester si le service répond XX à une requête YY.  Si résultat XXX : Le problème vient de <...>, sinon, le problème ailleurs.  

## Erreurs fréquentes

- Oubli de la configuration des ports UDP => le service n'est pas joignable
- Permissions incorrectes sur le fichier XXX  => La page demandée ne s'affiche pas
- ... 





