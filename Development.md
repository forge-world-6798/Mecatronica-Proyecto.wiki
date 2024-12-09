[titulo/nombre pryecto aun a decidir]

<p align="center">
  <img src="https://github.com/forge-world-6798/Mecatronica-Proyecto/blob/main/media/images/dread_final_photo.jpg" width="50%">
</p>

## Hardware design 🔨
### Materials Used 📋
- ESP32CAM
- 9gServos
- Perfboard
- Connector pins
- Multicolor wires
- Bit of elbow grease

### Building a prototype
#### 3D Printing

To start working on the project we first printed the standard version of the otto ninja.
It took two prints, one for the body and one for the wheels. We recommend printing without supports and with default infill.

![image](https://github.com/user-attachments/assets/453ee1d9-863e-4b07-a6a6-a234f336afe7)
#### Assembly

To build the project we just follow the instructions of the [otto project](https://github.com/OttoDIY/OttoNinja) as they are concise and well laid out. 

![image](https://github.com/user-attachments/assets/6e4bf0d3-2aa6-4c9a-9a9b-846fa97c27b8)

#### Building a PCB

To more power the ESP board and to connect all the components easily we decided to build our own PCB, this was however a lengthier process than originally expected.

Our first plan to power the board was to use a 9V battery and a circuit like this to drop down the voltage to 5V. But testing on a breadboard proved that the amperage was not enough to power the board, much less to power the board and motors as originally planned.

![image](https://github.com/user-attachments/assets/af628208-eb63-4590-be19-aa3839cf5dd8)


Seeing this, we pivoted to using a portable phone battery, which already has the required voltage and simplifies the wiring. This is the perfboard we made after this change.

![image](https://github.com/user-attachments/assets/3d0c0503-8389-4f25-8608-20fff5399d45)

### [escribir titulo que pegue más]
#### Designing 📐
In order of achieving the objective of covering the body and the electronics and making the robot resemble the original idea, we designed a simple cover piece with the shape of a dreadnought's main body. This decision posed a problem, as we didn't now how much space we had to save inside of the head for all the electronics we wanted to fit in, so we designed a tight belt to go around the otto's body in order to hold the dreadnought head.

For the design of this two parts the software used were [*Blender*](https://www.blender.org/) in the start, because is the tool we are more familiar with and it give us the possibility of creating the body in a more artistic way, and then the parts were modified in [*FreeCad*](https://www.freecad.org/index.php?lang=es_ES) to empty the solid body and make the holes for the camera and battery wire.

<p align="center">
  <img src="https://github.com/user-attachments/assets/d4b77ed6-5356-44fa-8e73-838688c62857" alt="Blender file" width="41.5%">
  <img src="https://github.com/user-attachments/assets/a06773c2-8996-4e42-84a5-585e84752e53" alt="FreeCad" width="45%">
</p>


> To change a file from *.Stl* to a FreeCad file we used this tutorial: [Stl2FreeCad](https://foro.bilbaomakers.org/viewtopic.php?t=87#:~:text=Ocultamos%20el%20objeto%20original%20importado,podremos%20hacer%20cosas%20en%20Freecad)

We also used Freecad to make the blueprints of the parts using the tool TechDraw.

<p align="center">
  <img src="https://github.com/user-attachments/assets/cf08ab7c-1e99-437a-bb5d-c2daa399c594" alt="part 1" width="45%">
  <img src="https://github.com/user-attachments/assets/3f618f7a-5660-4565-a5ee-b72d4cce3773" alt="part 2" width="45%">
</p>

#### 3D Printing

After finish the new designs for the body we once again printed them with the same parameters.

![image](https://github.com/user-attachments/assets/1b7c834c-75d2-4d1f-9663-432d37c3fdb7)


But this was too long a wait, so we started to play with the slicer settings. After raising the printing temperature and speeding up the motors, we dropped down the printing time, while maintaining a certain level of confidence that it would print correctly.

![image](https://github.com/user-attachments/assets/3e28d804-5cf9-4526-877e-adb15b127afa)
![image](https://github.com/user-attachments/assets/a6f12d67-3665-4640-a11d-67e8fbe64d8f)


#### Painting 🎨

This step is optional, but to more closely resemble the original inspiration for the project we used an airbrush and a couple miniature painting techniques to give a coat of paint to the boring plastic.

First we decided on a color scheme, and since we had a can of black primer on hand we went with the black templars. Their color scheme is convenient and hides printing imperfections. These were our references.

![image](https://github.com/user-attachments/assets/0998ecd8-c590-4e57-b9f3-bd397b913355)
![image](https://github.com/user-attachments/assets/f28ca98c-c5d8-41a9-a5c9-098ec289c7ed)

After priming black, we printed some stencils to add the details of the templar's cross, and painted parts in white and metallic.

![image](https://github.com/user-attachments/assets/9dbd1e80-04b6-43f6-889d-4f424ea21ca7)
![image](https://github.com/user-attachments/assets/253418ce-388c-4aa1-bff6-373cc6e119a9)
![image](https://github.com/user-attachments/assets/d21c2b87-f927-4c8a-a510-6a76ebb5d773)

With all the painting done we moved to the weathering with a drybrush of metallic paint; and adding the purity seals (the prayer papers waxed and wax stamps that are on the reference pictures).

![image](https://github.com/user-attachments/assets/566771a8-b11e-4e98-9568-a1bb5ace691e)

To make these we used painters tape as weathered paper and red dyed hot glue as the wax.

![image](https://github.com/user-attachments/assets/d4783e57-c1ec-4656-a060-462bee0e4261)
![image](https://github.com/user-attachments/assets/2b574c6a-88ac-46fb-8c0c-3fa597583b5e)

#### Upgrading the PCB 🆕

Still, sometimes the servos would give out and not move enough, so a small change was made to the board to add a condenser, to hopefully fix the drops in voltage that would stall the motors.

![image](https://github.com/user-attachments/assets/39130138-c4c4-4d41-b352-e2da839726f8)

This seemed to work, so we moved on from the first prototype board to our final board. This time using a double sided perfboard and a better division of space, we managed to cram the same components into a smaller form factor, allowing us more freedom in the design.

![image](https://github.com/user-attachments/assets/2fed2ae9-296f-4933-ba69-d93f7a80a442)

But, this new board was made using the first one as reference and then when we tested it with the body we designed the cam from the ESP32 was not aligned with the hole because the orientation of the board was upside down. For this reason we decided to make a new one. This third board has a more clean wiring and the space used is reduced again.

<p align="center">
  <img src="https://github.com/user-attachments/assets/8364e3b2-3325-41d1-abd2-e224863beda4" alt="front_board" width="43%">
  <img src="https://github.com/user-attachments/assets/67aa9bf7-04b6-4f66-b0c5-194bb88563d7" alt="back_board" width="40%">
</p>

## Software development 💻

Our objective was to control the robot remotely and not with a controller attached that is why we bought the ESP32 board.

### Arduino libraries needed

* [AsyncTCP](https://github.com/dvarrel/AsyncTCP) by dvarrel
* [ESP Async WebServer](https://github.com/mathieucarbou/ESPAsyncWebServer) by Me-No-Dev
* [ESP32Servo](https://madhephaestus.github.io/ESP32Servo/annotated.html) by Kevin Harrington, John K. Bennet
* [EspSoftwareSerial](https://github.com/plerup/espsoftwareserial/) by Dirk Kaar, Peter Lerup
* [OttoDIYLib](https://github.com/OttoDIY/OttoDIYLib) by Otto DIY, Camilo Parra Palacio

### Connectivity

With that in mind we arrive at our first decision: use Bluetooth or Wifi. If we use Bluetooth we can attach a Bluetooth controller and call it a day, but that way it is really difficult to work with the camera. So in reality we only had one choice from the start, to use WiFi.

Now going with the WiFi router we have to decide again between 2 possible options: connect to an existing WiFi or create an access point in the ESP32. Both options are valid, but the first one comes with a big drawback for us, and that is the necessity to flash the ESP32 whenever we switch places and also that we cannot connect to the university wifi without a lot of hassle.

With all of this sorted out we can continue to program knowing that we are gonna use WiFi in AP mode.

We just set up the AP in the ESP32 as follows:

```c
const char* ssid = "WebWay";
const char* password = "123456789";

// Here we set the Ip
IPAddress Ip(192, 168, 1, 1);
IPAddress NMask(255, 255, 255, 0);

// Create AsyncWebServer object on port 80
AsyncWebServer server(80);
```

And start it with the next lines:

```c
  // Connect to Wi-Fi
  WiFi.mode(WIFI_AP);
  WiFi.softAP(ssid, password);
  delay(100);
  WiFi.softAPConfig(Ip, Ip, NMask);

  // Print ESP32 Local IP Address
  Serial.print("IP Address: http://");
  Serial.println(WiFi.softAPIP());
```

### Control it from a Webpage

Now we know how to connect to the ESP32 from a computer or phone without using a cable, but nothing happens when we do it.

In order to display something we will need to use HTML and CSS to create the basic frontend and then JavaScript to send data to the ESP32 and to increase that basic functionality.

Thankfully there are multiple examples of how to control a motor from a Webpage

https://github.com/user-attachments/assets/b1621941-aa81-4c43-8f83-219d9f069345

or how to display the camera image

https://github.com/user-attachments/assets/48e434fb-e230-4338-b33f-4431d74165c7


https://github.com/user-attachments/assets/d51ccb0b-44f9-45da-901a-9fb3f16280f0


https://github.com/user-attachments/assets/84d4d4da-06e3-404f-86a3-ffc478980226


https://github.com/user-attachments/assets/13dba466-342e-444c-b3c0-d91ffa85172c

After trying multiple examples we reached the conclussion that none of them were what we were looking for, ones because they were not expandable at all and others because of the sheer amount of lines of code required (more than 3.000). So we just took some ideas from here and there, like the ability to rotate the image in the Webpage and not in the ESP32.

Looking for something simple and asynchronous we found that Asynchronous Websockets was what we wanted, because they can be implemented in just a couple of lines of code and is "infinitely" expandable and also can be connected to the frontend just as simple.

Now with the ability to send data from the ESP32 to the Webpage we can start to try to display an image.

#### The camera nightmare

As the title says this was not fun. Using the example code worked perfectly but it was really complicated and long, and as we did not need to focus a lot on the software part we decided to not use that approach, because with it we would have been limited to only show the camera or spend weeks trying to paint stuff on top.

Then the next approach was to use image, this may not be the best approach but it works as demonstrated in Unibotics.

Now the pipeline was as follows:

Frontend request photo -> Backend websocket recieves (Take photo) -> Takes photo and convertd it to base64 -> Sends the photo to the Frontend -> Frontend decodes it and sets it as the background -> Repeat every 100 ms

WE COULD ADD A DIAGRAM HERE

One issue that you may have thought off is that "can the ESP32 send HD image at 10 FPS?". And the answer is no, not even close. Using the example code it is capable of doing it but with the images approach it cannot.

The solution, reduce the quality of the image to 352 x 288. This solves most of the problems, but if the WiFi connection fails a bit the frontend image can flicker because of images being corrupt. This can be seen in the videos below.

https://github.com/user-attachments/assets/8c226172-a91c-4de7-b8b0-7e45f367509d

https://github.com/user-attachments/assets/eeedd380-ccc4-40c1-a379-981f4d5a151c

#### Building the Webpage 

I will not enter into much detail in this section because most of the stuff is basic html and CSS, but to do a recap here are the most important parts:

* The camera image is the background and a JS script updates it every 0.1 seconds
* On top of the image there is custom made svg that tries to simulate a camera visor. This svg can change from white to black with a button.

<p align="center">
  <img src="https://github.com/forge-world-6798/Mecatronica-Proyecto/blob/main/svg/camera_overlay_black.svg" />
</p>

<p align="center">
  <img src="https://github.com/forge-world-6798/Mecatronica-Proyecto/blob/main/svg/camera_overlay_white.svg" />
</p>

* A theme switcher button. Changes all black components to white and the opposite. It is also custom made.

<p align="center">
  <img src="https://github.com/forge-world-6798/Mecatronica-Proyecto/blob/main/svg/theme.svg" />
</p>

<p align="center">
  <img src="https://github.com/forge-world-6798/Mecatronica-Proyecto/blob/main/svg/theme_white.svg" />
</p>

* A rotate image button that rotates the image 180 degrees. It is also custom made.

<p align="center">
  <img src="https://github.com/forge-world-6798/Mecatronica-Proyecto/blob/main/svg/arrrow.svg" />
</p>

<p align="center">
  <img src="https://github.com/forge-world-6798/Mecatronica-Proyecto/blob/main/svg/arrrow_white.svg" />
</p>

* A clock. It tells time.
* Action buttons that control what the robot does. They comunícate with the ESP32.

The Webpage may not render perfectly because of your screen size or even browser, id you want to fix this then change the CSS values to your own liking.

### Controlling the robot

With everything else done we reach the end of our destination and the only thing missing is to move the robot.

First we need to define the actions that the robot will be capable of doing and in our cade we went with the basics:

1. STOP: Stops the robot
2. FWD: goes forward
3. BWD: goes backwards
4. ROT CLK: rotates clockwise 
5. ROT ICLK: rotates counterclockwise

With this we create the actions buttons in the frontend and in the backend we tell the websocket to listen to that actions

* Structure of a button in html

```html
    <div
      id="bt5"
      class="button"
      onclick="document.getElementById('bt5').classList.toggle('selected');
      document.getElementById('bt1').classList.remove('selected');
      document.getElementById('bt2').classList.remove('selected');
      document.getElementById('bt3').classList.remove('selected');
      document.getElementById('bt4').classList.remove('selected');
      var xhr = new XMLHttpRequest();xhr.open('POST', '/my_action', true);xhr.send();"
    >
      <div class="text">
        MY_ACTION
      </div>
    </div>
```

* Backend code to receive that action

```c
void my_action(AsyncWebServerRequest *request) {
  Serial.println("My Action");
  do_action = MY_ACTION;
}

server.on("/my_action", HTTP_POST, my_action);
```

The last part will be to execute the requested action in a loop until the user changes it and what better way to do it than using a switch case in our main loop.

### Moving the Robot

The first approach at moving it was using the Otto library as this robot is similar in shape to that one, and after calibrating the motors manually it "worked". It was not the best movement but at the very least it was finally moving. The code can be found ADD LINK HERE.

https://github.com/user-attachments/assets/5a7f1507-39f3-46e1-b10d-4e083d7ae4e3

Uploading videosTesting6.mp4…

But we wanted to move a little bit more fluidly so our next objective was to make the robot move as the one it is based on, the Otto Ninja.

A big problem was that the Otto Ninja does not use any piece that we use, the motors are different, the controller is different and even the batteries. We tried using the movements defined in an example inside the Otto Ninja repository but after adapting all the code our calibration values were way off and the robot did not move at all because of the lack of weight and the ever changing weight distribution. Also it did not help that one motor decided to work randomly.

https://github.com/user-attachments/assets/2f5e9c37-5de8-4263-a467-6501490db1bb

https://github.com/user-attachments/assets/41a262c8-3fc4-464e-8fa4-aa3d37f32e97

After printing the final pieces, putting everything in place and changing that pesky motor we calibrated everything properly until it worked.

https://github.com/user-attachments/assets/a432fdbe-4a27-43e1-a75e-7c9ccbc03224

https://github.com/user-attachments/assets/8df2d310-0858-4a8d-a82a-fa24cb8e6d4b

## Tests