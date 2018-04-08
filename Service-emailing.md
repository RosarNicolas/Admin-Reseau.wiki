# Mise en place d'un container mail avec dovecot
<br>
<u>url:</u> https://www.1and1.com/cloud-community/learn/application/e-mail/set-up-a-postfix-mail-server-with-dovecot-and-roundcube-on-centos-7/
<br>
<h3> Mail :</h3> 
Utilisation de dovecot comme serveur POP/IMAP
ainsi que POSTFIX en tant que MTA
<br>
<h3>Manipulations : </h3> 


sudo docker container run -d -p10025:25 --name mailContainer ubuntu /bin/bash









`sudo apt-get update` <br>
`sudo apt-get install postfix` <br>
// configuration de postfix <br>
`sudo dpkg-reconfigure postfix` <br>

