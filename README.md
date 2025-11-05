SerBOT – Autonomous Firefighter Robot (Arduino)

This Arduino sketch controls a fire-detecting & extinguishing robot built using:

L298N Motor Driver

2 DC Motors (Left & Right)

3 IR Flame/Fire Sensors (Left / Front / Right)

Servo Motor (spray nozzle direction)

Water Pump (extinguisher)

The robot continuously scans for fire using 3 IR flame sensors and reacts automatically by moving toward the fire and spraying water using a pump. The servo sweeps left–right to aim at the flame.

Hardware Pin Mapping
Component	Pin
Motor Driver – Enable A	D10
Motor 1 (Right) in1 / in2	D9 / D8
Motor 2 (Left) in3 / in4	D7 / D6
Motor Driver – Enable B	D5
IR Right Sensor	A0
IR Front Sensor	A1
IR Left Sensor	A2
Servo	A4
Pump	A5
Logic Summary
Sensor Condition	Action
Fire on Right (s1 < 250)	Stop → Spray → Servo sweep toward right
Fire at Front (s2 < 350)	Stop → Spray → Full servo scan
Fire on Left (s3 < 250)	Stop → Spray → Servo sweep toward left
Weak signal on Right zone	Reverse → Turn Right
Weak signal on Front zone	Move Forward
Weak signal on Left zone	Reverse → Turn Left
No Fire	Stop & Pump OFF
Key Functions
Function	Description
servoPulse()	Converts angle to microsecond PWM & moves servo
forword()	Move both motors forward
backword()	Move both motors backward
turnRight()	Rotate robot right
turnLeft()	Rotate robot left
Stop()	Stop all motors
Adjustable Parameters

At the top of the code:

int Speed = 160; // 0–255 motor PWM speed


You can increase/decrease this value to change motor speed.

Serial Debugging

The code outputs sensor values on Serial Monitor @ 9600 baud, which helps in tuning threshold values.
