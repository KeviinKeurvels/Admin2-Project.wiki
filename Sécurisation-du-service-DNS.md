# Identification des risques  

Plusieurs attaques peuvent être exécutées contre votre DNS public. Voici quelques exemples parmi d'autres:  

- **Attaque DDoS**: C'est une attaque utilisée pour faire une surcharge au niveau du réseau et dans notre cas, au niveau du DNS public. Le principe est de saturer la machine avec beaucoup de requêtes.
- **Cache Poisonning** Le hacker va stocker des informations qui sont incorrectes dans le cache du DNS (d'où le nom de Cache Poisonning). Après cela, le DNS va donc fournir de fausses informations aux clients et le DNS va les rediriger vers les machines des hackeurs (qui leurs veulent rarement du bien) et faire ce qu'il veut avec les clients.

# Contre-mesures contrant les risques identifiés
## Pour contrer les attaques DDos

- Mettre en place une redondance au niveau des serveurs pour que, quand le serveur principal est infecté, un autre puisse prendre sa place sur le temps que l'autre se fait réparer par un technicien. 

- Utiliser DNSSEC pour signer à l'aide de clés KSK et ZSK les paquets ainsi que les configurations.

- Un technicien doit vérifier assez fréquemment que les configurations du DNS public sont bien correctes.

- Réduire les temps pour le champ TTL (qui veut dire Time To Live) pour réduire la validité d'une requête DNS en cache. Cela permet que, si un afflux de requêtes arrive, elles vont rester moins longtemps.

## Pour contrer le Cache Poisonning

- Réduire les temps pour le champ TTL (qui veut dire Time To Live) pour réduire la validité d'une requête DNS en cache.

- Signer les noms de domaine avec DNSSEC.

- Supprimer le cache du serveur DNS assez régulièrement. 

# Choix des contre-mesures et justification.

Nous avons choisi de mettre en place le DNSSEC car il couvre beaucoup de failles et permet d'avoir une assez bonne sécurité.

## Configuration de DNSSEC

- Tout d'abord, mettez à jour bind9 pour être sûr d'avoir la dernière version à sécuriser. Cela peut-être fait avec ces commandes :  
`$ sudo apt update`
`$ sudo apt upgrade`

- Ensuite, avant de vraiment commencer à configurer, il faut installer les outils qui vont nous aider à mettre en place le DNSSEC. Cela peut être réalisé avec cette commande:  
`$ sudo apt install rng-tools`

- Par la suite, éditez le ficher **/etc/default/rng-tools** et ajoutez ces lignes à la fin du fichier:  
`HRNGDEVICE=/dev/urandom`  
`RNGDOPTIONS="-W 80% -t 20`

- Après cela, vous pouvez lancer le service que vous venez d'installer avec cette commande:  
`/etc/init.d/rng-tools start`

- Créez maintenant le répertoire **keys** dans **/etc/bind** et allez dedans. 
`cd /etc/bind`   
`mkdir keys`  
`cd keys`

- Maintenant, vous pouvez vous occuper de la génération des clés. Tout d'abord, vous allez devoir créer les clés (publiques et privées) KSK avec cette commande:  
`dnssec-keygen -f KSK -a RSASHA256 -b 2048 -n ZONE l1-3.ephec-ti.be`  

- Ensuite, créer les clés ZSK avec cette commande-ci:  
`dnssec-keygen -a RSASHA256 -b 2048 -n ZONE l1-3.ephec-ti.be`  

- Pour plus de simplicité, renommez les clés avec un format plus familier. Dans notre cas, nous les avons nommé **Kl1-3.ephec-ti.be.ksk.key** pour la KSK publique, **Kl1-3.ephec-ti.be.ksk.private** pour la KSK privée, **Zl1-3.ephec-ti.be.zsk.key** pour la ZSK publique et finalement ** Zl1-3.ephec-ti.be.zsk.private** pour la ZSK privé.

- Vérifiez que les fichiers avec vos clés ont bien les droits nécessaires, sinon tapez la commande:  
`chmod 600`  

PS: Vous pouvez voir les droits avec la commande: `ls -la /etc/bind/keys`

- À présent, mettez à la fin de votre fichier de zone ces 2 lignes-ci pour inclure les clés dans la zone.  
`$INCLUDE "/etc/bind/keys/l1-3.ephec-ti.be.zsk.key";`  
`$INCLUDE "/etc/bind/keys/l1-3.ephec-ti.be.ksk.key";`  

- Il faut maintenant signer la zone. Allez dans le dossier **/etc/bind/keys** et écrivez la commande:  
`dnssec-signzone -e20220610030000 -t -g -k ./l1-3.ephec-ti.be.ksk.key -o l1-3.ephec-ti.be ../db.l1-3.ephec-ti.be ./l1-3.ephec-ti.be.zsk.key`  

PS: **-e20220610030000**: cela correspond à la date d'expiration des clés. Le format est le suivant **eYYYYMMDDHHMMSS**.
- Pour finir, activez le DNSSEC dans la configuration du DNS public. Allez donc dans le fichier **/etc/bind/named.conf** et inscrivez dans les options ces 2 lignes:    
`dnssec-enable yes;`  
`dnssec-validation yes;`  

Ensuite, sauvegardez le fichier, redémarrez le service bind avec la commande `systemctl restart bind9.service` et voilà, DNSSEC est activé et configuré sur votre DNS public !  

PS: Si vous voulez tester que tout à bien fonctionné, tapez la commande `dig +short DNSKEY l1-3.ephec-ti.be` sur n'importe quel terminal. Si tout fonctionne, cela devrait vous renvoyer les clés publiques du serveur.
 

# Identification des risques résiduels (non-couverts par des contre-mesures)
- **Tunneling DNS**: Il va faire transiter des logiciels malveillants via le modèle client-serveur. Pour plus d'informations, [cliquez-ici](https://www.paloaltonetworks.com/cyberpedia/what-is-dns-tunneling).
- **Virus**: Si un virus est installé sur le serveur directement, DNSSEC ne pourra rien faire contre cela.

