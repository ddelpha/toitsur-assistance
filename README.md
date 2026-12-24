# Toit Sûr Assistance

Site statique, sans dépendance. Prévisualisation locale : `python3 -m http.server 8000`, puis http://localhost:8000/.

Domaine de production prévu : https://toitsur-assistance.fr/ (activation OVH en attente lors de la préparation).

## Déploiement OVH

La branche de préparation doit être fusionnée dans main uniquement après confirmation de l’hébergement, du protocole FTP/FTPS, du port, du répertoire distant et des trois secrets propres à ce client : OVH_FTP_SERVER, OVH_FTP_USERNAME, OVH_FTP_PASSWORD. Ne jamais copier les identifiants d’un autre client. Vérifier également l’identité de l’hébergeur sur le contrat.

Activer le déploiement via la variable de dépôt OVH_DEPLOY_ENABLED (valeur true) seulement lorsque ces contrôles sont terminés. Sans cette variable, le workflow ne déploie rien. Le workflow utilise comme valeurs de configuration à confirmer OVH_FTP_PROTOCOL, OVH_FTP_PORT, OVH_FTP_ROOT. Le workflow peut être lancé manuellement après activation.

Après publication, vérifier les URL principales, HTTPS, robots.txt et sitemap.xml, puis configurer Google Search Console. Confirmer les coordonnées, le SIRET, la TVA, l’assurance et les droits de publication des photos.
