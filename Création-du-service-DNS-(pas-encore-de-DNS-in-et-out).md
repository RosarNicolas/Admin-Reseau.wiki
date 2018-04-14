### Téléchargement de l'image:

    docker pull sameersbn/bind:latest

### Chargement de l'image :
    docker run -d --name=bind --dns=54.37.65.113 \
      --publish=54.37.65.113:53:53/udp --publish=54.37.65.113:10000:10000 \
      --volume=/srv/docker/bind:/data \
      --env='ROOT_PASSWORD=mdpLOL' \
      sameersbn/bind:latest
### Légende :
    --name        = nom du conteneur = bind
    --dns         = configure le DNS du container sur 127.0.0.1
    --publish     = DNS accessible sur 54.37.65.113 sur le port 53 => 54.37.65.113:53
    --publish     = rends le "webmin" accessible sur l'ip 54.37.65.113: sur le port 10000 => https://54.37.65.113:10000
    --volume      = pas utilisé pour le moment (pas mit dans cmd)
    --env         = mettre le mot de passe root à "mdpLOL"
    sameersbn = mise en place d'une interface web pour l'administration.

### Connexion à cette interface avec le login et mot de passe:
https://54.37.65.113:10000 <br>
**Se loger, aller dans l'onglet server => bind dns server.**



# Nouvelle configuration sans interface graphique : 

## Obtention de l'image : 
`sudo docker pull yeasy/bind:latest`

## Mise en place du container : 
> docker run -d --name=bindpasweb --dns=54.37.65.113 \
>       --publish=54.37.65.113:54:54/udp \
>       -v /srv/docker/bind:/data \
>       -v /srv/docker/etc:/etc/bind \
>       -v /srv/docker/zones:/var/lib/bind \
>       yeasy/bind:latest

// problème pour lancer démon

## Déclaration de zone : 
// Mettre esclave par rapport au DNS du prof?
> zone "wt3.ephec-ti.be" {
>                 type master;
>                 file "/etc/bind/wt3.ephec-ti.be";
>                 allow-transfer { /*adresse ip d'un serveur DNS esclave*/; };
>         };

## Configuration de base : 
Copie d'une configuration de base
> cp /etc/bind/db.local /etc/bind/wt3.ephec-ti.be

Modification du fichier
/* ... */

