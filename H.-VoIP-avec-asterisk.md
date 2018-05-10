ATTENTION AUX SUDO

//installer un container docker ubuntu et faire la config suivante dessus
sudo docker container run -ti -d --name=phone -p 5060:5060/tcp -p 5060:5060/udp ubuntu
<br>

Tout d'abord, veillez à avoir une distribution à jour :
sudo apt-get update
sudo apt-get upgrade 
<br>
Nous procédons ensuite à l'installation des dépendances :
apt-get install build-essential libxml2-dev libncurses5-dev linux-headers-`uname -r` libsqlite3-dev libssl-dev
// j'ai du enlever "libxml2-dev" et "linux-headers-`uname -r`" pour obtenir un téléchargement concluant
<br>

On télécharge la dernière version d’Asterisk et on l’installe :
mkdir /usr/src/asterisk
cd /usr/src/asterisk
apt-get install wget
wget http://downloads.asterisk.org/pub/telephony/asterisk/asterisk-15-current.tar.gz
tar -xvzf asterisk-15-current.tar.gz
cd asterisk-15.4.0/

./configure

	apt-get install uuid-dev

./configure

	apt-get install libjansson-dev

./configure
apt-get install libxml2-dev (pour utiliser make options)
./configure
make menuselect (terminal en full screen)

<br>

Dans le menu qui s'affiche, allez dans Core Sound Package et cochez à l'aide de la touche Espace CORE-SOUNDS-FR-ULAW. 
Quittez en pressant la touche Echap. Allez ensuite dans Music On Hold File Packages, décochez MOH-OPSOUND-WAV et cochez MOH-OPSOUND-ULAW. Enfin, allez dans Extras Sound Packages et cochez EXTRA-SOUNDS-FR-ULAW.

<br>

Revenez à l'écran principal et appuyez sur Echap pour terminer et pressez S pour sauvegarder.
<br>
Ensuite:
!!!!!!!!!!!! Avant d'effectuer ces commandes, assurez vous que vous avez une connexion Internet configurée et active.
make
make install
make samples
make config
<br>
sudo asterisk -vvvvvvc
(exit with asterisk running in background) ctrl+c
<br>
-------------------
CONFIG ASTERISK
-------------------
Paraméter le son en francais
apt-get install vim
Modifier le fichier /etc/asterisk/sip.conf et modifiez la ligne :
;language=en -> language=fr (enlver le point-virgule)
<br>
modifier les utilisateurs
Modifier le fichier /etc/asterisk/users.conf et veillez que la configuration de la rubrique général corresponde avec ce qui suit :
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
nat = yes //force_rport
<br>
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
 <br>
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
<br>
Explications : 
[6002] –> Numéro SIP
type=friend –> type d’objet SIP, friend = utilisateur
host=dynamic –> Vous pouvez vous connecter a ce compte SIP a partir de n’importe quelle adresse IP
dtmfmode=rfc2833 –> type de rfc utilisé
disallow=all –> Désactivation de tous les codecs
allow=ulaw –> Activation du codec µlaw
fullname = Albert DUPONT –> Prénom et NOM de l’utilisateur (ce qui sera afficher sur le téléphone lors d’un appel)
username = adupont –> Nom d’utilisateur
secret=secret –> Mot de passe du compte SIP
context = work –> Contexte (on verra ça dans le fichier extensions.conf)
<br>
Une fois le fichier users.conf enregistré allez dans la console Asterisk, tapez reload en enfin tapez la commande sip show users. (apparaissent les 2 users crées)
<br>
//// cfr template pour facilité ///
http://denisrosenkranz.com/tuto-installer-et-configurer-asterisk-sous-debian-6-et-ubuntu/
<br>
Nos user ne peuvent pas encore s'appeler.
Nous allons éditer le fichier extensions.conf qui permet de configurer le Dialplan
vi /etc/asterisk/extensions.conf
<br>
Nous allons donc configurer Asterisk de tel sorte que l’utilisateur 6001 puisse appeler le numéros 6002.
<br>
Voici donc pour exemple mon fichier extensions.conf
Ce sont le trois dernières lignes qui vont nous intéresser.
[general]
static=yes
writeprotect=no
clearglobalvars=no
[globals]
CONSOLE=Console/dsp                             ; Console interface for demo
IAXINFO=guest                                   ; IAXtel username/password
TRUNK=DAHDI/G2                                  ; Trunk interface
TRUNKMSD=1                                      ; MSD digits to strip (usually 1 or 0)
 <br>
[work]
exten => _6XXX,1,Dial(SIP/${EXTEN},20)
exten => _6XXX,2,Hangup()
<br>

Dans ces trois dernières lignes nous allons voir deux choses, les contextes et les extensions.
[work] est le contexte c’est une sorte de conteneur dans lequel les utilisateurs faisant partis de ce contexte pourrons communiquer entre eux.
Lors de la création de nos deux utilisateurs nous avons spécifié le contexte work.
<br>
exten => : déclare l’extension (on peut aussi simplement dire numéros)
_6XXX : Prend les extensions (ou numéros) de 6000 a 6999 le « _ » permet d’utiliser des regex
1 : Ordre de l’extension
Dial : application qui va être utilisé
SIP: Protocol qui va être utilisé
${EXTEN} : variable de l’extension composé, si on appelle le 6001 la variable ${EXTEN} prendra comme valeur 6001
20: temps d’attente avant de passer a l’étape suivante.
<br>
Donc la ligne exten => _6XXX,1,Dial(SIP/${EXTEN},20) se traduit par:
Quand on compose le numéro (par exemple) 6001, on appelle le numéro 6001 et si au bout de 20 secondes il n’y a pas de réponses on passe à la ligne du dessous.
<br>
Dans le cas du numéros 6001 la ligne devient comme ceci: exten => 6001,1,Dial(SIP/6001,20), mais l’avantage de la ligne précédente est qu’elle permet d’appeler les numéros de 6000 a 6999.
<br>
La seconde ligne : exten => _6XXX,2,Hangup() permet de raccrocher si il n’y a pas de réponses au bout des 20 secondes.
<br>
Maintenant, vous pouvez enregistrer votre fichier extensions.conf et faire un reload dans la console d’Asterisk.
<br>

Finalement,
Modifier le fichier /etc/asterisk/sip.conf

<br>
[general]
context=incoming
bindport=5060
udpbindaddr=0.0.0.0
tcpbindaddr=0.0.0.0
language=fr
<br>
localnet= 172.17.0.1
localnet= 54.37.65.136
externip= 54.37.65.136
srvlookup=yes
<br>
videosupport = yes

<br>



Télécharger X-LITE et le configurer
http://denisrosenkranz.com/tuto-installer-et-configurer-asterisk-sous-debian-6-et-ubuntu/