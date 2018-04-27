## Comment l'avons-nous créé et pourquoi ? : 

<p>Création d'un conteneur pour chaque site web.
Nous avons choisi de conserver le même Docker file pour créer chaque conteneur contenant chacun un site web.
Par facilité, nous avons décidé d'héberger un site web sur chaque vps.
</p>
<p>
En plus de cela, nous avons créé un volume partagé entre notre vps et le conteneur lorsque celui-ci est créé.
Les documents se trouvant dans le fichier partagé 
"/home/[VPS_USER]/Admin-Reseau/volume_vitrine"
exemple sur le vps517673 : 
"/home/nicolas/Admin-Reseau/mon_volume"
Pour mettre les dossiers dans ce volume, nous devons effectuer un pull depuis notre github et copier les éléments dans le volume. (Il est possible de faire en sorte que les fichiers soient directement envoyé depuis le github partagé sur le vps mais n'a pas encore été réalisé (problèmes rencontrés pour ajouter de nouveaux volumes)).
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
    
Voir où il se retrouve:
    "docker volume inspect mon_volume"
    
Le mettre ailleurs:
    "mv /var/lib/docker/volumes/mon_volume /home/nicolas/serveurWeb"
    
Mettre page HTML du dossier github dans le volume dans la directory "_data"


-------------------------------
CREATION DE L'IMAGE
------------------------------- 
A l'endroit où se trouve le docker file !!! Ne pas oublier le point !!!
  "docker build -t [web] . " 

-------------------------------
CREATION DU CONTENEUR
AVEC PORTS DEMANDES
-------------------------------
Créer le conteneur avec les ports adaptés:
  //"docker run -p 8080:80 -d --name [conteneur name] [image name]"
  // conteneur 80 et hote 80 (le premier)
  // tenter avec volume :
  //"docker run -p 80:80 -d --name [conteneur name] -v /home/nicolas/serveurWeb/mon_volume:/var/www/html [web]
  // endroit du volume sur conteneur web ==> "/var/www/html"
  // MAIS copie manuelle du dossier github partagé (à mettre à jour avec "git pull origin master")
  // et copier fichiers nécessaires (.html, css ...) dans le volume partagé

// copier dans volume ce qui arrive via git hub
sudo cp intranet/intranet.html mon_volume/intranet.html
sudo cp vitrine/vitrine.html mon_volume/vitrine.html

// conteneur vitrine
"docker run -p 81:80 -d --name vitrine -v /home/nicolas/Admin-Reseau/mon_volume:/var/www/html web"
// conteneur intranet
"docker run -p 82:80 -d --name intranet -v /home/nicolas/Admin-Reseau/mon_volume:/var/www/html web"


-------------------------------
COMMENTAIRES GENERAUX
-------------------------------
Il faut aller mettre une page web SUR le conteneur DANS "www/html".
Il faut envoyer le fichier dynamiquement en utilisant un volume ==> dossier partagé entre le conteneur et le vps.
( volume créé sur vps puis partage lors de la création du conteneur)

-------------------------------
A TESTER
-------------------------------
http://54.37.65.113:81/vitrine.html.php
http://54.37.65.113:82/intranet.html.php
