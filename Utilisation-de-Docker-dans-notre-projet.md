Nous avons bien évidemment utilisé Docker pour mettre en place tous nos services sur nos VPS. Chaque container est build à partir d'un Dockerfile correspondant à ses besoins. Nous avons donc par exemple un Dockerfiles pour les containers utilisant bind (services DNS), un pour Dockerfile pour le container du serveur mail, celui du serveur web, etc.

## Persistance des données

Certaines d'entre nous ont mis en place un moyen d'avoir des données persistantes avec des bind mounts ou named volumes. Dans l'optique d'améliorer notre projet nous pourrions recréer les containers n'ayant pas de persistance de données et la leur ajouter. 

- Named volumes : Docker permets de la persistance de données en créant, sur l'hôte qui fait tourner les containers, des dossiers où seront stockés les données.
- Bind mounts : Assez similaire aux bind mounts sauf qu'ici on peut cibler l'endroit sur l'hôte où les données seront stockées. On peut ajouter et modifier les données depuis l'hôte. Ces changements seront aussi faits dans les/les containers utilisant le bind mount.

Il est donc pratique d'utiliser des bind mounts pour certains containers. On peut accéder plus facilement aux différentes configurations depuis l'hôte si on le veux. Pour d'autres containers il sera plus interessant d'utiliser des named volumes. Par exemple pour les postes clients où on veut avoir une persistance des données mais utiliser les bind mounts surchargeraient l'organisation des fichiers sur la machine hôte. Cependant, avec les named volumes on aurait besoin de se connecter à chaque poste client pour installer les fichiers de configuration nécessaires.

Il est possible d'avoir plusieurs named volumes et bind mounts sur un container mais les premiers essais n'ont pas été concluant. 


## Réseau entre containers

Nous avions d'abord pensé à utiliser un réseau overlay pour permettre une communications entre les containers sur les différents VPS. Nous avons abandonné cette idée quand notre prof nous a indiqué que cela faisait partie des compétences avancées. Bien que cela aurait pu être interessant nous étions déjà en retard et nous n'étions pas assez informé sur le Docker swarm et les réseaux overlay.

Nous avons au final utilisé un réseau bridge pour connecter les containers les containers du VPS 176.96.231.161 entre eux. Ils communiquent par ce réseau "woodytoys_network". Le VPS 176.96.231.159 ne possède qu'un container, un container apache en charge du service web. Nous n'avons pas eu besoin de créer un réseau sur ce VPS et l'entièreté du traffic sont des requêtes web venant de l'extérieur du VPS. Le container apache écoute sur le port 80/tcp du VPS pour recevoir ces requêtes. Le VPS 176.96.231.160 quand à lui n'est pas utilisé. Il est bloqué dû à une erreur de configuration dans les fichiers sudoers. Nous ne pouvons plus rien faire dessus à cause de cela.

