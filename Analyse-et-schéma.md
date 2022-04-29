# Modélisation du réseau

Explication de comment le réseau WoodyToys est mis en place sur le prototype : Quel service sur quel VPS?  Pourquoi ? Comment les subnets sont représentés?  Quelles limitations existent au niveau du prototype? etc. 

## Swarm et réseau overlay
Notre première idée était de mettre en place un réseau overlay sur lequel on mettrai l'ensemble des containers Docker. Pour faire cela on doit d'abord initialiser un swarm sur un VPS et placer les autres VPS dedans. On a alors un hôte qui fait office de manager et les autres sont des workers. Le manager gère le swarm. On crée ensuite un réseau overlay.

A la création des containers on indique qu'ils appartiennent appartiennent au réseau overlay créé.

On peut avec ce réseau overlay avoir une communication entre deux containers se trouvant sur des VPS différents, tout en utilisant leurs adresses privées. C'est comme si tous les containers (peu importe le VPS sur lequel ils se trouvent) appartenaient à un réseau privé. On à donc une organisation ressemblante au réseau privé qu'aura notre client avec woodytoys.be. 

Le changement de configuration pour passer du prototype au réseau du client est simple. Il suffit de configurer le réseau privé et les machines à l'intérieur avec les adresses utilisées dans le prototype.

## Pour le moment
L'installation d'un swarm et d'un réseau overlay est au final quelque chose que nous mettrons en place plus tard de manière optionnelle. Nous allons pour le moment répartir les différents services dans les VPS dont chacun à un réseau local. 

VPS 1 : 176.96.231.159
- serveur web
- serveur mail

VPS 2 : 176.96.231.160
- serveur VoIP

VPS 3 : 176.96.231.161
- serveur SOA publique
- serveur SOA privé
- serveur forwarder
- serveur resolver
- // ensemble des postes clients (ordis/postes VoIP) ?

Nous avons décidé de mettre le serveur VoIP seul sur un VPS car il prendrait apparemment pas mal de ressources (source: Virginie VAN DEN SCHRIECK). Le mettre avec beaucoup d'autres services pourrait ralentir le fonctionnement dû à de la surcharge.

Lorsqu'un container d'un serveur DNS doit gérer des requêtes venant de l'extérieur du VPS sur lequel il est il doit écouter sur le port 53 (tcp et udp) de celui-ci. Le SOA publique reçoit des requêtes venant de l'extérieur (internet). son container doit donc mapper sur port 53 sur celui du VPS (udp et tcp). 

Le forwarder va envoyer des requêtes vers soit le SOA privé, soit le resolver. Si l'un des deux derniers se trouve dans un VPS différent du forwarder il doit être sur un VPS où il n'y à pas d'autre serveur DNS qui écoute sur le port 53. Deux containers DNS écoutant des requêtes venant de l'extérieur sur les mêmes ports du VPS n'est pas possible. Si ces trois containers sont sur le même VPS, pas de problème car le SOA privé et le resolver ne gère pas des requêtes venant de l'extérieur.

// limitations du proto

Passer du prototype au réseau de l'entreprise du client est plus compliqué. Nous utilisons dans les configurations des adresses IP privées (quand on accède à un container se trouvant sur le même VPS) et des IP publiques (quand on doit atteindre un container sur un autre VPS). Il faudra configurer le réseau client et puis modifier les fichiers de configuration.

# Schéma du prototype

Affichage et explication du schéma du prototype et de son adressage. 



