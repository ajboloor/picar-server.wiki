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
* This would ensure that each time the Pi is rebooted, it will try to stay on the same static IP. 
2. Forwarding the port (basically telling the router to make a port available on the internet with the Pi's global IP address, and this port would be mapped with the SSH Port 22, to enable global access to the Pi).
* Open your Router admin page (Eg.: 192.168.1.1)
* Navigate to the Port-forwarding page and fill in the information:
   * External Port: 43932 (or a number between 1 and 64534, a number above 10000 is good, this would be your first layer of security)
   * Internal Port: 22 (default port for SSH is 22, you can change this if you want, but you must also change it in the Pi)
   * IP Address: 192.168.1.123 (Enter the local IP of the Pi here)
   * Enable Port Forwarding
* It would look something like this for a Cisco router:

![router_port_forwarding](https://github.com/ajboloor/picar-server/blob/master/media/router_port_forwarding.jpg?raw=true?raw=true "Router Port Forwarding")
3. Now fetch the global IP address:
```
curl ifconfig.me
```
The output will be of the form x.x.x.x; remember this IP.

---
### Password-less login
