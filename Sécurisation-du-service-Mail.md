# Identification des risques
Plusieurs attaques peuvent arriver contre les serveurs mails. Les plus connues et courantes sont les suivantes:  
- **Phishing**: cette attaque consiste à envoyer un mail malveillant qui va conduire le client visé vers un site qui va le piéger et va recueillir ses données. Le mail malveillant peut aussi installer un virus sur l'ordinateur de la cible.
- **Le SPAM**: malheureusement très connu, le SPAM est une technique qui permet de faire surcharger le serveur en lui envoyant pleins de mails. Cela peut généré une saturation des boîtes mails et peut même surcharger le serveur mail.
- **Spoofing**: technique permettant d'envoyer des emails en utilisant une adresse source diverse (et des fois immaginaire).
- **DDOS**: technique permettant de surcharger le serveur en lui envoyant une tonne de requêtes ce qui le rend indisponible.
# Contre-mesures contrant les risques identifiés
Il existe plusieurs moyens de contrer les risques expliqués plus tôt. En voici quelques-uns:
- utiliser un logiciel qui utilise les protocoles DKIM, DMARC ou SPF qui permettent de limiter le spam.
- Utiliser fail2ban pour vérifier qu'aucune attaque DDOS n'est arrivée.
- Crypter les échanges avec du cryptage TLS qui permet qu'aucune personne mal intentionnée ne puisse lire les échanges
- Pour éliminer le SPAM, un excellent logiciel est **SpamAssassin** qui supprime de manière drastique le spam.

# Choix des contre-mesures et justification.
## SpamAssassin
Voici comment installer et configurer SpamAssassin:  

- Tout d'abord, installez SpamAssassin avec cette commande:  
`apt-get install spamassassin libmail-spf-query-perl`  

**2 fichiers doivent être configurés pour SpamAssassin. **

- Le premier fichier est celui qui se trouve dans **/etc/spamassassin/local.cf**. Voici la configuration à y mettre:  
`# SpamAssassin Configuration`  
`rewrite_header Subject  *****SPAM*****`  
`use_bayes               1`  
`bayes_auto_learn        1`  
`required_score          5.0`  
`skip_rbl_checks         0`  
`report_safe             0`  

- Le deuxième fichier est celui qui se trouve dans **/etc/default/spamassassin**. Il suffit juste de changer le `ENABLED=0` en `ENABLED=1` pour activer SpamAssassin.

- Pour finir, redémarrez SpamAssassin avec cette commande:  
`/etc/init.d/spamassassin restart`

## OpenDKIM
- Pour installer OpenDKIM, tapez cette commande:  
`apt install opendkim`  

- Pour configurer OpenDKIM, nous devons aller dans le fichier de configuration:  
`nano /etc/opendkim.conf`
  
- Changez la ligne `Mode v` par `Mode sv` pour dire que vous allez aussi signer les emails sortants

- Enlevez ensuite les commentaires aux lignes suivantes pour les activer:
`Keyfile`  
`KeyTable`  
`SigningTable`    
`ExternalIgnoreList`    
`InternalHosts`  

- Et finalement, ajoutez à la fin du fichier, la ligne `Domain l1-3.ephec-ti.be` ainsi que `RequireSafeKeys False`

- Ensuite, nous allons configurer le fichier contenant la table des signatures:  
`nano /etc/opendkim/SigningTable`  

- Pour indiquer à OpenDKIM qu'il doit signer les requêtes de votre domaine, vous devez indiquer à la fin du fichier:  
`*@l1-3.ephec-ti.be default._domainkey.l1-3.ephec-ti.be`  

PS: la clé est identifiée par default._domainkey.l1-3.ephec-ti.be (default étant le sélecteur DKIM (il permet de choisir une clé spécifique pour le domaine dans le cas où nous aurions plusieurs domaines)).

- Sauvegardez le fichier

- Éditez le fichier contenant la table des clés:  
`nano /etc/opendkim/KeyTable`  

- Ajoutez cette ligne qui spécifie où se situe la clé privée DKIM:  
`default._domainkey.l1-3.ephec-ti.be l1-3.ephec-ti.be:default:/etc/opendkim/keys/l1-3.ephec-ti.be/default.private`  

- Sauvegardez le fichier  

- Éditez le fichier contenant les hôtes de notre réseau qui sont des hôtes *trusted*:
`nano /etc/opendkim/TrustedHosts`  

- Ajoutez la ligne `*.l1-3.ephec-ti.be` à la fin du fichier pour autoriser toutes les adresses email contenues dans ce domaine.  

- Nous allons maintenant générez les clés privées et publiques. Pour cela, et toujours dans l'optique d'être flexible dans le cas de gestion de plusieurs domaines, créez un dossier pour votre domaine dans le dossier des clés:  
`mkdir /etc/opendkim/keys/l1-3.ephec-ti.be`  

- Pour créer les clés, nous allons utiliser l'outil **opendkim-genkey**. Tapez la commande suivante:  
`opendkim-genkey -b 1024 -d l1-3.ephec-ti.be -D /etc/opendkim/keys/l1-3.ephec-ti.be -s default -v`  

-Après cela, opendkim doit être le propriétaire des clés pour pouvoir les utiliser. Pour cela, tapez cette commande:  
`chown opendkim:opendkim /etc/opendkim/keys -R `  

- Pour finaliser la configuration de DKIM, vous devez mettre la clé publique dans la configuration de votre DNS. Cette clé se trouve à l'emplacement suivant:  
`cat /etc/opendkim/keys/l1-3.ephec-ti.be/default.txt`

- La dernière étape est de connecter postfix à OpenDKIM. Allez dans le fichier de configuration de postfix:  
`nano /etc/postfix/main.cf`  

- Ajoutez ces lignes là à la fin du fichier pour que postfix fasse appel à OpenDKIM quand il en aura besoin:  
`smtpd_milters = inet:127.0.0.1:8891`  
`non_smtpd_milters = $smtpd_milters milter_default_action = accept `  

- Finalement, redémarrez OpenDKIM:  
`service opendkim restart`  

- Ainsi que postfix:  
`service postfix restart`  

Et voilà tout est configuré pour OpenDKIM !

## SPF
Pour activer SPF, ajoutez tout simplement à votre fichier de zone, la ligne suivante:  
`l1-3.ephec-ti.be.    IN      TXT     "v=spf1 include:mail.l1-3.ephec-ti.be ip4:176.96.231.161 -all"`  
Cela active SPF pour la zone l1-3.ephec-ti.be.  
## DMARK
Pour activer DMARK, ajoutez tout simplement à votre fichier de zone, la ligne suivante:  
`_dmarc  IN      TXT     "v=DMARC1; p=reject;"`  
Cela active DMARK pour la zone l1-3.ephec-ti.be. À noter que le paramètre p sert à dire, dans ce cas-ci, que les e-mails frauduleux vont être rejetés. 
## TLS
- Pour configurer TLS, il vous faut tout d'abord générer la clé et le certificat. Pour cela, allez dans le dossier de postfix:  
`cd /etc/postfix`  

- Et tapez la commande suivante:  
`openssl req -nodes -new -x509 -keyout dsfc.key -out dsfc.crt`  

- Allez ensuite dans le fichier de configuration de postfix:  
`nano /etc/postfix/main.cf`

- Et ajoutez les directives suivantes:  
`smtpd_use_tls = yes`  
`smtpd_tls_key_file = /etc/postfix/dsfc.key`  
`smtpd_tls_cert_file = /etc/postfix/dsfc.crt`  
`smtpd_tls_ask_ccert = yes`  
`smtpd_tls_req_ccert = yes`  
`smtpd_tls_security_level = encrypt`  
`smtpd_tls_auth_only = yes`  
`smtpd_tls_ccert_verifydepth = 1`  
`smtpd_tls_session_cache_database = btree:/var/lib/postfix/smtpd_scache`  
`smtpd_tls_session_cache_timeout = 86400`

Et voilà TLS est configuré !
