# Organisation des configurations 

Les fichiers de configuration du service mail se trouvent [ici](https://github.com/KeviinKeurvels/Admin2-Project/tree/secondeSess/configuration_mail/fichiersUser)(exemple avec une adresse mail commerciaux et secrétaire). 

Ils ont organisés de la manière suivante : 

- La configuration de Postfix, responsable de l'envoi de mails se trouve dans le fichier `main.cf` au path `/etc/postfix` sur le serveur mail.
- La configuration de Dovecot, responsable de la récupération de mails avec POP et IMAP se trouve dans le fichier `dovecot.conf` au path `/etc/dovecot` sur le serveur mail.
- Chaque répertoire utilisateur dans `/home` possède un répertoire `Maildir` (ex: `/home/toto/Maildir`). Maildir permets de stocker les mails dans un répertoire plutôt que dans un fichier unique.
- Sur les postes client (ordis), chaque répertoire utilisateur dans `/home` possède un fichier `.muttrc` qui lui permets de s'identifier auprès du serveur mail.

# Maintenance

## Procédure pour mettre à jour le(s) logiciel(s) serveur

On mets a jour  le conteneur, postfix et dovecot en utilisant `apt update` pour chercher les mises à jour et `apt upgrade` pour les installer. Cette mise à jour doit s'effectuer avec des droits root.
```
apt-get update
apt-get upgrade 
```

Si vous souhaitez mettre à jour un des deux services, postfix ou dovecot, utilisez : 
```
apt-get upgrade postfix
apt-get upgrade dovecot
```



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

- Logs de Dovecot : `/var/log/dovecot.log`, ils contiennent : 
   - messages d'erreurs concernant des problèmes de configuration de Dovecot.
   - messages concernant la connection d'utilisateurs au serveur mail. Ceux-ci permettent d'identifier des problèmes liés à la configuration de mutt coté client.
- Logs de Postfix : `/var/log/postfix.log`, ils contiennent :
   - messages d'erreurs concernant des problèmes de configuration de Postfix.
   - messages d'envoi de mails 
   - messages de réception de mails 
- Vérifier la connexion au serveur mail depuis un poste client en faisant un `ping` à son adresse IP. On peut obtenir celle-ci en effectuant un dig. Si le ping n'a pas de réponse il y a un problème au niveau de la connexion.
```
docker exec -ti <POSTE-CLIENT> /bin/bash

dig mail.<NOM-DE-DOMAINE>
ping <IP-MAIL>
```
- Vérifier que les services tournent bien sur le serveur mail.
```
docker exec -ti mail /bin/bash

netstat -nltpu
postfix status
```  
Avec la commande `netstat` on doit voir le service dovecot écouter sur plusieurs ports. La commande `postfix status` devrait nous afficher à un moment : "postfix/postfix-script: the Postfix mail system is running: PID: ...". Si on a ces deux cas c'est que les services tournent bien. Sinon, relancez les services.
```
postix start
dovecot
```

## Erreurs fréquentes

- La ligne `set spoolfile="+INBOX"` dans `.muttrc` permets d'indiquer au client que les mails sont stockés sur le serveur. Si la ligne n'est pas là il ira chercher les mails dans le répertoire `/var/mail` de l'ordi.
- La ligne `set imap_pass="<PASSWORD>"` dans `.muttrc` permets d'indiquer le mots de passe qu'utilisera l'utilisateur quand il se connectera au serveur. Si le mot de passe est incorrect la connexion est impossible.
- Dans `.muttrc` les lignes `set from=...` et `set imap_user=...` utilisent la forme `<USER>@<NOM-DE-DOMAINE>` tandis que les lignes `set folder=...` et `set smtp_url=...` utilise la forme `<USER>@mail.<NOM-DE-DOMAINE>`. <User> est le nom d'utilisateur et pas son adresse mail.
- L'utilisateur doit avoir les bons droit pour son `Maildir` (voir procédure en cas d'ajout d'un nouvel utilisateur). Si ce n'est pas le cas il ne pourra pas créer les fichier nécessaire à la première connexion et ne pourra ni lire ses mails, ni en créer de nouveaux.





