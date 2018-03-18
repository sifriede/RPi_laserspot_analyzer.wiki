# Welcome to the RPi_laserspot_analyzer wiki!

Tested with **Raspberry Pi 3 + raspbian stretch + Python3.6 + PyQt5**

PiCamera: Joy-It Raspberry Pi Weitwinkel Kamera


## Requirements

`sudo apt-get -y install libbz2-dev liblzma-dev libsqlite3-dev libncurses5-dev libgdbm-dev zlib1g-dev libreadline-dev libssl-dev tk-dev build-essential libncursesw5-dev libc6-dev openssl gfortran libopenblas-dev liblapack-dev`

### Python3.6:
`cd ~/Downloads`

`wget https://www.python.org/ftp/python/3.6.4/Python-3.6.4.tgz`

`tar xzvf Python-3.6.4.tgz`

`cd Python-3.6.4`

`./configure`

`make -j4`

`sudo make install`

### pip:
`cd ~/Downloads`

`wget https://bootstrap.pypa.io/get-pip.py`

`sudo python3.6 get-pip.py`


### SIP:
`cd ~/Downloads`

`wget https://sourceforge.net/projects/pyqt/files/sip/sip-4.19.8/sip-4.19.8.tar.gz`

`tar xzvf sip-4.19.8.tar.gz`

`cd sip-4.19.8`

`python3.6 configure`

### pyqt5:
`cd ~/Downloads`

`wget https://sourceforge.net/projects/pyqt/files/PyQt5/PyQt-5.10.1/PyQt5_gpl-5.10.1.tar.gz`

`tar xzvf PyQt5_gpl-5.10.1.tar.gz`

`cd PyQt5_gpl-5.10.1`

`python3.6 configure.py`

`make -j4`

`sudo make install`

### scipy:
`sudo pip3.6 install numpy matplotlib scipy` 

### pillow:
`sudo pip3.6 install pillow`


## Screenshot
![](https://github.com/sifriede/RPi_laserspot_analyzer/blob/master/what_it_should_look_like.png)
![](https://github.com/sifriede/RPi_laserspot_analyzer/blob/master/what_it_should_look_like.png)
