# Introduction
The firmware development environment is built around a set of virtual machines. Each developer needs to create, and configure, a new set of virtual machines. It's a lot of steps, but this page will guide you through it.

### Host Machine

Make sure that you've run Software Update at least once.

Install git: xcode-select --install

Generate an SSH key: ssh-keygen

Give the public key to GitHub

cat ~/ssh/id_rsa.pub | pbcopy

GitHub | Settings | SSH Keys, Add SSH Key, paste it

mkdir ~/sproutling

cd sproutling

git clone git@github.com:Sproutling/buildroot-sproutling.git
git clone git@github.com:Sproutling/sproutling-firmware.git
git clone git@github.com:Sproutling/sproutling-linux.git
git clone git@github.com:Sproutling/sproutling-tools.git


### Virtual Machines

There are three different development environments that cover the full range of chips used in the product: Ubuntu 12.04, Ubuntu 14.02, and Windows 7. 
Because all of our development machines are running OS X, you'll need to set up guest images for each of the development environments. 
There are several virtualization environments that will work, and you can choose the one you like, but for this guide we'll be using VirtualBox (because it's free).

Install the latest VirtualBox from https://www.virtualbox.org/wiki/Downloads
Download and install the 'VirtualBox Extension Pack' from the Downloads page
Download the Ubuntu images from: http://www.osboxes.org/ubuntu/

While you're waiting for the images to download (it'll take awhile)...

### Launch VirtualBox
Create a new machine
Give the new machine a name. Something like 'Ubuntu 12.04'
Set the type to 'Ubuntu, 32bit'
Create it without a virtual drive (ignore the warnings)
Select the Machine, click Settings
Change Base Memory to 2048MB
Change Video Memory to 128MB
Enable 3D acceleration
Network...set the adapter type to “Bridged Adapter” and confirm that it auto-selects the correct device
Shared Folders…
Create a shared folder for your home directory (enable auto-load)
Create a shared folder for ~/sproutling (enable auto-load)
If you're still waiting for the image file to download, you'll need to take a break and come back. Go get a cup of coffee. Don't worry, we'll be here when you get back. Feel free to save the VM settings and close VirtualBox in the interim.

### Ubuntu
Once the file is downloaded, reopen VirtualBox and open the Settings for the machine you created above (assuming that you had closed everything). Then...

Move the downloaded VDI file to the directory that was created for the machine (~/VirtualBox VMs/)
In the Storage tab, set the SATA controller to use the VDI file
That's it for configuring the machine. Save and close the Settings, and then...

Start the machine, log in, and wait for it to complain about language packs
Follow the prompts to install the language packs
In the Device menu, Insert the Guest Additions CD, let it auto-run.

Note: If you ever run Software Updates in the guest you’ll need to reinstall Guest Additions

Restart the machine

Eject the Guest Additions disk
Confirm that /media contains the directories “sf_<username>” and “sf_sproutling”
If you're creating the Ubuntu 14.04 image, you'll need to...
sudo usermod osboxes --append --group vboxsf
Log out and then log in (so that the new group takes effect)
In a new terminal window (in the guest)
ln -s /media/sf_sproutling ~/sproutling
ln -s /media/sf_bfoz/.ssh ~/.ssh
Now your Ubuntu image should be all set to go. At this point you can either go back to the beginning and make the other Ubuntu image, or keep going with this one. The other image is probably downloading, so let's carry on.

But first, run sudo apt-get update

### NBoot / sam-ba

sudo apt-get install uboot-mkimage tk8.5-dev minicom
sudo apt-get install tk8.4:i386 tclx8.4:i386 tcl8.4:i386
Copy the NBoot tarball from Dropbox/Firmware/ATMEL to a non-shared directory
tar zxf NBoot.tgz
cd NBoot
ln -s <linux_root>/arch/arm/boot/zImage
ln -s <linux_root>/arch/arm/boot/dts/sproutling_charger.dtb at91sam9n12ek.dtb
ln -s <buildroot_at91>/output/images/rootfs.ubi
ln -s <buildroot_at91>/output/images/u-boot.bin

### ARM Toolchain

Before you can build anything, you'll need to copy the ARM GCC toolchain to someplace convenient. Putting it in ~/sproutling works well, and the rest of this guide will assume that's where it is.

Assuming you have the company Dropbox configured and sync'd...

cp <Dropbox Folder>/Firmware/ATMEL ~/sproutling
cd ~/sproutling && tar zxf gcc-arm.tgz

### AT91 Linux

If you cloned the sproutling-linux repository in OS X you're going to find out that the Linux build process uses mmap(), which doesn't work with shared folders. So, we're going to be doing out-of-tree builds, which are a good idea anyway. Assuming that you've cloned the Linux repository into the shared folder 'sproutling/sproutling-linux', and that you'll be using the non-shared directory '~/linux-build' for the build tree:

sudo apt-get install build-essential:i386
cd sproutling-linux
ARCH=arm CROSS_COMPILE=../gcc-arm/bin/arm-none-eabi- O=~/linux-build make at91_sproutling_defconfig
ARCH=arm CROSS_COMPILE=../gcc-arm/bin/arm-none-eabi- O=~/linux-build make zImage
ARCH=arm CROSS_COMPILE=../gcc-arm/bin/arm-none-eabi- O=~/linux-build make sproutling_charger.dtb

### Buildroot

sudo apt-get install bison flex texinfo gettext libncurses5-dev
Make a shallow clone of the AT91 fork of Buildroot: git clone --depth 1 --branch master https://github.com/linux4sam/buildroot-at91.git

NOTE: Clone into a non-shared directory. Otherwise, make will fail.

Clone the repository for our Buildroot customizations: git clone https://github.com/Sproutling/buildroot-sproutling

cd buildroot-at91
make BR2_EXTERNAL=../buildroot-sproutling charger_defconfig
make

