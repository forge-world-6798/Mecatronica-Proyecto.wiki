## Building a prototype
### 3D Printing

To start working on the project we first printed the standard version of the otto ninja.
It took two prints, one for the body and one for the wheels. We recommend printing without supports and with default infill.

![image](https://github.com/user-attachments/assets/453ee1d9-863e-4b07-a6a6-a234f336afe7)
#### Assembly

To build the project we just follow the instructions of the [otto project](https://github.com/OttoDIY/OttoNinja) as they are concise and well laid out. 

![image](https://github.com/user-attachments/assets/6e4bf0d3-2aa6-4c9a-9a9b-846fa97c27b8)

### Building a PCB

To more power the ESP board and to connect all the components easily we decided to build our own PCB, this was however a lengthier process than originally expected.

Our first plan to power the board was to use a 9V battery and a circuit like this to drop down the voltage to 5V. But testing on a breadboard proved that the amperage was not enough to power the board, much less to power the board and motors as originally planned.

![image](https://github.com/user-attachments/assets/af628208-eb63-4590-be19-aa3839cf5dd8)


Seeing this, we pivoted to using a portable phone battery, which already has the required voltage and simplifies the wiring. This is the perfboard we made after this change.

![image](https://github.com/user-attachments/assets/3d0c0503-8389-4f25-8608-20fff5399d45)

After making this prototype the idea was to design a pcb and order it, but after the designs were made, it ended up being way more expensive than we expected. We still used the designs as inspiration for the final versions of the board though.

<p align="center">
  <img src="https://github.com/user-attachments/assets/f4697393-4311-46e4-a7ad-2d71842f5727" alt="pcb1" width="50%">
  <img src="https://github.com/user-attachments/assets/c572751c-0bbe-4722-8b4d-d5c066281061" alt="pcb2" width="40%">
</p>

The gerber files for the pcb can be found [here](https://github.com/forge-world-6798/Mecatronica-Proyecto/blob/main/pcb/pcb/pcb_gerber.zip).

## Building our idea
### Designing 📐
In order of achieving the objective of covering the body and the electronics and making the robot resemble the original idea, we designed a simple cover piece with the shape of a dreadnought's main body. This decision posed a problem, as we didn't now how much space we had to save inside of the head for all the electronics we wanted to fit in, so we designed a tight belt to go around the otto's body in order to hold the dreadnought head.

For the design of this two parts the software used were [*Blender*](https://www.blender.org/) in the start, because is the tool we are more familiar with and it give us the possibility of creating the body in a more artistic way, and then the parts were modified in [*FreeCad*](https://www.freecad.org/index.php?lang=es_ES) to empty the solid body and make the holes for the camera and battery wire.

<p align="center">
  <img src="https://github.com/user-attachments/assets/d4b77ed6-5356-44fa-8e73-838688c62857" alt="Blender file" width="41.5%">
  <img src="https://github.com/user-attachments/assets/a06773c2-8996-4e42-84a5-585e84752e53" alt="FreeCad" width="45%">
</p>

> To change a file from *.Stl* to a FreeCad file we used this tutorial: [Stl2FreeCad](https://foro.bilbaomakers.org/viewtopic.php?t=87#:~:text=Ocultamos%20el%20objeto%20original%20importado,podremos%20hacer%20cosas%20en%20Freecad)

We also used Freecad to make the blueprints of the parts using the tool TechDraw.

<p align="center">
  <img src="https://github.com/forge-world-6798/Mecatronica-Proyecto/blob/main/svg/carcasa.svg" alt="part 1" width="45%">
  <img src="https://github.com/forge-world-6798/Mecatronica-Proyecto/blob/main/svg/cinturon.svg" alt="part 2" width="45%">
</p>

And also to create the assembly, that can be found [here](https://github.com/forge-world-6798/Mecatronica-Proyecto/blob/main/3dCad/ensamblaje.FCStd).

<p align="center">
  <img src="https://github.com/forge-world-6798/Mecatronica-Proyecto/blob/main/3dCad/image.png" alt="Assembly">
</p>

### 3D Printing

After finish the new designs for the body we once again printed them with the same parameters.

![image](https://github.com/user-attachments/assets/1b7c834c-75d2-4d1f-9663-432d37c3fdb7)


But this was too long a wait, so we started to play with the slicer settings. After raising the printing temperature and speeding up the motors, we dropped down the printing time, while maintaining a certain level of confidence that it would print correctly.

![image](https://github.com/user-attachments/assets/3e28d804-5cf9-4526-877e-adb15b127afa)
![image](https://github.com/user-attachments/assets/a6f12d67-3665-4640-a11d-67e8fbe64d8f)


### Painting 🎨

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

### Upgrading the PCB 🆕

Still, sometimes the servos would give out and not move enough, so a small change was made to the board to add a condenser, to hopefully fix the drops in voltage that would stall the motors.

![image](https://github.com/user-attachments/assets/39130138-c4c4-4d41-b352-e2da839726f8)

This seemed to work, so we moved on from the first prototype board to our final board. This time using a double sided perfboard and a better division of space, we managed to cram the same components into a smaller form factor, allowing us more freedom in the design.

![image](https://github.com/user-attachments/assets/2fed2ae9-296f-4933-ba69-d93f7a80a442)

But, this new board was made using the first one as reference and then when we tested it with the body we designed, the cam from the ESP32 was not aligned with the hole because the orientation of the board was upside down. For this reason we decided to make a new one. This third board has a more clean wiring and the space used is reduced again.

<p align="center">
  <img src="https://github.com/user-attachments/assets/8364e3b2-3325-41d1-abd2-e224863beda4" alt="front_board" width="43%">
  <img src="https://github.com/user-attachments/assets/67aa9bf7-04b6-4f66-b0c5-194bb88563d7" alt="back_board" width="40%">
</p>



### Power Suply

The ESP32 used in the project needs a **5V** power supply the same as the servos. For this element of the robot at start we used the output from our laptops or a **5V** phone charger.

We learned in different blogs and documentations that is better to add a different power supply for the board and other for the servos. The main idea was to use two *Lipo* batteries but due to budget and that we didn't have a way to connect them, we had to still use a phone powebank, wich has an output of **5V** and **2.1 Ah**.

Furthermore, the wire we use is an old phone charger wire that is longer than expected and too rigid, so it cause instability to the robot.

This and the size of the battery made us make the decision of keeping the battery outside of the robot and using the length of the cable to increase the range of the robot evangelion style. 

<p align="center">
  <img src="https://github.com/user-attachments/assets/af01adc5-4612-4d77-ab85-497e92d11593" alt="battery" width="50%">
</p>