# fichier de zones
    // tentative pour recréer le fichier de zone
    $TTL 3600
    $ORIGIN wt3.ephec-ti.be.
    @       IN SOA  ns1.wt3.ephec-ti.be. he201426.students.ephec-ti.be.(
    		     2018051802		; Serial
			   3600		; Refresh
			   3000		; Retry
			1209600		; Expire
			 604800 )	; Negative Cache TTL

    ;
    @		IN	NS	ns1.wt3.ephec-ti.be.
    @		IN	MX	10 mail
    ns1		IN	A	54.37.65.113
    mail		IN	A	54.37.65.113
    web		IN	A	54.37.65.113
    vitrine 	IN	CNAME	web
    intranet	IN	CNAME	web
    b2b		IN	CNAME	web
    ;smtp		IN	CNAME	mail
    ;pop3		IN	CNAME	mail
    ;imap		IN	CNAME	mail

# named.conf.local
    //
    // Do any local configuration here
    //

    // Consider adding the 1918 zones here, if they are not used in your
    // organization
    //include "/etc/bind/zones.rfc1918";
    zone "wt3.ephec-ti.be" {
                 type master;
                 file "/data/bind/etc/zones/db.wt3.ephec-ti.be";
                 allow-transfer { 127.0.0.1; }; // n'autoriser la récursion qu'en local
         };