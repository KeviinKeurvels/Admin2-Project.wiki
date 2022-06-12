# Etat de fonctionnement (le 13/06/2022)

**Enfiiiiiiiiiin presque tout fonctionne !!!**  

## Ce qui fonctionne: 
* L'envoi d'email dans le même réseau
* La réception d'email dans le même réseau
* L'envoi d'email vers un compte mail en dehors du réseau (Gmail non compris à cause de [ça](https://support.google.com/mail/answer/10336?visit_id=637906307569079753-1767404917&p=NotAuthorizedError&rd=1) )
* La réception d'email venant de l'extérieur du réseau

## Ce qui ne fonctionne pas:  
* L'envoi d'email vers un compte Gmail en dehors du réseau à cause de [ça](https://support.google.com/mail/answer/10336?visit_id=637906307569079753-1767404917&p=NotAuthorizedError&rd=1)

# Problème du 12/06/2022
Aucun mail ne peut être envoyé de l'intérieur vers l'extérieur du réseau...

# Résolution du problème du 12/06/2022
L'IP de mon VPS était repris dans la liste noire de Spamhaus. J'ai envoyé un mail en indiquant que j'étais étudiant et que c'était un projet pour l'école et par la suite, ils m'ont débloqué.  
![blacklist](https://user-images.githubusercontent.com/93135833/173233783-53c8e2ee-4597-4f09-b006-0600c88d3dea.png)

# Problème du 11/06/2022
Plus aucune erreur dans les logs et pourtant, aucun mail ne peut être lu.

# Résolution du problème du 11/06/2022
Dovecot allait lire les mails dans le répertoire /home/_user_/Maildir et Postfix allait stocker les mails dans le répertoire /var/mail/_user_   

![image](https://user-images.githubusercontent.com/93135833/173233326-c3d29944-bf8b-4f87-a550-e8c0e0d422b9.png)  
(_https://static9.depositphotos.com/1656786/1194/v/600/depositphotos_11948928-stock-illustration-contradictory-sign.jpg_)




# Problème du 01/06/2022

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
### Pistes suivies : 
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

## Bibliographie des liens pour la résolutions des problèmes du 01/06/2022

1) [How to configure Mutt to access /var/mail/](https://www.linuxquestions.org/questions/linux-newbie-8/how-to-configure-mutt-to-access-var-mail-4175555196/), La communauté, 10 avril 2015, consulté le 24 mai 2022
   - Résumé : Forum expliquant un problème avec le dossier /var/mail
   - Avis sur la ressource : Ressource aidant un peu à comprendre le problème mais sans résoudre le mien.

1) [Virtual user mail system with Postfix, Dovecot and Roundcube](https://wiki.archlinux.org/title/Virtual_user_mail_system_with_Postfix,_Dovecot_and_Roundcube), La communauté mais validé par des administrateurs, 18 février 2022, consulté le 24 mai 2022
   - Résumé : Article expliquant comment configurer Postfix, Dovecot et Roundcube
   - Avis sur la ressource : Ressource expliquant très clairement la configuration mais cette configuration ne rentre pas dans mes besoins

1) [how to configure mutt mail client for mail server other that gmail](https://www.linuxquestions.org/questions/linux-general-1/how-to-configure-mutt-mail-client-for-mail-server-other-that-gmail-855150/), La communauté, 28 février 2011, consulté le 25 mai 2022
   - Résumé : Forum expliquant plus d'information sur comment utiliser GMAIL avec le service mail.
   - Avis sur la ressource : Ressource très intéressante mais trop avancé à mon étape de configuration

1) [SETTING UP A MAIL SERVER AND CLIENT ON UBUNTU USING POSTFIX AND MUTT](https://smalldata.tech/blog/2016/08/03/ubuntu-postfix-mutt-gmail), Victor Parmar, 27 Février 2018, consulté le 25 mai 2022
   - Résumé : Article expliquant comment configurer un serveur mail
   - Avis sur la ressource : Ressource très peu intéressante car n'expliquant rien, l'auteur donne juste les fichiers de configuration.

1) [How to Install Dovecot on Ubuntu 20.04](https://tecadmin.net/install-dovecot-ubuntu-20-04/), Rahul, 21 mai 2020, consulté le 25 mai 2022
   - Résumé : Page expliquant de manière assez précise comment installer dovecot
   - Avis sur la ressource : Ressource utile pour pouvoir configurer dovecot

1) [How To Install and Configure Postfix on Ubuntu 20.04](https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-postfix-on-ubuntu-20-04), Hanif Jetha et Mark Drake, 21 mai 2020, consulté le 25 mai 2022
   - Résumé : Article expliquant comment configurer Postfix
   - Avis sur la ressource : Ressource utile et très détaillée mais allant trop loin et faisant la liaison avec les bases de données (ce que je ne fais pas)

1) [How To Set Up a Postfix E-Mail Server with Dovecot](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-postfix-e-mail-server-with-dovecot), Lukas Erlacher,  14 Novembre 2013, consulté le 26 mai 2022
   - Résumé : Article expliquant une autre façon de configurer postfix avec dovecot.
   - Avis sur la ressource :  Ressource utile et très détaillée mais ne m'aidant pas dans mon problème.

1) [5 Ways to Fix “Recipient Address Rejected Access Denied” Error](https://www.partitionwizard.com/partitionmagic/recipient-address-rejected-access-denied.html), [Ariel](https://www.partitionwizard.com/author/ariel.html), 30 novembre 2021, consulté le 26 mai 2022
   - Résumé : Article expliquant comment solutionner le problème de **Recipient Address Rejected Access Denied**
   - Avis sur la ressource : Ressource très intéressante mais avec des solutions qui ne m'aident pas après test de ceux-ci.

1) [How to Fix ‘Recipient Address Rejected’ Error when Sending Emails](https://appuals.com/recipient-address-rejected-error/), [Kamil Anwar](https://appuals.com/author/kamilanwar/), 18 septembre 2021, consulté le 27 mai 2022
   - Résumé : Article expliquant une manière de régler le problème de **Recipient Address Rejected**
   - Avis sur la ressource : Ressource très intéressante mais n'aidant pas pour le problème actuel

1) [Mutt won't log in: Login failed](https://askubuntu.com/questions/549374/mutt-wont-log-in-login-failed), La communauté, 13 novembre 2014, consulté le 27 mai 2022
   - Résumé : Forum expliquant comment régler le problème de **Login failed**
   - Avis sur la ressource : Ressource utile et m'ayant aidé quand j'ai eu ce problème là.

# Résolution du problème du 1/06/2022
Mettre cette commande dans le fichier .muttrc dans le répertoire /home/_user_ des utilisateurs:  
```
set spoolfile ="+INBOX"
```
Tout simplement :'(

