Not a fan of the SSH terminal interface? You can connect to the Pi using a VNC (Virtual Network Computing) viewer.

Here is how you can get started:
1. Login to the Pi as usual using SSH
2. Enable VNC by:
```
sudo raspi-config
```
* Interfacing Options >> VNC >> Enable
3. Reboot the Pi
    ```
    sudo reboot now
    ```
4. Install VNC Viewer from [https://www.realvnc.com/en/connect/download/vnc/](https://www.realvnc.com/en/connect/download/vnc/) on your laptop.
5. Open VNC viewer. Open a new connection: File >> New Connection
    * Use the local IP of the Pi and the SSH port (22 by default)
    * Use your credentials to login
6. You should be able to see the same screen when you initially connected to the Pi using HDMI