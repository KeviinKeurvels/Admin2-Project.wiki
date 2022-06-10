# Utilisation de Docker dans le cadre du projet
Nous avons utilisé des conteneurs Docker, sur des VPS qui nous étaient alloués, pour pouvoir séparer chaque service dans un endroit à part et pour pouvoir, si on le souhaitait pour une raison ou une autre, pouvoir travailler sur un autre OS (par exemple Debian au lieu d'Ubuntu).  

Cela arrange aussi le problème d'avoir un problème dans un service et que, à cause de cela, tout le serveur plante, crash ou se corrompt.  

C'est donc à la fois une façon utile de travailler et une façon d'éviter les problèmes plutôt gênant.   

# Comment installer Docker
Si nous allons voir sur le [site de Docker](https://docs.docker.com/engine/install/ubuntu/), des commandes nous aient donné pour pouvoir l'installer. Voici les différentes commandes:  
1. `sudo apt-get remove docker docker-engine docker.io containerd runc`  
1. `sudo apt-get install ca-certificates curl gnupg lsb-release`  
1. `curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg`  
1. ` echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null `  
1. `sudo apt-get install docker-ce docker-ce-cli containerd.io docker-compose-plugin`  
# Comment créer un Dockerfile
Pour créer un Dockerfile, créez d'abord un fichier nommé Dockerfile de préférence dans un dossier portant le nom de ce que vous allez faire comme service (par exemple, pour un Dockerfile qui va être utilisé pour faire un service mail, mettez-le de préférence dans un dossier nommé _mail_). Voici le commande pour créer un fichier nommé Dockerfile:  
`touch Dockerfile`  
Allez en mode d'édition de ce fichier (`nano Dockerfile`)  et copiez un template comme celui-ci:  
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










