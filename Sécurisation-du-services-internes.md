# Identification des risques

- Accès non autorisé aux partages Samba
- Réponses falsifiées / Phishing auprès du resolver : envoi d'une réponse DNS erronée redirigeant vers un site mal intentionné.
- Déni de service (DOS/DDOS)
- Accès non autorisé à la base de données 
- Injection SQL

# Contre-mesures contrant les risques identifiés

- Proxy web
- Limiter l'accès à la base de donnée (administrateur et sites web)
- Pare-feu, bloquage des ports non utilisés par les services.
- Fail2ban 
- Sécurisation de Samba (limiter les utilisateurs ayant accès, droits spécifiques sur les partages, ...)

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




# Identification des risques résiduels (non-couverts par des contre-mesures)
