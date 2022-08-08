# Organisation des configurations 

Les fichiers de configuration du service mail se trouvent [ici](https://github.com/KeviinKeurvels/Admin2-Project/tree/secondeSess/configuration_mail)(exemple avec une adresse mail commerciaux et secrétaire). 

Ils ont organisés de la manière suivante : 

- La configuration de Postfix, responsable de l'envoi de mails se trouve dans le fichier `main.cf` au path `/etc/postfix` sur le serveur mail.
- La configuration de Dovecot, responsable de la récupération de mails avec POP et IMAP se trouve dans le fichier `dovecot.conf` au path `/etc/dovecot` sur le serveur mail.
- Chaque répertoire utilisateur dans `/home` possède un répertoire `Maildir` (ex: `/home/toto/Maildir`). Maildir permets de stocker les mails dans un répertoire plutôt que dans un fichier unique.
- Sur les postes client (ordis), chaque répertoire utilisateur dans `/home` possède un fichier `.muttrc` qui lui permets de s'identifier auprès du serveur mail.

# Maintenance

## Procédure pour mettre à jour le(s) logiciel(s) serveur

<Liste des commandes avec explication de chaque étape>

## Procédure en cas d'ajout d'un nouvel utilisateur

Tout nouvel utilisateur nécessitera l'ajout d'un utilisateur UNIX sur le serveur mail ainsi que sur les postes clients (ordinateurs) sur lesquels la boite mail doit être accessible. 

### Coté serveur

- Ajouter l'utilisateur voulu avec la commande `adduser` : 
```
adduser <USER-NAME>
```
- La création de l'utilisateur ajoutera un dossier `<USER-NAME>` dans `/home`. On doit y créer le répertoire `Maildir` et donner les droits à l'utilisateur avec la commande `chown <USER-NAME>:<USER-NAME>`.

### Coté client
Sur chaque ordinateur depuis lequel on veut atteindre la nouvelle boite mail :
- Ajouter l'utilisateur précédemment ajouté sur le serveur mail (même nom, même mot de passe).
```
adduser <USER-NAME>
```
- Dans le répertoire `/home/<USER-NAME>` ajouter un fichier `.muttrc`. Reprenez ce fichier depuis le Github ou depuis le répertoire d'un autre utilisateur et modifiez le pour convenir aux besoins

## Procédure en cas de départ d'un employé

### Coté serveur 

- Suppression de l'utilisateur en utilisant `userdel`.
```
userdel <USER-NAME>
```

- Suppression de son répertoire `/home` avec `rm -r` qui supprimera également son répertoire `Maildir` et donc ses mails. 
```
rm -r /home/<USER-NAME>
```

### Coté client

Processus similaire. On supprime l'utilisateur avec `userdel` et on supprime son répertoire `/home/<USER-NAME>`avec `rm -r`.

# Troubleshooting

## Procédures et collecte d'information

En cas de dysfonctionnement, voici les éléments à observer pour trouver des informations de debug : 

- Logs : `/var/log/dovecot.log` / `var/log/postfix.log`
- Procédure de test 1 : Taper la commande "...." pour tester la joignabilité du service.  Si résultat XXX : Le problème vient de <...>, sinon, le problème ailleurs.  
- Procédure de test 2 : Taper la commande "...." pour tester si le service répond XX à une requête YY.  Si résultat XXX : Le problème vient de <...>, sinon, le problème ailleurs.  

## Erreurs fréquentes

- Oubli de la configuration des ports UDP => le service n'est pas joignable
- Permissions incorrectes sur le fichier XXX  => La page demandée ne s'affiche pas
- ... 





