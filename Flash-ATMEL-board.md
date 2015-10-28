#First time setup steps

Fix NBoot...

cd NBoot

Edit the N script and remove the leading path from the SAMBA variable. It should be 'sam-ba/sam-ba'.

Configure VirtualBox to capture the development board. Otherwise, OS X will prevent the guest from seeing the device.

Connect the USB A-miniB cable to the development board

Hold the BOOT button while toggling the power switch

Open the VM's settings in VirtualBox and click USB

Click the "Add" button and add the device for the development board. It's probably called "Unknown Device".

Unplug the USB cable

Count to 42

Plug in the USB cable

Click the USB icon at the bottom of the VM window and verify that the device has been captured (it should have a check mark next to it)

Flashing a new image

cd NBoot

sudo ./N

Serial Console

Connect the serial port adapter

Configure your terminal app for /dev/ttyUSB0 and no flow control

Open the terminal app

If you just flashed a new image, reset the board to load the new image
