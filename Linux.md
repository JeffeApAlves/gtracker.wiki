# Misc

## mc

`sudo apt-get install mc`

File explorer para linux na linha de comando:

# Rede 

## Verificando quais portas estão escutando

`netstat -atp tcp | grep -i "listen"`

-------

`sudo fuser 80/tcp`

-------
`sudo nmap <IP>`

`ss -tnlp `

# Usuário

Criando um usuário

`adduser -m <nome_usuario>`

# SSH

1. Gerar chave

`ssh-keygen -t rsa `

2. Copiar a chave pública para o servidor (local temporário= pasta tmp): 

`ssh-copy-id <usuariossh>r@<ip-machine>`

ou

`scp /home/usuário/.ssh/id_rsa.pub <usuariossh>@<ip-machine>:/tmp `

3. Acessar o servidor via ssh

`ssh <usuariossh>@<ipdoservidor> `

4. Concatenar o conteúdo da chave para o arquivos de clientes autorizados no servidor. 

`cat /tmp/id_rsa.pub >> ~/.ssh/authorized_keys2 `