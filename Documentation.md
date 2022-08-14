
# Maintenance
Voyons comment mettre à jour et configurer un VPS vierge.


## Mise à jour des packets
La première chose à faire est de mettre à jour les paquets du VPS. Pour cela, lancez les commandes suivantes : 
```
sudo apt update
sudo apt install
```
La première commande va chercher les mises à jour disponibles pour le système et les programmes. La seconde va installerons mises à jour trouvées avec ``apt update`` sans supprimer les paquets installés.

Différents autres outils peuvent être utiles comme par exemple netstat
```
sudo apt install net-tools
```

## Mise en place d'une connexion SSH
Pour plus de sécurité lorsqu'on gagne accès à un VPS, c'est de mettre en place une communication chiffrée par SSH. Pour qu'un connection SSH soit possible, le serveur qu'on souhaite atteindre doit avoir la possibilité. On doit donc installer un serveur OpenSSH. Pour vérifier si celui-ci est déjà présent sur notre VPS on peut se connecter en SSH au localhost sur le VPS. Si on obtiens une erreur comme celle qui suit c'est que OpenSSH n'est pas présent sur le VPS. [4]
```
username@host:~$ ssh localhost 
ssh: connect to host localhost port 22: Connection refused username@host
```

Pour configurer OpenSSH allez voir les étapes sur le site [phoenixnap.com](https://phoenixnap.com/kb/ssh-to-connect-to-remote-server-linux-or-windows)[4].

 La première étape est de générer une paire de clés ssh. Il y a plusieurs moyens de le faire. Nous avons voir la méthode avec la commande ``ssh-keygen``. On définit une passphrase pour cette paire de clés.
```
ssh-keygen -t rsa -f <PATH_CLÉ>
```
Nous devons ensuite envoyer la clé publique sur le serveur que nous voulons atteindre. La commande ``ssh-copy-id`` qui suit ajoute la clé publique dans le fichier .ssh/authorized_keys du serveur. L'utilisateur est un utilisateur déjà existant sur le VPS.
```
ssh-copy-id -i <PATH_CLÉ_PUBLIQUE> <UTILISATEUR>@<IP>
```

Pour se connecter en SSH on utilisera :
```
ssh <UTILISATEUR>@<IP>
```

Pour plus de facilité d'utilisation on peut modifier le fichier .ssh/config. On y mets pour chaque connection SSH l'adresse IP du serveur, l'utilisateur qu'on utilise ainsi que le path vers la clé privée. On suit, pour chaque connection SSH, la configuration suivante :
```
Host <IP>
User <UTILISATEUR>
IdentityFile <PATH_CLÉ_PRIVÉE>
```
Nous ne sommes alors plus obligé de taper l'utilisateur à chaque fois qu'on se connecte au VPS.

Après avoir mis en place les connections par clés nécessaires il est fortement conseillé de désactiver l'authentification par mot de passe. Pour cela il faut aller dans le fichier .ssh/config et de mettre transformer ``PasswordAuthentification yes`` à la place de ``PasswordAuthentification no``.

## Installation de Docker
Nous allons suivre le tutoriel de [hostinger.fr](https://www.hostinger.fr/tutoriels/installer-docker-sur-ubuntu)[1].

1. Installer quelques paquets pré requis. Voilà une commande pour tous les installer d'un coup :
```
sudo apt-get install  curl apt-transport-https ca-certificates software-properties-common
```
2. Ajouter les dépôts Docker. Nous ajoutons d'abord la clé PGP. Nous ajoutons ensuite le dépôt et mettons à jour ses informations.
```
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
sudo apt update
``` 
3. Installer Docker
```
sudo apt install docker-ce
```
4. Vérifier le status de Docker avec ``systemctl``.
```
sudo systemctl status docker
```
<br>

L'utilisation des commandes Docker nécessitent l'utilisation de sudo. Il y a une méthode pour éviter de taper sudo à chaque fois donné dans la documentation Docker [7]. Voyons les différentes étapes :
1. Créer le group docker et ajouter l'utilisateur souhaité dans ce groupe :
```
sudo groupadd docker
sudo usermod -aG docker <UTILISATEUR>
``` 
2. Se déconnecter puis reconnecter pour que l'appartenance au groupe soit réévaluée. On peut aussi faire ça en utilisant la commande :
```
newgrp docker
```


## Organisation des fichiers
Nous avons mis l'ensemble des fichiers de configurations sur un Github. L'idée est de clone le repertory pour ensuite les utiliser dans le VPS. Nous avions pendant l'année utilisé 3 branches différentes. Une pour chaque VPS qui était à notre disposition. Nous pouvions de cette manière avoir sur le VPS uniquement les fichiers utilisés dans celui-ci.
Pour la seconde session nous n'utilisons qu'un seul VPS. Nous avons donc regroupé l'ensemble des fichiers dans une seule branche à part pour distinguer le travail fourni pendant l'année et celui pour la seconde session.

Nous avons un dossier contenant tous les Dockerfiles pour les images de nos containers. Les autres dossiers contiennent tous les fichiers de configurations en fonction des services (un pour web, mail, samba, forwarder, resolver, soa privé et publique, postes clients).

Alexandre a utilisé des bind mounts pour ses containers Docker. Kevin n'a pas utilisé de bind mounts et a simplement recopié les fichiers. La première option est fortement conseillée.


## Gestion des utilisateurs
On utilisera des utilisateurs samba pour le serveur samba. Pour les postes client (et donc mail) on utilisera des utilisateurs UNIX. On a des utilisateurs de même noms car pour accéder à samba depuis les postes clients on utilise des utilisateurs UNIX. Nous seront l'utilisation de utilisateurs plus en détail dans les explications concernant les différents services.

## Ajustement des différents services
Il faut ajuster les différentes configurations au nouveau VPS et si besoin aux nouveaux besoins du projet. Tout se trouve dans les différentes maintenances. Celles des services DNS, web et mail sont disponible dans les différentes parties documentation du wiki. Chaque documentation explique l'organisation des fichiers et les étapes à suivre pour modifier les configurations et ajouter des utilisateurs des ces services.

La documentation du DNS par exemple explique les étapes à suivre lors de l'ajout de services ou de machines dans le réseau Docker. Celle du service web explique comment mettre en pace un nouveau site web dans notre domaine.
Tous expliquent comment mettre à jour les paquets et logiciels.

- [Documentation DNS](https://github.com/KeviinKeurvels/Admin2-Project/wiki/Documentation-du-service-DNS)
- [Documentation web](https://github.com/KeviinKeurvels/Admin2-Project/wiki/Documentation-du-service-Web)
- [Documentation mail](https://github.com/KeviinKeurvels/Admin2-Project/wiki/Documentation-du-service-Mail)

# Guide de déploiement

## Récupération des fichiers

Il faut d'abord faire un ``git clone`` du Github. On choisit ensuite la branche du Github et on se place dessus en utilisant ``git switch``. Durant l'année nous avions 3 VPS et avions mis en pace une branche pour chacun. Dans le cas de la deuxième session nous avons une seule branche contenant tous les fichiers nécessaires.


## Lancements des containers
Pour commencer on va créer toutes les images dont on a besoin. On va pour cela utiliser les Dockerfiles se trouvant dans le dossier Dockerfiles. Dans ce dernier chaque sous dossier contient un Dockerfile correspondant à un ou des containers qu'on créera. On va se placer à tour de rôle dans chacun des ces sous-dossier et on execute la commande ``docker build`` en donnant un nom pour chaque image.
```
docker build -t <NOM_IMAGE> .
```
Dans le cas de l'image pour mail il y a un problème lorsqu'on nous demande de sélectionner un type de configuration Postfix. Nous avons retiré les lignes ``RUN apt install mutt mailutils bsd-mailx -y --fix-missing`` et ``RUN apt install dovecot-imapd dovecot-pop3d -y --fix-missing``. Nous devons installer manuellement ce que nous avons retiré après avoir crée le container.

<br>
On va ensuite créer le réseau dans lequel vont se trouver les container.

```
docker network create woodytoys_network
```

<br>

Attention : Nous allons faire écouter un des containers sur le port 53 du VPS or il est possible que systemd-resolved écoute déjà sur ce port sur Ubuntu. Voici comment le désactiver :

```
sudo systemctl disable systemd-resolved
sudo systemctl stop systemd-resolved
```
On mets ensuite la ligne suivante dans  ``[main]`` section of your ``/etc/NetworkManager/NetworkManager.conf`` :
```
dns=default
```
On télécharge NetworkManager si il n'est pas encore présent sur le système. On supprime le resolv.conf et relance ensuite NetworkManager pour qu'il recrée un fichier resolv.conf. <b>Attention : </b> On installe d'abord NetworkManager avant de supprimer le fichier resolv.conf. Sinon on perd l'accès à internet et on ne peut plus rien installer.
```
sudo apt-get install network-manager
rm /etc/resolv.conf

sudo systemctl restart NetworkManager
```

<br>

On va ensuite lancer les différents containers. Les premiers utilisent des bid mounts et la plupart de leurs fichiers de configurations sont installés. Il faudra éventuellement les modifier pour qu'ils correspondent au VPS. D'autre n'utilisent pas de bind mounts. Pour ces derniers il faudra y placer les fichiers de configurations à la main.
```
docker run -d -p 53:53/udp -p 53:53/tcp --mount type=bind,source=/home/<UTILISATEUR>/Admin2-Project/config_soa_publique/bind,target=/etc/bind  --network woodytoys_network --privileged --name soa_pub soa_pub
``` 
```
docker run -d  --mount type=bind,source=/home/<UTILISATEUR>/Admin2-Project/config_soa_prive/bind,target=/etc/bind --network woodytoys_network --privileged --name soa_priv soa_priv
```
```
docker run -d  --mount type=bind,source=/home/<UTILISATEUR>/Admin2-Project/config_forwarder/bind,target=/etc/bind --network woodytoys_network --privileged --name forwarder forwarder
```
```
docker run -d  --mount type=bind,source=/home/<UTILISATEUR>/Admin2-Project/config_resolver/bind,target=/etc/bind --network woodytoys_network --privileged --name resolver resolver
```
```
docker run -d -t -p --mount type=bind,source=/home/<UTILISATEUR>/Admin2-Project/config_samba/etc/samba,target=/etc/samba --network woodytoys_network --privileged --name samba samba
```
```
docker run -d -t -p 80:80 -p 443:443 --network woodytoys_network --name web apache2
```
```
docker run -d -t -p 25:25 -p 587:587 -p 465:465 -p 110:110 -p 995:995 -p 143:143 -p 993:993  --network woodytoys_network --privileged --name mail mail
```
À l'intérieur du container mail on installe tous ce dont on a besoin et qu'on a pas pu faire avec le Dockerfile (voir plus haut) :
```
apt install mutt mailutils bsd-mailx -y --fix-missing
apt install dovecot-imapd dovecot-pop3d -y --fix-missing
```



Quelques postes clients :
```
docker run -d -t --mount type=bind,source=/home/ubuntu/Admin2-Project/config_postes/home,target=/home/ --network woodytoys_network --privileged --name ordi1 postes
docker run -d -t --mount type=bind,source=/home/ubuntu/Admin2-Project/config_postes/home,target=/home/ --network woodytoys_network --privileged --name ordi2 postes
docker run -d -t --mount type=bind,source=/home/ubuntu/Admin2-Project/config_postes/home,target=/home/ --network woodytoys_network --privileged --name ordi3 postes
```


## Ajout et modifications des configurations

Pour modifier les fichiers de configurations on peut le faire depuis les dossier du VPS directement lorsqu'on utilise un bind mount. Pour ceux qui n'en utilisent pas il faudra rentrer dans le container. Pour les containers utilisant un bind mount les fichiers de configurations seront déjà présent aux bons endroits. Pour ceux qui n'en n'utilise pas nous devrons les installer manuellement.

On accède aux containers avec la commande `docker exec`.  Il est fortement recommandé de mettre à jour les packets du container. Faites le donc dès le début.
```
docker exec -ti <NOM-CONTAINER> /bin/bash
sudo apt update
sudo apt upgrade
```

En se connectant aux containers avec `docker exec` on se trouve directement connecté à l'utilisateur root. Ce n'est pas sécurisé du tout. Suivez ces étapes pour chaque container pour changer ça : 

- Créez un nouvel utilisateur admin et donnez lui un mot de passe : 
```
adduserr admin
```

- Ajoutez admin dans le groupe sudo, de cette manière admin fera partie des suckers, il aura des droits root en utilisant `sudo` devant ses commandes  : 
```
usermod -aG sudo admin
```
- Désactivez la connexion à root en allant dans le fichier `/etc/passwd` et en remplaçant la ligne `root:x:0:0:root:/root:/bin/bash`en `root:x:0:0:root:/root:/sbin/nologin`


<b>Trouver moyen de changer d'utilisateur par défaut !

### Pour le SOA publique :
- modifier le fichier ``named.con``f pour donner à la zone le bon nom.
- modifier le fichier ``db.l1-3.ephec-ti.be`` pour que les RR correspondent au réseau.
- créer directory de log : ``/var/log/named``, les fichiers se créeront tout seul à l'interieur.

### Pour le forwarder :
- modifier le fichier ``named.conf`` pour donner à la zone directe le bon nom. Mettre l'ip du soa privé dans ``forwarders { <IP_SOA_PRIV>; };``. Éventuellement changer la plage d'adresses ip du réseau docker dans l'acl ``internals``.
 ``` 
acl internals{<PLAGE_IP_RESEAU>};
zone <NOM_DE_DOMAINE_VPS> IN {
	type forward;
	forwarders { <IP_SOA_PRIVE>; };
	forward only;
};
 ```
 - créer directory de log : ``/var/log/named``. 

### Pour le SOA privé :
- modifier le fichier ``named.conf``pour donner les bon noms de zones pour la directe et reverse. Éventuellement modifier l'adresse ip dans l'acl forwarder. L'ip doit être celle du container forwarder.
- modifier le fichier de zone ``db.l1-3.ephec-ti.be`` 
- modifier le fichier de zone reverse ``reverse.l1-3.ephec-ti.be``
 - créer directory de log : ``/var/log/named``. 

### Pour le resolver :
- éventuellement modifier l'ip du frowarder dans ``allow-query={<IP_FORWARDER>}``
- créer directory de log : ``/var/log/named``.
- modifier le fichier ``etc/resolv.conf`` et remplacer la ligne nameserver pour y mettre l'ip privée du container resolveur.



### Pour le serveur Samba :
On va créer un utilisateur Samba par utilisateur. Chacun aura accès au répertoire partagé et à son propre répertoire Samba personnel. pour chaque utilisateur :
- création sur le serveur de l'utilisateur + lui donner un mot de passe 
```
sudo useradd -s /bin/true <USER-NAME>
sudo smbpasswd -a <USER-NAME>
```
- Création des répertoires correspondants et changer les permissions. 
```
sudo mkdir /shares
sudo mkdir /shares/partages
sudo mkdir /shares/personnels
sudo mkdir /shares/personnels/<USER-NAME>
sudo chown <USER-NAME>:<USER-NAME> /shares/personnels/<USER-NAME>
sudo chmod 700 /shares/personnels/<USER-NAME>
```

### Pour le serveur mail :
On doit ajouter le fichier `main.cf` dans `/etc/postix` et. `dovecot.conf`dans `/etc/dovecot`. Pour ces deux fichiers des modifications devront être apportées concernant entre autres le nom de domaine et les adresses IP autorisées. On doit également copier dans `/var/spool/postfix/etc`les fichiers `host.conf`, `resolv.conf`et `services` se trouvant de base dans `/etc`. On peut le faire à l'aide de la commande `cp`.
```
cp etc/resolv.conf var/spool/postfix/etc/resolv.conf
cp etc/services var/spool/postfix/etc/services
cp etc/host.conf var/spool/postfix/etc/host.conf
```

On lance postfix et dovecot :
```
postfix start
dovecot
```

Concernant l'ajout d'utilisateurs pour mail (coté serveur et coté client) référez-vous à la [documentation du service mail](https://github.com/KeviinKeurvels/Admin2-Project/wiki/Documentation-du-service-Mail).

### Pour le serveur web :
- On ajoute la configuration d'Apache `apache2.conf` dans `/etc/apache2`. On doit y modifier l'adresse IP du vps utilisé.
- On ajoute les fichiers de configuration pour le virtual hosting dans `/etc/apache2/sites-available`. On doit dans chacun modifier le nom de domaine utilisé. Remplacez `l1-3.ephec-ti.be` par votre nom de domaine.
- On ajoute dans `/var/www/html` un répertoire par site web et on supprime le fichier `index.html` présent de base.. Ces répertoires contient les fichiers html du site correspondant. Ajoutez les fichier `index.php` et `dbadd.php` pour b2b et `index.html` pour www. 
- Ajoutez un directory de log par site dans les logs `/var/log/apache2`. Chacun doit prendre le nom du site (ex : www pour www.nomdedomaine.com).
- Activez chacun des sites avec la commande `a2ensite`. Donnez à la commande un fichier se trouvant dans le répertoire `/etc/apache2/sites-available`.
```
a2ensite www-l1-3.conf
a2ensite b2b-l1-3.conf
```

- Lancez ensuite le service Apache2 avec :
```
service apache2 start
```
- Installer PHP et vérifier qu'il est bien installé :
 ```
apt-get install php -y
php --version
```
- Installer mysql-server et php-mysql : 
```
apt-get install mysql-server -y
apt-get install php-mysql -y
```

- Lancez MySQL onnectez-vous à la console MySQL : 
 ```
 service mysql start
 mysql
```
Si vous recevez un message :
```
ERROR 2002 (HY000): Can't connect to local MySQL server through socket '/var/run/mysqld/mysqld.sock' (2)
```
Allez dans le fichier `/etc/mysql/my.cnf`et ajoutez ces lignes à la fin et réésayez.
```
[mysqld]
socket=/var/run/mysqld/mysqld.sock
[client]
socket=/var/run/mysqld/mysqld.sock
```

- Créez et lancez le fichier `database.sql` présent dans Github. Il créera un nouvel utilisateur qui sera utilisé pour le site web b2b, une base de donnée et une table remplie de données. Vous pouvez supprimer le fichier après. Dans le shell MySQL : 
```
mysql> source database.sql
```

### Pour les postes clients :
- modifier le fichier ``resolv.conf``pour y mettre l'adresse ip privée du forwarder en tant que nameserver : ``nameserver <IP_FORWARDER>``


(Pour correspondre au réseau qu'on a, on doit possiblement modifier: fichiers DNS, samba(Les répertoires partagés existants), mail, ...)
-> Petite explication + Lien vers les documentations

## Etapes supplémentaires

### Lancement des services 

- Forwarder, resolver, sea publique et soa privé : ``named -f &``dans chacun des container
- Samba : `` service smbd start`` dans le container samba 
- Mail : ``postfix start ``et `` dovecot`` dans le container mail


### Mount des répertoires privés et personnels
- création des répertoires `shares, shares/personnel et shares/partages` sur les ordis : 
 ```
 mkdir shares
 mkdir shares/personnel
 mkdir shares/partages
```
- Créer sur chaque ordi les utilisateurs précédemment créés sur le container Samba :
 ```
adduser <USER-NAME>
```
- Sur chaque ordi créer un groupe `partage_samba` et mettre tous les utilisateurs dedans. 
```
groupadd partage_samba
```
Pour chaque utilisateur :
```
usermod -a -G partage_samba <USER-NAME>
```

- Pour chaque ordi/utilisateur, mount le répertoire partagé et les répertoires personnels :
```
mount -t cifs -o user=<USER-NAME>,uid=<USER-ID>,gid=<GROUP-ID>,dir_mode=0700,file_mode=0700 //<SAMBA-IP>/<USER-NAME> /shares/personnel
mount -t cifs -o user=<USER-NAME>,uid=<USER-ID>,gid=<GROUP-ID>,dir_mode=0770,file_mode=0770 //<SAMBA-IP>/partages /shares/partages
```
On attribue la possession des répertoires personnels aux utilisateurs respectifs et on donne des permissions seulement au propriétaire. De cette manière seule cette personne y aura accès quand elle se connectera. Pour le répertoire partagé on donne tous les droits au groupe auquel appartiennent les utilisateurs. 

Pour trouver les uid des utilisateurs utilisez : `id -u <USER-NAME>`.
Pour le gid utilisez : `id -G <USER-NAME>` ou `getent group`.

Vous pourrez ensuite accéder aux répertoires samba en vous connectant avec l'utilisateur correspondant.

(lancement des dns (named -f &), Mount Samba, création de nouveaux utilisateurs, ...)

# Bibliographie
| N°  | Auteur | Date de rédaction | Date de consultation | Titre | Lien | 
|---|---|---|---|---|---|
| 1 |Hostinger - Ismail|19 Mai 2022| 13 Juillet 2022 | Comment installer et configurer Docker sur Ubuntu 18.04 | https://www.hostinger.fr/tutoriels/installer-docker-sur-ubuntu |
| 2 |Borislav Tonev| 17 Février 2022| 13 Juillet 2022 | What is Docker and How To Install it on a VPS? | https://www.scalahosting.com/blog/what-is-docker-and-how-to-install-it-on-a-vps/|
| 3 |Infomaniak |-| 13 Juillet 2022 | Se connecter en SSH et utiliser des commandes en ligne | https://www.infomaniak.com/fr/support/faq/1941/se-connecter-en-ssh-et-utiliser-des-commandes-en-ligne |
| 4 |Goran Jevtic |24 Septembre 2018 | 13 Juillet 2022 | How to Use SSH to Connect to a Remote Server in Linux or Windows | https://phoenixnap.com/kb/ssh-to-connect-to-remote-server-linux-or-windows |
| 5 |La communauté mais validé par des administrateurs|6 Juin 2022| 13 Juillet 2022 | Wiki Ubuntu-fr - SSH | https://doc.ubuntu-fr.org/ssh |
| 6 |OVHcloud | 31 Mars 2022 | 13 Juillet 2022 | Créer une clé SSH| https://docs.ovh.com/fr/dedicated/creer-cle-ssh-serveur-dediees/ | 
| 7 |Docker| - | 15 Juillet 2022 | Post-installation steps for Linux| https://docs.docker.com/engine/install/linux-postinstall/|
| 8 |Communauté|6 Avril 2015| 7 Aout 2022 | Mount cifs Network Drive: write permissions and chown | https://unix.stackexchange.com/questions/68079/mount-cifs-network-drive-write-permissions-and-chown |
| 9 |Communauté| 9 Septembre 2021| 7 Aout 2022 | No write permission on mounted CIFS drive | https://serverfault.com/questions/1077107/no-write-permission-on-mounted-cifs-drive|
| 10 |Marin Nedea |28 Juillet 2018| 7 Aout 2022 | Linux and gifs permissions | https://sysadmins.tech/linux-and-cifs-files-permissions/ |
| 11 |La communauté mais validé par des administrateurs|4 Avril 2022| 7 Avril 2022 | PowerDNS - Wikipedia| https://en.wikipedia.org/w/index.php?title=PowerDNS&oldid=1080951485 | 
| 12 |Inconnu|Inconnu| Site officiel PowerDNS | Site officiel PowerDNS | https://www.powerdns.com | 
| 13 |La communauté mais validé par des administrateurs|10 Février 2021 | 7 Avril 2022 | Secure64 Software - Wikipedia | https://en.wikipedia.org/w/index.php?title=Secure64_Software&oldid=1006074499 |
| 14 |Inconnu|Inconnu| 7 Avril 2022 | Secure64 DNS Cache - site officiel Secure64 | https://secure64.com/products/secure64-dns-cache/ |
| 15 |Inconnu|Inconnu| 7 Avril 2022 | Site officiel MaraDNS | https://maradns.samiam.org |
| 16 |Inconnu|Inconnu| 7 Avril 2022 | Secure64 DNS Authority - site officiel Secure64 | https://secure64.com/products/secure64-dns-authority/ |
| 17 |La communauté mais validé par des administrateurs|15 Décembre 2021| 7 Avril 2022 | Unbound (DNS server) - Wikipedia | https://en.wikipedia.org/w/index.php?title=Unbound_(DNS_server)&oldid=1085821613 |
| 18 |La communauté mais validé par des administrateurs|2 Mai 2022| 7 Avril 2022 | YADIFA - Wikipedia | https://en.wikipedia.org/wiki/YADIFA|
| 19 |Inconnu|Inconnu| 7 Avril 2022 | Site officiel yadifa | https://www.yadifa.eu | 
| 20 |Walter Parker, Richard Watson, Matt Muller, Yohannn Lepage, ... | 23 Avril 2022 | 7 Avril 2022 | Domain Name System (DNS): Which is better, Bind or PowerDNS? - Quora| https://www.quora.com/Domain-Name-System-DNS-Which-is-better-Bind-or-PowerDNS | 
| 21 |Inconnu|Inconnu| 7 Avril 2022 | BIND DNS: Pros, Cons and Alternatives | https://ns1.com/resources/bind-dns-pros-cons-and-alternatives| 
| 22 |Chris Buxton|14 Janvier 2020| 7 Avril 2022 | All About BIND DNS: Who, How, & Why | https://acloudguru.com/blog/engineering/all-about-bind-dns-who-how-why | 
| 23 |La communauté mais validé par des administrateurs|28 Mars 2022| 7 Avril 2022 | Domain Name System Security Extensions - Wikipedia | https://en.wikipedia.org/w/index.php?title=Domain_Name_System_Security_Extensions&oldid=1079728537 |
| 24 |La communauté mais validé par des administrateurs|31 Mars 2022| 7 Avril 2022 | TSIG - Wikipedia | https://fr.wikipedia.org/w/index.php?title=TSIG&oldid=192453829|
| 25 |La communauté mais validé par des administrateurs|27 Aout 2020| 7 Avril 2022 | Split-horizon DNS - Wikipedia | https://en.wikipedia.org/w/index.php?title=Split-horizon_DNS&oldid=975294102 |
| 26 |La communauté mais validé par des administrateurs|28 Novembre 2019| 7 Avril 2022 | DNS over HTTPS - Wikipedia | https://fr.wikipedia.org/w/index.php?title=DNS_over_HTTPS&oldid=164940964 |