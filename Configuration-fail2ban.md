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


### Il est nécessaire de restart le service
    sudo /etc/init.d/fail2ban restart
    sudo /etc/init.d/fail2ban status
<br>
<br>
