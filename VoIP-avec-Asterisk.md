## Install Ubuntu docker container and configure it like it follows : 

    sudo docker container run -ti -d --name=phone --restart on-failure:5 -p 5060:5060/tcp -p 5060:5060/udp ubuntu
Expose it on port 5060 on TCP and 5060 on UDP

## Have an up-to-date distribution 
    sudo apt-get update
    sudo apt-get upgrade 

## We will install dependancies

    apt-get install build-essential libxml2-dev libncurses5-dev linux-headers-`uname -r` libsqlite3-dev libssl-dev uuid-dev libjansson-dev

## Download and install the latest version of asterisk

    mkdir /usr/src/asterisk
    cd /usr/src/asterisk
    apt-get install wget
    wget http://downloads.asterisk.org/pub/telephony/asterisk/asterisk-15-current.tar.gz
    tar -xvzf asterisk-15-current.tar.gz
    cd asterisk-15.4.0/

    ./configure

    make menuselect 

In the menu go to Core Sound Package and check CORE-SOUNDS-FR-ULAW with space bar. Quit by pressing ESC. Then go to Music On Hold Packages, uncheck MOH-OPSOUND-WAV and check MOH-OPSOUND-ULAW. Fnally, go to Extra Sound Packages and check EXTRA-SOUNDS-FR-ULAW.

Hit ESC and press S to save the configuration

## Make commands
❗️❗️❗️❗️❗️ It's mendatory to have a good wifi connection ❗️❗️❗️❗️❗️

    make
    make install
    make samples
    make config

## Enter the asterisk CLI
    sudo asterisk -vvvvvvc

exit with asterisk running in background by ctrl+c

# Asterisk Configuration

## Sounds in French
Modify file /etc/asterisk/sip.conf
    apt-get install vim
    language=fr

## Add or modify users
Modify the file /etc/asterisk.users.conf like the following one

    [general]
    hasvoicemail = yes
    hassip = yes
    hasiax = yes
    callwaiting = yes
    threewaycalling = yes
    callwaitingcallerid = yes
    transfer = yes
    canpark = yes
    cancallforward = yes
    callreturn = yes
    callgroup = 1
    pickupgroup = 1
    nat = yes

    [6001]
    type=friend
    host=dynamic
    dtmfmode=rfc2833
    disallow=all
    allow=ulaw
    fullname = John DOE
    username = jdoe
    secret=secret
    context = work

    [6002]
    type=friend
    host=dynamic
    dtmfmode=rfc2833
    disallow=all
    allow=ulaw
    fullname = Albert DUPONT
    username = adupont
    secret=secret
    context = work

Our users can't call each other yet
### Edit the /etc/asterisk/extensions.conf file to configure the dialplan

    vi /etc/asterisk/extensions.conf


    [general]
    static=yes
    writeprotect=no
    clearglobalvars=no
    [globals]
    CONSOLE=Console/dsp                             ; Console interface for demo
    IAXINFO=guest                                   ; IAXtel username/password
    TRUNK=DAHDI/G2                                  ; Trunk interface
    TRUNKMSD=1                                      ; MSD digits to strip (usually 1 or 0)
 
    [work]
    exten => _6XXX,1,Dial(SIP/${EXTEN},20)
    exten => _6XXX,2,Hangup()

### Save this file and go to the asterisk CLI by tapping 
    asterisk -vvvvvc

### Then reaload the configuration
    reload
 
### Finally modify the file /etc/asterisk/sip.conf and add

    [general]
    context=incoming
    bindport=5060
    udpbindaddr=0.0.0.0
    tcpbindaddr=0.0.0.0
    language=fr
    localnet= 172.17.0.1
    localnet= 54.37.65.136
    externip= 54.37.65.136
    srvlookup=yes

Now you can download X-LITE and configure it <br>
http://denisrosenkranz.com/tuto-installer-et-configurer-asterisk-sous-debian-6-et-ubuntu/

## Troubleshooting
### ...dans le container asterisk
    cat /var/log/asterisk/messages<br> -> affiche les logs du container<br>
    cat /var/log/Asterisk/cdr-csv/Master.csv -> affiche la liste des appels<br>
### ...dans la console asterisk
Accéder à la console Asterisk avec la commande : asterisk -vvvvc
Au plus le nombre de 'v' est important dans la commande précédente, au plus les logs seront verbeux.
Lire les logs qui s'y présentent