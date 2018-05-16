### Téléchargement de l'image:

    docker pull sameersbn/bind:latest

### Chargement de l'image :
    docker run -d --name=bind --dns=54.37.65.113 \
      --publish=54.37.65.113:53:53/udp \
      --volume=/srv/docker/bind:/data \
      --env='WEBMIN_ENABLED=false' \
      --restart on-failure:5 \
      sameersbn/bind:latest
### Légende :
    --name        = nom du conteneur = bind
    --dns         = configure le DNS du container sur 127.0.0.1
    --publish     = DNS accessible sur 54.37.65.113 sur le port 53 => 54.37.65.113:53
    --volume      = volume de partage
    --env         = désactiver webmin
    sameersbn = mise en place d'une interface web pour l'administration.


## Configuration de base : 
    cp /etc/bind/db.local /etc/bind/wt3.ephec-ti.be
Copier le fichier de configuration par défaut en le renommant avec le nom de domaine voulu (p.ex.)

### Modification du nouveau fichier copié : 
   
   
    ;
    $TTL    3600
    $ORIGIN wt3.ephec-ti.be.
    @       IN      SOA     ns1.wt3.ephec-ti.be. he201426.wt3.ephec-ti.be. (
                     2018051003         ; Serial
                           7200         ; Refresh
                           3000         ; Retry
                        1209600         ; Expire
                         604800 )       ; Negative Cache TTL
    ;
    @               IN      NS      ns1.wt3.ephec-ti.be.
    @               IN      MX      10 mail
    @               IN      TXT     "v=spf1 a mx ip4:54.37.65.113"
    ns1             IN      A       54.37.65.113
    mail            IN      A       54.37.65.113
    web             IN      A       54.37.65.113
    vitrine         IN      CNAME   web
    intranet        IN      CNAME   web
    b2b             IN      CNAME   web
    smtp            IN      CNAME   mail
    pop3            IN      CNAME   mail
    imap            IN      CNAME   mail
    mail._domainkey IN      TXT     ( "v=DKIM1; h=sha256; k=rsa; "
              "p=MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAwHVxCRl4dMgTqjx6o3AbaQkcQ/Ji6OXy9/rYEoweLZiUZLNSAxSMB+hpebchKJa/TlfqRSZJNFj    XncUOeHIgVyrQDZfPf8zBehoUuIMiOUG7A0MEoUY5EgGCToudstT0qAAh42VrPc3u7alyZQeod54JjSh+W5pccMQoP1ygmipixel34Q51OMwTRrNVHoWisk3A0    TpjPz2se7"
              "7TQ09IJp7gLYy89Z08eqS3/4T/1MgTduUDrRzRjuO0kTzvG1e5Tpg3kObN3r1fRYIFnYc7i0AuDHSemQYFedWjIYXKDopA8lrkkZyjLENBjDJxVzC2nQ3xEcp    6ob7YPmVwh0TApwIDAQAB" )  ; ----- DKIM key mail for wt3.ephec-ti.be
    _dmarc          IN      TXT     ("v=DMARC1;p=none;sp=reject;pct=20;" 
            "adkim=r;aspf=r")

    _sip._udp		SRV	0	0	5060	sip
    _sip._tcp		SRV 	0	0	5060	sip
    sip			IN	A	54.37.65.113



## Déclaration de zone & résolveur : 
### Les fichiers de config se trouvent dans /srv/docker/bind/bind/etc : 


    named.conf.local ==> modifier pour obtenir ceci : 

    zone "wt3.ephec-ti.be" {
                     type master;
                     file "/data/bind/etc/zones/db.wt3.ephec-ti.be";
                     allow-transfer { 127.0.0.1; }; // n'autoriser la récursion qu'en local
        };

### Résolveur
    named.confd.options ==> mettre l'ip 8.8.8.8 dans forwarders en enlevant les commentaires.
Actuellement, nous utilisons le résolveur de google

### reload le bind : 
    sudo docker kill -s HUP [nom du container]
    sudo docker kill -s HUP bind


### Voir les logs:
    sudo docker logs bind

## Vérification du fonctionnement : 
Il existe de nombreux moyens de vérifier le fonctionnement du service DNS entre autre : 

<u>Avec des outils web (gratuit):<u>
1. **https://mxtoolbox.com**.<br> Ce site effectue une batterie de test pour vérifier l'état du DNS ( les différents record sont tester et un feedback est proposé en cas de problème détecté).

<u>Ou bien par des test des services utilisant le DNS :<u>
1. Accéder aux sites web <br>
https://vitrine.wt3.ephec-ti.be/ <br>
https://intranet.wt3.ephec-ti.be/ <br>
https://b2b.wt3.ephec-ti.be/ <br>

2. Envoyer un mail avec une adresse "@wt3.ephec-ti.be"

<u>Ou encore en vérifiant les logs:</u> <br>
1. Voir troubleshooting <br>
https://github.com/RosarNicolas2TL1/Admin-Reseau/wiki/J.-Troubleshooting
