# Identification des risques

- Accès non autorisé aux partages Samba
- Réponses falsifiées / Phishing auprès du resolver : envoi d'une réponse DNS erronée redirigeant vers un site mal intentionné.
- Déni de service (DOS/DDOS)
- Accès non autorisé à la base de données 
- Injection SQL

# Contre-mesures contrant les risques identifiés

- Proxy web
- Limiter l'accès à la base de donnée (administrateur et sites web)
- Pare-feu, bloquage des ports non utilisés par les services.
- Fail2ban 
- Sécurisation de Samba (limiter les utilisateurs ayant accès, droits spécifiques sur les partages, ...)

# Choix des contre-mesures et justification.

## Sécurisation de samba
Voyons quelques points de la configuration `smb.conf` qui permettent d'améliorer la sécurité

# Identification des risques résiduels (non-couverts par des contre-mesures)
