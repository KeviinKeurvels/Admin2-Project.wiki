# Organisation des configurations 

Les fichiers de configuration du service A se trouvent ici (lien vers le répertoire github correspondant). 

Ils ont organisés de la manière suivante : 

- Les utilisateurs sont définis dans le fichier xxx.cfg
- Le service principal est configuré dans le fichier yyy.cfg
- ... 
- ... 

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

<Liste des commandes avec explication de chaque étape>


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





