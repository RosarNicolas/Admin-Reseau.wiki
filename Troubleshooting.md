## DNS
### ...Dans le vps
    sudo docker --tail=10 logs bind

## WEB
### ...dans le container
    cat /var/log/apache2/access.log -> affiche les accès aux sites web<
    cat /var/log/apache2/error.log

## MAIL 
### ...sur le VPS
    sudo docker logs mail
### ...dans le container mail
    cat /var/log/mail/mail.log<br>
    cat /var/log/mail/mail.warn -> tentative d'utilisation du service par des personnes mal intentionnées<br>
    cat / varr/log/mail.clamav.log -> vérification du statut de la base de données du container mail<br>

## FAIL2BAN<br>
### ...sur le VPS
    cat /var/log/fail2ban.log<br>
    cat /var/log/fail2ban.log.1<br>

## ASTERISK
### ...dans le container asterisk
    cat /var/log/asterisk/messages<br> -> affiche les logs du container<br>
    cat /var/log/Asterisk/cdr-csv/Master.csv -> affiche la liste des appels<br>
### ...dans la console asterisk
Accéder à la console Asterisk avec la commande : asterisk -vvvvc<br>
Au plus le nombre de 'v' est important dans la commande précédente, au plus les logs seront verbeux.<br>
Lire les logs qui s'y présentent<br>

## FILESHARING
[Info Troubleshooting](https://www.samba.org/samba/docs/using_samba/ch12.html)<br>
Une bonne méthode à avoir pour résoudre un problème dans Samba est la suivante : 
### Vérifier les logs Samba
     smbd -l /var/log/samba 
Les logs sont placés par défaut dans /usr/local/samba/smbd.log et /usr/local/samba/var/nmd.log
Les Logs levels indiquent la gravité du log sur une échelle de 0 à 10. Au niveau 0, rien n'est fait.
### Utilitaire de test Samba
Un set de tests rigoureux qui essayent les parties principales de Samba. Ces informations se trouvent dans le répertoire /docs/textdocs de la distribution Samba. 
### Utilitaire Centos
### Arbre de défaillance (Fault Tree)
### Documentation & FAQs
### Groupe de discussion Samba
### Archives de la liste de diffusion consultable
