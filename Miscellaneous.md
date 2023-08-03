## Calibration
The coordinates of the seven destinations in the Cage can be adjusted by changing the coordinates in the `get_instruction_location` function in `game.py`. To streamline the process, you can run the `calibrate.py` to launch a GUI that would display you the coordinates of the drone (currently setup for `GREG` but can be adjusted in line 11) as it moves in the Cage. That way, you can place the drone over your new destinations and easily see the coordinates of the destinations. 

## Keyboard UI
Launching `keyboard_UI.py` displays a GUI that allows you to control the drone by pressing on four buttons (forward, backward, left, right) WASD-style (hence the name keyboard UI). 