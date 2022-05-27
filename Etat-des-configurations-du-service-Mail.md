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
- L'erreur qui arrive à ce moment-là est que **mutt** nous informe que:  
![image](https://user-images.githubusercontent.com/93135833/170726999-10c7c898-9c3f-493a-a4f5-082c1374fa3c.png)  
- Nous pouvons voir que **mutt** regarde en réalité sur l'ordinateur client si les dossiers s'y trouvent car si nous créons les répertoires sur le poste client, le message n'apparait plus **MAIS** le mail n'est envoyé ni dans la boite mail du poste client, ni dans la boite mail du serveur. 
- Si nous écrivons quand même un mail avec mutt et que nous l'envoyons, il nous indique:  
![image](https://user-images.githubusercontent.com/93135833/170733558-fb580886-0a72-49dd-b07f-423d89bd2bcd.png)  
Cela signifie donc qu'il ne veut pas envoyer l'email à l'adresse tutu@l1-3.ephec-ti.be.  
- Voyant ce problème-là, nous sommes en droit de nous demander ce qui cloche. Si nous regardons du côté du fichier de configuration de postfix (**/etc/postfix/main.cf**), nous pouvons voir ceci:  
```
# Define server identity
myhostname = mail.l1-3.ephec-ti.be
mydomain = l1-3.ephec-ti.be

# Outgoing mail must use this as source address domain
myorigin = $mydomain
# Accepting local mail delivery for those destinations
mydestination = $myhostname, localhost.$mydomain, localhost, $mydomain, localhost.l1-3.ephec-ti.be

smtpd_banner = $myhostname ESMTP $mail_name

# Network from which we accept smtp connexions
mynetworks = 172.19.0.0/24 176.96.231.0/24 127.0.0.0/8 [::1]/128
smtpd_relay_restrictions = permit_mynetworks, reject

#Log configuration
maillog_file=/var/log/postfix.log
#pour les databases
alias_maps =
#hash:/etc/aliases
alias_database =
# hash:/etc/aliases
virtual_alias_maps =
# hash:/etc/postfix/virtual
#home_mailbox = Maildir/
```
- Si nous analysons le tout nous pouvons voir plusieurs choses:
```
myhostname = mail.l1-3.ephec-ti.be
mydomain = l1-3.ephec-ti.be
```
Ceci configure que le nom du serveur est *mail.l1-3.ephec-ti.be* et spécifie le domaine dans lequel il se situe.  

```
mydestination = $myhostname, localhost.$mydomain, localhost, $mydomain, localhost.l1-3.ephec-ti.be
```
Ceci autorise tout les réseaux suivants à lire des mails depuis serveur mail. On autorise bien tout le réseau **l1-3.ephec-ti.be** avec **$mydomain**.  

```
mynetworks = 172.19.0.0/24 176.96.231.0/24 127.0.0.0/8 [::1]/128
```
Ceci autorise les réseaux suivant à établir des connexion SMTP avec le serveur mail. Nous pouvons bien voir le réseau **172.19.0.0/24** qui représente bien le réseau privé contenant tout les conteneurs Docker. Sans cela, il nous indique qu'il ne peut pas établir de connexion avec le serveur mail.  

```
smtpd_relay_restrictions = permit_mynetworks, reject
```
Ceci indique que si nous connaissons pas le mail, nous le rejetons.  

```
maillog_file=/var/log/postfix.log
```
Ceci indique où se trouve les logs pour postfix.  
```
alias_maps =
virtual_alias_maps =
```
Ceci indique bien que nous travaillons sans alias pour les utilisateurs car un précédent problème était à propos de ça.
```
alias_database =
```
Ceci indique que nous travaillons sans base de données de sorte à ce que le logiciel Postfix ne croit pas le contraire.  

Comme nous pouvons le voir, tout est bien configuré et la liaison entre le PC et le serveur mail et établi mais le problème persiste.




