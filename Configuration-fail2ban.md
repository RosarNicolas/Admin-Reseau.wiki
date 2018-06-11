**Nous avons mis en place le service fail2ban sur nos vps pour bannir les les ip qui tentent de se connecter de force.**

### Tout d’abord
    sudo apt-get install fail2ban -y
    cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local

### Ensuite créer le fichier <u>/etc/fail2ban/filter.d/f2b-loop.conf</u> et y inclure :
https://github.com/RosarNicolas2TL1/Admin-Reseau/blob/master/config/fail2ban/etc_fail2ban_filter.d_f2b-loop.conf

<br>

### Enfin changer <u>/etc/fail2ban/jail.local</u> selon ses choix
https://github.com/RosarNicolas2TL1/Admin-Reseau/blob/master/config/fail2ban/etc_fail2ban_jail.local

Par défaut ==> uniquement ssh est protégé par fail2ban

Ajout en changeant en "true" pour protéger d'autres services

<br>

### Essai d'ajout de fail2ban en liason avec asterisk
<p>Le but étant de protéger le service voip contre son utilisation par des personnes externes.
Ajouter les lignes suivantes au fichier jail.local :</p>

    [asterisk-iptables]
    enabled = true
    filter = asterisk
    action = iptables-allports[name=ASTERISK, protocol=all]

    logpath = /var/log/asterisk/messages
    maxretry = 5
    bantime = 3600
    findtime = 120

<br>
<u>Possibilité de bannir un IP manuellement : </u><br>
sudo fail2ban-client set asterisk-iptables banip 95.211.190.12



<br>


### Il est nécessaire de restart le service
    sudo /etc/init.d/fail2ban restart
    sudo /etc/init.d/fail2ban status
<br>
<br>

## Troubleshooting
### ...sur le VPS
    cat /var/log/fail2ban.log<br>
    cat /var/log/fail2ban.log.1<br>