# Utilisation de Docker dans le cadre du projet
Nous avons utilisé des conteneurs Docker, sur des VPS qui nous étaient alloués, pour pouvoir séparer chaque service dans un endroit à part et pour pouvoir, si on le souhaitait pour une raison ou une autre, pouvoir travailler sur un autre OS (par exemple Debian au lieu d'Ubuntu).  

Cela évite aussi le fait d'avoir un problème dans un service et que, à cause de cela, tout le serveur plante, crash ou se corrompt.  

C'est donc à la fois une façon utile de travailler et une façon d'éviter les problèmes plutôt gênants.   

# Comment installer Docker
Si vous allez voir sur le [site de Docker](https://docs.docker.com/engine/install/ubuntu/), des commandes vous sont données pour pouvoir l'installer. 

Voici les différentes commandes:  
1. `sudo apt-get remove docker docker-engine docker.io containerd runc`  
1. `sudo apt-get install ca-certificates curl gnupg lsb-release`  
1. `curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg`  
1. ` echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null `  
1. `sudo apt-get install docker-ce docker-ce-cli containerd.io docker-compose-plugin`  

# Comment créer un Dockerfile
Pour créer un Dockerfile, créez d'abord un fichier nommé Dockerfile de préférence dans un dossier portant le nom de ce que vous allez faire comme service (par exemple, pour un Dockerfile qui va être utilisé pour faire un service mail, mettez-le de préférence dans un dossier nommé _mail_).  

Voici la commande pour créer un fichier nommé Dockerfile:  
`touch Dockerfile`  

Allez en mode d'édition de ce fichier (`nano Dockerfile`)  et copiez un _template _comme celui-ci:  

```
# Indiquez la version de l'OS que vous souhaitez
FROM ubuntu:latest

# Installer les outils 
RUN apt update -y && apt upgrade -y
RUN apt install <nom des outils>


# Récupération des fichiers dans un dossier de config présent sur le VPS
COPY config/<nom du premier fichier dans le dossier config> <chemin dans le conteneur>
COPY config/<nom du deuxième fichier dans le dossier config> <chemin dans le conteneur>
COPY config/<nom du troisième fichier dans le dossier config> <chemin dans le conteneur>

# Exposer le conteneur sur un port particulier
EXPOSE <port>

CMD <commande qui s'exécutera sur le VPS>
```  

Remplacez les champs par ce que vous voulez. Voici un exemple: 
 
```
# Indiquez la version de l'OS que vous souhaitez
FROM ubuntu:latest

# Installer les outils 
RUN apt update -y
RUN apt upgrade -y
RUN apt-get update
RUN apt-get upgrade

RUN apt-get install nano
RUN apt install net-tools
RUN apt install dnsutils -y
RUN apt-get install iputils-ping -y


# Récupération des fichiers dans un dossier de config présent sur le VPS
COPY config/db.l1-3.ephec-ti.be /etc/bind
COPY config/named.conf /etc/bind

# Exposer le conteneur sur un port particulier
EXPOSE 53/tcp
EXPOSE 53/udp
EXPOSE 953/tcp

CMD tail -f /dev/null
``` 

# Créer une image Docker à partir du Dockerfile

Maintenant que votre Dockerfile est fait, vous pouvez passer à la création de l'image Docker. Pour faire cela, tapez cette commande:  
`sudo docker build .`  

Cela va créer votre image que vous pouvez d'ailleurs voir si vous tapez la commande suivante:  
`sudo docker images`  

# Lancer un conteneur Docker  

Pour finir, vous pouvez lancer votre conteneur en tapant la commande suivante:  
`sudo docker run -d -p80:80 --name <nom du conteneur> -it <le hash de votre image>` 
 
Si nous regardons de plus près, nous pouvons voir plusieurs choses:  
* **-d**: il indique que le conteneur doit être allumé même lorsque vous n'êtes pas dedans. Le **-d** veut dire _deamon _qui est, par définition, un programme qui tourne en arrière plan.  

* **-p80:80**: il indique quel port le conteneur va utiliser et avec quel port du VPS vous allez le lier. Ici nous prenons le port 80 du conteneur que nous mettons sur le port 80 du VPS.

* **--name**: il indique le nom que vous voulez mettre à votre conteneur. Il est utile pour y voir plus clair dans tout vos conteneurs.

* **-it**: il indique que vous allez utiliser _bash_ pour exécuter cette commande.

* **le hash de votre image**: il indique quelle image doit être lancée. Vous pouvez voir les différents hash en tapant la commande `sudo docker images`.

# Voir tout les conteneurs Docker créés
Pour voir tout les conteneurs Docker créés, tapez la commande:  
`sudo docker ps -a` 

# Pour rentrer dans un conteneur

Pour rentrer dans un conteneur, tapez la commande suivante:  
`sudo docker exec -it <nom du conteneur> /bin/bash`  

Si nous regardons de plus près, nous pouvons voir plusieurs choses:  

* **-it**: il indique que vous allez utiliser _bash_ pour exécuter cette commande.  
* **nom du conteneur**: il indique le conteneur dans lequel vous voulez entrer.
* **/bin/bash**: il indique que vous allez utiliser _bash_ dans le conteneur. 



