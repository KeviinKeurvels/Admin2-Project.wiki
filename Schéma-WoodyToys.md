Cette section affiche le schéma WoodyToys global et présente les éléments globaux du schéma.  Les détails de chaque service seront repris dans les sections des services concernés (vous pouvez en indiquer les liens ici pour faciliter la navigation).  

## Schéma physique
Ce schéma représente le réseau woodytoys.be tel qu'il sera une fois installé chez le client.

![schema_physique](https://user-images.githubusercontent.com/94830560/166463769-66a13453-b6a8-45c1-8f5f-28431fc4242c.png)



On a ici une vue du réseau privé woodytoys. Ce réseau à l'adresse 172.19.0.0 /16.

156.32.187.21 est l'adresse publique du réseau woodytoys.be.

### DMZ (172.19.1.0 /24) :
Ensemble des machines ayant un contact direct avec l'extérieur.
- ns.woodytoys.be, 172.19.1.1, SOA publique, serveur autoritaire du domaine. (zone?)
- web.woodytoys.be, 172.19.1.2, serveur web. 
- mail.woodytoys.be, 172.19.1.3, serveur mail.
- voip.woodytoys.be

### Postes utilisateurs (172.19.2.0 /24) :
Contient tous les postes client (ordinateurs, téléphones, ...) du réseau. On les regroupe par localisation : 
1) Direction
2) Secrétariat
3) Service comptable
4) Bureaux des commerciaux
5) Atelier
6) Hangar

### Secured zone (172.19.3.0 /24) :
Comprends l'ensemble des serveurs et machines devant être protégés de l'extérieur et l'intérieur.
- soa.woodytoys.be, 172.19.3.1, SOA privé.

### Autres serveurs (172.19.4.0 /24) : 
- forwarder.woodytoys.be, 172.19.4.1
- resolver.woodytoys.be, 172.19.4.2
- dhcp.woodytoys.be



## Schéma logique VPS
Schéma logique de ce qui est présent sur les VPS pour le moment.

![schema_logique](https://user-images.githubusercontent.com/94830560/165658622-94e5fcf8-fb8d-48ed-b187-6f7c5db0f7d7.png)


- Le serveur VoIP doit être dans la DMZ car il doit être joint par l'extérieur et par l'entreprise pour tout les appels.
- Le serveur mail doit être dans la DMZ car il doit être joint par l'extérieur et par l'entreprise pour les envois de mails (si quelqu'un de l'extérieur envoi un mail à une personne de l'entreprise, celui-ci sera stocké dans le serveur mail de l'entreprise)





