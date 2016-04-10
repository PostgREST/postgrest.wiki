### Debian

#### Installation
    cp postgrest-wrapper /usr/local/bin
    chmod a+x /usr/local/bin/postgrest-wrapper

    cp postgrest.init.d /etc/init.d/postgrest
    chmod a+x /etc/init.d/postgrest

    cp postgrest.default /etc/default/postgrest

    mkdir /var/log/postgrest
    chown postgrest:postgrest /var/log/postgrest

    update-rc.d postgrest defaults
