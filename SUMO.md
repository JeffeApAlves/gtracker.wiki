## Instalação

1. Instalar os pacotes

`sudo apt-get install sumo sumo-tools sumo-doc`

2. Adicionar a variável de ambiente SUMO_HOME

`SUMO_HOME = <path do sumo>`

`nano $HOME/.baschrc`

`SUMO_PATH=<path_do_bin_sumo>`

[Manual de instalação](http://sumo.dlr.de/wiki/Installing)

## Descrição das ferramentas

**osmBuild.py:** executa o netconver e o polyconvert

**osmGet:** download do map

**sumo-gui:** execução a simulação com o modo gráfico habilitado

**sumo:** simulação sem o modo gráfico

**netconvert:** converte mapas(osm,...) para o formato sumo

**polyconvert:** converte os poligonos do mapa para o formato sumo

**netedit:** editor de net.xml (formato sumo)