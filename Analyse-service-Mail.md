# Besoins techniques

Traduction du CdC en besoins techniques.  

Notre client, Mr Cooper, souhaiterait:
* que chacun de ses employés ait une adresse email au format **nom.prenom@woodytoys.be**
* avoir deux adresses mails fixes: **contact@woodytoys.be** redirigée vers la secrétaire et **b2b@woodytoys.be** redirigée vers les commerciaux
*  que ses employés puissent consulter leurs mails via un client mail classique de type lourd et à distance.

Nous devons mettre en place:
1. un système d'envoi de mails à distance permettant d'envoyer un mail au serveur depuis un poste client présent dans l'entreprise mais aussi depuis leur domicile ou en déplacement. Le serveur doit donc être joignable depuis l'extérieur.
2. un système de stockage de mails (mailbox) sur le serveur mail.
3. un système de lecture de mails à distance permettant de consulter ses mails stockés sur le serveur depuis un poste client présent dans l'entreprise mais aussi depuis leur domicile ou en déplacement. Le serveur doit donc, aussi, être joignable depuis l'extérieur pour la consultation de mails.
4. chiffrer l'envoi et la lecture de mails


Il est également envisageable d'utiliser un filtrage de spams tel que **SpamAssassin** pour ne pas réduire la possibilité d'avoir un afflux de spams dans le réseau.

# Identification et comparaison des solutions possibles


## Descriptif des solutions possibles
### Pour les MUAs 
- A. mail: MUA qui peut envoyer des mails mais ne peut pas en récupérer
- B. mutt: MUA qui peut envoyer des mails et peut en récupérer facilement
- C. Alpine: MUA écrit par l'Université de Washington qui est basé sur Pine et qui est libre.
### Entre un MRA et un MAA
- A. Fetchmail :  MRA que l'on retrouve sur beaucoup de systèmes d'exploitation de type UNIX.
- B. Dovecot: serveur POP et IMAP (MAA) permettant aussi de faire du MDA 
- C. Roundcube: Webmail écrit en PHP et Javascript
### Pour les MDAs
- A. Dovecot: serveur POP et IMAP (MAA) permettant aussi de faire du MDA 
- B. procmail: MDA permettant de filtrer les courriels entrants (filtrer les spams, expéditeurs) 
### Pour les MTAs
- A. Sendmail: MTA descendant du logiciel ARPANET Delivermail et par défaut sur les systèmes Unix
- B. Postfix: MTA comme une alternative plus rapide, plus facile à administrer et plus sécurisée que l'historique Sendmail.

**_Légende_**
* **MUA: logiciel client en console interne**
* **MAA: logiciel client permettant l'accès aux mails à distance**
* **MRA: logiciel client permettant la consultation de mails à distance**
* **MTA: connexion entre 2 MUAs**
* **MSA: authentification d'un client**
* **MDA: stockage de mails**


## Comparatif 
### Pour les MUAs 
**_mail:_**
>- fonctionne avec du SMTP
>- indisponibilité de faire de l'IMAP
>- indisponibilité de faire du POP
>- mode console uniquement
>- gratuit

**_mutt:_**
>- fonctionne avec du SMTP
>- fonctionne avec de l'IMAP et/ou du POP
>- facile à mettre en place et à utiliser
>- mode console uniquement
>- gratuit

**_Alpine:_**
>- fonctionne avec du SMTP
>- fonctionne avec de l'IMAP et/ou du POP
>- mode console uniquement
>- très puissant
>- gratuit

### Entre un MRA et un MAA

**_Fetchmail:_**
>- fonctionne avec de l'IMAP et/ou du POP
>- ne fonctionne pas avec du SMTP
>- gère IPv6
>- gratuit

**_Dovecot:_**
>- fait des requêtes POP ou IMAP
>- gère IPv6, SSL et TLS
>- peut aussi stocker des mails
>- gratuit 

**_Roundcube:_**
>- Webmail
>- fait des requêtes IMAP uniquement
>- écrit en PHP et en Javascript
>- gratuit

### Pour les MDAs

**_Dovecot:_**
>- fait des requêtes POP ou IMAP
>- gère IPv6, SSL et TLS
>- peut aussi stocker des mails
>- gratuit

**_procmail:_**
>- distributeur de mails
>- filtrage pour éliminer le spam
>- plus de mise à jour depuis 2001
>- gratuit

### Pour les MTAs

**_Sendmail:_**
>- fait des requêtes SMTP
>- mis par défaut sur les systèmes Unix
>- pas trop sécurisé
>- gratuit

**_Postfix:_**
>- fait des requêtes SMTP
>- beaucoup plus sécurisé que Sendmail
>- plus rapide que Sendmail
>- plus facile à administrer que Sendmail
>- prend en charge IPv6
>- gratuit

## Choix, descriptif précis et justification de la solution

### mutt comme MUA

Nous avons choisi mutt comme MUA car celui-ci permet d'envoyer et de lire ses mails facilement et rapidement. Il est aussi facile à administrer.
Nous n'avons pas pris comme MUA:
* mail car il ne peut récupérer les mails
* Alpine car plus compliqué à mettre en place pour un résultat qui, dans le cas de cette société, sera équivalent

### Dovecot comme MAA et MDA

Nous avons choisi Dovecot comme MDA et MAA car c'est un protocole pour consulter ses mails et qu'il gère IPv6, SSL et TLS. Il permet aussi d'être là en tant MDA, c'(est-à-dire pour le stockage de mails. Il permet donc de faire 2 choses avec un seul protocole.
Nous n'avons pas pris comme MDA:
* procmail car, même si il permet facilement de filtrer des mails, il n'est plus mis à jour depuis près de 21 ans et cela peut poser des problèmes plus tard avec d'autres protocoles car il est trop obsolète.
Nous n'avons pas pris comme MRA/MAA:  
* Fetchmail car il ne peut pas envoyer de mails
* Roundcube car le client ne voulait pas de Webmail

### Postfix comme MTA et MSA

Nous avons choisi postfix comme MTA et MSA car c'est un protocole très utilisé pour envoyer ses mails et qu'il gère IPv6.
Nous n'avons pas pris comme MTA:
* Sendmail car Postfix est la même chose mais en plus sécurisé, rapide et en plus facile à administrer

### Schéma du réseau
Voici un schéma de ce à quoi va ressembler le réseau pour la partie mail:
![mail](https://user-images.githubusercontent.com/93135833/164708036-f6e70858-1b89-4faf-9864-8326c6ef9896.png)

Pour le schéma complet, [cliquez-ici](https://github.com/KeviinKeurvels/Admin2-Project/wiki/Sch%C3%A9ma-WoodyToys)

## Eléments de configuration (à compléter)

Pour installer la solution, voici les étapes qu'il faudra suivre : 

- [ ] Installer mutt, postfix et dovecot  
- [ ] Créer des comptes pour les différents utilisateurs (y compris les adresses fixes)
- [ ] Sécuriser les envois et les rédactions de mails avec TLS (si possible, y ajouter du S/MIME pour le chiffrement de bout en bout)
- [ ] Installer des méthodes anti-spams tels que SPF, DKIM, le reverse DNS ou le DMARC
- [ ] Tester la connectivité à distance

## Bibliographie 
| N°  | Titre | Lien | 
|---|---|---|
| 1 | Apache HTTP Server - Wikipedia | https://fr.wikipedia.org/wiki/Apache_HTTP_Server |
| 2 | Apache SpamAssassin | https://spamassassin.apache.org/ | 
| 3 | Alpine - Wikipedia | https://fr.wikipedia.org/wiki/Alpine |
| 4 | Cours Administration II | https://moodle.ephec.be/pluginfile.php/373598/mod_resource/content/0/Admin-Res-Sys-II_6_Mail.pdf |
| 5 | Dovecot - Wikipedia | https://fr.wikipedia.org/wiki/Dovecot |
| 6 | Email - Mail User Agent (MUA) - Mail Client | https://datacadamia.com/marketing/email/mua |
| 7 | Fetchmail - Wikipedia | https://fr.wikipedia.org/wiki/Fetchmail |
| 8 | Fonctionnement du courrier électronique (MTA, MDA, MUA) | https://www.commentcamarche.net/contents/172-fonctionnement-du-courrier-electronique-mta-mda-mua | 
| 9 | How To Configure the Apache Web Server on an Ubuntu or Debian VPS | https://www.digitalocean.com/community/tutorials/how-to-configure-the-apache-web-server-on-an-ubuntu-or-debian-vps |
| 10 | Mail terminology | https://afreshcloud.com/sysadmin/mail-terminology-mta-mua-msa-mda-smtp-dkim-spf-dmarc |
| 11 | mailx - Wikipedia | https://fr.wikipedia.org/wiki/Mailx |  
| 12 | mutt - Wikipedia| https://fr.wikipedia.org/wiki/Mutt |
| 13 | Postfix - Wikipedia | https://fr.wikipedia.org/wiki/Postfix |
| 14 | procmail - Wikipedia | https://fr.wikipedia.org/wiki/Procmail |
| 15 | Roundcube - Wikipedia | https://fr.wikipedia.org/wiki/Roundcube |
| 16 | Sendmail - Wikipedia | https://fr.wikipedia.org/wiki/Sendmail |
| 17 | TP9 : Configuration Apache | https://moodle.ephec.be/mod/book/view.php?id=220478&chapterid=44118 | 
| 18 | Updating Apache to the Latest Version in Linux | https://docs.rackspace.com/support/how-to/updating-apache-to-the-latest-version-in-linux/ | 

