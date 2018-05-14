### Global access
1. First we have to set up a static local IP for the Pi:
* Edit the dhcpcd (Dynamic Host Configuration Protocol) file:
```
sudo nano /etc/dhcpcd.conf
```
* Copy paste the following:
```
interface eth0
static ip_address=192.168.x.y/24
static routers=192.168.x.1
static domain_name_servers=192.168.x.1
```
* Replace x with the number associated with your router's admin page (if admin page is 192.168.1.1, then x = 1)
* Replace y with a number between 100 and 255 that will from now on be the IP address of the Pi.

---
### Password-less login