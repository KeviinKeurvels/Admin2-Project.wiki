# Identification des risques
Plusieurs attaques peuvent arriver contre les serveurs mails. Les plus connues et courantes sont les suivantes:  
- **Phishing**: cette attaque consiste à envoyer un mail malveillant qui va conduire le client visé vers un site qui va le piéger et va recueillir ses données. Le mail malveillant peut aussi installer un virus sur l'ordinateur de la cible.
- **Le SPAM**: malheureusement très connu, le SPAM est une technique qui permet de faire surcharger le serveur en lui envoyant pleins de mails. Cela peut généré une saturation des boîtes mails et peut même surcharger le serveur mail.
- **Spoofing**: technique permettant d'envoyer des emails en utilisant une adresse source diverse (et des fois inexistante).
- **DDOS**: technique permettant de surcharger le serveur en lui envoyant une tonne de requêtes ce qui le rend indisponible.
# Contre-mesures contrant les risques identifiés
Il existe plusieurs moyens de contrer les risques expliqués plus tôt. En voici quelques-unes:
- utiliser un logiciel qui utilise les protocoles DKIM, DMARC ou SPF qui permettent de limiter le spam.
- Utiliser fail2ban pour vérifier qu'aucune attaque DDOS n'est arrivée.
- Crypter les échange avec du cryptage TLS qui permet qu'aucune personne mal intentionné ne puisse lire les échanges
- Pour éliminer le SPAM, un excellent logiciel est **SpamAssassin** qui supprime de manière drastique le spam.

# Choix des contre-mesures et justification.
## SpamAssassin
Voici comment installer et configurer SpamAssassin:  
- Tout d'abord, installez SpamAssassin avec cette commande:  
`apt-get install spamassassin libmail-spf-query-perl`  
2 fichiers doivent être configurés pour SpamAssassin. 
- Le premier fichier est celui qui se trouve dans **/etc/spamassassin/local.cf**. Voici la configuration à y mettre:  
`# SpamAssassin Configuration`  
`rewrite_header Subject  *****SPAM*****`  
`use_bayes               1`  
`bayes_auto_learn        1`  
`required_score          5.0`  
`skip_rbl_checks         0`  
`report_safe             0`  
- Le deuxième fichier est celui qui se trouve dans **/etc/default/spamassassin**. Il suffit juste de changer le `ENABLED=0` en `ENABLED=1` pour activer SpamAssassin.
- Pour finir, redémarrer SpamAssassin avec cette commande:  
`/etc/init.d/spamassassin restart`

# Identification des risques résiduels (non-couverts par des contre-mesures)
