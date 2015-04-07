LVM es una implementación de un administrador de volúmenes lógicos para el kernel Linux.
LVM incluye muchas de las características que se esperan de un administrador de volúmenes, incluyendo:
- Redimensionado de grupos lógicos
- Redimensionado de volúmenes lógicos
- Instantáneas de sólo lectura (LVM2 ofrece lectura y escritura)
- RAID0 de volúmenes lógicos.

Xen Project utiliza particiones LVM para poder instalar los sistemas operativos a virtualizar. Para realizar este tipo de particiones debemos instalar la siguiente herramienta:

- # apt-get install lvm2

Antes de crear las particiones LVM debemos tener en cuenta cual es el espacio con el que disponemos para realizar la instalación del sistema operativo virtualizado para esto podemos usar cualquiera de estos comandos:
- # lsblk -fm
- # fdisk -l
- # df -h

Deberemos inicializar LVM para que utilice un volumen físico (para el caso de este ejemplo usaremos sda5):
 - # pvcreate /dev/sda5

Ahora LVM tiene donde guardar sus sectores y crearemos un Volumen Group (vg) usando el volumen físico; a este volumen lo llamaremos `vg0`:

- # vgcreate vg0 /dev/sda5






