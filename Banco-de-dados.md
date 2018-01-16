# PostGreSQL (Banco de dados)

## Instalação

# pgAdm

Ferramenta de adm do banco de dados(PostgreSQL)

## Instalação 

## Executando a ferramenta

       python <python_path>/site-packages/pgadmin4/pgAdmin4.py

## Configuração

       sudo nano ~<python_path>/site-packages/pgadmin4/config.py

1. Verificando o banco

       psql -h HOST -U USUARIODOBANCO -W
       SELECT version();

2. Configuração do IP  e porta do servidor 
        
       sudo nano /etc/postgresql/9.6/main/postgresql.conf

3. Configuração forma de acesso dos usuários

       sudo nano /etc/postgresql/9.6/main/pg_hba.conf

4. Criação de usuário banco de dados

       psql -h 192.168.42.1 -U postgres -W

       CREATE USER nomedousuario SUPERUSER INHERIT CREATEDB CREATEROLE;
       ALTER USER my_user_name with password 'my_secure_password';
       ALTER USER nomedousuario PASSWORD 'senha';

5. LOG

       nano /var/log/postgresql/postgresql-9.6-main.log

