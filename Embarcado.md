# ESP32

O toolchain possui um gdb client que pode ser usado com o OpenOCD para debug.

## Toolchains

[Manual de instalação](https://github.com/espressif/esp-idf/blob/master/docs/get-started/linux-setup.rst)

[Configuração toolchain](https://esp-idf.readthedocs.io/en/v2.0/linux-setup.html)    

Configuração

Adicionar no .bashrc o path do toolchain na variável PATH 

`export PATH=$PATH:<path do toolchain>/bin`

## SDK (esp-idf) 

### Instalação 

1. Clonar o repositório oficial e os submodulos 

`git clone --recursive https://github.com/espressif/esp-idf `

2. Adicionar no .bashrc a variável de ambiente IDF_PATH apontando para o bin do repositório clonado 

`export IDF_PATH=~/esp/esp-idf`

### Atualização

`git pull`

`git pull --recurse-submodules`

[Manual de instalação e configuração](http://esp-idf.readthedocs.io/en/latest/get-started/)
        
# M0+

# RTOS (FreeRTOS)