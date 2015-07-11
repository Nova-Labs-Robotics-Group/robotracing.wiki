
If you are like me that most of your development tools are on your laptop (a Macbook Pro in my case) -- you may want to run an emulated Rasberry Pi environment on your laptop to get started, do most of you development and once you're code is mature send it to that actual Rasberry Pi.

Here are some resources/steps to help you do that.

1. The vmware virtual machines (to my knowledge) do not support the ARM architecture so you probably cannot use vmware, parallels, virtual box and the like.
2. QEMU however does support ARM emulation.
3. For the mac I found this [link](https://www.raspberrypi.org/forums/viewtopic.php?f=2&t=3909) that has a how-to on installing qemu for you mac to emulate rasperrypi
4. After installing QEMU follow this link [Full Raspberry Pi (Raspbian) emulation with qemu
](http://paulscott.co.za/blog/full-raspberry-pi-raspbian-emulation-with-qemu/)