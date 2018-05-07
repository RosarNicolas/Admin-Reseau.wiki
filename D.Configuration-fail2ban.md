**Nous avons mis en place le service fail2ban sur nos vps pour bannir les les ip qui tentent de se connecter de force.**

### D’abord
    sudo apt-get install fail2ban -y
    cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local

### Ensuite créer le fichier <u>/etc/fail2ban/filter.d/f2b-loop.conf</u> et y inclure :
    [INCLUDES]
    Before = common.conf
    [DEFINITION]
    failregex = \]\s+Ban\s+<HOST>
    ignoreregex = \[f2b-loop.*\]\s+Ban\s+<HOST>


### Enfin changer <u>/etc/fail2ban/jail.local</u> selon ses choix
    [DEFAULT]
    ignoreip = 127.0.0.1 54.37.65.113
    # nombre négatif pour ban pr toujours
    # 10800 = 3 heures
    bantime = 10800
    # findtime ==> ban un hote si il a dépassé les maxentry durant ce findtime
    # 86400 = 1 jour
    findtime = 86400
    maxretry = 5
    
    [f2b-loop2]
    enabled = true
    filter = f2b-loop
    bantime = 86400 // 1 jour
    findtime = 604800  // 1 semaine
    logpath = /var/log/fail2ban.log
    maxretry = 3
    
    [f2b-loop3]
    enabled = true
    filter = f2b-loop
    bantime = 604800 // 1 semaine
    findtime = 2592000  // 1 mois
    logpath = /var/log/fail2ban.log
    maxretry = 3



    # par défaut ==> que ssh est protéger avec fail2ban
    # ajout en changeant en "true" pour protéger d'autres services
  


    sudo /etc/init.d/fail2ban restart
    sudo /etc/init.d/fail2ban status
