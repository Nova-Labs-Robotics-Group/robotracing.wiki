
1) Base – Arman has researched some options for the base and put them on the Wiki page.  We need to review these and decide which one we want to use as the baseline at our next meeting.  You can find the wiki page here: https:Nova-Labs-Robotics-Group/robotracing/wiki/Good%20RC%20Bases

 
2) Alamode - I bought an Alamode which hooks directly to the GPIO on the Raspberry Pi 2 and takes the place of an Arduino.  In addition to having all of the pinouts of an Arduino, it has a Real Time Clock and a Micro SD data logging interface.  It also has a place to install servo headers that will provide the 5 volts and ground needed in addition to the servo signal.  This should make our connections a lot easier.  We need someone to become familiar with the board and also to help solder on all of the headers at our next meeting.   Details on the Alamode are at: http://wyolum.com/projects/alamode/

 

3) Raspberry Pi Camera and OpenCV - I have a Raspberry Pi camera from a GoPiGo that we can use instead of a webcam for video.  I have attached it to the Raspberry Pi 2  and have it working with the camera utilities.  But we still need to get it working with OpenCV if we want to use the vision processing software that I wrote for Hummerbot.  We need someone to research how to install OpenCV on the Raspberry Pi 2 and get it working with the Raspberry Pi camera.  I have found many references but like these two best:

http://www.pyimagesearch.com/2015/02/23/install-opencv-and-python-on-your-raspberry-pi-2-and-b/

http://www.uco.es/investiga/grupos/ava/node/40

 

4) Power Supply – The Raspberry Pi and the Alamode are each powered via MicroUSB connectors.  We also need 5-6V sources for the steering servo and the RC receiver.  To be compatible with the old system, we would need to be able to provide this power using a 7.4 input from a LiPo battery but it would be great if we could also make it compatible with up to 24 volts to support any conceivable base. We need someone to design and build the power circuitry that will provide two 10 Watt (2.1 A) 5 V USB circuits, a number of other 5 V 2 Amp circuits, and raw power to the ESC.  A switch to turn the whole thing on and even a recharging circuit would also be nice.

 

5) Case – The Raspberry Pi 2 (with an attached Alamode), the Pi Camera, and the ESC, and possibly the battery, all need to be mounted on something that can be attached to the base.  We need someone to design a case, ideally one that can be built from parts created with  the laser cutter (or possibly a 3D printer).  Note that for the laser cutter, to my surprise I have found OpenOffice Draw to be the best software for designing parts to be cut.

