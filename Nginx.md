# Instalacao:

## Preparar repositório de arquivos estáticos

1. Coletar do projeto os arquivos estáticos para que o nginx possa servi-lo

`python manage.py collectstatic`

2. Copiar os demais arquivos estáticos para o repositório

`cp -r <path_do_site>/personal/static/* <path_do_rep_estatico>`  

## Instalar nginx

1. Instalar o pacote nginx

`sudo aptitude install nginx`

2. Configuração nginx

Criar um arquivo de configuração

`sudo nano /etc/nginx/sites-available/gtracker.conf`

Obs: Configurar o path dos arquivos estáticos 

4. Colocar um link simbólico em sites-enable para rodar o site 

Usando o arquivo já existente

`sudo nano /lib/systemd/system/nginx.service`

5. Script de inicialização

`sudo nano /var/www/gTracker/gtracker_start.sh`

6. Recarregar o servicos

`sudo systemctl daemon-reload`