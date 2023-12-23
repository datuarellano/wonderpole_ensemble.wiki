## Requirements
1. A computer
2. Arduino IDE software* 
3. Wonderpole source code
4. Assembled Wonderpole circuit board
5. USB cable

> *Advanced users may use whatever IDE or code editor they have, such as VSCode. I highly recommend the PlatformIO extension or Arduino extension. 

## Instructions
### Grab the latest Arduino IDE software 
1. Go to https://www.arduino.cc/en/software
2. Download and install the right package for your operating system
### Grab the Wonderpole source code
1. Go to https://github.com/datuarellano/wonderpole_ensemble
2. Click on the green button labelled "CODE" 
	1. Basic user: Download the ZIP package. 
	2. Advanced user: pull the git repo

![Download code](img/download-code.png)	

3. Unzip the package on your computer
4. Transfer the folder into "Documents/Arduino"
5. Rename the folder to "wonderpole_ensemble". *In Arduino land, the folder and the main sketch (.ino file) must share the same name.*

### Open the Wonderpole sketch 
1. Launch the Arduino IDE app.
2. Open the Sketchbook panel from the sidebar on the left (the one with the folder icon).
3. Double click on "wonderpole_ensemble" to open the project. 

### Install dependencies
1. Some libraries need to be installed in the IDE. Go to the sidebar and open the Library Manager panel (the one with the books icon). Search for, and install the following libraries:
	1. **Mozzi** by Tim Barrasss
	2. **Bounce2** by Thomas O Fredericks

![Install libraries](img/install-libs.png)	

### Upload the code
1. Connect the Wonderpole's Arduino Nano to your computer via a USB cable.
2. Select the right port and board from the "Select Board" menu

![Select board](img/select-board1.png)
![Select board](img/select-board2.png)

3. Click UPLOAD button (round green button with right facing arrow)

![Upload code](img/upload-code.png)

### Do a simple test
Even without hooking up to a pair of speakers or headphones, we know that the code has been uploaded successfully when you observe the following:
1. Two of the Arduino's onboard LEDs will be lit.
2. The accelerometer module's green LED is on.
3. The tactile button's LED will be on.
4. When you press the tactile button, the other LED bulb next to the accelerometer module will light up.

Check if all potentiometers and switches are functioning. Refer to the instructional video for the expected functionality and default sounds.

---

Watch the [instructional video on Youtube](https://youtu.be/qaJtPftjJcc?si=Vhmsvd2NGTaTXLjp).

[![Wonderpole Build Guide Video Part B on Youtube](img/thumb_2.png)](https://youtu.be/qaJtPftjJcc?si=Vhmsvd2NGTaTXLjp)