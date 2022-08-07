# Etat de fonctionnement


Voici les fonctionnalités qui fonctionnent : 

- SOA privé fonctionnel pour la zone l1-3.ephec-ti.be
- Forwarder opérationnel 
- Resolver opérationnel : Accès à internet
- Cloud interne fonctionnel (personnel et partagé), sécurité à améliorer (vérifier fonctionnement des priorités et groupes)
- Accès aux sites de l'entreprise depuis les postes internes. 

Ne fonctionnent pas : 


- Problème avec la zone reverse : SERVFAIL lors d'une requête

# Problème de permissions sur les mount samba


## Problème lors d'un chown ou chmod sur les directory coté ordi.

Avec les mount cifs on ne peut pas changer les permissions par après. Il faut l'indiquer dans la commande de mount. On utilisera dans la commande de mount les paramètres ``uid, guid, dir_mode, file_mode`` pour indiquer les permissions.

## Droits répertoires samba perso ok, mais pas répertoire partagés.

Les droits sur le répertoire personnel sont ok. On a tous les droits quand on est connecté avec le bon utilisateur. Mais pour les droits du répertoire partagé il y a un problème. On a aucun droit alors qu'on devrait les avoir.

-> problème de configuration ?


# Bibliographie
| N°  | Auteur | Date de rédaction | Date de consultation | Titre | Lien | 
|---|---|---|---|---|---|
| 1 |Communauté|6 Avril 2015| 7 Aout 2022 | Mount cifs Network Drive: write permissions and chown | https://unix.stackexchange.com/questions/68079/mount-cifs-network-drive-write-permissions-and-chown |
| 2 |Communauté| 9 Septembre 2021| 7 Aout 2022 | No write permission on mounted CIFS drive | https://serverfault.com/questions/1077107/no-write-permission-on-mounted-cifs-drive|
| 3 |Marin Nedea |28 Juillet 2018| 7 Aout 2022 | Linux and gifs permissions | https://sysadmins.tech/linux-and-cifs-files-permissions/ |