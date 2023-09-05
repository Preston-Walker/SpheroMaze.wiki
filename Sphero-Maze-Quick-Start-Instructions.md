# Sphero Maze Setup Instructions
## Step 0: Charge the Spheros
The Spheros take a fairly long time to charge, you will want to begin charging them at least an hour before you plan to run the maze. I recommend charging them overnight before the demonstration to ensure they begin the day with a full charge. 

The Spheros must be charged in their original shells, the shells we printed are too thick for them to charge through.
![spheros_charging](https://github.com/Preston-Walker/SpheroMaze/assets/99163918/64bbf08b-cab6-4230-a82e-11478dc052f9)


## Step 1: Set up
### Construct the PVC camera mount. 
Make sure the blue on the PVC is on the same side as the blue tape on the maze. Also point the blue tape on the webcam in the same direction. The screw on top of the camera fixture can be tightened to prevent the camera from moving.
![camera_mount](https://github.com/Preston-Walker/SpheroMaze/assets/99163918/40172860-2ea9-471b-8f46-224f6a8caad6)
### Place the Walls, Sphero and Endpoint in the Maze
Make sure the endpoint square (this can be on either the red or orange side), the blue Sphero ball, and the yellow maze walls are placed in the maze. All of these can be adjusted after the program is running, but they need to be in the box from the start to set the camera filters.
### Log in to the demo computer
An environment to run the program is configured for the computer tagged with EE10945. You should find a login screen for a Sphero_Maze account. The password is "sphero_maze". If the account doesn't show up, you can find it by selecting "other user" and typing "CB416-EE10945\Sphero_Maze" for the username, still using "sphero_maze" for the password.
![sphero_login](https://github.com/Preston-Walker/SpheroMaze/assets/99163918/ae368ea9-82f4-414f-a29e-4b3e4222aee5)

### Connect the webcam
Plug the USB cord from the webcam into the demo computer that you will be using to run the maze. A USB extender is stored with the maze and can be used to help the cord reach the computer better.

## Step 2: Configure the Program
### Launch the Program
Open VS Code on the demo computer stored with the maze. Open the Sphero Maze folder and select the maze_main.py file (C:\Users\Sphero_Maze\Documents\SpheroMaze-master\maze_main.py). Click on the arrow in the top right corner to run the python file. This should automatically activate a python environment stored in the venv folder found in the SpheroMaze-master directory.

Once the GUI is opened, any additional windows that are opened can be closed by clicking on the button used to open the window. (e.g. close the Maze Walls window by clicking the Maze Walls button again)

### Test the Camera
Test the camera by selecting the live feed button. If you see the maze, everything is good, and you can close the window by clicking the Live Feed button again. If it shows a live feed from the built in webcam (it shows your face) or the program crashes, you need to select a different camera. To change the camera, select the camera_main.py file, scroll to line 24, and set CAMERA_NUMBER to 0, 1, or 2. Typically I find that 0 is correct, but it has been other numbers before. Once the camera is changed, relaunch the maze_main.py file. 

### Set Maze corners
In order for the program to know the bounds of the maze you need to select the 4 corners. To do so, click on the Corners button. Next select the outside edge of each of the corners of the maze. The window should automatically close when you are finished.
![corners](https://github.com/Preston-Walker/SpheroMaze/assets/99163918/72d9dd27-f9f2-4a32-bf5f-e78ba5b2b4eb)

### Set Camera Filters
Next, the program needs to be adjusted to detect the walls, endpoint, and ball. All of these are color-based detection using a Hue, Saturation, Value scale. The filters appear in the order of Walls -> Endpoint -> Ball. For each filter, adjust the slider until the desired object(s) are white while everything else is black, then press the space bar to move to the next filter. If you are struggling with the HSV scale, more information can be found [here](https://github.com/Preston-Walker/SpheroMaze/wiki/HSV-Filter-Guide).

Once the filters are set, the Maze Walls and Sphero Position buttons can be used to verify that everything is working. 
![walls](https://github.com/Preston-Walker/SpheroMaze/assets/99163918/540cd7c3-79ff-4fce-97f7-5361454f85ab)

### Connect the Sphero
First select a Sphero and note the label on the bottom. It will be labeled WPW or GWR. To power on the Sphero, remove it from the charger and the half-shell that it charges in, put it in the blue shell and knock on the shell twice. Lights should turn on to indicate that the Sphero is on. Next you should open Bluetooth settings on the computer and pair the Sphero (or just ensure that it is still paired from last time). Once paired, click on the button just above Orientation and select the option that matches the Sphero you just paired (Sphero-WPW or Sphero-GWR). You should then be able to connect it by clicking the Connect button.
![balls](https://github.com/Preston-Walker/SpheroMaze/assets/99163918/03faae64-19c4-4623-a359-4318e892e866)
![GWR](https://github.com/Preston-Walker/SpheroMaze/assets/99163918/f4763039-f05c-4e71-af6e-aefb817c4e4d)


### Orient the Sphero
This should be the final step to getting everything set up. Remove the top half of the blue Sphero shell and click the Orientation button on the GUI.  When you do so, one light should turn on. Spin the Sphero so that that one light points at the wall with the yellow tape. Once this is done, screw the top half onto the Sphero again.
![Orientation](https://github.com/Preston-Walker/SpheroMaze/assets/99163918/b1b4dc4e-b681-4a66-8787-06542e3c0d19)
![yellow_tape](https://github.com/Preston-Walker/SpheroMaze/assets/99163918/3ec73846-2d09-4de6-a1c2-9938412c60ac)

## Step 3: Run the Maze
Run the maze by pressing the Start button on the GUI. If the ball doesn't begin to move within a couple of seconds, press Stop and then Start again. After the ball solves the maze, you can press stop, move the endpoint, walls, and/or the Sphero, and then start the maze again. So long as the camera doesn't move and the lighting conditions don't change, no settings should need to be changed. 

When the first Sphero runs out of battery, put it back on the charger, connect the second Sphero, and start the maze again. If the Sphero begins to struggle to solve the maze after doing well for a while, low battery is likely the issue.