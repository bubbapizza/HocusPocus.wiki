Here's a page for storing info on the hocuspocus door controller software

From scratch, login as 'debian' user and do this:

### Installation
Set up python3 in a virtual environment for the custom Adafruit_BBIO library:
```
 apt-get install build-essentials python3 python3-dev virtualenv
 virtualenv -p /usr/bin/python3 py3env
 source py3env/bin/activate
```

Download all the code we need:
```
 mkdir ~/src
 cd ~/src
 git clone https://github.com/bubbapizza/HocusPocus.git
 git clone https://github.com/bubbapizza/adafruit-beaglebone-io-python.git
```

Install the fixed version of the Adafruit_BBIO libarary:
```
 cd adafruit-beaglebone-io-python
 python setup.py install
```

Add udev rules for gpio pins so debian user can control them:
```
 cd ~/src/HocusPocus/udev
 sudo cp 10-abracadabra.rules /etc/udev/rules.d
 sudo udevadm control --reload-rules
```

fix permissions on gpio sysfs so debian user can export gpio pins:
```
 sudo chgrp debian /sys/class/gpio
 sudo chmod g+rwx /sys/class/gpio
 sudo chgrp debian /sys/class/*export
 sudo chmod g+w /sys/class/*export
```

### Start service
Start up Randy's door controller service:
```
 cd ~/src/HocusPocus/hocuspocus
 python run.py door.ini
```

### Open the door
Now the door controller is running so we have to send a USR1 signal to it in order to open the door.  Open a 2nd ssh session to the BB and login as either 'root' or 'debian', then run the following command to open the door:
```
 kill -USR1 `cat /tmp/door_controller.pid`
```

If all is good, the door should open for around 5 seconds!!!!  Wheeee!!!

