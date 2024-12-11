# Tests

https://github.com/user-attachments/assets/b3d0ef01-f8f5-418b-b08c-ec6c6c4ae1c1

https://github.com/user-attachments/assets/0bc1101b-383e-4a11-aef5-8923d0c4173e

## Materials Used 📋
- ESP32CAM
- 9gServos
- Perfboard
- Connector pins
- Multicolor wires
- Bit of elbow grease

## Budget 💶
|Item|Price|
|---|---|
|Breadboard double faced 90x70 mm|2.15€|
|ESP32-CAM|12€|
|9g Servomotors|1.87€/unit|
|Wires |Repurposed from old cables|
|450 mF Condenser|Repurposed from old boards|
|PLA used | 6.11 €|
|TOTAL:| 27.74 € |

## Software Instructions 📃

To use this project you need to follow the next instructions

1. Install the [Arduino IDE](https://www.arduino.cc/en/software).
2. Download the necessary libraries.

* [AsyncTCP](https://github.com/dvarrel/AsyncTCP) by dvarrel
* [ESP Async WebServer](https://github.com/mathieucarbou/ESPAsyncWebServer) by Me-No-Dev
* [ESP32Servo](https://madhephaestus.github.io/ESP32Servo/annotated.html) by Kevin Harrington, John K. Bennet
* [EspSoftwareSerial](https://github.com/plerup/espsoftwareserial/) by Dirk Kaar, Peter Lerup
* [OttoDIYLib](https://github.com/OttoDIY/OttoDIYLib) by Otto DIY, Camilo Parra Palacio

3. Select one of the available source codes that are found inside the src folder:
* src: includes the movement using the Otto library
* mov_a_mano: includes the movement done by hand. You may need to change the calibration parameters.

4. Plug the ESP32 with a flasher board
5. Select the ESP32 board inside the Arduino IDE
6. Flash the selected code
7. In your computer or smartphone select the WebWay WiFi and input the password (by default is 123456789)
8. In your browser go to 192.168.1.1
9. Enjoy


## Future Posible Upgrades ⏫

* Use a more compact battery that fits into the robot.
* Use two separate current inputs for ESP and servos.
* Order the PCB instead of making it by hand.
* Edit the shell to lower the inertia when moving.
* Fusion of the "belt" and the main body.
* Add the arm's servos