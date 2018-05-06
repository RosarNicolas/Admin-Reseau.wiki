Sur la VM, générer une nouvelle pair avec ssh-keygen avec un user sur ma VM. Clés RSA 4096 bits.
« ssh-keygen -t rsa -b 4096 »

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
Créer répertoire « authorized_keys »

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
Appuyer sur CTRL + X suivi de « Y » et « entrée » pour enregistrer et quitter
-	Ssh-agent (pour éviter de devoir retaper la pass phrase à chaque fois qu’on sollicite l’utilisation de la clé privée).




Service sshd reload
