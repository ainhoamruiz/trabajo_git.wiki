Se ha desplegado la máquina virtual del enrutador central (pfSense) en el servidor tbworkers3 usando KVM.

Comando de despliegue KVM utilizado:

Bash
sudo virt-install --name pfsense --memory 2048 --vcpus 2 --disk size=20,bus=virtio,format=qcow2 --cdrom /var/lib/libvirt/images/pfsense.iso --network network=default,model=virtio --network network=red_main,model=virtio --network network=red_internal,model=virtio --os-variant freebsd12.0 --graphics vnc,listen=0.0.0.0 --noautoconsole --check disk_size=off
Configuración de Redes e IPs:

WAN (vtnet0): Red default (Recibe IP por DHCP del host para salida a Internet).

LAN / red_internal (vtnet2): IP Fija 10.10.10.1

DHCP Activado: Rango 10.10.10.10 - 10.10.10.100 (Los hot-desks cogerán red e internet automáticamente).

OPT1 / red_main / DMZ (vtnet1): IP Fija 192.168.100.1

DHCP Desactivado: Los servidores web/balanceadores deben configurarse con IP estática manual apuntando a esta puerta de enlace.

Acceso a la Interfaz Web de Administración:
A partir de ahora, la gestión del firewall se hace vía web desde cualquier máquina conectada a la red interna:

URL: https://10.10.10.1

Usuario por defecto: admin

Contraseña por defecto: pfsense