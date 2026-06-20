# Autonomous Obstacle-Avoiding Robot Car

## Overview

This Arduino project controls an autonomous robot car that uses an ultrasonic distance sensor and a servo motor to detect and avoid obstacles. The robot continuously moves forward until it detects an object within a specified distance. When an obstacle is encountered, the robot reverses, scans both sides, and turns toward the direction with more open space.

## Features

* Autonomous forward movement
* Obstacle detection using an ultrasonic sensor
* Servo-mounted sensor scanning
* Automatic obstacle avoidance
* Directional decision-making based on available space
* Serial monitor debugging output

## Hardware Requirements

* Arduino Uno (or compatible board)
* TB6612FNG or compatible motor driver
* 2 DC motors with wheels
* Ultrasonic sensor (HC-SR04)
* Servo motor (SG90 or similar)
* Robot chassis
* Battery pack
* Jumper wires

## Pin Configuration

| Component             | Arduino Pin |
| --------------------- | ----------- |
| Motor Driver STBY     | 3           |
| Right Motor PWM       | 5           |
| Left Motor PWM        | 6           |
| Right Motor Direction | 7           |
| Left Motor Direction  | 8           |
| Ultrasonic Trigger    | 13          |
| Ultrasonic Echo       | 12          |
| Servo Signal          | 2           |

## Constants

| Constant      | Value | Description                  |
| ------------- | ----- | ---------------------------- |
| SPEED         | 100   | Motor speed (0-255)          |
| TURN_SPEED    | 100   | Turning speed                |
| WALL_DISTANCE | 20 cm | Obstacle detection threshold |

## How It Works

### 1. Forward Movement

The robot continuously measures the distance directly in front of it.

```cpp
if (frontDistance > WALL_DISTANCE || frontDistance == 0)
```

If the path is clear, the robot moves forward.

### 2. Obstacle Detection

When an object is detected within 20 cm:

1. Robot stops
2. Robot backs up briefly
3. Servo scans left and right
4. Distances are compared
5. Robot turns toward the side with more space

### 3. Direction Selection

```cpp
if (leftDistance > rightDistance)
```

The robot turns left if the left side has more open space.

```cpp
else if (rightDistance > leftDistance)
```

The robot turns right if the right side has more open space.

### 4. Distance Measurement

The HC-SR04 ultrasonic sensor calculates distance using sound wave travel time:

```cpp
distance = duration * 0.034 / 2;
```

Where:

* `duration` = echo pulse time in microseconds
* `0.034` = speed of sound in cm/µs
* Division by 2 accounts for the round trip of the sound wave

## Main Functions

### `moveForward()`

Drives both motors forward.

### `moveBackward()`

Drives both motors backward.

### `turnLeft()`

Rotates the robot left by reversing the left motor and advancing the right motor.

### `turnRight()`

Rotates the robot right by reversing the right motor and advancing the left motor.

### `stopCar()`

Stops both motors.

### `lookLeft()`

Rotates the servo to 165° and measures distance.

### `lookRight()`

Rotates the servo to 15° and measures distance.

### `getDistance()`

Measures distance using the ultrasonic sensor and returns the value in centimeters.

### `avoidWall()`

Complete obstacle avoidance routine:

1. Stop
2. Reverse
3. Scan left
4. Scan right
5. Compare distances
6. Turn toward the clearer path

## Serial Monitor Output

The program outputs debugging information at 9600 baud:

```text
Left Distance: 45
Right Distance: 20
Move right motor
Move left motor
```

Open the Arduino Serial Monitor to observe sensor readings and robot decisions.

## Installation

1. Install the Arduino IDE.
2. Install the Servo library (included with most Arduino IDE installations).
3. Connect the hardware according to the pin configuration table.
4. Upload the sketch to the Arduino board.
5. Power the robot.
6. Place the robot in an open area and observe its navigation behavior.

## Possible Improvements

* Use non-blocking code with `millis()` instead of `delay()`
* Add smoother turning based on measured distances
* Implement wall-following behavior
* Add multiple ultrasonic sensors
* Introduce variable motor speeds
* Store and analyze obstacle history for smarter navigation
* Add Bluetooth or Wi-Fi remote monitoring

## Troubleshooting

### Robot Does Not Move

* Verify motor driver wiring.
* Check battery voltage.
* Ensure STBY pin is set HIGH.

### Distance Always Reads 0

* Verify HC-SR04 connections.
* Check trigger and echo pins.
* Confirm the sensor is receiving power.

### Robot Turns Incorrectly

* Verify motor polarity.
* Swap motor connections if left/right movement is reversed.

### Servo Does Not Rotate

* Check servo power supply.
* Verify signal wire is connected to pin 2.
* Ensure the Servo library is installed.

## Author

Autonomous obstacle-avoiding robot car project developed using Arduino, ultrasonic sensing, and servo-based environmental scanning.
