## PARTICIONAMIENTO DEL DISCO
Deberemos instalar Ubuntu server como el sistema operativo host, para esto realizaremos las siguientes particiones:
- /boot 300Mb
- /swap (RAM x2)
- /raiz 20GB
- /home 50GB (depende el tamaño del HDD)
- El resto de el disco darle formato ext4 sin punto de montaje esto es para volumenes LVM que ocuparan los Hypervisores con el sisetma operativo deseado.

## CONFIGRACIÓN DE LAS INTERFACES DE RED
Para configurar nuestro dispositivo de red debemos editar el siguiente archivo:

- # vim /etc/network/interfaces

Podemos realizar configuraciones de red con DHCP o con direcciones estáticas; para esto podremos tener el siguiente contenido en el archivo mencionado:
<blockquote>
#This file describes the network interfaces available on your system # and how to activate them. For more  information, see interfaces(5).<br />
#The loopback network interface <br />
    auto lo<br />
    iface lo inet loopback<br />
#The primary network interface<br />
     auto eth0<br />

#DHCP not needed<br /> 
#iface eth0 inet dhcp<br /> 
     iface eth0 inet static <br />
     address 192.168.10.15 <br />
     netmask 255.255.255.0 <br />
     network 192.168.10.0 <br />
     broadcast 192.168.10.255 <br />
     gateway 192.168.10.1 <br />
     dns-nameservers 8.8.8.8 8.8.4.4 <br />
</blockquote>

Guardarmos y ahora iremos a editar resolv.conf:

-> # sudo nano /etc/resolv.conf

Le añadimos:

     nameserver 8.8.8.8 nameserver 8.8.4.4 search midominio.local

Lo siguiente es añadir la IP fija al archivo hosts:

-> # nano /etc/hosts

Y le añadimos:

     192.168.10.15   vmtest01.midominio.local  vmtest01

Reiniciamos la tarjeta de red:

-> # ifdown eth0 && sudo ifup eth0

Lo hacemos de esa forma ya que el Ubuntu 14.04 tiene un bug, no  funciona correctamente el servicio networking, para solucionarlo debemos hacer lo siguiente:

-> # apt-get install git 

-> # git clone https://github.com/metral/restore_networking.git 

-> # cd restore_networking/ 

-> # ./restore_networking.sh  

-> # service networking restart

     networking stop/waiting

     networking start/running

Fuente: https://itiramos.wordpress.com/2014/11/13/configurar-red-estatica-en-ubuntu-server-14-04-lts/

## INSTALACIÓN DE GNOME
La instalación de Xen Project no la pude ejecutar sin instalar gnome, sin embargo no estoy seguro si se puede hacer sin este GUI, por lo que instalar Gnome me ayudo a el hypervisor de XEN se vea.
Para la instalación debemos ejecutar:
- > # apt-get install xorg gnome-core gnome-system-tools gnome-app-install
Luego de instalado estos paquetes reiniciar el equipo
- > # sudo reboot


