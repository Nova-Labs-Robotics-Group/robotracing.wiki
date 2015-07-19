Hi,
As discussed I ordered 4x of the  DC/DC converters, and we picked up some connectors from Hobby place in Chantilly, so I should have those ready by next  Sat.   http://www.amazon.com/JBtek-Stepdown-Converter-Regulator-Voltmeter/dp/B00Y7I56MS
 
 
However I am also looking at other power options that are nice, including ones that include battery backup for main battery failure so that the Pi’s do not stop, and options there which use an IO pin to signal the PI that it is on backup or main battery has failed or other situation (like pressing a shutdown button) that makes it need to do a  safe halt shutdown within a couple min. There are various kinds available but I am looking at combining functions in simplest way which may not be elegant commercial design practice. Those are a longer project and not needed right away.
 
I also ordered a few Sonar sensors  to try to make my BOEbot Arduino also navigate the cones (longer delivery – won’t get this week).  They output a + 5 volt pulse-width dependent on the delay between sending pulse and receiving pulse, and have a 15 degree reception cone angle – so I would need several or vary the pointing direction of the BOT to test surroundings. It may be impossible but I have some ideas, but will know better when I see the cone layout rules. These show basics of how it works, and simple test code.
http://www.instructables.com/id/Arduino-Range-Finder-Tutorial/
https://www.arduino.cc/en/Tutorial/Ping?from=Tutorial.UltrasoundSensor
 
So 2 techniques I am thinking about are:
Use multiple sensors, test for surroundings, cycling across multiple sensors, continuously navigate and control drive direction based on data.
Use single sensor, rotate Bot to different angles while stationary, check for proximity of surroundings at different angles, decide next way-point and go there, then repeat.
 
I do not know yet how close I have to get to the cone to make an identifyable echo.