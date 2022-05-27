# Etat de fonctionnement

Toutes les fonctionnalités ont essayé d'être configurées (cfr [lien vers la liste des tâches de l'analyse](https://github.com/KeviinKeurvels/Admin2-Project/wiki/Analyse-service-Mail)). 

## Voici les fonctionnalités qui fonctionnent : 

- Un utilisateur sur un PC peut se connecter à sa boite mail personnelle se situant sur son ordinateur.
- Un utilisateur sur un PC sait faire un ping vers le serveur mail (ping mail.l1-3.ephec-ti.be).

## Ne fonctionnent pas : 

- Un utilisateur sur un PC ne sait pas se connecter à sa boite mail sur le serveur mail.  
Message de postfix.log :  
```May 27 14:03:48 mail postfix/qmgr[5088]: 55A0CE0E72: from=<>, size=2560, nrcpt=1 (queue active)
May 27 14:03:48 mail postfix/local[11259]: warning: specify "strict_mailbox_ownership = no" to ignore mailbox ownership mismatch
May 27 14:03:48 mail postfix/local[11259]: 55A0CE0E72: to=<toto@l1-3.ephec-ti.be>, relay=local, delay=435338, delays=435338/0.04/0/0.02, dsn=4.2.0, status=deferred (cannot update mailbox /var/mail/toto for user toto. destination /var/mail/toto is not owned by recipient)
May 27 14:03:48 mail postfix/local[11259]: using backwards-compatible default setting relay_domains=$mydestination to update fast-flush logfile for domain "l1-3.ephec-ti.be"
May 27 14:03:48 mail postfix/qmgr[5088]: 55A0CE0E72: from=<>, status=expired, returned to sender
May 27 14:03:48 mail postfix/qmgr[5088]: 55A0CE0E72: removed
```  

- L'envoi de mail n'est pas possible.
## Pistes suivies : 
- Tout d'abord, regarder si les utilisateurs ont bien des répertoires personnels sur le PC à l'endroit **/home**. 
- Ensuite, regarder si un fichier .muttrc est bien créé pour chaque utilisateur
- Voir si dans ce fichier .muttrc la configuration est bien correcte. Voici ce qui se situe dans le fichier **/home/toto/.muttrc**:   
```set header_cache =~/.mutt/cache/headers
set message_cachedir =~/.mutt/cache/bodies
set realname = "toto@l1-3.ephec-ti.be"
set from = "toto@l1-3.ephec-ti.be"
#set edit_headers=yes
set ssl_starttls=no
set ssl_force_tls=no
# Imap settings
set imap_user = "toto@l1-3.ephec-ti.be"
set imap_pass = "toto"
set folder = "imap://toto@l1-3.ephec-ti.be@mail.l1-3.ephec-ti.be"
set smtp_url = "smtp://$imap_user:$imap_pass@mail.l1-3.ephec-ti.be"
set smtp_pass = $imap_pass
#set beep_new
set editor = "nano"
```  
Nous pouvons voir que tout est bien configurés. Il y a bien la configuration pour mutt (`set header_cache =~/.mutt/cache/headers` et `set message_cachedir =~/.mutt/cache/bodies`), la configuration de l'utilisateur et de son e-mail (`set realname = "toto@l1-3.ephec-ti.be"`, `set from = "toto@l1-3.ephec-ti.be"`), la désactivation de SSL pour être sûr que ce n'est pas ça qui pose problème (`set ssl_starttls=no`, `set ssl_force_tls=no`), la configuration d'IMAP pour le client (`set imap_user = "toto@l1-3.ephec-ti.be"`, `set imap_pass = "toto"`, `set folder = "imap://toto@l1-3.ephec-ti.be@mail.l1-3.ephec-ti.be"`) et la configuration SMTP pour le client (`set smtp_url = "smtp://$imap_user:$imap_pass@mail.l1-3.ephec-ti.be"`, `set smtp_pass = $imap_pass`).  

Nous avons même configuré que l'éditeur par défaut était nano (`set editor = "nano"`) pour être sûr que ça ne pose pas de problème non plus.  

- Nous pouvons ensuite tester en lançant **mutt* sur le poste client avec la commande:  
`mutt`  
- À ce moment là, il établit bien la connexion avec le serveur donc c'est pas un problème à ce niveau là. 
- L'erreur qui arrive à ce moment-là est que mutt nous informe que:  
![image](https://user-images.githubusercontent.com/93135833/170726999-10c7c898-9c3f-493a-a4f5-082c1374fa3c.png)  
- Nous pouvons voir que mutt regarde enfaite sur l'ordinateur client si les dossiers se trouvent car si nous créons les répertoires sur le poste client, le message n'apparait plus **MAIS** le message n'est envoyé ni dans la boite mail du poste client, ni dans la boite mail du serveur. 
