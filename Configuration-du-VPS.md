### Sur le shell de la Virtual Machine, générer une nouvelle paire de clés sur 4096 bits 
    ssh-keygen -t rsa -b 4096

### Obersver le contenu du répertoire .ssh. Devrait s'y trouver 2 fichiers de clés (id_rsa.pub et id_rsa). La première peut être ouverte en lecture et écriture par l'utilisateur root et en mode lecture par tous les utilisateurs
    ls -a
    cd .ssh
    ls

### Se connecter au vps en root
    ssh root@vps517673.ovh.net

### Ajouter un user 
    adduser userName
    [mot de passe]

### Sortir du vps et envoyer la clé publique au compte userName sur le vps
    exit
    ssh-copy-id nicolas@vps517673.ovh.net
    mdp de userName sur vps

➡️ La clé publique sera transférée dans un fichier appelé « authorized_keys »

### Ajout utilisateur vvandens sur vps:
    adduser vvandens
    [motDePasse]

### Sortir du vps et ajouter la clé publique de vvandens au compte distant vvandens
    scp vvandens.pub vvandens@vps517673.ovh.net:/home/vvandens

### Revenir dans le vps et créer un fichier « authorized_keys »

### Copier clé publique de vvandens dans « authorized_keys »
    cat vvandens.pub > authorized_keys

### Modifier le fichier “/etc/ssh/sshd_config”
    sudo vi sshd_config
    PermitRootLogin = no (ne pas permettre au root de se co en ssh)
    PasswordAuthentication = no  (enlever co par mdp pour tout le monde)

Sauver le fichier <br>
Une fois ceci fait, rendez vous dans le directory /etc/ssh et effectuez la commande
`sshd restart`

Explications : <br>
PermitRootLogin = no ; Evite la connexion au root en ssh <br>
PasswordAuthentication = no ; Interdit la connexion par mot de passe => uniquement avec les clés publiques/privées <br>

Finalement, tapez cette commande `service sshd reload`.

## Maintenant vous pouvez configurer les services suivants : 
[Sudoers file](https://github.com/RosarNicolas2TL1/Admin-Reseau/wiki/Ajouter-un-utilisateur-au-fichier-des-sudoers)<br>
[Fail2Ban](https://github.com/RosarNicolas2TL1/Admin-Reseau/wiki/Configuration-fail2ban)
