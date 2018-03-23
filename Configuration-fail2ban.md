**Nous avons mis en place le service fail2ban sur nos vps pour bannir les les ip qui tentent de se connecter de force.**

### D’abord
`sudo apt-get install fail2ban -y`<br>
`cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local`<br>

### Ensuite
// créer le fichier « /etc/fail2ban/filter.d/f2b-loop.conf<br>
`[INCLUDES]`<br>
`Before = common.conf`<br>
`[DEFINITION]` <br>
`failregex = \]\s+Ban\s+<HOST>`<br>
`ignoreregex = \[f2b-loop.*\]\s+Ban\s+<HOST>`

### Enfin
`# changer /etc/fail2ban/jail.local selon ses choix`

`[DEFAULT]`<br>
`ignoreip = 127.0.0.1 54.37.65.113`<br>
`# nombre négatif pour ban pr toujours`<br>
`# 10800 = 3 heures`<br>
`bantime = 10800`<br>
`# findtime ==> ban un hote si il a dépassé les maxentry durant ce findtime`<br>
`# 86400 = 1 jour`<br>
`findtime = 86400`<br>
`maxtry = 5`<br>
<br>
`[f2b-loop2]`<br>
`enabled = true`<br>
`filter = f2b-loop`<br>
`bantime = 86400` // 1 jour<br>
`findtime = 604800`  // 1 semaine<br>
`logpath = /var/log/fail2ban.log`<br>
`maxretry = 3`<br>
<br>
`[f2b-loop3]`<br>
`enabled = true`<br>
`filter = f2b-loop`<br>
`bantime = 604800` // 1 semaine<br>
`findtime = 2592000`  // 1 mois<br>
`logpath = /var/log/fail2ban.log`<br>
`maxretry = 3`<br>
<br>

`# par défaut ==> que ssh est protéger avec fail2ban`<br>
`# ajout en changeant en "true" pour protéger d'autres services`<br>
<br>
`sudo /etc/init.d/fail2ban restart`<br>
`sudo /etc/init.d/fail2ban status`<br>
