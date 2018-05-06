# Apache doit écouter sur le port 80
Listen 80
<VirtualHost *:80>
    DocumentRoot "var/www/vitrine"
    ServerName wt3.ephec-ti.be
  
    # Autres directives ici
</VirtualHost>

// Copier le fichier "000-default.conf" (un truc du genre)
// se trouvant dans le conteneur web à l'emplacement "/etc/apache2/sites-enabled/000-default.conf"