# Custom-Monitor
Documenting the process throughout the custom monitor project. This was a summer project, and the first time making a monitor.

Project overview:
This project began after taking apart an old family laptop, specifically the SONY VAIO PCG-71312M (2010/2011). This thing is OLD, rocking windows 7, 3GB of RAM and a CORE I3 M330 with 2.13GHZ clock speed, it was clear this laptop wasn't winning any awards. That being said, a deepdive of DIY youtube encouraged me to take a deeper look inside this laptop and find anything that could still be useful. Most I've found no use for like the motherboard, cpu and ram, others like the HDD I found were still healthy, so I used it in my Home server setup as extra storage (it actually was what started my homelabbing hobby). However the display may of been old, but it was still massive, its 15.6" size still stood up next to my current monitors and I thought it would be interesting to turn it into an extra monitor. 

The monitor was a 15.6" CCFL-backlit TN LCD at 1366×768 resolution. TN's have a noticable weakness, viewing angle can washout the color and brightness. I can still justify it as a PC monitor since it'll be static so as long as I fix it in a good position it should be fine. If I was designing a GOOD monitor I would almost certainly pick another screen, but its important to remember I want a relatively cheap project to work on, and recycling an old display is better for the enviroment than ordering a new monitor. I'm doing this mostly to practice 3D printing a case, since I haven't printed in a while and I've never been an expert. I also wanted to learn Autodesk Fusion since it an industry standard and its good practice for my indiviual project next year.

To hold the monitor up I planned to attach it to my monitor arm, that way no spring and weight issues would occur with the spare stands I had.

Parts & Materials:
All panels need a driverboard to be connected to a computer, the HDMI and Display port on your monitors are attached to a driver board. That board has 2 other parts. The inverter, which converts the DC power to high voltage AC that runs in the panel, creating the image. The other part is the buttons, used to control the monitor with a 5 buttons normally including a menu, select and power. The buttons are connected to the driver board, which acts as the "base". The panel directly connects to the driver board, and the inverter sits between the driverboard and another connection on the panel.

Other materials include the material used to 3D print. This project was only able to be done thanks to the university of Southamptons lab and technicians who very kindly helped me with printing and let me discuss this project with them.

Design & CAD:
The design is split into 2, the base that houses the panel, and on its back holds the display board, buttons and inverter, and the cover which hides the pannel by covering it which also encloses the panel, stopping it from falling out. In fusion, I used the hybrid design as it let me import and edit parts during development, a feature I found helpful since the assembly only let me import components. I designed simple versions of the parts I'll need to attach, and built around them. I imported a model for the monitor bracket, and had drawn a rough design for how I wanted the parts placed. I also left space for a possible raspberry pi attachment that let me mount a pi on the back, letting me test and debug any RPI.

Build Log:

Results / Final Thoughts:
