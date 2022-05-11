# Organisation des configurations 

Les fichiers de configuration du service A se trouvent ici (lien vers le répertoire github correspondant). 

Ils ont organisés de la manière suivante : 

- Le service principal est configuré dans le fichier named.conf
- La zone l1-3.ephec-ti.be est définie dans le fichier db.l1-3.ephec-ti.be

# Maintenance

## Procédure pour mettre à jour le(s) logiciel(s) serveur

- Tout d'abord, il faut faire un backup du fichier de configuration. Cela peut-être réalisé avec la commande suivante:  
`$ sudo cp /etc/bind/named.conf /etc/bind/bind-backup.conf`
- Maintenant, nous allons stopper le service bind9 avant de le mettre à jour. Voici la commande:  
`$ sudo service bind9 stop`
- Ensuite, nous allons mettre à jour le service bind. Pour cela, nous allons utiliser une commande qui va juste mettre à jour le service sans mettre à jour tout le serveur. La commande est la suivante:  
`$ sudo apt-get upgrade bind9`
- Maintenant que la mise à jour est faite, nous pouvons démarrer notre service avec cette commande:  
`$ sudo service bind9 start`
- Pour finir, nous allons nous assurer que la dernière version du service bind est bien installé. Pour cela, nous allons utiliser cette commande:  
`$ named -v`  

##Procédure en cas d'ajout d'un nouveau service
- Tout d'abord, rajoutez le RR (Ressource Record) dans le fichier de zone (dans notre exemple, c'est le fichier /etc/bind/db.l1-3.ephec-ti.be). Voici la commande:  
`$ sudo nano /etc/bind/db.l1-3.ephec-ti.be`  
Et rajoutez, en fin de fichier, le nom du service ainsi que l'adresse ip pour joindre ce service.  
- Après avoir sauvegardé le fichier, relancez le service avec la commande:  
`$ sudo service bind9 restart`

##Procédure en cas de suppression d'un service
- Tout d'abord, enlevez le RR (Ressource Record) dans le fichier de zone (dans notre exemple, c'est le fichier /etc/bind/db.l1-3.ephec-ti.be). Voici la commande:  
`$ sudo nano /etc/bind/db.l1-3.ephec-ti.be`  
Et supprimez,  le nom du service ainsi que l'adresse IP pour joindre ce service. N'oubliez pas d'enlever l'espace blanc pour que chaque service soit l'un en dessous de l'autre sans espace entre (c'est plus propre ;) ). 
- Après avoir sauvegardé le fichier, relancez le service avec la commande:  
`$ sudo service bind9 restart`



# Troubleshooting

## Procédures et collecte d'information

En cas de dysfonctionnement, voici les éléments à observer pour trouver des informations de debug : 

- Logs : Fichiers /X/Y/logs.log
- Procédure de test 1 : Taper la commande "...." pour tester la joignabilité du service.  Si résultat XXX : Le problème vient de <...>, sinon, le problème ailleurs.  
- Procédure de test 2 : Taper la commande "...." pour tester si le service répond XX à une requête YY.  Si résultat XXX : Le problème vient de <...>, sinon, le problème ailleurs.  

## Erreurs fréquentes

- mauvaise configuration de l'IP pour un Ressource Record dans le fichier de zone => le service n'est pas joignable
- oubli de désactiver les requêtes récursives pour le SOA externe => le serveur devient un résolveur
- oubli du point dans le fichier de zone à la fin d'un FQDN => le service n'est pas joignable





