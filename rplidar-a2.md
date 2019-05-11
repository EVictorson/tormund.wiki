Issues:  
  
When running the example stuff supplied by slamtec I get issues, so I'm trying to proceed with the ros libraries.  
  
originally, rviz would crash on the jetson tx2.  
  
I was able to solve this by updating mesa as indicated here:  
http://ubuntuhandbook.org/index.php/2018/01/how-to-install-mesa-17-3-3-in-ubuntu-16-04-17-10/
  
Now rviz launches fine but the rplidar driver still fails to launch.  
  
Build kernel with loadable kernel module as indicated by jetson hacks:  
https://www.jetsonhacks.com/2017/03/25/build-kernel-and-modules-nvidia-jetson-tx2/  

During kernel make ensure usb serial is enabled and ch341 as indicated here:  
https://devtalk.nvidia.com/default/topic/1032862/jetson-tx2/a-guide-to-solve-usb-serial-driver-problems-on-tx2/  

It looks like the issue is with not having the kernel module installed at all.  Install from here:  
  
https://samliu.github.io/2018/01/06/rplidar-a2.html

The RPLidar comes with a little chip that converts USB to TTY, which is what the actual lidar unit uses (but you want to connect with USB for convenience). That chip requires a driver that is only included in some versions of Linux. If you aren’t seeing a result for ls /dev | grep ttyUSB then download it here from the SILabs website.  
  
The installation goes as follows:  
  
Extract the tarball  
make ( your cp210x driver )  
cp cp210x.ko /lib/modules/`uname -r`/kernel/drivers/usb/serial  
insmod /lib/modules/`uname -r`/kernel/drivers/usb/serial/usbserial.ko  
insmod cp210x.ko  
  
Now it's FINALLY appearing as a /dev/ttyUSB device...
  
With udev rule as shown in the comms directory the device remaps to /dev/rplidar and is able to communicate just fine.  Success!  