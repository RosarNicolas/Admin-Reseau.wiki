# Samba - Partage de fichiers
Source : https://openclassrooms.com/courses/mettre-en-place-un-serveur-samba

### Télécharger l'image de Docker Hub
    docker run --name=samba -p 140:140 -p 446:446 -d dreamcat4/samba

### Connect to container
    sudo docker exec -ti samba bash

## Création des clients
Pour que les clients puissent se connecter au serveur, avant il va falloir créer leurs comptes d'utilisateur. Sous Linux, vous pouvez même créer des groupes d'utilisateurs. Dans notre exemple, nous allons imaginer une famille avec les parents et leurs deux enfants. Il y aura donc le groupe Parents et le groupe Enfants.

Chaque client aura accès à trois dossiers :
* Son dossier personnel
* Le dossier du groupe (ici Parents ou Enfants)
* Un dossier commun à tous les groupes

### Créons les groupes 
    groupadd Parents
    groupadd Enfants

### Maintenant, créons les utilisateurs avec la commande
    useradd -m -g Enfants enfant1
    useradd -m -g Enfants enfant2
    useradd -m -g Parents parent1
    useradd -m -g Parents parent2

### Nous allons ensuite lier ces utilisateurs à Samba via la commande 
    smbpasswd -a enfant1
    smbpasswd -a enfant2
    smbpasswd -a parent1
    smbpasswd -a parent2

### Maintenant créons les différents dossiers avec la commande 
    mkdir /home/Enfants
    mkdir /home/Parents
    mkdir /home/Commun

Le dossier Enfants sera accessible uniquement par le groupe éponyme, de même pour le dossier Parents. Le dossier Commun sera lui accessible par tous le monde.

Pour rendre le dossier Commun accessible à tout le monde, il faut taper la commande :

    chmod 777 /home/Commun

Le répertoire Parents sera réservé au groupe Parents. Nous devons donc attribuer ce répertoire au groupe Parents et leur donner les droits

    chown -R root:Enfants /home/Enfants
    chmod -R 770 /home/Enfants

La première commande attribue le répertoire Parents à l'utilisateur root (vous pouvez l'attribuer à un autre utilisateur, de préférence un qui appartienne au groupe Parents) et au groupe Parents.

La deuxième commande donne tous les droits sur le répertoire Parents au propriétaire (c'est à dire root) et au groupe propriétaire, c'est à dire Parents.

Nous faisons de même avec le répertoire Enfants :

    chown -R root:Enfants /home/Enfants
    chmod -R 770 /home/Enfants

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
	    directory mask = 077

    [Parents]
	    path = /home/Parents
	    comment = repertoire accessible uniquement pour le groupe parents
	    valid users = @Parents
	    browsable = yes
	    read only = no
	    writable = yes
	    directory mask = 0770
	    create mask = 0770

    [Enfants]
	    path = /home/Enfants
	    comment = repertoire accessible uniquement pour le groupe enfants
	    valid users = @Enfants
	    browsable = yes
	    read only = no
	    writable = yes
	    directory mask = 0770
	    create mask = 0770

    [enfant1]
	    path = /home/enfant1
	    comment = repertoire accessile uniquement pas l'enfant1
	    valid users = enfant1
	    browsable = yes
            read only = no
            writable = yes
            directory mask = 0770
            create mask = 0770

    [enfant2]
            path = /home/enfant2
            comment = repertoire accessile uniquement par l'enfant2
            valid users = enfant2
            browsable = yes
            read only = no
            writable = yes
            directory mask = 0770
            create mask = 0770


    sudo docker stop samba   
    sudo docker start samba
    NO RESTART

### Monter le volume
    sudo apt install cifs-utils 
### Créer le fichier avec lequel on va faire le partage
    mkdir enfant1 (par exemple)
### Monter le volume
    sudo mount -t cifs //172.17.0.4/Enfants /home/loic/enfant1 -o "user=enfant1"

    su root 
    [VPS password]

    cd enfant1
    vi testEnfant
écrire quelque chose dedans

sortir du root et rentrer dans le container

aller dans /home/Enfants/

    cat testEnfant

🎆🎇🎆 Le texte apparaît 🎆🎇🎆





