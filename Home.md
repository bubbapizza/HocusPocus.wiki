Here's a page for storing info on the hocuspocus door controller software

From scratch, login as 'debian' user and do this:

### Installation

Add a hocuspocus user to run the service, download software, configure permissions for hocuspocus user.

---
 adduser hocuspocus
 sudo apt-get install build-essentials python3 python3-dev virtualenv
 cd /opt
 sudo git clone https://github.com/bubbapizza/HocusPocus.git
 cd HocusPocus
 sudo git clone git://github.com/adafruit/adafruit-beaglebone-io-python.git
 sudo chown -R hocuspocus:hocuspocus /opt/HocusPocus
---

Set up python3 in the py3env virtual environment for running hocuspocus:
 cd /opt/HocusPocus
 sudo -u hocuspocus virtualenv -p /usr/bin/python3 py3env


Install the latest version of the Adafruit_BBIO libarary and the hocuspocus software into the virtual environment:
 cd /opt/HocusPocus/adafruit-beaglebone-io-python
 sudo -u hocuspocus ../py3env/bin/python setup.py install
 
 cd /opt/HocusPocus
 sudo -u hocuspocus py3env/bin/python setup.py install


Add udev rules for gpio pins so debian user can control them:
 cd /opt/HocusPocus/udev 
 sudo cp 10-abracadabra.rules /etc/udev/rules.d
 udevadm control --reload-rules

fix permissions on gpio sysfs so hocuspocus user can export gpio pins:
 sudo chgrp hocuspocus /sys/class/gpio
 sudo chmod g+rwx /sys/class/gpio
 sudo chgrp hocuspocus /sys/class/gpio/*export
 sudo chmod g+w /sys/class/gpio/*export


=== Start service ===
Start up Randy's door controller service as the 'hocuspocus' user:
 sudo -u hocuspocus /opt/HocusPocus/py3env/bin/python /opt/HocusPocus/hocuspocus/run.py door.ini


=== Open the door ===
Now the door controller is running so we have to send a USR1 signal to it in order to open the door.  Open a 2nd ssh session to the BB and login as either 'root' or 'hocuspocus', then run the following command to open the door:
 kill -USR1 `cat /tmp/door_controller.pid`
