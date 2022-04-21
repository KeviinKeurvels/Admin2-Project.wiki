# Etat de fonctionnement

Toutes les fonctionnalités ont été configurées (cfr [lien vers la liste des tâches de l'analyse]). 

Voici les fonctionnalités qui fonctionnent : 

- Fonctionnalité 1
- Fonctionnalité 2
- ... 

Ne fonctionnent pas : 

- DNS privé : Ne peut pas être testé var le forwarder ne fonctionne pas.
- Forwarder et accès à internet: Problème de requête récursive. Quand on effectue un dig depuis l'intérieur du réseau overlay on a le message d'erreur : "WARNING: recursion requested but not available". Vérifier les options pour lac récursif mais ça m'a l'air bon.
- Directory partagés : pas encore implémentée.
- Containers pour représenter les postes clients : Pas encore implémentés. Réfléchir aux différents outils nécessaires (mute, ...).
- Fonctionnalité X : Accès refusés aux clients internes.  Message de log : <..... >.  Pistes suivies : <........ >

