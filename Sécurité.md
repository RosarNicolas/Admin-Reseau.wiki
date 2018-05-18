### Site web
Pour empêcher la connexion au serveur via l'ip (et voir les fichiers webs), nous avons ajouter ces lignes au fichier de configuration par défaut (000-default.conf) : <br>

    ServerAdmin me@domain.com
    RewriteEngine on
    RewriteRule ^/(.*)$ https://vitrine.wt3.ephec-ti.be/$1 [R]
