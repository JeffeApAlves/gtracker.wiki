# ESP32

O toolchain possui um gdb client que pode ser usado com o OpenOCD para debug.

## Toolchains

### Instalação e configuração


2. Adicionar no .bashrc o path do toolchain na variável PATH 

`export PATH=$PATH:$HOME/esp/xtensa-esp32-elf/bin`

## SDK 

1. Instalação do SDK esp-idf

Clonar o repositório oficial e os submodulos [(link repositório oficial)](https://github.com/espressif/esp-idf)

2. Adicionar no .bashrc a variável de ambiente IDF_PATH apontando para o bin do repositório clonado 

`export IDF_PATH=~/esp/esp-idf`

[Manual de instalação e configuração](http://esp-idf.readthedocs.io/en/latest/get-started/)
        
[Configuração toolchain](https://esp-idf.readthedocs.io/en/v2.0/linux-setup.html)    
