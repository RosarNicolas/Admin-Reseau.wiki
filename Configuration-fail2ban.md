# Fail2ban

Nous avons mis en place le service fail2ban sur nos vps pour bannir les les ip qui tentent de se connecter de force.

`sudo apt-get install fail2ban -y`
`cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local`

`# changer /etc/fail2ban/jail.local selon ses choix`

`ignoreip = 127.0.0.1 54.37.65.113`
`# nombre négatif pour ban pr toujours`
`# 10800 = 3 heures`
`bantime = 10800 ;`
`# findtime ==> ban un hote si il a dépassé les maxentry durant ce findtime`
`# 604800 = 1 semaine`
`findtime = 604800`
`maxtry = 5`

`# par défaut ==> que ssh est protéger avec fail2ban`
`# ajout en changeant en "true" pour protéger d'autres services`

`sudo /etc/init.d/fail2ban restart`
`sudo /etc/init.d/fail2ban status`