# Organisation des configurations 

Les fichiers de configuration du service A se trouvent ici (lien vers le répertoire github correspondant). 

Ils sont organisés de la manière suivante : 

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
- Pour finir, nous allons nous assurer que la dernière version du service bind est bien installée. Pour cela, nous allons utiliser cette commande:  
`$ named -v`  

## Procédure en cas d'ajout d'un nouveau site web
- Tout d'abord, rajoutez le RR (Ressource Record) dans le fichier de zone (dans notre exemple, c'est le fichier /etc/bind/db.l1-3.ephec-ti.be). Voici la commande:  
`$ sudo nano /etc/bind/db.l1-3.ephec-ti.be`  
Et rajoutez, en fin de fichier, le nom du hostname (pour un site commençant par www, le nom sera www) ainsi que l'adresse IP pour joindre ce site web.  
- Après avoir sauvegardé le fichier, relancez le service avec la commande:  
`$ sudo service bind9 restart`

## Procédure en cas d'ajout d'un nouveau service
- Tout d'abord, rajoutez le RR (Ressource Record) dans le fichier de zone (dans notre exemple, c'est le fichier /etc/bind/db.l1-3.ephec-ti.be). Voici la commande:  
`$ sudo nano /etc/bind/db.l1-3.ephec-ti.be`  
Et rajoutez, en fin de fichier, le nom du service ainsi que l'adresse IP pour joindre ce service.  
- Après avoir sauvegardé le fichier, relancez le service avec la commande:  
`$ sudo service bind9 restart`

## Procédure en cas de suppression d'un service
- Tout d'abord, enlevez le RR (Ressource Record) dans le fichier de zone (dans notre exemple, c'est le fichier /etc/bind/db.l1-3.ephec-ti.be). Voici la commande:  
`$ sudo nano /etc/bind/db.l1-3.ephec-ti.be`  
Et supprimez,  le nom du service ainsi que l'adresse IP pour joindre ce service. N'oubliez pas d'enlever l'espace blanc pour que chaque service soit l'un en dessous de l'autre sans espace entre eux (c'est plus propre ;) ). 
- Après avoir sauvegardé le fichier, relancez le service avec la commande:  
`$ sudo service bind9 restart`

# Troubleshooting

## Procédures et collecte d'informations

En cas de dysfonctionnements, voici les éléments a observer pour trouver des informations de debug : 

- Vérifier les logs: les logs sont disponibles dans le répertoire **/var/log/named**
- Procédure de test 1 : Taper la commande `ping ephec-ti.be` pour tester la joignabilité du domaine **ephec-ti.be**. S'il n'y a pas de réponse, cela veut dire que le domaine ephec-ti.be n'est pas accessible et, par cascade, le sous-domaine avec.
- Procédure de test 2 : Taper la commande `ping l1-3.ephec-ti.be` pour tester la joignabilité du service. S'il n'y a pas de réponse, cela veut dire que le domaine ephec-ti.be ne connait pas la zone l1-3 ou que ce dernier n'est pas accessible.
- Procédure de test 3 : Taper la commande `dig @ns110.ovh.net l1-3.ephec-ti.be` pour tester si le serveur de chez ovh (dans cet exemple-ci) connait et sait accéder à la zone **l1-3.ephec-ti.be** 

## Erreurs fréquentes

- Mauvaise configuration de l'IP pour un Ressource Record dans le fichier de zone => le service n'est pas joignable
- Oubli de désactiver les requêtes récursives pour le SOA externe => le serveur devient un résolveur
- Oubli du point dans le fichier de zone à la fin d'un FQDN (Full Qualified Domain Name)  => le service n'est pas joignable





