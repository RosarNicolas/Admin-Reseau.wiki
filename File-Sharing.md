# Samba - Partage de fichiers
Source : https://openclassrooms.com/courses/mettre-en-place-un-serveur-samba

### Télécharger l'image de Docker Hub
    docker run --name=samba -p 140:140 -p 446:446 -d dreamcat4/samba

### Connect to container
    sudo docker exec -ti samba bash

## Création des clients
Pour que les employés puissent se connecter au serveur, avant il va falloir créer leurs comptes d'utilisateur. Sous Linux, vous pouvez même créer des groupes d'utilisateurs. 

### Créons les groupes 
    groupadd Employes
    groupadd Direction
    groupadd Secretariat

### Maintenant, créons les utilisateurs avec la commande
    useradd -m -g Employes carole
    useradd -m -g Employes jean
    useradd -m -g Direction directeur
    useradd -m -g Secretariat secretaire

### Nous allons ensuite lier ces utilisateurs à Samba via la commande 
    smbpasswd -a carole
    smbpasswd -a jean
    smbpasswd -a directeur
    smbpasswd -a secretaire

### Maintenant créons les différents dossiers avec la commande 
    mkdir /home/Employes
    mkdir /home/Direction
    mkdir /home/Secretariat
    mkdir /home/Commun

Le dossier Employes sera accessible uniquement par le groupe éponyme, de même pour le dossier Direction et Secretariat. Le dossier Commun sera lui accessible par tous le monde.

Pour rendre le dossier Commun accessible à tout le monde, il faut taper la commande :

    chmod 777 /home/Commun

Le répertoire Employes sera réservé au groupe Employes. Nous devons donc attribuer ce répertoire au groupe Employes et leur donner les droits

    chown -R root:Employes /home/Employes
    chmod -R 770 /home/Employes

La première commande attribue le répertoire Employes à l'utilisateur root (vous pouvez l'attribuer à un autre utilisateur, de préférence un qui appartienne au groupe Parents) et au groupe Employes.

La deuxième commande donne tous les droits sur le répertoire Direction au propriétaire (c'est à dire root) et au groupe propriétaire, c'est à dire Direction.

Nous faisons de même avec le répertoire Direction et Secrétariat:

    chown -R root:Direction /home/Direction
    chmod -R 770 /home/Direction
    chown -R root:Secretariat /home/Secretariat
    chmod -R 770 /home/Secretariat


Voilà, notre serveur est installé et les comptes des clients sont créés. Il ne reste plus qu'à configurer le serveur.

## Configuration du serveur
Le fichier de configuration de Samba se trouve dans /etc/samba. Allons-y :

    cd /etc/samba
Maintenant copions le fichier de configuration de Samba afin d'éviter de tout refaire à cause d'une mauvaise manipulation :

    cp /etc/samba/smb.conf /etc/samba/smb.conf.save

### Modifier smb.conf pour qu'il ressemble à celui-ci

    workgroup = WORKGROUP
WORKGROUP est le nom du groupe de travail par défaut dans lequel le serveur Samba interviendra. Sauf si vous l'avez changé sur vos machines, laissez-le tel quel.

    server string = %h server
Ici vous pouvez indiquer le nom de votre serveur sur le réseau. Vous pouvez mettre ce que vous voulez.

Ici, le %h est une variable d'environnement et représente le hostname de la machine, c'est à dire le nom que vous lui donnez. Ainsi, si vous changez le nom de votre machine, le nom de votre serveur sur le réseau changera tout seul sans avoir besoin d'aller le changer dans les fichiers de configuration.

    security = user
Cette commande force les utilisateurs à s'authentifier via le nom de compte et le mot de passe que vous avez préalablement défini. Un utilisateur ne pourra accéder à aucun fichier s'il ne s'est pas authentifié.

Nous allons maintenant faire en sorte que les clients puissent accéder à leur répertoire personnel qui n'est autre que leur home

    [home]
	    path = /home
	    comment = Home Directories
	    browsable = yes
            read only = no
	    create mask = 0700
	    directory mask = 0700

    [Commun]
	    path = /home/Commun
	    comment = repertoire accessible par tout le monde
	    browsable = yes
	    read only = no
	    writable = yes
	    valid users = parent1, parent2, enfant1, enfant2
	    create mask = 0700
	    directory mask = 0770

    [Direction]
	    path = /home/Direction
	    comment = repertoire accessible uniquement pour le groupe Direction
	    valid users = @Direction
	    browsable = yes
	    read only = no
	    writable = yes
	    directory mask = 0770
	    create mask = 0770

    [Employes]
	    path = /home/Employes
	    comment = repertoire accessible uniquement pour le groupe Employes
	    valid users = @Employes
	    browsable = yes
	    read only = no
	    writable = yes
	    directory mask = 0770
	    create mask = 0770

    [carole]
	    path = /home/carole
	    comment = repertoire accessile uniquement pas Carole
	    valid users = carole
	    browsable = yes
            read only = no
            writable = yes
            directory mask = 0770
            create mask = 0770

    [jean]
            path = /home/jean
            comment = repertoire accessile uniquement par Jean
            valid users = jean
            browsable = yes
            read only = no
            writable = yes
            directory mask = 0770
            create mask = 0770

    [directeur]
            path = /home/directeur
            comment = repertoire accessile uniquement par le directeur
            valid users = directeur
            browsable = yes
            read only = no
            writable = yes
            directory mask = 0770
            create mask = 0770

    [secretaire]
            path = /home/secretaire
            comment = repertoire accessile uniquement par la secretaire
            valid users = secretaire
            browsable = yes
            read only = no
            writable = yes
            directory mask = 0770
            create mask = 0770
    
    exit
    sudo docker stop samba   
    sudo docker start samba
    NO RESTART

### Monter le volume
    sudo apt install cifs-utils 
### Créer le fichier avec lequel on va faire le partage
    mkdir carole(par exemple)
### Monter le volume
    sudo mount -t cifs //172.17.0.4/Employes /home/loic/carole -o "user=carole"

    su root 
    [VPS password]

    cd carole
    vi testCarole

écrire quelque chose dedans

sortir du root et rentrer dans le container

aller dans /home/Employes/

    cat testCarole

🎆🎇🎆 Le texte apparaît 🎆🎇🎆


## Troubleshooting
[Info troubleshooting Samba](https://www.samba.org/samba/docs/using_samba/ch12.html)<br>
Une bonne méthode à avoir pour résoudre un problème dans Samba est la suivante :
### Vérifier les logs Samba
    smbd -l /var/log/samba 
    nmbd -l /var/log/samba

Les logs sont placés par défaut dans /usr/local/samba/smbd.log et /usr/local/samba/var/nmd.log Les Logs levels indiquent la gravité du log sur une échelle de 0 à 10. Au niveau 0, rien n'est fait.

### Utilitaire de test Samba
Un set de tests rigoureux qui essayent les parties principales de Samba. Ces informations se trouvent dans le répertoire /docs/textdocs de la distribution Samba.

### Utilitaire Centos
### Utilitaire Centos
### Arbre de défaillance (Fault Tree)
### Documentation & FAQs
### Groupe de discussion Samba
 

