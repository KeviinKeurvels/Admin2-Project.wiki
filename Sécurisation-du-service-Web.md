# Identification des risques

- Injection SQL
- Défacement
- Attaque de type "Man in the middle" (récolte de données)
- Mots de passes trop simples à deviner
- Vulnérabilité logicielle au sein des packets
- XSS : Cross site scripting -> similaire aux injections SQL mais pour des lancement de script coté serveur web. Permets de récupérer des données ou exécuter des scripts malicieux.


- Risques physiques / hardware -> accès facile à la machine

# Contre-mesures contrant les risques identifiés
- HTTPS
- Politique sur les mots de passes
- Proxy web / proxy web reverse
- Limiter les services et paquets / désactiver les modules non utilisés ? -> limiter les possibles vulnérabilitées
- Mise à jour fréquente des packets / installation de patches contre les vulnérabilités 
- Bloquer les ports/points d'accès non utilisés
- Désactiver la signature du serveur web 
- Mise en place d'un WAF détectant les injections SQL et attaques XXS
- Mettre en place un CSP

# Choix des contre-mesures et justification.

## Politique sur les mots de passes

Des mots de passes complexes sont indispensable pour garantir la sécurité de nos installations (serveur web et autres). Des règles concernant les mots de passes doivent êtres établies pour empêcher quelqu'un de les trouver facilement. On peut adopter plusieurs règles concernant : 
- La longueur du mot de passe
- Leur complexité
- L'interdiction d'utiliser des mots de tous les jours, des suites logiques de numéros, etc. Des mots de passes pouvant se trouver dans des bibliothèques de mots de passes.
- La fréquence à laquelle changer ces mots de passes
- L'utilisations de logiciels calculant la robustesse de des mots de passes 
- La mise en place d'un processus à suivre en cas de vol ou perte de mot de passe



## Désactiver la signature du serveur web

La signature d'un site web permets à des personnes mal intentionnées d'obtenir des données sensibles sur le serveur web (type de serveur, version, système d'exploitation, ...). On peut la désactiver en allant dans le fichier `/etc/apache2/apache.conf` et en ajoutant à la fin du fichier : 
```
ServerSignature Off
ServerTokens Prod
```

Relancez ensuite le service apache avec la commande `service apache2 reload`.

## Mesures anti attaques XSS 

Une attaque XSS (Cross Site Scripting) est effectuée par un hacker en lançant un script du coté du client pour interférer avec son accès au site web. Elles permet de récupérer le login d'un utilisateur du site et gagner accès à tous ce à quoi cet utilisateur avait accès (vol de données, modification de configurations, etc.). La personne attaquant cherche un point d'entrée où elle peut faire passer du texte qui sera ensuite affiché sur le site. Elle utilisera la balise HTML `<script>` pour faire exécuter son script malveillant.

Les attaques XSS sont de trois types, chacun utilisant un type de point d'entrée différent : 
- Reflected XSS, utilisant des paramètres d'url qui seront affichés comme point d'entrée.
- Stored XSS, où l'attaquant envoie des données qui seront affichées plus tard. 
- DOM-based XSS, lorsque l'attaquant envoie des données via un traitement coté client qui sera ensuite affiché (par exemple un formulaire).

Plusieurs manières d'éviter les attaques XSS : 
- Vérifier toutes les points d'entrées et vérifier les valeurs données (ex: vérifier les inputs d'un formulaire).
- Utiliser un WAF (Web Application Firewall) qui peut bloquer des robots et autres activités suspectes pouvant indiquer une attaque.
- Utiliser un CSP (Content Security Policy), un ensemble de règles pour limiter l'origine des ressources utilisées par le site web.

Un WAF est un pare-feu spécialisé pour gérer le traffic web. Nous allons utiliser ModSecurity, un WAF Open Source. On indique en général aux WAF un ensemble de règles à suivre pour filtrer au mieux le traffic suspicieux tout en évitant des faux positifs. Heureusement il existe un ensemble de règles appelées "OWASP ModSecurity Core Rule Set" qui définit des règles basées sur le top 10 OWASP des risques de sécurité web. Nous allons utiliser cet ensemble de règles.

<br><br>

1. Commencez par installer ModSecurity sur le serveur web : 
```
apt install libapache2-mod-security2 -y
```
2. Copier la configuration ModSecurity par défaut vers la configuration utilisée : 
```
cp /etc/modsecurity/modsecurity.conf-recommended /etc/modsecurity/modsecurity.conf
```
3. Modifiez la ligne `SecRuleEngine DetectionOnly` dans le fichier `/etc/modsecurity/modsecurity.conf` et mettez-y `SecRuleEngine On` à la place. Cela permets d'activer le blockage et plus seulement indiquer un danger.
4. Téléchargez le dernier [CRS](https://coreruleset.org/installation/) depuis Github, vérifiez que le checksum correspond avec ce qui est présent sur le site et dézippez le fichier si le checksum est correct : 
```
apt-get install wget
apt install unzip

wget https://github.com/coreruleset/coreruleset/archive/refs/tags/v3.3.2.zip
sha1sum v3.3.2.zip && echo ProvidedChecksum 
unzip v3.3.2.zip
```
5. Déplacez le CRS et les règles dans le dossier modsecurity : 
```
cp coreruleset-3.3.2/crs-setup.conf.example /etc/modsecurity/crs-setup.conf
cp -r coreruleset-3.3.2/rules/ /etc/modsecurity/
```
6. Aller dans le fichier `/etc/apache2/mods-enabled/security2.conf` et ajouter les lignes : 
```
IncludeOptional /etc/modsecurity/*.conf
Include /etc/modsecurity/rules/*.conf
```
La première ligne est peut-être déjà présente. 

7. Relancer Apache : 
```
service apache2 reload
```
Si vous rencontrez un problème lors du reload d'apache et que le terminale affiche `AH00526: Syntax error on line 845 of /etc/modsecurity/crs/crs-setup.conf`, allez à nouveau dans le fichier `/etc/apache2/mods-enabled/security2.conf` et mettez la ligne `IncludeOptional /usr/share/modsecurity-crs/*.load` en commentaire (ajouter un # devant).

<br><br>
Pour la CSP nous avons utilisé dans le fichier index.php du site b2b la balise `<meta>` qui va décrire une règle CSP : 
```html
<meta http-equiv="Content-Security-Policy" content="default-src 'self'; ">
```
Cette CSP indique que seules les ressources venant du site sont utilisées, notamment les scripts. 

## Mesures anti injection SQL

Les injections SQL sont des attaques similaires aux attaques XSS dans le sens où l'attaquant va chercher un point d'accès et essayer d'entrer des requêtes SQL pour récolter des données sensibles de la DB voir modifier ou supprimer des données.

Plusieurs manières d'éviter les injections SQL : 
- Vérifier toutes les points d'entrées et vérifier les valeurs données (ex: vérifier les inputs d'un formulaire).
- Utiliser un WAF (Web Application Firewall) qui peut bloquer des robots et autres activités suspectes pouvant indiquer une attaque.
- Limiter les utilisateurs et leurs droits.

Pour le WAF, allez voir le point au dessus.

Au niveau des utilisateurs on a : 
- Un utilisateur Admin
- Un utilisateur avec les droits de SELECT sur la table PRODUCT de notre base de données.
- Un utilisateur avec les droits de INSERT sur la table PRODUCT de notre base de données.

Le nombre d'utilisateurs et leurs droits dépend évidement des accès à la base de données depuis le site web. 

## HTTPS 
Nous allons suivre le tutoriel de [digitalocean](https://www.digitalocean.com/community/tutorials/how-to-secure-apache-with-let-s-encrypt-on-ubuntu-20-04-fr) pour installer certbot. Un logiciel logiciel permettant d'obtenir un certificat SSL "Let's encrypt" et qui se chargera d'automatiser au maximum le processus.

1. Installer certbot et python-certbot-apache : 
```
apt install certbot python3-certbot-apache
```

2. Activez le plugin apache de certbot. Il modifiera la configuration apache et la rechargera à chaque fois que c'est nécessaire : 
```
certbot --apache
```
Vous allez suite à cela devoir donner une adresse mail valide. Elle sera utilisée pour envoyer des notifications de renouvellement et des alertes de sécurité. Vous allez ensuite lire (si vous avez le courage) et accepter les conditions d'utilisations. On vous demande ensuite si vous voulez partager votre adresse mail à la "Electric Frontier Foundation". Vous pouvez accepter ou refuser.

Certbot ira chercher dans les fichiers utilisés pour le Virtual host les différents domaines disponibles. Vous pouvez sélectionner les noms de domaines voulus ou si vous voulez tous les sélectionner laissez le champ vide et appuyez sur enter.

Après un petit temps d'attente certbot vous confirme la mise en place de HTTPS pour vos domaines. Vérifier en allant sur les sites en utilisant HTTPS.

<br>

Les certificats Let's Encrypt ne durent que 90 jours. Cependant Certbot a mis en place un script `/etc/cron.d` qui va se lancer deux fois par jour. Ce script automatise le renouvellement du certificat SSL.

Pour vérifier le fonctionnement de ce renouvellement automatique on peut taper les commandes suivantes : 
```
systemctl status certbot.timer
certbot renew --dry-run
```

Le premier affiche si le renouvellement est activé et quand il se relancera. La deuxième simule un renouvellement de certificat.

# Identification des risques résiduels (non-couverts par des contre-mesures)

Tous les risques cités ont été abordé par une ou plusieurs solutions. Mais ces solutions ne sont pas fiables à 100% et il existe surement d'autres risques qui n'ont pas été abordés. On aurait pu également désactiver les ports non utilisés sur le serveur web ou bien même un proxy web reverse.
