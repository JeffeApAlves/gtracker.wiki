# Misc

## mc

`sudo apt-get install mc`

File explorer para linux na linha de comando:

# Rede 

## Mapeamento dos hosts

1. Editar o arquivo

`nano /etc/hosts`

## Verificando quais portas estão escutando

`netstat -atp tcp | grep -i "listen"`

-------

`sudo fuser 80/tcp`

-------
`sudo nmap <IP>`

`ss -tnlp `

# Usuário

## Criando um usuário

`adduser -m <nome_usuario>`

## Habilitando o sudo para o usuário

1. Executar o visudo

`visudo`

`<usuario> ALL=NOPASSWD: ALL`

# SSH

1. Gerar chave

`ssh-keygen -t rsa `

2. Copiar a chave pública para o computador (remoto): 

`ssh-copy-id <usuariossh>r@<ip-machine>`

ou

`scp /home/usuário/.ssh/id_rsa.pub <usuariossh>@<ip-machine>:/tmp `

`ssh <usuariossh>@<ip-machine> `

`cat /tmp/id_rsa.pub >> ~/.ssh/authorized_keys2 `