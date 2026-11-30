# Dell : accès au LAN du pfSense
nmcli con add type ethernet ifname enp0s31f6 con-name PFSENSE ipv4.method manual ipv4.addresses 192.168.1.2/24 ipv4.gateway 192.168.1.1 ipv4.dns 192.168.1.1
nmcli con up PFSENSE
