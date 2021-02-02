# Drone Control Commands

The bot uses the command "!D control" to tell the bot to send the command to the tello(s) e.g "!D takeoff" will send the message takeoff to the drone to use any of the drone control commands you must have the CurrentBotFlyerRole

The drone controls are the same as the Tello SDK as that's what both existing users and the drone understand so why change it.

## Control Commands
command = puts the drone into SDK Mode <br>
takeoff = Auto Take-off <br>
land = Auto Land <br>
emergency = Stops all motors immediately <br>
up x = Moves up by x <br>
down x = Moves down by x <br>
left x = Moves drone left by x <br>
right x = Moves drone right by x <br>
forward x = Moves drone forwards by x <br>
back x = Moves drone backwards by x <br>
cw x = Rotates the drone clockwise by x degrees <br>
ccw x = Rotates the drone 1§counterclockwise by x degrees <br>
flip x = flips the drone in direction x <br>
go x y z speed = Tello fly to x y z in speed (cm/s) x: 20-500 y: 20-500 z: 20-500 speed: 10-100 <br>
curve x1 y1 z1 x2 y2 z2 speed = Tello fly a curve defined by the current and two given coordinates with speed (cm/s) If the arc radius is not within the range of 0.5-10 meters, its responses false x1, x2: 20-500 y1, y2: 20-500 z1, z2: 20-500 speed: 10-60 x/y/z cannot be between -20 – 20 at the same time.


## Set Commands
speed x = set speed to x cm/s x: 10-100<br>
rc a b c d = Send RC control via four channels. a: left/right (-100~100) b: forward/backward (-100~100) c: up/down (-100~100) d: yaw (-100~100) <br>
wifi ssid pass = Set Wi-Fi with SSID password <br>


## Read Commands
battery? = Displays The Current Battery Levels <br>
height? = Displays Current Height Of The Tello <br>
speed? = Displays Current Speed Setting <br>
time? = Displays Current Flight Time <br>
temp? = Displays the temperature (℃) <br>
attitude? = get IMU attitude data <br>
baro? = get barometer value (m) <br>
acceleration? = get IMU angular acceleration data (0.001g) <br>
tof? = get distance value from TOF (cm）<br>
wifi? = Displays the Wi-Fi SNR <br>
