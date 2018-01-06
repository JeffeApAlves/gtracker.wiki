
## Sniffer

wireshark

## Ntopng

## Mapeamento dos hosts

1. Editar o arquivo

`nano /etc/hosts`

## Ports
      
15672                                                  web Adm RabbitMQ

1883                                                   MQTT

3000                                                   ntopng

8000                                                   gtracker.com

8020           /var/www/gtracker/run/daphne.sock       Daphne

8010           /var/www/gtracker/run/gtracker.sock     uwsgi

5432                                                   gtracker-data

/phpldapadmin/                                          Adm LDAP