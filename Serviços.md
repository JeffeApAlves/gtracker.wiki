# Instalação do Supervisor

`sudo apt-get install supervisor`

# Configuração 

Editar arquivo 

`nano /etc/supervisor/supervisord.conf`

Excluir comentário da linha 

1. Adicionar o caminho do diretorio que possui os conf's e scripts de inicialização

`files = /etc/supervisor/conf.d/*.conf  <caminho do diretorio startup>/*.conf`

## Arquivos *.conf
  
    [program:daphne]
    command=<path_do_script_de_inicialização>/daphne_start.sh
    user=gtracker
    stdout_logfile=/var/www/gtracker/logs/daphne.log
    redirect_stderr=true
    autostart=true
    autorestart=true

`sudo nano  /etc/supervisor/conf.d/<app-django>.conf`

     [program:gtracker]
     command=<path_do_script_de_inicialização>/app_start.sh
     user=gtracker
     stdout_logfile=/var/www/gtracker/logs/gtracker.log
     redirect_stderr=true
     autostart=true
     autorestart=true

Verifica os arquivos conf e start com as novas configurações

`sudo supervisorctl reread`

`sudo supervisorctl update`

Comando possíveis

`sudo supervisorctl COMMAND <nome_do_processo>`

Commands:

status | stop | start | restart

# Gerenciador de serviços

[Inicializando serviços](http://www.bosontreinamentos.com.br/linux/16-inicializacao-init-runlevels-init-d-inittab-e-telinit-linux/)

Para visualizar o nome do serviço instalar da

`sudo aptitude install python-dev`

`pip install setproctitle`

### Utilitário visualizar serviços  

Verifica o status de um serviço

`sudo service <serviço> COMMAND` 

Command:

status | start | stop | restart

Exemplo:

`sudo service postgresql status`

### Lista serviços

`ps axf`