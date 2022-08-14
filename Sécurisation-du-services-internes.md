# Identification des risques

- Accès non autorisé aux partages Samba
- Réponses falsifiées / Phishing auprès du resolver : envoi d'une réponse DNS erronée redirigeant vers un site mal intentionné.
- Déni de service (DOS/DDOS)
- Accès non autorisé à la base de données 
- Injection SQL
- Attaques visant des vulnérabilités logicielles
- Mots de passes trop faciles à deviner

# Contre-mesures contrant les risques identifiés

- Proxy web
- Limiter l'accès à la base de donnée (administrateur et sites web)
- Pare-feu, bloquage des ports non utilisés par les services.
- Fail2ban 
- Sécurisation de Samba (limiter les utilisateurs ayant accès, droits spécifiques sur les partages, ...)
- Mise en place de DNSSEC
- Politique sur les mots de passes

# Choix des contre-mesures et justification.

## Sécurisation de samba
Voyons quelques points de la configuration `smb.conf` qui permettent d'améliorer la sécurité.

### nombre de connexions, hôtes autorisés et interfaces autorisés
`max connections = XXX` définit le nombre de connections simultanées au serveur maximales possibles. Mettez le nombre d'ordinateurs dans votre réseau vu qu'il n'y a que depuis eux que les personnes auront accès aux partages Samba.

`max smbd processes = XXX` permets de limiter le nombre de processus qui tournent sur le serveur. Cela permets d'éviter la surcharge lorsque le serveur n'a pas les capacités pour prendre en charge de nouveaux utilisateurs. 

```
host allow = X Y Z
host deny = A B C
```
`host allow` et `host deny` permettent de créer des whitelist et blacklist pour autoriser ou refuser certains hôtes. On indique des adresses IP ou des plages d'adresses. Mettez les IP des ordinateurs vu qu'il n'y a que depuis eux que les personnes auront accès aux partages Samba.

```
interfaces = X
bind interfaces only = yes
```
Permets de limiter les interfaces sur lesquelles peut y avoir une connexion. En mettant `eth*` pour le paramètre interfaces` on peut par exemple limiter les connexions via le réseau ethernet.

### Utilisateurs

Un certain nombre de paramètres permettent de gérer l'accès des utilisateurs, notamment la possibilité d'avoir des utilisateurs "guest". Ces utilisateurs sont considérés comme des invités et ont des droits réduits.

`security = user` Oblige les gens à se connecter à un partage en utilisant un nom d'utilisateur et un mot de passe valide.

`guest ok = no` ou `public = no` indique qu'en aucun cas quelqu'un peut se connecter à un partage sans compte utilisateur ou mot de passe valide. Consultez la [documentation pour `smb.conf`](https://www.samba.org/samba/docs/current/man-html/smb.conf.5.html).

`map to guest = Never` permets également de refuser une connection d'un utilisateur guest. Toute personne essayant de se connecter avec un utilisateur ou un mot de passe non valide sera refusée. Il existe aussi le moyen de mettre `bad user`, `bad password` et `bad uid` pour ce paramètre, chacun faisant quelque chose de différent. [Documentation "map to guest"]()https://www.samba.org/samba/docs/current/man-html/smb.conf.5.html#MAPTOGUEST.

`valid users = X Y Z` permets d'indiquer quels utilisateurs ont accès à un partage.

### Droits

```
create mask = XXXX
directory mask = XXXX
```
Permets de limiter des droits d'utilisateurs pour les fichiers et les répertoires. A la création d'un nouveau fichier par exemple, Samba effectuera un AND logique entre les permissions UNIX du répertoire parent et le create mask. Le résultat sera les nouvelles permissions du fichier.

```
force create mode = XXXX
force directory mode = XXXX
```
Permets de forcer des droits d'utilisateurs pour les fichiers et répertoires. Ici, à la création d'un fichier, Samba effectue un OR logique entre le résultat obtenu après le AND logique du create mask et le force create mode. Le résultat sera les permissions finales du fichier.

Dans notre cas nous avons mis en place pour les partages personnels : 
```
create mask = 0700
directory mask = 0700
force create mode = 0000
force directory mode = 0000
```
et pour le partage "partage" : 
```
create mask = 0770
directory mask = 0770
force create mode = 0000
force directory mode = 0000
```
Nous avons mount les partages sur les ordis comme suit : user1 sur ordi1, user2 sur ordi2 et user3 sur ordi3. Nous avons mis comme droits pour les répertoires personnels 0700 et pour le répertoire partagé 0770. De cette manière si user1 est connecté sur ordi1 il aura accès au répertoire partagé et à son répertoire personnel. Si user2 se connecte sur ordi1 il n'aura pas accès au répertoire personnel de user1 mais quand même au répertoire partagé.

### Mesures supplémentaires

`browseable = no` permets de ne plus rendre le partage visible directement dans la liste de partages disponibles. 

La mise en place d'un pare-feu est conseillé pour bloquer les ports non utilisés par Samba. Les ports utilisés par Samba sont : 137/UDP, 138/UDP, 139/TCP et 445/TCP.

## Limiter l'accès à la base de donnée à l'administrateur et aux sites web.

Nous devons limiter l'accès à la base de données à un administrateur et aux sites web utilisant l'utilisant, et cela de manière sécurisée. Dans le fichier `etc/mysql/mysql.conf.d/mysqld.cnf` on peut indiquer quelles hôtes ont accès à la base de donnée. De base l'accès est restreint à l'IP 127.0.0.1, le localhost. Ça tombe bien, la base de donnée se trouve sur le serveur web. 

Nous avons mis en place deux utilisateur pour la base de donnée : user et user2. Ces deux utilisateurs sont utilisé par le site b2b pour accéder à la DB. Le premier à uniquement la permission de SELECT sur la table PRODUCT et le second uniquement la permission de INSERT sur cette même table.

## Mise en place d'un pare-feu

Dans un réseau réel, un pare-feu doit se trouver à un emplacement stratégique. Le placer sur le routeur entre notre réseau privé et internet permets de protéger notre réseau depuis l'extérieur. Pour filtrer le traffic à l'intérieur du réseau il faudrait le mettre sur le/les switch(s) du réseau privé vu que tout le traffic interne y passe.  

Pour ce projet ce n'est pas possible (pas de routeur et switch). Vu qu'il n'y a pas de switch dans notre réseau interne on pourrait mettre en place un pare-feu sur chacun des serveurs. Même chose pour l'absence de routeur. On se dit qu'on doit mettre un pare-feu sur le VPS directement.  

Mettre un pare-feu sur le VPS pour bloquer certains traffic en fonction des ports ne sert à rien à notre sécurité réseau vu que nous décidons lors d'un `docker run` quels ports seront mappés, c'est-à-dire quels ports seront ouverts. Lorsque nous mettons un pare-feu directement sur le VPS ([voir sécurisation prototype](https://github.com/KeviinKeurvels/Admin2-Project/wiki/Sécurisation)) c'est uniquement pour protéger le VPS lui-même. Il faudra alors laisser ouvert les différents ports utilisés par les containers docker ([voir documentation prototype](https://github.com/KeviinKeurvels/Admin2-Project/wiki/Documentation)).

<br> 

Pour protéger les serveurs d'attaques internes on va installer des pare-feu qui bloquent les ports non utilisés. Pour le serveur web, les postes client l'atteignent depuis l'adresse IP publique. On revient donc au point d'au dessus, pas besoin de bloquer les ports.

En revanche, les autres serveur sont atteints depuis l'intérieur avec leurs adresses privées. Pour chacun d'eux : 

1. Installez ufw et activez le : 
```
apt-get install ufw

ufw enable
```
Si vous recevez des messages d'erreurs contenant `Permission denied (you must be root)` quittez le container et rejoignez le avec `docker exec -ti --privileged <CONTAINER> /bin/bash`. Vous pouvez aussi régler le problème en utilisant le paramètre `--privileged` dans le `docker run` au lancement du container.

2. Autorisez les différents services en fonction des serveurs. ufw ira directement voir la liste des services dans le fichier `/etc/services` et activera les ports correspondants. `ufw allow` autorise le traffic entrant et `ufw allow out` autorise le traffic sortant.
```
ufw allow <SERVICE>
ufw allow out <SERVICE>
```
   Services en fonction des serveurs : 
   - web : http, https
   - mail : smtp, pop3, imap2, imaps, pop3s, submissions
   - samba : netbios-ns, netbios-dgm, netbios-ssn, microsoft-ds
   - soa_priv, resolver, forwarder : domain
On peut voir l'ensemble de règles mises en place avec : 
```
ufw status verbose
```
3. Relancez ufw : 
```
ufw reload
```


## Mise en place de Fail2ban

Fail2ban est un logiciel anti ados et anti brute force analysant les logs à la recherche de comportement douteux (trop d'erreurs de mots de passes, recherche de vulnérabilités, etc.). Il mettra en place des règles de pare-feu pour bannir des adresses ip suspectes. Nous allons mettre en place Fail2ban sur tous les serveurs internes dans le cas ou la menace viendrait de l'intérieur. 

Il faudrait également mettre en place Fail2ban sur le routeur du réseau pour bloquer les attaques venant de l'extérieur mais dans le cas de ce projet on va le mettre sur le VPS qui est le point d'entrée de tout le traffic extérieur. Ce point concerne la [sécurisation prototype](https://github.com/KeviinKeurvels/Admin2-Project/wiki/Sécurisation).

Sur chacun des serveurs (web, mail, samba, soa_priv, soa_pub, resolver, forwarder) : 
```
apt-get install fail2ban
```
Lancez ensuite fail2ban et vérifiez son statut : 
```
service fail2ban start
service fail2ban status
```

Il est possible qu'un message d'erreur de type `[13632]: ERROR   Failed during configuration: Have not found any log file for sshd jail` apparaisse. Cela signifie qu'il manque un fichier de log, il faut le créer. Cherchez dans le fichier `/etc/fail2ban/jail.conf` le "jail" correspondant, le service qu'il surveille (ici sshd). Regardez le logpath et créez le fichier de log. 

Si le logpath indique une variable, celle-ci se trouve dans `etc/fail2ban/paths-common.conf`. Vous pouvez la trouver facilement avec : 
```
cat /etc/fail2ban/paths-common.conf | grep <NOM-VARIABLE>
```
Dans le cas où cette variable pointe vers une autre, recommencez jusqu'à avoir un path de log et créez le.

Fail2ban possède une configuration de base qu'il est possible de modifier si on a besoin de quelque chose de très spécifique.


## Politique sur les mots de passes

Des mots de passes complexes sont indispensable pour garantir la sécurité de nos installations (serveur web et autres). Des règles concernant les mots de passes doivent êtres établies pour empêcher quelqu'un de les trouver facilement. On peut adopter plusieurs règles concernant : 
- La longueur du mot de passe
- Leur complexité
- L'interdiction d'utiliser des mots de tous les jours, des suites logiques de numéros, etc. Des mots de passes pouvant se trouver dans des bibliothèques de mots de passes.
- La fréquence à laquelle changer ces mots de passes
- L'utilisations de logiciels calculant la robustesse de des mots de passes 
- La mise en place d'un processus à suivre en cas de vol ou perte de mot de passe



# Identification des risques résiduels (non-couverts par des contre-mesures)

Touts les risques cités ont étés couvertes par des mesures vues plus haut. Cependant ces mesures ne sont pas sans failles ou 100% efficaces. Parmi les mesures qu'on aurait pu encore mettre en place : 

## Proxy web / HTPP
Serveur parmi lequel les requêtes http transitent (intérieur vers extérieur et vice-versa dans le cas d'un proxy reverse). Il permets de : 
- filtrer les requêtes
- utiliser dans les requêtes l'IP du proxy plutôt que du la machine à l'origine de la requête

## DNSSEC 
DNSSEC permets l'utilisation d'une signature cryptographique qui prouve que la réponse d'une requête DNS est authentique et vient du bon serveur de noms et pas d'une autre machine essayant de renvoyer une réponse malicieuse.

