# Uploading the source code

1. Download and install the latest Arduino IDE software 
	1. Go to https://www.arduino.cc/en/software
	2. Download and install the right package for your operating system
2. Download the Wonderpole source code
	1. Go to https://github.com/datuarellano/wonderpole_ensemble
	2. Click on the green button labelled "CODE" 
		1. Basic user: Download the ZIP package. 
		2. Advanced user: pull the git repo
3. Unzip the package on your computer
4. Double-click on the file named *wonderpole_ensemble.ino* to open it in the Arduino IDE app. The app will show you a message, telling you that the file needs to be inside a folder of the same name. Click OK to proceed. 
5. Install dependencies
	1. Some files need to be added one by one. Go to Sketch > Add File.. and add these files found inside the same folder as the main .ino file:
		1. accelerometer_advanced_setup.h
		2. accelerometer.h
		3. controls.h
		4. ribbon.h
		5. setup.h
	2. Some libraries need to be installed in the IDE. Go to the sidebar and open the Library Manager panel (the one with the books icon). Search for, and install the following libraries:
		1. **Mozzi** by Tim Barrasss
		2. **Bounce2** by Thomas O Fredericks
6. Upload the code
	1. Select the right port and board from the "Select Board" menu
	2. Click UPLOAD button (round green button with right facing arrow)