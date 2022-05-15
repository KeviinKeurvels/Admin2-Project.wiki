# Identification des risques  

Plusieurs attaques peuvent être exécutées contre votre DNS public. Voici quelques exemples parmi d'autres:  

- **Attaque DDoS**: C'est une attaque utilisé pour faire une surcharge au niveau du réseau et, dans notre cas, au niveau du DNS public. Le principe est de saturer la machine avec pleins de requêtes.
- **Cache Poisonning** Le hacker va stocker des informations qui sont incorrectes dans le cache du DNS (d'où le nom de Cache Poisonning). Après cela, le DNS va donc fournir de fausses informations aux clients et le DNS va les rediriger vers les machines des hackeurs (qui leurs veulent rarement du bien) et faire ce qu'il veut avec les clients.

# Contre-mesures contrant les risques identifiés
## Pour contrer les attaques DDos

- Mettre en place une redondance au niveau des serveurs pour que, quand le serveur principal est infecté, un autre puisse prendre sa place sur le temps que l'autre se fait réparé par un technicien. 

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


# Identification des risques résiduels (non-couverts par des contre-mesures)
