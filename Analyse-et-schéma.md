# Modélisation du réseau

Explication de comment le réseau WoodyToys est mis en place sur le prototype : Quel service sur quel VPS?  Pourquoi ? Comment les subnets sont représentés?  Quelles limitations existent au niveau du prototype? etc. 

## Swarm et réseau overlay
Notre première idée était de mettre en place un réseau overlay sur lequel on mettrai l'ensemble des containers Docker. Pour faire cela on doit d'abord initialiser un swarm sur un VPS et placer les autres VPS dedans. On a alors un hôte qui fait office de manager et les autres sont des workers. Le manager gère le swarm. On crée ensuite un réseau overlay.

A la création des containers on indique qu'ils appartiennent appartiennent au réseau overlay créé.

On peut avec ce réseau overlay avoir une communication entre deux containers se trouvant sur des VPS différents, tout en utilisant leurs adresses privées. C'est comme si tous les containers (peu importe le VPS sur lequel ils se trouvent) appartenaient à un réseau privé. On à donc une organisation ressemblante au réseau privé qu'aura notre client avec woodytoys.be. 

### Passer du prototype au réseau réel
Le changement de configuration pour passer du prototype au réseau du client est simple. Il suffit de configurer le réseau privé de notre client et les machines à l'intérieur avec les adresses utilisées dans le prototype.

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

Le forwarder va envoyer des requêtes vers soit le SOA privé, soit le resolver. Si les deux derniers se trouvent sur un autre VPS, leurs containers doivent écouter sur le port 53 de ce VPS. On ne peut pas avoir deux containers qui sont mappé sur le même port de l'hôte.
De ce fait le SOA privé et le resolver ne peuvent pas être sur le même VPS sauf si ils sont dans le VPS du forwarder et qu'ils ne gèrent du coup pas de requêtes venant de l'extérieur.


### Limites du à ce prototype
1) Comme vu avant on ne peut pas mettre les serveurs DNS dans les différents VPS comme on veut.
2) On peut pas joindre une machine de n'importe quel type sur un VPS distant :  
 Quand une machine ou un container extérieur essaie de communiquer avec un container dans un VPS il fera d'abord une requête DNS (SOA publique ou privé) pour obtenir l'IP correspondante. Le port ne pouvant pas être transmis lors d'une requête DNS on utilisera uniquement l'adresse du VPS. 
Certains containers utilisent des ports spécifiques qu'on peut mapper avec celui du VPS sur lequel il se trouve (DNS : 53, VoIP : , WEB : 80, ...). Les requêtes gérés par ces services seront d'office envoyés en directions de ces ports. Mais dans le cas où les containers n'ont pas de service particulier, on mappe sur un port quelconque. Dans ce deuxième cas le container ne pourra pas être atteint.

### Passer du prototype au réseau réel
Passer du prototype au réseau de l'entreprise du client est plus compliqué. Nous utilisons dans les configurations des adresses IP privées (quand on accède à un container se trouvant sur le même VPS) et des IP publiques (quand on doit atteindre un container sur un autre VPS). Il faudra configurer le réseau client et puis modifier les adresses IP dans les fichiers de configuration.



# Schéma du prototype

Affichage et explication du schéma du prototype et de son adressage. 



