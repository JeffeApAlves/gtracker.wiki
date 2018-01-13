# Descrição
******************************************************************

Server para clientes gdb.Rodando na raspberry pi 0, transformando-a em um adapter jtag.
    
É possível configurar a interface de uso. no caso foi configurado de forma a utilizar o GPIOS da própria rb.

### Configuração openocd: 
          
[Manual de configuração](http://esp-idf.readthedocs.io/en/latest/api-guides/jtag-debugging/tips-and-quirks.html#jtag-debugging-tip-openocd-configure-target)

### Configuração a interface para RBPI0

arquivo de configuração da interface se enontra na rasp em 

1. Abrir o arquivo de configuração da interface respectivo da rb para edição 

`nano /usr/local/share/openocd/scripts/interface/raspberrypi-native.cfg`

2. Adicionar ou editar as propriedades
           
`bcm2835gpio_swd_nums 25 24`

`bcm2835gpio_trst_num 7 `

`bcm2835gpio_srst_num 18`

`adapter_khz 20000`
