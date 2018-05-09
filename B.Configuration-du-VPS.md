Sur le shell de la Virtual Machine, générer une nouvelle paire de clés sur 4096 bits : <br><br>
`ssh-keygen -t rsa -b 4096`

Dans le répertoire .ssh et observer le contenu. Devrait s'y trouver 2 fichiers de clés (id_rsa.pub et id_rsa). La première peut être ouverte en lecture et écriture par l'utilisateur root et en mode lecture par tous les utilisateurs.<br><br>
'''ls -a 
cd .ssh
ls
'''


Aller dans le répertoire « /.ssh/ » et observer contenu. C’est un dossier caché (-a)
« cd .ssh »
Il faut y trouver 2 clés :
-	Clé public dans « id_rsa.pub »	 rw par root, r pour tous
-	Clé privée dans « id_rsa »	 rw que par root


Se connecter en root:
"ssh root@vps517673.ovh.net"

Ajouter un user : 
« Adduser nicolas »
[mot de passe]

Envoyer la clé public au serveur à distance (depuis compte Nicolas de centos) :
« ssh-copy-id nicolas@vps517673.ovh.net  ”
(mdp de Nicolas sur vps)

La clé publique sera transférée dans un fichier appelé « authorized-keys ».


Ajout user prof sur vps:
« Adduser vvandens »
(« EphecEphec »)


Ajouter clé prof :
« Scp vvandens.pub vvandens@vps517673.ovh.net:/home/vvandens »
Créer fichier « authorized_keys »

Copier clé privée de la prof dans « authorized_keys » (un fichier que j’ai créé) :
« cat vvandens.pub > authorized_keys “

Dans “/etc/ssh” ,
Modifier fichier “sshd_config” pour mettre
-	PermitRootLogin  no (ne pas permettre au root de se co en ssh)
-	PasswordAuthentication  no  (enlever co par mdp pour tout le monde)


Désactiver  connexion ssh pour root :
-	Vi /etc/ssh/sshd_config
-	PermitLoginRoot no
-	/etc/init/d/sshd restart
Désactiver l’authentification par mot de passe :
-	Vi /etc/ssh/sshd_config
-	PasswordAuthentification no





Service sshd reload
