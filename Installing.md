**OpenPlotter** can work on [Debian](https://www.debian.org) and derivatives ([Raspbian](http://www.raspbian.org), [Ubuntu](http://www.ubuntu.com), [Lubuntu](http://lubuntu.net), [Navigatrix](http://navigatrix.net)...).

### Install dependencies
`sudo apt-get update`

`sudo apt-get install build-essential cmake gettext git-core gpsd gpsd-clients libgps-dev wx-common libwxgtk2.8-dev libglu1-mesa-dev libgtk2.0-dev wx2.8-headers libbz2-dev libtinyxml-dev libportaudio2 portaudio19-dev x11vnc xrdp libusb-1.0-0-dev libasound-dev libpulse-dev python-pip python-wxgtk2.8 isc-dhcp-server hostapd lxterminal`

### Compiling OpenCPN

`cd`

`git clone git://github.com/OpenCPN/OpenCPN.git`

`cd OpenCPN`

`mkdir build`

`cd build`

`cmake ../`

`make`

`sudo make install`

### Compiling SDR and aisdecoder
