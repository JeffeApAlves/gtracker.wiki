# Instalação do Supervisor

`sudo apt-get install supervisor`

# Configuração 

Editar arquivo 

`nano /etc/supervisor/supervisord.conf`

Excluir comentário da linha 

`files = /etc/supervisor/conf.d/*.conf`

Obs: Um segundo include feito após essa linha provocou o não aparecimento dos apps disponíveis

Criar o arquivo de  Configuração 

`sudo nano  /etc/supervisor/conf.d/daphne.conf`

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

`sudo supervisorctl <cmd> <nome_do_processo>`

Onde

nome_do_process: nome do processo criado

cmd: Possíveis => status | stop | start | restart`

# Gerenciador de serviços

[Inicializando serviços](http://www.bosontreinamentos.com.br/linux/16-inicializacao-init-runlevels-init-d-inittab-e-telinit-linux/)

Para visualizar o nome do serviço instalar da

`sudo aptitude install python-dev`

`pip install setproctitle`

### Utilitário visualizar serviços  

Verifica o status de um serviço

`sudo service <serviço> status/start/stop/restart`

Exemplo:

`sudo service postgresql status`

### Lista serviços

`ps axf`