# Building OpenPlotter
---

**Valid for v0.8.0**

---

Instructions in case you want to migrate OpenPlotter to another board different than the Raspberry Pi running some Debian system derivative. Probably, You will also have to do some adaptations in OpenPlotter code.

## Extra sources

Add OpenCPN sources: 

https://launchpad.net/~opencpn/+archive/ubuntu/opencpn

http://opencpn.org/ocpn/start_install-ubuntu-ppa

## Required packages

cmake gettext gpsd python-w1thermsensor i2c-tools x11vnc xrdp python-wxgtk3.0 hostapd dnsmasq network-manager network-manager-gnome rfkill mpg123 python-gammu gammu mosquitto libusb-1.0-0-dev libfftw3-dev nmap qt5-default qt5-qmake libbz2-dev libproj-dev libnova-dev nettle-dev libqt4-dev libasound2-dev libpulse-dev libtool autoconf automake liboctave-dev python-dev python-matplotlib iceweasel opencpn opencpn-plugin-aisradar opencpn-plugin-br24radar opencpn-plugin-calculator opencpn-plugin-dr opencpn-plugin-draw opencpn-plugin-gradar opencpn-plugin-gxradar opencpn-plugin-launcher opencpn-plugin-nmeaconverter opencpn-plugin-ocpndebugger opencpn-plugin-otcurrent opencpn-plugin-projections opencpn-plugin-rotationctrl opencpn-plugin-s63 opencpn-plugin-sweepplot opencpn-plugin-tidefinder opencpn-plugin-vdr opencpn-plugin-celestial opencpn-plugin-climatology opencpn-plugin-climatology-data opencpn-plugin-findit opencpn-plugin-iacfleet opencpn-plugin-logbookkonni opencpn-plugin-polar opencpn-plugin-rtlsdr opencpn-plugin-statusbar opencpn-plugin-watchdog opencpn-plugin-weatherfax opencpn-plugin-weatherrouting opencpn-plugin-objsearch opencpn-plugin-route opencpn-plugin-sar opencpn-plugin-squiddio

These packages are required for Raspbian distributions. You may need some extra packages not present by default in your Debian derivative distribution.

## Required Python packages

paho-mqtt pyudev pyrtlsdr pynmea2 twython

## Installing Signal K

http://signalk.org/installation.html

OpenPlotter assumes that you are installing Signal K in ~/.config/signalk-server-node/

* Add a file _signalk-server-node/bin/openplotter_ with execution permission containing:

`#!/bin/bash`

`DIR="$( cd "$( dirname "${BASH_SOURCE[0]}" )" && pwd )"`

`$DIR/signalk-server -s ./settings/openplotter-settings.json $*`

* Add a file _signalk-server-node/settings/openplotter-settings.json_ containing:

`{`
	`"vessel" : {`
		`"name" : "OpenPlotter",`
		`"uuid" : "xxxxxxxx"`
	`},`
	`"pipedProviders" : [{`
			`"pipeElements" : [{`
					`"type" : "providers/tcp",`
					`"options" : {`
						`"host" : "127.0.0.1",`
						`"port" : "10110"`
					`}`
				`}, {`
					`"type" : "providers/nmea0183-signalk",`
					`"optionMappings" : [{`
							`"toOption" : "selfId",`
							`"fromAppProperty" : "selfId"`
						`}, {`
							`"toOption" : "selfType",`
							`"fromAppProperty" : "selfType"`
						`}`
					`]`
				`}`
			`],`
			`"id" : "kplex_output"`
		`}, {`
			`"pipeElements" : [{`
					`"type" : "providers/udp",`
					`"options" : {`
						`"port" : "7777"`
					`}`
				`}, {`
					`"type" : "providers/liner"`
				`}, {`
					`"type" : "providers/from_json"`
				`}`
			`],`
			`"id" : "OP_sensors"`
		`}, {`
			`"pipeElements" : [{`
					`"type" : "providers/execute",`
					`"options" : {`
						`"command" : "actisense-serial /dev/ttyOP_N2K"`
					`}`
				`}, {`
					`"type" : "providers/liner"`
				`}, {`
					`"type" : "providers/n2kAnalyzer"`
				`}, {`
					`"type" : "providers/n2k-signalk"`
				`}`
			`],`
			`"id" : "CAN-USB"`
		`}`
	`],`
	`"interfaces" : {}`
`}`

* Replace port 10110 by 10111 in _signalk-server-node/lib/interfaces/nmea-tcp.js_

## Compiling packages

https://github.com/sailoog/pgroup.git

https://github.com/sailoog/rpitx.git

https://github.com/sailoog/csdr.git

https://github.com/sailoog/librtlsdr.git

https://github.com/sailoog/qtcsdr.git

https://github.com/sailoog/kalibrate-rtl.git

https://github.com/sailoog/aisdecoder.git

https://github.com/sailoog/kplex.git

https://github.com/sailoog/canboat.git

https://github.com/sailoog/geomag.git

https://github.com/sailoog/RTIMULib2.git

## Compiling Zygrib

http://www.zygrib.org/#section_debian

## Installing OpenPlotter

* Clone OpenPlotter repository

`cd`

`cd .config`

`git clone https://github.com/sailoog/openplotter.git`

* Add to the top of _/boot/config.txt_

`[OPENPLOTTER]`

`#HEADLESS`

`# uncomment to force screen resolution (only VNC remote desktop)`

`#framebuffer_width=800`

`#framebuffer_height=600`

`# uncomment to set WiFi access point. wlan0, wlan1, wlan2 ... default=wlan0`

`#device=wlan0`

`# uncomment to set WiFi access point. SSID must have a maximum of 32 characters, default=OpenPlotter`

`#ssid=OpenPlotter`

`# uncomment to set WiFi access point. Password must have a minimum of 8 characters, default=12345678`

`#pass=12345678`

`# uncomment to set WiFi access point. b=IEEE 802.11b, g=IEEE 802.11g, defaul=g`

`#hw_mode=g`

`# uncomment to set WiFi access point. 1 to 11, default=6`

`#channel=6`

`# uncomment to set WiFi access point. 1=WPA, 2=WPA2, 3=both, default=2`

`#wpa=2`

`# uncomment to select device connected to Internet and share connection. wlan0, wlan1, wlan2 ... default=0`

`#share=0`

`[RASPBIAN]`

## Settings

* Create a file _/etc/modprobe.d/blacklist.conf_ containing:

`blacklist dvb_usb_rtl28xxu`

`blacklist rtl2832`

`blacklist rtl2830`

* Add a file _~/.gammurc_ containing:

`[gammu]`

`port = `

`model = `

`connection = `

`synchronizetime = yes`

`logfile = `

`logformat = nothing`

`use_locking = `

`gammuloc = `

* Add a file _/etc/mosquitto/conf.d/openplotter.conf_ containing:

`allow_anonymous false`

`password_file /etc/mosquitto/passwd.pw`

* Add a file _/etc/polkit-1/localauthority/50-local.d/org.freedesktop.NetworkManager.pkla_ containing:

`[nm-applet]`

`Identity=unix-group:netdev`

`Action=org.freedesktop.NetworkManager.*`

`ResultAny=yes`

`ResultInactive=no`

`ResultActive=yes`


* Add to the end of _/etc/sysctl.conf_:

`net.ipv4.ip_forward=1`

* Make auto-run this file at startup _~/.config/openplotter/startup.py_

## OpenCPN connections

Net    localhost:10110 1        TCP            Input                In: None, Out: None

Net    localhost:10110 1        UDP            Output                In: None, Out: Send RMB

## Running OpenPlotter

`python ~/.config/openplotter/openplotter.py`

Probably the system will complain about missed packages. Install required packages, make the code changes you need and report your experience please. Good luck!!!
