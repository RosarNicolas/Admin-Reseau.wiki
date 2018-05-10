### Téléchargement de l'image:

    docker pull sameersbn/bind:latest

### Chargement de l'image :
    docker run -d --name=bind --dns=54.37.65.113 \
      --publish=54.37.65.113:53:53/udp \
      --volume=/srv/docker/bind:/data \
      --env='WEBMIN_ENABLED=false' \
      sameersbn/bind:latest
### Légende :
    --name        = nom du conteneur = bind
    --dns         = configure le DNS du container sur 127.0.0.1
    --publish     = DNS accessible sur 54.37.65.113 sur le port 53 => 54.37.65.113:53
    --volume      = volume de partage
    --env         = désactiver webmin
    sameersbn = mise en place d'une interface web pour l'administration.


# Nouvelle configuration sans interface graphique : 

## Déclaration de zone : 
### Mettre esclave par rapport au DNS du prof?
    zone "wt3.ephec-ti.be" {
                     type master;
                     file "/data/bind/etc/zones/db.wt3.ephec-ti.be";
                     allow-transfer { /*adresse ip d'un serveur DNS esclave*/; };
    };


## Configuration de base : 
    cp /etc/bind/db.local /etc/bind/wt3.ephec-ti.be
Copier le fichier de configuration par défaut en le renommant avec le nom de domaine voulu (p.ex.)

### Modification du nouveau fichier copié
    $TTL 3600 ; 1 hour
    $ORIGIN wt3.ephec-ti.be.
    @       IN SOA  ns1.wt3.ephec-ti.be. he201426.wt3.ephec-ti.be. (
                                       2018041901 ;serial
                                       3600       ; refresh (1 hour)
                                       3000       ; retry (50 minutes)
                                       4619200    ; expire (7 weeks 4 days 11 hours 6 minutes 40 seconds)
                                       604800     ; minimum (1 week)
                                       )

    @                           IN      NS      ns1.wt3.ephec-ti.be.
    ns1				IN		A		54.37.65.113
    www				IN		A		54.37.65.113
    b2b				IN		A		54.37.65.115
    intranet		        IN		A		54.37.65.107	



### Les fichiers de config se trouvent dans /srv/docker/bind/bind/etc.

    named.confd.options ==> mettre l'ip 8.8.8.8 dans forwarders en enlevant les commentaires.

    named.conf.local ==> modifier pour obtenir ceci : 

    zone "wt3.ephec-ti.be" {
                     type master;
                     file "/data/bind/etc/zones/db.wt3.ephec-ti.be";
                     allow-transfer { 127.0.0.1; }; // n'autoriser la récursion qu'en local
        };

### reload le bind
    sudo docker kill -s HUP [nom du container]
    sudo docker kill -s HUP bind


## Voir les logs:
    sudo docker logs bind
