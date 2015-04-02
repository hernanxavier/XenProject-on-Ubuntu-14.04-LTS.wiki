## PARTICIONAMIENTO DEL DISCO
Deberemos instalar Ubuntu server como el sistema operativo host, para esto realizaremos las siguientes particiones:
- /boot 300Mb
- /swap (RAM x2)
- /raiz 20GB
- /home 50GB (depende el tamaño del HDD)
- El resto de el disco darle formato ext4 sin punto de montaje esto es para volumenes LVM que ocuparan los Hypervisores con el sisetma operativo deseado.

## CONFIGRACIÓN DE LAS INTERFACES DE RED



## INSTALACIÓN DE GNOME
La instalación de Xen Project no la pude ejecutar sin instalar gnome, sin embargo no estoy seguro si se puede hacer sin este GUI, por lo que instalar Gnome me ayudo a el hypervisor de XEN se vea.
Para la instalación debemos ejecutar:
- ># apt-get install xorg gnome-core gnome-system-tools gnome-app-install


