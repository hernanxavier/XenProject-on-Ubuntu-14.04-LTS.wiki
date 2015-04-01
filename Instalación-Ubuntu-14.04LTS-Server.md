## PARTICIONAMIENTO DEL DISCO
Deberemos instalar Ubuntu server como el sistema operativo host, para esto realizaremos las siguientes particiones:
- /boot 300Mb
- /swap (RAM x2)
- /raiz 20GB
- /home 50GB (depende el tamaño del HDD)
- El resto de el disco darle formato ext4 sin punto de montaje esto es para volumenes LVM que ocuparan los Hypervisores con el sisetma operativo deseado.
