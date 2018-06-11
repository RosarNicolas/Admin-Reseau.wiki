## Pull mailserver image from github

    docker pull tvial/docker-mailserver:latest

## Download the docker-compose.yml, the .env and setup.sh file
    sudo curl -o setup.sh https://raw.githubusercontent.com/tomav/docker-mailserver/master/setup.sh; sudo chmod a+x ./setup.sh
	
    sudo curl -o docker-compose.yml https://raw.githubusercontent.com/tomav/docker-mailserver/master/docker-compose.yml.dist

    sudo curl -o .env https://raw.githubusercontent.com/tomav/docker-mailserver/master/.env.dist

## Download docker-compose on the VPS

    sudo curl -L https://github.com/docker/compose/releases/download/1.21.1/docker-compose-$(uname -s)-$(uname -m) -o /usr/local/bin/docker-compose

### Changer les permissions
    sudo chmod +x /usr/local/bin/docker-compose

### Verify the docker-compose version
    sudo docker-compose --version

## Add email account
    sudo ./setup.sh email add username@domain
    Enter password : password

## Create dkim key
    sudo ./setup.sh config dkim

## Copy the content of the mail.txt file
    vi /config/opendkim/keys/wt3.ephec-ti.be
    sudo cat mail.txt

## Go to 
    cd /svr/docker/bind/bind/etc/zones/db3.wt3.ephec-ti.be

Increase the date in _serial_ and paste the content of the mail.txt file at the end of this file
### Then add those lines : 
    _dmarc          IN      TXT     ("v=DMARC1;p=none;sp=reject;pct=20;" 
        "adkim=r;aspf=r")

### Save and quit

## Reload the confifguration
    sudo docker kill -s HUP conteneurName
    sudo docker logs conteneurName --tail=10

this command show logs and verify that is good . <br>
--tail=10 show the 10 last lines of the log file

## Finally
    sudo docker-compose -up mail

<br>

## Vérification du fonctionnement : <br>
<u>Envoie d'un email avec une adresse "@wt3.ephec-ti.be" : </u><br>
Vous pouvez vérifier le fonctionnement avec le compte mail : <br>
Pseudo : "conctact@wt3.ephec-ti.be" <br>
Mot de passe : (demander le mot de passe si nécessaire) <br>


<u>Vérifier les logs:</u><br>
### sur le VPS
    sudo docker logs mail
### dans le container mail
    cat /var/log/mail/mail.log
    cat /var/log/mail/mail.warn -> tentative d'utilisation du service par des personnes mal intentionnées<br> 
    cat /var/log/mail.clamav.log -> vérification du statut de la base de données du container mail<br>