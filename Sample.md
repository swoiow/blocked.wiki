```
(global_cache) {
    cache {
        # [5, 60]
        success 35536 3600 300
        # [1, 10]
        denial 4192 600 60
        prefetch 50 40m 10%
    }
}

.:53  {
    import global_cache
#    bind 127.0.0.1

    prometheus 0.0.0.0:9153


#    cancel 5s
    bufsize 1232
    errors
    reload
#    loop
#    health

#    log . {
#        class all
#    }

#    log . "{remote} {type} | {name} | {rcode} {duration} {>opcode}" {
#        class success error
#    }

    blocked {
#        log
        wildcard
        hostname_query REFUSED 

        resp_type SOA {
            nx AAAA 
            refused ANY NS ANY HTTPS PTR 
        }

        cache_data /opt/dns/rules.dat

        black_list local+/opt/dns/black.lst.conf
        black_list local+/opt/dns/Complete.conf 
#        black_list https://raw.githubusercontent.com/notracking/hosts-blocklists/master/dnscrypt-proxy/dnscrypt-proxy.blacklist.txt

#        white_list /opt/dns/white.lst.conf 
    }

    turned push {
        from *.push.apple.com *.ntp.org
        to 127.0.0.1:5301
        prefer_udp
        policy sequential
    }

    turned inside {
        rules cache+/opt/dns/inside.dat

        to tls://223.5.5.5
        prefer_udp
        max_concurrent 100
        policy sequential
    }

    turned final {
        from .
        to 127.0.0.1:5302
        prefer_udp
        max_concurrent 200
        policy sequential
    }
}
```