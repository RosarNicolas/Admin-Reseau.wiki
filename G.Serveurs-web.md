!!! créer container !!!
sudo docker run -dti -p 80:80 --name web -v /home/loic/Admin-Reseau/volumeWeb:/var/www/html ubuntu
!!! créer container !!!

## Comment les avons-nous créé et pourquoi ? : 

<p>Création d'un conteneur pour chaque site web.
Nous avons choisi de conserver le même Docker file pour créer chaque conteneur contenant chacun un site web.
Par facilité, nous avons décidé d'héberger un site web sur chaque vps.
</p>
<p>
En plus de cela, nous avons créé un volume partagé entre notre vps et le conteneur lorsque celui-ci est créé.
Les documents se trouvant dans le fichier partagé <br>
"/home/[VPS_USER]/Admin-Reseau/volume_vitrine"<br>
Exemple sur le vps517673 : <br>
"/home/nicolas/Admin-Reseau/mon_volume"<br>
</p>
Pour mettre les dossiers dans ce volume, nous devons effectuer un pull depuis notre github sur lequel se trouve un dossier avec le même nom que le volume.
</p>


-------------------------------
Créer la structure de fichier suivante :
 ./Dockerfile                                                
 ./apache-config.conf                                        
-------------------------------


-------------------------------
CREATION DU VOLUME
-------------------------------
    "docker volume create mon_volume"
    
Voir où le volume se trouve:
    "docker volume inspect mon_volume"
    
Le déplacer dans la structure liée au github:
    "mv /var/lib/docker/volumes/mon_volume /home/nicolas/Admin-Reseau"
    
Mettre la page web dans le dossier idoine sur le github et effectuer un pull sur le vps.


-------------------------------
CREATION DE L'IMAGE
------------------------------- 
A l'endroit où se trouve le docker file !!! Ne pas oublier le point !!!
  "docker build -t [web] . " 

-------------------------------
CREATION DU CONTENEUR
-------------------------------
Paramètres : 
 conteneur 80 et hôte 80 (le premier)<br>
 tenter avec volume :<br>
 `docker run -p 80:80 -d --name [conteneur name] -v /home/nicolas/serveurWeb/mon_volume:/var/www/html [web]`<br>
 Place du volume dans le conteneur web ==> "/var/www/html"<br>
 Copier les fichiers nécessaires (.html, css ...) dans le volume partagé sur le github <br>
 ( Mettre à jour le github sur le vps avec la commande "git pull origin master")<br>
 :no_entry_sign: Nommé le fichier "index" (l'extension peut être ".php" ou ".html") :no_entry_sign: <br>


// conteneur (exemple) vitrine
"docker run -p 80:80 -d --name vitrine -v /home/nicolas/Admin-Reseau/volume_vitrine:/var/www/html web"



-------------------------------
COMMENTAIRES GENERAUX
-------------------------------
Il faut aller mettre une page web SUR le conteneur DANS "www/html".
Il faut envoyer le fichier dynamiquement en utilisant un volume ==> dossier partagé entre le conteneur et le vps.
( volume créé sur vps puis partage lors de la création du conteneur)

-------------------------------
A TESTER
-------------------------------
Le site vitrine se trouve à l'adresse : 
www.wt3.ephec-ti.be

-------------------------------
Virtual Hosting
-------------------------------
Copier le fichier "000-default.conf" 

(se trouvant dans le conteneur web à l'emplacement "/etc/apache2/sites-available/000-default.conf")

Et le mettre dans le dossier "/etc/apache2/" avec le nom du site adapté.

Ex:
- vitrine.conf
- intranet.conf
- b2b.conf

# config virtual host
    <VirtualHost *:80>
        ServerAdmin he201426@wt3.ephec-ti.be
        ServerName vitrine.wt3.ephec-ti.be
        DocumentRoot /var/www/html/vitrine/index.php

        <Directory /var/www/html/vitrine/>
            Options Indexes FollowSymLinks MultiViews
            AllowOverride All
            Order deny,allow
            Allow from all
        </Directory>

    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined

    </VirtualHost>