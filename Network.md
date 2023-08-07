# Настройка сетевой инфраструктуры

# Настройка сетевых интерфейсов

Для настройки сетевого интерфейса необходимо отредактировать файл конфигурации:
```
sudo nano /etc/network/interfaces
```
Файл конфигурации должен иметь примерно следующий вид:

```
# The loopback network interface
auto lo
iface lo inet loopback
# The primary network interface
allow-hotplug ens160 
auto ens160
iface ens160 inet static
        address 192.168.1.2
        netmask 24
        network 192.168.1.0
        gateway 192.168.1.1
        broadcast 192.168.1.255
        dns-nameservers 1.1.1.1
```