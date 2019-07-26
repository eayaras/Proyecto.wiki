Para utilización de la Omega 2s de debe actualizar el firmware, ya que esta vine desactualizada por defecto de fabrica y no permite utilizar el GPIOs, esto proceso se realiza como lo indica del povedor del procesador OMEGA, este nos da dos opciones para realizar este proceso.

*  [Actualización por wifi](https://docs.onion.io/omega2-docs/first-time-setup.html)

* [Actualización por puerto serial](https://docs.onion.io/omega2-docs/updating-the-omega-using-console.html)

Posteriormente se procede a relizar la conexión con el micrcontrolador por medio del protocolo Jtag, para el cual se debe crear el archivo sysfsgpio-onion.cfg creado a partir del archivo sysfsgpio-raspberrypi.cfg que se encuentra en  /usr/share/openocd/scripts/interface, dentro de este archivo configuramos los pines de jtag que vamos a utilizar en nuestra tarjeta onion en nuestro caso tms -> 11, tdi -> 2, tck -> 3, tdo -> 17 y trst -> 16.

cd /usr/share/openocd/scripts/interface
cp sysfsgpio-raspberrypi.cfg sysfsgpio-onion.cfg

despues de realizar esto creamos el archivo con la configuración del stm32f412 que vamos a utilizar.

cd /usr/share/openocd/scripts/target
cp stm32f4x.cfg stm32f446.cfg
vi stm32f446.cfg

Finalmente se  comprueba que el microcontrolador esta funcionando, esto se realiza por meido de un blinnk que es programado a traves de chibios . para esto descargamos la carpeta que se encuentra en :



al tener descargada esta carpeta buscamos un demo que coincida con nuestro nmicroporcesador

en nuestro caso ChibiOS_19.1.0\demos\STM32\RT-STM32F411RE-NUCLEO64

 editamos el archivo main.c

[blink main.c]https://github.com/eayaras/Proyecto/blob/master/mainc.PNG

realizamos un make dentro del directorio ChibiOS_19.1.0\demos\STM32\RT-STM32F411RE-NUCLEO64

luego ingresamos a ChibiOS_19.1.0\demos\STM32\RT-STM32F411RE-NUCLEO64\build cambiamos el nombre del archivo ch.elf por io.elf y lo copiamos a la omega 

scp io.elf root@192.168.3.1:

parar programar el micro con los archivos creados creamos un archivo onion.cfg el cual es un archivo con parámetros que se le pasan al Openocd, y es donde se hace un llamado a los archivos de configuración de jtag para poder llevar a cabo la programación.

a continuación el archivo usado

source [find interface/sysfsgpio-onion.cfg]
set WORKAREASIZE 0x10000
transport select "jtag"

source [find target/stm32f446.cfg]
reset_config  trst_only 

init
reset halt

wait_halt
sleep 1
#flash  write_image erase  io.elf 0x08000000 
program io.elf verify reset
reset halt
reset run
shutdown

El segundo archivo, se trata de un script: script_programa.sh, el cual tiene la función de manejar el reset y los boot0 y boot1 del STM32F412, a continuación se muestra el script.

/#!/bin/sh
/# BOOT0 GPIO0
/# BOOT1 GPIO19
/# TRST GPIO1
/# BOOT0 = 0 Main flash
/# BOOT0 = 1 Embedded SRAM
/#omega2-ctrl gpiomux set pwm0 gpio
/#omega2-ctrl gpiomux set pwm1 gpio
/# Boot1 = 1
echo "19" >  "/sys/class/gpio/unexport"
echo "19" >  "/sys/class/gpio/export"
echo "out" > "/sys/class/gpio/gpio19/direction"
echo "1" >  "/sys/class/gpio/gpio19/value"
/# Boot0 = 1
echo "0" >  "/sys/class/gpio/unexport"
echo "0" >  "/sys/class/gpio/export"
echo "out" > "/sys/class/gpio/gpio0/direction"
echo "1" >   "/sys/class/gpio/gpio0/value"
sleep 1
/# Reset
echo "15" >  "/sys/class/gpio/unexport"
echo "15" >  "/sys/class/gpio/export"
echo "out" > "/sys/class/gpio/gpio15/direction"
echo "1" >   "/sys/class/gpio/gpio15/value"
sleep 1
echo "0" >  "/sys/class/gpio/gpio15/value"
sleep 1
echo "1" >   "/sys/class/gpio/gpio15/value"
openocd -f onion.cfg

echo "0" >   "/sys/class/gpio/gpio0/value"

/# Reset
#echo "15" >  "/sys/class/gpio/unexport"
#echo "15" >  "/sys/class/gpio/export"
#echo "out" > "/sys/class/gpio/gpio15/direction"
echo "1" >   "/sys/class/gpio/gpio15/value"
sleep 1
echo "0" >  "/sys/class/gpio/gpio15/value"
sleep 1
echo "1" >   "/sys/class/gpio/gpio15/value"

estos archivos deben estar dentro de la omega 

probramos la programación ejecutando 

openocd -f onion.cfg

ejecutados el script 

cd /root
./script_programa.sh

Luego, se procede a verificar la conexión con el modulo bbluetooth por emdio de comunicación serial 