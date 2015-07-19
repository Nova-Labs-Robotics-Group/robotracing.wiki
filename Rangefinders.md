SONAR Range finders - 4 cm to 400 cm 
These are cheap and I have not verified functionality, but will have some to try shortly. Here is some more info.

I ordered a few Sonar sensors  to try to make my BOEbot Arduino also navigate the cones (longer delivery – won’t get this week).  They output a + 5 volt pulse-width dependent on the delay between sending pulse and receiving pulse, and have a 15 degree reception cone angle – so I would need several or vary the pointing direction of the BOT to test surroundings. It may be impossible but I have some ideas, but will know better when I see the cone layout rules. These show basics of how it works, and simple test code. 
http://www.instructables.com/id/Arduino-Range-Finder-Tutorial/
https://www.arduino.cc/en/Tutorial/Ping?from=Tutorial.UltrasoundSensor

So 2 techniques I am thinking about are:
Use multiple sensors, test for surroundings, cycling across multiple sensors, continuously navigate and control drive direction based on data.
Use single sensor, rotate Bot to different angles while stationary, check for proximity of surroundings at different angles, decide next way-point and go there, then repeat.

I do not know yet how close I have to get to the cone to make an identifyable echo.
http://ecx.images-amazon.com/images/I/71eHUXSBtIL._SL1500_.jpg


