# fichier de zones
    // tentative pour recréer le fichier de zone
    $TTL 86400
    $ORIGIN wt3.ephec-ti.be.
    @       IN SOA  ns1.wt3.ephec-ti.be. he201426.students.ephec-ti.be.(
                                2018050601 ;serial
                                3600       ; refresh
                                3000       ; retry
                                4619200    ; expire
                                86400      ; minimum
                                )

    @               IN      NS      ns1.wt3.ephec-ti.be.
    @               IN      MX      10 mail
    ns1             IN      A       54.37.65.113
    mail		IN      A       54.37.65.113
    web		IN	A	54.37.65.113
    vitrine         IN      CNAME	web
    intranet	IN      CNAME	web
    b2b		IN      CNAME	web
    smtp		IN	CNAME	mail
    pop3		IN	CNAME	mail
    imap		IN	CNAME	mail
