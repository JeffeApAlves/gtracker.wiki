# Instalação ferramenta de adm do banco de dados(Postgres)

# Configuração

    sudo nano ~/.virtualenvs/gTracker/lib/python3.5/site-packages/pgadmin4/config.py

Executando  a ferramenta de gerenciamento

    python ../env/lib/python3.6/site-packages/pgadmin4/pgAdmin4.py

# Banco de dados (postgres)

## Verificando o banco

        psql -h HOST -U USUARIODOBANCO -W
        SELECT version();

## Configuração do IP  e porta do servidor 
        
    sudo nano /etc/postgresql/9.6/main/postgresql.conf

## Configuração forma de acesso dos usuários

        sudo nano /etc/postgresql/9.6/main/pg_hba.conf

## Criação de usuário banco de dados

        psql -h 192.168.42.1 -U postgres -W

        CREATE USER nomedousuario SUPERUSER INHERIT CREATEDB CREATEROLE;
        ALTER USER my_user_name with password 'my_secure_password';
        ALTER USER nomedousuario PASSWORD 'senha';

## LOG

    nano /var/log/postgresql/postgresql-9.6-main.log

