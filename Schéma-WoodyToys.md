Cette section affiche le schéma WoodyToys global et présente les éléments globaux du schéma.  Les détails de chaque service seront repris dans les sections des services concernés (vous pouvez en indiquer les liens ici pour faciliter la navigation).  

## Schéma physique
Ce schéma représente le réseau woodytoys.be tel qu'il sera une fois installé chez le client.

![schema_physique](https://user-images.githubusercontent.com/94830560/165656554-587a31fa-4d79-45d4-a143-e2ff34a070d3.png)

Soit 156.32.187.21, l'adresse publique du réseau woodytoys.be.



## Schéma logique VPS
Schéma logique de ce qui est présent sur les VPS pour le moment.

![schema_logique](https://user-images.githubusercontent.com/94830560/165658622-94e5fcf8-fb8d-48ed-b187-6f7c5db0f7d7.png)


- Le serveur VoIP doit être dans la DMZ car il doit être joint par l'extérieur et par l'entreprise pour tout les appels.
- Le serveur mail doit être dans la DMZ car il doit être joint par l'extérieur et par l'entreprise pour les envois de mails (si quelqu'un de l'extérieur envoi un mail à une personne de l'entreprise, celui-ci sera stocké dans le serveur mail de l'entreprise)





