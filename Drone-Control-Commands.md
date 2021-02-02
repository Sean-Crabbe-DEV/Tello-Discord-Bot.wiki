The bot uses the command "!D control" to tell the bot to send the command to the tello(s) e.g "!D takeoff" will send the message takeoff to the drone


command = puts the drone into SDK Mode 

takeoff = Auto Take-off 

land = Auto Land 

emergency = Stops all motors immediately 

up x = Moves up by x 

down x = Moves down by x 

left x = Moves drone left by x 

right x = Moves drone right by x 

forward x = Moves drone forwards by x 

back x = Moves drone backwards by x 

cw x = Rotates the drone clockwise by x degrees

ccw x = Rotates the drone 1§counterclockwise by x degrees

flip x = flips the drone in direction x

go x y z speed = Tello fly to x y z in speed (cm/s) x: 20-500 y: 20-500 z: 20-500 speed: 10-100

curve x1 y1 z1 x2 y2 z2 speed = Tello fly a curve defined by the current and two given coordinates with speed (cm/s) If the arc radius is not within the range of 0.5-10 meters, its responses false x1, x2: 20-500 y1, y2: 20-500 z1, z2: 20-500 speed: 10-60 x/y/z cannot be between -20 – 20 at the same time.


## Set Commands

speed x = set speed to x cm/s x: 10-100

rc a b c d = Send RC control via four channels. a: left/right (-100~100) b: forward/backward (-100~100) c: up/down (-100~100) d: yaw (-100~100)

wifi ssid pass = Set Wi-Fi with SSID password


## Read Commands

battery? = Displays The Current Battery Levels 

height? = Displays Current Height Of The Tello 

speed? = Displays Current Speed Setting 

time? = Displays Current Flight Time

temp? = Displays the temperature (℃)

attitude? = get IMU attitude data

baro? = get barometer value (m)

acceleration? = get IMU angular acceleration data (0.001g)

tof? = get distance value from TOF (cm）

wifi? = Displays the Wi-Fi SNR
