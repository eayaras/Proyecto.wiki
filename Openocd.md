
## INSTALANDO OPENOCD SOBRE ONION-OMEGA2

Para programar el micro STM32F44Z6 es necesario contar con la cadena de herramientas para usar el protocolo JTAG, en este caso se utilizó el programa OPENOCD.

Inicialmente se debe contar con una cadena de herramientas, las cuales se pueden intsalar con el comando:

sudo apt-get install -y git wget subversion build-essential libncurses5-dev zlib1g-dev gawk flex quilt git-core unzip libssl-dev python-dev python-pip libxml-parser-perl

Una vez se tengan las herramientas debidamente instaladas, se realiza los pasos necesarios para instalar el OpenOCD. Primero se debe contar con la cadena de herramientas para el uso del sistema embebido Onion-Omega2. Por lo tanto se debe clonar el siguiente repositorio:

git clone https://github.com/OnionIoT/source.git

Luego nos ubicamos en la carpeta source

cd source

Ahora se debe realizar una actualización de los feeds, que se hace con el comando:

scripts/feeds update -a

Luego de esto, instalamos la herramienta openocd para que se encuentre disponible dentro de la configuración del kernel.

scripts/feeds install openocd

En ocasiones se tienen inconvenientes con el repositorio por defecto del Openocd, por tal razón se debe modificar el archivo Makefile presente en la carpeta feeds con el siguiente comando:

gedit feeds/packages/utils/openocd/Makefile

Basta con cambiar la dirección url que viene por defecto por la siguiente:

PKG_SOURCE_URL:=http://repo.or.cz/r/openocd.git

Y se construye el menu config, donde la herramienta se inluye en el kernel para su uso mediante el comando:

make menuconfig

En el menu de configuración se debe navegar, primero hasta la sección "Utilities" para luego buscar y seleccionar el openocd. Salir del menu de configuración y realizar el respectivo make

make


## ENVIO DE LOS ARCHIVOS OPENOCD A LA ONION PARA INSTALARLOS

Dado que el sistema embebido Onion-Omega2 utiliza OpenWrt, es posible enviar los progrmas en archivos .ipk para su instalación con ayuda del comando "opkg". dicho esto, se procede a enviar el archivo .ipk del openocd, para ello lo ubicamos con el comando:

find -iname *.ipk | grep openocd

Nos debemos conectar al wifi del sistema embebido Onion omega2 y a continuación se envia el archivo al embebido con ayuda del comando scp:

scp openocd_v0.9.0-1_mipsel_24kc.ipk root@192.168.3.1:

La contraseña por defecto del omega2+ es: onioneer, el archivo quedará guardado en la carpeta /root del Onion-Omega2.

Una vez enviado el archivo, nos conectamos por medio de "ssh" al Omega2 con el comando:

ssh root@192.168.3.1

A continuación nos situamos en la carpeta root

cd /root

Y continuamos con la instalacion de la herramienta OpenOCD en la Onion Omega con el comando:

opkg install openocd_v0.9.0-1_mipsel_24kc.ipk 

Lo más probable es que al momento de instalar el openocd, hagan falta librerías las cuales también se deben enviar a a la Onion para su posterior instalación, estas librerias son:

    libusb-1.0
    libusb-compat
    libftdi1
    hidapi

Dichas librerías deben buscarse dentro de la carpeta clonada del repositorio de OnionIoT, con el siguiente comando

find -iname *.ipk | grep <librería>

A medida que cada una de las librerias es identificada, se envian a la Onion usando scp.

scp <archivo> root@192.168.3.1:

Una vez, se hayan encontrado y enviado las librerias requeridas, nos conectamos por medio de ssh con la Onion

ssh root@192.168.3.1

Y procedemos con la instalación de cada una ellas que por defecto debe estar en la carpeta root

opkg install <librería>

Una vez realizada la instalación, se deben configurar varios archivos, con el fin de adaptarlos a nuestro caso particular. Conectarse al embebido Onion-Omega2 por ssh

ssh root@912.168.3.1

Ingresar la contraseña que por defecto es "onioneer".

El protocolo de comunicación entre la ONION y el MCU es JTAG.

Una interfaz JTAG es una interfaz especial de cuatro o cinco pines agregadas a un chip, diseñada de tal manera que varios chips en una tarjeta puedan tener sus líneas JTAG conectadas, Los pines del conector son

    TDI (Entrada de Datos de Testeo)
    TDO (Salida de Datos de Testeo)
    TCK (Reloj de Testeo)
    TMS (Selector de Modo de Testeo)
    TRST (Reset de Testeo) es opcional.

A continuación creamos el archivo de configuración de pines para que la onion pueda usar el JTAG.

cd /usr/share/openocd/scripts/interface
cp sysfsgpio-raspberrypi.cfg sysfsgpio-onion.cfg

Ahora se debe mModificar el archivo asignado los pines adecuados según el esquemático de la tarjeta para "tck tms tdi tdo" y adicionalmente para "trst"

vi sysfsgpio-onion.cfg

Para nuestro caso, tms -> 11, tdi -> 2, tck -> 3, tdo -> 17 y trst -> 16. Luego de tener el archivo de configuración, creamos el archivo con la configuración del STM32f4 que estamos empleando con los siguientes comandos:

cd /usr/share/openocd/scripts/target
cp stm32f4x.cfg stm32f446.cfg
vi stm32f446.cfg

Con el editor VI, se debe buscar la línea que tiene la variable "set _BSTAPID1" y colocar el id 0x06421041 que es el que corresponde a nuestro microcontrolador STM32F446.

