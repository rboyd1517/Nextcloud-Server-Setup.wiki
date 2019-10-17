# Raspbian Image
* Use Raspbian Lite image or Raspbian with Desktop image if GUI is desired.
* Add empty “ssh” file in boot partition (visible in Windows) to enable ssh for one boot.
* Need Raspberry Pi's MAC address set up in router for DHCP Static Lease.
* Use PuTTY to connect via ssh. User `pi`, intial password `raspberry`.
* Run `sudo raspi-config` and enabled SSH under interfacing options.

To enable exfat:

sudo apt-get install <span style="color:#ff0000">exfat-fuse</span> exfat-utils

VNC (Remote Desktop)

To set up VNC:

sudo raspi-config

Navigate to Interfacing Options > VNC and select Yes.

If using the Raspbian-lite image, you will need to install the Desktop: