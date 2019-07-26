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



Luego, se procede a verificar la conexión con el modulo bbluetooth por emdio de comunicación serial 