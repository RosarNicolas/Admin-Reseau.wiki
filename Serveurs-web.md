!!! créer container !!!
sudo docker run -dti -p 80:80 --name web -v /home/nicolas/Admin-Reseau/Admin-Reseau/volumeVitrine:/var/www/html ubuntu
!!! créer container !!!
<br>
## Comment les avons-nous créé et pourquoi ? : 

<p>Création d'un conteneur pour les trois sites web.
Nous avons choisi d'utiliser un Docker file pour créer un conteneur contenant les trois sites web.
( virtual hosting : plusieurs sites web sur la même adresse ip )
</p>
<p>
En plus de cela, nous avons créé un volume partagé entre notre vps et le conteneur lorsque celui-ci est créé.
Les documents se trouvent dans le fichier partagé<br>
(volume = dossier partagé entre le conteneur et le vps)<br>
"/home/nicolas/Admin-Reseau/Admin-Reseau/volume_vitrine"<br>
En modifiant ceux-ci, les même documents dans le container sont modifiés.
</p>
Pour mettre les dossiers dans ce volume, nous devons effectuer un pull depuis notre github sur lequel se trouve un dossier avec le même nom que le volume.
</p>

### Commande pour récupérer les données du github et les mettres sur le vps : 
    sudo git pull origin master

<br>

## Créer la structure de fichier suivante :                   

./Dockerfile                                                
./apache-config.conf   

<br>

## Créer l'image : 

### A l'endroit où se trouve le docker file (Dockerfile) !!! Ne pas oublier le point !!! 
    "docker build -t web . " 
web étant le nom que nous avons donné à l'image ainsi créée.

<br>

## Créer le conteneur :

Paramètres : 
 Le conteneur expose son port 80 tout comme l'hôte 80 (le premier de 80:xx)<br>
 `docker run -p 80:80 -d --name [conteneur name] --restart on-failure:5 -v /home/nicolas/Admin-Reseau/Admin-Reseau/volume_vitrine:/var/www/html [image name]`<br>
 Place du volume dans le conteneur web ==> "/var/www/html"<br>
 Copier les fichiers nécessaires (.html, css ...) dans le volume partagé sur le github <br>
 ( Mettre à jour le github sur le vps avec la commande "git pull origin master")<br>
 :no_entry_sign: Nommé le fichier "index" (l'extension peut être ".php" ou ".html") :no_entry_sign: <br>

<br>

## Commande : 
    "docker run -p 80:80 -p 443:443 -d --restart on-failure:5 --name webs -v /home/nicolas/Admin-Reseau/Admin-Reseau/volume_vitrine:/var/www/html web"

<br>

## Sites
Le site vitrine se trouve à l'adresse : vitrine.wt3.ephec-ti.be
Le site intranet se trouve à l'adresse : intranet.wt3.ephec-ti.be
Le site b2b se trouve à l'adresse : b2b.wt3.ephec-ti.be


### Virtual Hosting
Le Dockerfile crée automatiquement les fichiers de config nécessaire en les placant dans la directory "sites-enabled"

Ex:
- vitrine.conf
- intranet.conf
- b2b.conf

<br>

### Restriction de l'accès au site intranet
Grâce aux paramètres du virtual hosting, nous avons pû n'autoriser l'accès au site web intranet qu'à certaines IP.

<br>

## Vérification du fonctionnement : 
<u>Accéder aux sites web aux adresses suivants</u><br>
https://vitrine.wt3.ephec-ti.be/ <br>
https://intranet.wt3.ephec-ti.be/ <br>
https://b2b.wt3.ephec-ti.be/ <br>

<u>Vérifier les logs:</u><br>
### sur le VPS
    sudo docker logs mail
### dans le container mail
    cat /var/log/mail/mail.log
    cat /var/log/mail/mail.warn -> tentative d'utilisation du service par des personnes mal intentionnées<br> 
    cat /var/log/mail.clamav.log -> vérification du statut de la base de données du container mail<br>