# Mise en place d'un container mail avec dovecot
<br>
<u>url:</u> https://www.1and1.com/cloud-community/learn/application/e-mail/set-up-a-postfix-mail-server-with-dovecot-and-roundcube-on-centos-7/
<br>
<h3> Mail :</h3> 
Utilisation de dovecot comme serveur POP/IMAP
ainsi que POSTFIX en tant que MTA
<br>
<h3>Manipulations : </h3> 

// container comme ubuntu ==> nécessite de spécifier l'état actif avec -t
`sudo docker run -d -t -p10025:10025 --name mailcontainer ubuntu`
`sudo docker exec -ti mailcontainer /bin/bash`
<br>
Choisir `1` ==> pour ne pas spécifier de configuration.

Dans le fichier "main.conf.proto" : 
Changer le hostname,
`myhostname = wt3.ephec-ti.be`
ainsi que le nom de domaine,
`mydomain=wt3.ephec-ti.be`

décommenter:
myorigin avec $hostnamle

aussi,
inet_interfaces avec all et celui avec localhost


mydestination avec $myhostname (le premier)

home_mailbox (le maildir)

inet_protocols = all

`sudo apt-get update` <br>
`sudo apt-get install postfix` <br>
// configuration de postfix <br>
`sudo dpkg-reconfigure postfix` <br>

