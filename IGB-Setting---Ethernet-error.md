## IGB Setting Ethernet Intel I211 Not detected in Ubuntu 16.04

1. Move the base driver tar file to the directory of your choice. For
   example, use '/home/eros/igb' or '/usr/local/src/igb'.

2. Untar/unzip the archive, where <x.x.x> is the version number for the
   driver tar file:
   tar zxf igb-<x.x.x>.tar.gz

3. Change to the driver src directory, where <x.x.x> is the version number
   for the driver tar:
   cd igb-<x.x.x>/src/

4. Compile the driver module:
```
   # make install
   # or sudo make install
```
   The binary will be installed as:
   `/lib/modules/<KERNEL VERSION>/updates/drivers/net/ethernet/intel/igb/igb.ko`

   The install location listed above is the default location. This may differ
   for various Linux distributions.

5. Load the module using the modprobe command:
   modprobe <igb> [parameter=port1_value,port2_value]

   Make sure that any older igb drivers are removed from the kernel before
   loading the new module:
   `rmmod igb; modprobe igb`

6. Setup local ip for EROS
   Just go to Edit Connection, change IP to manual
   IP : 10.42.43.xxx
   Gateway : 10.42.43.1

7. Run modprobe in startup
   Open `/etc/rc.local`
   Insert `modprobe igb` before exit

8. Reboot System


**Documented by Khilmi**