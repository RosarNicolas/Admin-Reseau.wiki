!!! créer container !!!
sudo docker run -dti -p 80:80 --name web -v /home/nicolas/Admin-Reseau/Admin-Reseau/volumeVitrine:/var/www/html ubuntu
!!! créer container !!!

## Comment les avons-nous créé et pourquoi ? : 

<p>Création d'un conteneur pour les trois sites web.
Nous avons choisi d'utiliser un Docker file pour créer un conteneur contenant les trois sites web.
( virtual hosting : plusieurs sites web sur la même adresse ip )
</p>
<p>
En plus de cela, nous avons créé un volume partagé entre notre vps et le conteneur lorsque celui-ci est créé.
Les documents se trouvent dans le fichier partagé <br>
"/home/nicolas/Admin-Reseau/Admin-Reseau/volume_vitrine"<br>
En modifiant ceux-ci, les même documents dans le container sont modifiés.
</p>
Pour mettre les dossiers dans ce volume, nous devons effectuer un pull depuis notre github sur lequel se trouve un dossier avec le même nom que le volume.
</p>
<p>
Commande pour récupérer les données du github et les mettres sur le vps : 
`sudo git pull origin master`
</p>


## Créer la structure de fichier suivante                                

./Dockerfile                                                
./apache-config.conf   


## Créer le volume

    "docker volume create mon_volume"
    
### Voir où le volume se trouve:
    "docker volume inspect mon_volume"
    
### Le déplacer dans la structure liée au github:
    "mv /var/lib/docker/volumes/mon_volume /home/nicolas/Admin-Reseau"
    
Mettre la page web dans le dossier idoine sur le github et effectuer un pull sur le vps.


## Créer l'image

### A l'endroit où se trouve le docker file !!! Ne pas oublier le point !!! 
    "docker build -t [web] . " 

## Créer le conteneur

Paramètres : 
 conteneur 80 et hôte 80 (le premier)<br>
 tenter avec volume :<br>
 `docker run -p 80:80 -d --name [conteneur name] -v /home/nicolas/serveurWeb/mon_volume:/var/www/html [web]`<br>
 Place du volume dans le conteneur web ==> "/var/www/html"<br>
 Copier les fichiers nécessaires (.html, css ...) dans le volume partagé sur le github <br>
 ( Mettre à jour le github sur le vps avec la commande "git pull origin master")<br>
 :no_entry_sign: Nommé le fichier "index" (l'extension peut être ".php" ou ".html") :no_entry_sign: <br>

## Exemple avec vitrine
    "docker run -p 80:80 -d --name vitrine -v /home/nicolas/Admin-Reseau/volume_vitrine:/var/www/html web"


## COMMENTAIRES GENERAUX

Il faut aller mettre une page web SUR le conteneur DANS "www/html".
Il faut envoyer le fichier dynamiquement en utilisant un volume ==> dossier partagé entre le conteneur et le vps.
( volume créé sur vps puis partage lors de la création du conteneur)

## Site vitrine
Le site vitrine se trouve à l'adresse : vitrine.wt3.ephec-ti.be


### Virtual Hosting

Copier le fichier "000-default.conf" 

(se trouvant dans le conteneur web à l'emplacement "/etc/apache2/sites-available/000-default.conf")

Et le mettre dans le dossier "/etc/apache2/" avec le nom du site adapté.

Ex:
- vitrine.conf
- intranet.conf
- b2b.conf
