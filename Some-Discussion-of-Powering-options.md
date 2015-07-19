From: Nick Carter 
July 19, 2015 
Subject: power supplies
Some interesting things - ideas for power improvements

DC/DC converters to 5V 2A.
http://www.amazon.com/JBtek-Stepdown-Converter-Regulator-Voltmeter/dp/B00Y7I56MS
Current approach is to tap from the 7.2V battery on the Truck to feed these 2 DC/DC converters for the PI boards.
There is a 2 pin power connector where a "T" connection can be inserted. 7.2V connectors from Hobby shop are $1.99. Wire is 16GA.

Other improvements could be soft shutdown protection or battery backup for the PI boards.
Here is more info on thought invoking products.

http://www.adafruit.com/products/1565

These guys make some interesting stuff too. PI UPS e.g. PI camera control
http://www.openelectrons.com/index.php?module=pagemaster&PAGE_user_op=view_page&PAGE_id=17&MMN_position=9:9


Rasp PI Power requirements
https://www.raspberrypi.org/help/faqs/#powerHub

**These are about using ext power backup or delayed soft shutdown from mechanical button push.**
https://www.pi-supply.com/product/pi-supply-raspberry-pi-power-switch/
https://www.pi-supply.com/pi-supply-switch-v1-1-code-examples/
https://www.pi-supply.com/pi-supply-switch-v1-1-assembly-instructions/

http://pastebin.com/AAFHwFLr


Interrupts
The best way to enable the soft shutdown feature of the Pi Supply Switch in terms of efficiency of the code and load on the CPU is using an interrupt based script, rather than the following one which uses a while loop. The code for the interrupt method is posted below.
1             # Import the modules to send commands to the system and access GPIO pins
2             from subprocess import call
3             import RPi.GPIO as gpio
4             # Define a function to keep script running
5             def loop():
6             raw_input()
7
8             # Define a function to run when an interrupt is called
9             def shutdown(pin):
10              call('halt', shell=False)
11
12           gpio.setmode(gpio.BOARD) # Set pin numbering to board numbering
13           gpio.setup(7, gpio.IN) # Set up pin 7 as an input
14           gpio.add_event_detect(7, gpio.RISING, callback=shutdown, bouncetime=200) # Set 
15           up an interrupt to look for button presses
16
17           loop() # Run the loop function to keep script running


OR # Pi Supply Soft Shutdown Script that also adds an output to prevent shutdown too.
# Version 1.2
# Nathan Bookham 2013
# Stephen Longhurst 2013

# Import the modules to send commands to the system and access GPIO pins
from subprocess import call
import RPi.GPIO as gpio

# Define variables to store the pin numbers
soft_shutdown_pin = 16 # Default pin for Pi Supply is 7
keep_powered_pin = 18 # Default pin for Pi Supply is 8

# Define a function to run when an interrupt is called
def shutdown():
    # Cleanup GPIO
    gpio.cleanup()

    # Shutdown with halt and power off in 1 minute
    call(['shutdown', '-hP','+1'], shell=False)

# Set pin numbering to board numbering
gpio.setmode(gpio.BOARD)

# Setup the input Pin to wait on
gpio.setup(soft_shutdown_pin, gpio.IN)

# Pin to pull high to keep the Pi Supply giving us power
gpio.setup(keep_powered_pin, gpio.OUT, initial=gpio.HIGH)

# Run the shutdown function
shutdown()



Loading a Python file during boot process
Once you have entered either the interrupt based or while loop based code above into the Python IDE, you then need to create a folder called PiSupply in the /home/pi directory. Save the above code (whichever you choose) in the newly created folder at /home/pi/PiSupply – naming the file softshut.py or similar.
Then open an LXTerminal session, and use the Nano text editor to add some code to enable the Python script we just created to run when the Pi boots up. Type in:  

1	sudo nano /etc/rc.local
and then add in the following code:
1	python /home/pi/PiSupply/softshut.py &
before the line that says:
1	exit 0
Press Ctrl+X to exit the Nano editor and when prompted press Y and then Enter in order to save the file you just edited.
Obviously the file name softshut.py that we used above can be whatever you want it to be, and the folder names and locations are all up to you as well…you just need to make sure that you maintain these throughout the above locations to make sure this code will function correctly on boot. In the above example we have used physical pin 7 on the GPIO header, which as you can see corresponds to the 4th pin from the right, on the top row (when looking down on the Pi from above, with the RCA video connector socket facing towards you). You can change this to use any different GPIO pin, we just chose pin 7 as it is next to physical pin 8 which is the required pin to use for the automatic power supply switching without any additional code.
It is additionally possible to add some code to the above to change to a pin other than physical pin 8 for the main automatic power off functionality…more on this soon.
