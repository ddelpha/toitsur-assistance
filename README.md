# Toit Sûr Assistance

Site statique, sans dépendance. Prévisualisation locale : `python3 -m http.server 8000`, puis http://localhost:8000/.

Domaine de production : https://toitsur-assistance.fr/ (premier déploiement à vérifier).

## Déploiement OVH

Hébergement OVH propre à ce client : FTP port 21, répertoire distant /www/. Les trois secrets de dépôt OVH_FTP_SERVER, OVH_FTP_USERNAME et OVH_FTP_PASSWORD sont requis. Ne jamais copier les identifiants d’un autre client. Chaque push sur main déclenche le déploiement ; le workflow peut également être lancé manuellement. FTP classique ne chiffre pas la connexion ; privilégier un transfert chiffré si l’offre permet une configuration compatible.

Après publication, vérifier les URL principales, HTTPS, robots.txt et sitemap.xml, puis configurer Google Search Console. Confirmer les coordonnées, le SIRET, la TVA, l’assurance et les droits de publication des photos.
