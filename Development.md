

https://github.com/user-attachments/assets/5a7f1507-39f3-46e1-b10d-4e083d7ae4e3


https://github.com/user-attachments/assets/2d06d727-a3cf-4017-8590-c24428c28ada


https://github.com/user-attachments/assets/4782862e-fc86-40f8-9c3e-0cb74552f9e7


https://github.com/user-attachments/assets/a432fdbe-4a27-43e1-a75e-7c9ccbc03224


https://github.com/user-attachments/assets/8df2d310-0858-4a8d-a82a-fa24cb8e6d4b


https://github.com/user-attachments/assets/48e434fb-e230-4338-b33f-4431d74165c7


https://github.com/user-attachments/assets/d51ccb0b-44f9-45da-901a-9fb3f16280f0


https://github.com/user-attachments/assets/84d4d4da-06e3-404f-86a3-ffc478980226


https://github.com/user-attachments/assets/13dba466-342e-444c-b3c0-d91ffa85172c


https://github.com/user-attachments/assets/8c226172-a91c-4de7-b8b0-7e45f367509d


https://github.com/user-attachments/assets/eeedd380-ccc4-40c1-a379-981f4d5a151c


https://github.com/user-attachments/assets/b1621941-aa81-4c43-8f83-219d9f069345

## 3D design

## Hardware design
### Materials Used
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

[ADD CURA SCREENSHOT]
#### Assembly

To build the project we just follow the instructions of the otto project [ADD LINK] as they are concise and well laid out. 

[ADD PDF SCREENSHOT]
#### Building a PCB

To more power the ESP board and to connect all the components easily we decided to build our own PCB, this was however a lengthier process than originally expected.

Our first plan to power the board was to use a 9V battery and a circuit like this to drop down the voltage to 5V. But testing on a breadboard proved that the amperage was not enough to power the board, much less to power the board and motors as originally planned.

[ADD CIRCUIT IMAGE][ADD BREADBOARD IMAGE]

Seeing this, we pivoted to using a portable phone battery, which already has the required voltage and simplifies the wiring. This is the perfboard we made after this change.

[ADD CIRCUIT IMAGE][ADD PERFBOARD PHOTOS]

### Building the final version
#### 3D Printing

After receiving the new designs for the body we once again printed them with the same parameters, and encountered no problems.
[ADD CURA SCREENSHOT]
#### Painting

This step is optional, but to more closely resemble the original inspiration for the project we used an airbrush and a couple miniature painting techniques to give a coat of paint to the boring plastic.

[ADD PROGRESS PICTURE] [ADD FINISHED PICTURE]

#### Upgrading the PCB

Still, sometimes the servos would give out and not move enough, so a small change was made to the board to use two power sources, one for the ESP, and one for the servos with higher voltage.

[ADD CIRCUIT IMAGE][ADD PERFBOARD PHOTOS]


## Software development

Our objective was to control the robot remotely and notbwith a controller attached that is why we bought the ESP32 board.

### Connectivity

With that in mind we arrive at our first decisión: use Bluetooth or Wifi. If we use Bluetooth we can attach a Bluetooth controller and call it a day, but that way it is really difficult to work with the camera. So in reality we only had one choice from the start, to use WiFi.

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

Thankfully there are múltiple examples of how to control a motor from a Webpage

VIDEO HERE

or how to display the camera imagen

VIDEO HERE

After trying multiple examples we reached the conclusión that none of them were what we were looking for, ones because they were not expandible at all and others because of the sheer amount of lines of code required (more than 3.000). So we just took some ideas from here and there, like the ability to rotate the imagen in the Webpage and not in the ESP32.

Looking for something simple and asyncronous we found that AsyncronousWebsockets was what we wanted, because they can be implemented in just a couple of lines of code and is "infinitely" expandible and also can be connected to the frontend just as simple.

Now with the ability to send data from the ESP32 to the Webpage we can start to try to display an image.

#### The camera nighmare

As the title says this was not fun. Using the example code worked perfectly but it was really complicated and long, and as we did not need to focus a lot on the software part we decided to not use that approach, because with it we would have been limited to only show the camera or spend weeks trying to paint stuff on top.

Then the next approach was to use image, this may not be the best approach but it works as demonstrated in Unibotics.

Now the pipeline was as follows:

Frontend request photo -> Backend websocket recieves (Take photo) -> Takes photo and convertd it to base64 -> Sends the photo to the Frontend -> Frontend decodes it and sets it as the background -> Repeat every 100 ms

WE COULD ADD A DIAGRAM HERE

One issue that you may have thought off is that "can the ESP32 send HD image at 10 FPS?". And the answer is no, not even close. Using the example code it is capable of doing it but with the images approach it cannot.

The solution, reduce the quality of the image to PUT RESOLUTION HERE. This solves most of the problems, but if the WiFi connection fails a bit the frontend image can flicker because of images being corrupt. This can be seen in the videos below.

ADD VIDEOS HERE

#### Building the Webpage 

https://github.com/user-attachments/assets/bdc2b9ee-cf8c-4cb9-b3ad-72d9238b028d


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

ADD VIDEOS HERE

But we wanted to move a litrlw bit more fluidly so our next objective was to make the robot move as the one it is based on, the Otto Ninja.

A big problem was that the Otto Ninja does not use any piece that we use, the motors are different, the controller is different and even the batteries. We tried using the movements defined in an example inside the Otto Ninja repository but after adapting all the code our calibration values were way off and the robot did not move at all because of the lack of weight and the everchanging weight distribution. Also it did not help that one motor decided to work randomly.

ADD VIDEOS HERE

After printing the final pieces, putting everything in place and changong that pesky motor we calibrated everything properly until it worked.

ADD VIDEOS HERE


### Videos to add later

![Video](https://github.com/forge-world-6798/Mecatronica-Proyecto/blob/main/videos/Test1.mp4)
![Video](https://github.com/forge-world-6798/Mecatronica-Proyecto/blob/main/videos/camDevSecond1.mp4)
![Video](https://github.com/forge-world-6798/Mecatronica-Proyecto/blob/main/videos/camDevSecond2.mp4)
![Video](https://github.com/forge-world-6798/Mecatronica-Proyecto/blob/main/videos/devCamera1.mp4)
![Video](https://github.com/forge-world-6798/Mecatronica-Proyecto/blob/main/videos/devCamera2.mp4)
![Video](https://github.com/forge-world-6798/Mecatronica-Proyecto/blob/main/videos/devCamera3.mp4)
![Video](https://github.com/forge-world-6798/Mecatronica-Proyecto/blob/main/videos/devCamera4.mp4)
![Video](https://github.com/forge-world-6798/Mecatronica-Proyecto/blob/main/videos/videoTesting1.mp4)
![Video](https://github.com/forge-world-6798/Mecatronica-Proyecto/blob/main/videos/videoTesting2.mp4)
![Video](https://github.com/forge-world-6798/Mecatronica-Proyecto/blob/main/videos/videoTesting3.mp4)
![Video](https://github.com/forge-world-6798/Mecatronica-Proyecto/blob/main/videos/videoTesting4.mp4)
![Video](https://github.com/forge-world-6798/Mecatronica-Proyecto/blob/main/videos/videoTesting5.mp4)
![Video](https://github.com/forge-world-6798/Mecatronica-Proyecto/blob/main/videos/videoTesting6.mp4)
![Video](https://github.com/forge-world-6798/Mecatronica-Proyecto/blob/main/videos/videoTesting7.mp4)


## Tests