# Nginx

## Preparação do repositório de arquivos estáticos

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


# gunicorn ou uwsgi

## Instalação

`pip install gunicorn`

1. Criar o script de inicialização executando

`sudo nano <path_da_solucão_web>/<app_script_start>.sh`

Finalizando 

`kill -HUP sudo kill -HUP `cat <web_django.pid>``

`uwsgi --stop <web_django.pid>`

Referencias: 

[Configurando ambiente de produção](http://tutos.readthedocs.io/en/latest/source/ndg.html)

[Configurando ambiente de produção](http://pythonclub.com.br/configurando-um-servidor-de-producao-para-aplicacoes-python.html) 

[Configurando ambiente de produção](http://docs.gunicorn.org/en/latest/run.html)

[Configurando ambiente de produção](https://www.youtube.com/watch?v=G1U6rQa8x1s)

[Configurando ambiente de produção](http://uwsgi-docs.readthedocs.io/en/latest/Nginx.html)

[Configurando ambiente de produção](http://michal.karzynski.pl/blog/2013/06/09/django-nginx-gunicorn-virtualenv-supervisor/) 