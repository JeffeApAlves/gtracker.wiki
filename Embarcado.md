# ESP32

O toolchain possui um gdb client que pode ser usado com o OpenOCD para debug.

## Toolchains

[Manual de instalação](https://github.com/espressif/esp-idf/blob/master/docs/get-started/linux-setup.rst)

[Configuração toolchain](https://esp-idf.readthedocs.io/en/v2.0/linux-setup.html)    

Configuração

Adicionar no .bashrc o path do toolchain na variável PATH 

`export PATH=$PATH:<path do toolchain>/bin`

## Debug

### Instalando as dependencias

`sudo apt-get install build-essential git-core cmake doxygen libusb-1.0 make libtool pkg-config autoconf automake texinfo`

### Openocd (server)

O ESP32 utiliza uma versão alterada do openocd. Essa versão pode ser adquirida através do comando abaixo:

`git clone --recursive https://github.com/espressif/openocd-esp32.git `

### Compilando OpenOCD
-----------------
Para compila o OpenOCD use a sequencia de comandos abaixo:

     cd <diretorio onde foi clonado>
     sudo apt-get install make libtool pkg-config autoconf automake texinfo libusb-1.0 
     ./bootstrap (when building from the git repository)
     ./configure --enable-sysfsgpio --enable-bcm2835gpio
     make
     sudo make install

As opções --enable-sysfsgpio --enable-bcm2835gpio são para uso do GPIO da Raspberry como jtag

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

# Raspberry PI

## wiringpi

Instalação da biblioteca de manipulação de GPIO. (utilizada na função de reset do ESP32)

`sudo apt-get install wiringpi`
