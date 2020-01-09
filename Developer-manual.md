# Self-driving car
## Table of contents
- [The task](##the-task)
- [The hardware](##the-hardware)
    - [Chassis](###chassis)
    - [Motor controller](###motor-controller)
    - [Batteries](###batteries)
    - [Breadboard](###breadboard)
    - [Jumper cables](###jumper-cables)
    - [Raspberry Pi](###raspberry-pi)
    - [Camera](###camera)
    - [Ultrasonic sensor](###ultrasonic-sensor)
- [Building the car](##building-the-car)
- [The software](##the-software)

## The task
As a sophomore computer engineering student at [Széchenyi István University](https://admissions.sze.hu/welcome), I took a course called "Microelectromechanical systems". Basically it was about microcontrollers, sensors and all the basic hardware around the world IoT. For the end of the semester, as a big homework, we had to do a project. It could be anything involving Arduino, Raspberry, ESP32 etc. Of course we had to consult with our teacher beforehand, but I don't remember anybody's idea turned down. The goal was to get to know one of these systems and start using them. At the end the more features you could complete and the more complicated they are (e.g. communication with other devices, collecting, storing and querying data, sending email or push notification to phone) the better grade you got.<br/>
The project I choose was to build a small RC like car with a Raspberry Pi on top and a camera attached to it, that could drive autonomously, following a well-visible line on the floor. Other than that, it should be a simple RC car that I can control from my phone, so no extra remote control is needed. I also planned an ultrasonic sensor on the front of the car so that when it is in autonomous mode, it cannot hit the wall by any accident.

## The hardware
### Chassis
For the base of the car I ordered a chassis made from hard plastic (acrylic a.k.a plexiglass) with four wheels and four dc motors. This set, with all of it's parts is, in my opinion, the most popular for these kind of projects. It is easy to assemble, it comes with all the screws and nuts for that, however you will need a small screwdriver. The motors are brushed DC motors but they are said to be long lasting. I ordered the four-wheel drive (4WD) version, which is a bit overkill for this project, the two-wheel drive (2WD) version would have been enough. If you are planning to build something like this and you want a lot of different sensors on your car, you may run out of GPIO ports if you go with the 4WD, so my advice is to choose the 2WD unless you really need the 4WD.<br/>

![Car_chassis](images/1.jpg)

It also comes with a AA battery case. Batteries are not included but you can use it to power the motors. The case has two wires leading from it. One red(+) and one black(-). If you put 4 AA batteries in it they will connected in serial and since they are 1.5V each, you'll get 6V in total. It is **NOT** advised to connect this directly to the motors. You will need a motor controller (see next section)

![Battery_case](images/2.jpg)

I ordered this set from a hungarian website because this way I got is faster, but if you are not in a hurry check out eBay, Aliexpress or Banggood. They have better prices but it takes longer for you to get it.<br/>
[Hungarian website](https://www.vigvari.hu/tlista_altalanos_kereso)<br/>
[eBay 4WD](https://www.ebay.com/sch/i.html?_from=R40&_trksid=m570.l1313&_nkw=car+dc+motor+chassis+4wd&_sacat=0&LH_TitleDesc=0&_osacat=0&_odkw=car+dc+motor+chassis)<br/>
[ebay 2WD](https://www.ebay.com/sch/i.html?_from=R40&_trksid=m570.l1313&_nkw=car+dc+motor+chassis&_sacat=0&LH_TitleDesc=0&_osacat=0&_odkw=rc+chassis)<br/>

### Motor controller
For this project I went with the **L298N** motor controller. In my opinion it's one of the best for these kind of projects.<br/>
With this you can control either two DC motors or one stepper motor. The ones in this kit are normal DC motors but we have four of them so I put two of these contorllers on my car. It is possible to wire two motors to one output of the controller but for that you'll need a beefy input. 4 AA batteries won't be enough to power them all. At least not for a long time and with high power.<br/>

![L298N_motor_controller](images/3.png)

It has 3 inputs in the front. If you use 4 AA batteries or a 9V battery like I did (see next section) or anything higher voltaged, up to 12V, you will have to connect your + wire to the left input, labeled **5 to 35V**. If your input voltage is higher than 12V, you need to remove the **12V Jumper**, so the 5V regulator can kick in. Your - wire must go to the middle input labeled **GND**. From here you also need a line to a **GND** pin on your microcontorller (it doesn't matter what board you use). The wires from the motor go on the two sides labeled **Motor A** and **Motor B**. These are outputs. On the motors there are two inputs (see pic below). You need to wire these to the controller output. It doesn't matter which cable goes to which side. If you swap the two cables to motor will spin in the opposite direction.<br/>
You can control the output of the contorller via the Input pins labeled **Input1** to **Input4**. If you want to control the speed of the motors, not just turning them on or off, you will need to connect these pins to PWM enabled pins on your microcontroller

![DC_motor](images/4.png)

I also ordered this controller from a hungarian website to get it faster but, as I said before, if you are not in a hurry check out eBay, Aliexpress, Banggood for better prices.<br/>
[Hungarian webshop](https://shop.tavir.hu/product_info.php/meghajtas-motor-servo-motor-meghajtomodul-l298n-p-176)
[eBay - L298N](https://www.ebay.com/sch/i.html?_from=R40&_trksid=m570.l1313&_nkw=l298n&_sacat=0)

### Batteries
The car kit comes with a battery case for 4 AA batteries and at the beginning I used them as an input for the motors but they proved to be insufficient so I switch to 9V batteries, one for each controller.<br/>
To connect a 9V battery to the controller you need a connector, something like this:

![9V_connector_cable](images/5.jpg)

With this, it is the same as before, red is +, black is -

### Breadboard
You can solder in all the cables or just twist the ends of the cables together but it's more complicated and more prone to errors, so I advise to use a breadboard. They are cheap and come in many different sizes<br/>
Order from eBay [here](https://www.ebay.com/sch/i.html?_from=R40&_trksid=m570.l1313&_nkw=breadboard&_sacat=0&LH_TitleDesc=0&_osacat=0&_odkw=l298n)

![Breadboard](images/7.jpg)

### Jumper cables
They are simple jumper cables, used for microcontrollers. They come in various sizes. Pay attention to that the ends can be either male or female<br/>
Order from eBay [here](https://www.ebay.com/sch/i.html?_from=R40&_trksid=m570.l1313&_nkw=jumper+cabel&_sacat=0&LH_TitleDesc=0&_osacat=0&_odkw=breadboard)

![Jumper_cable](images/8.jpg)

### Raspberry Pi
I never had a Raspberry Pi before and the new Pi4 just came out, so I went with that. I choose the 4GB version, which is way overkill for this project, but I plan to use it for other projects later so I might need it.<br/>
I ordered it from a hungarian website. In this case it is not really true that from foreign site it would be cheaper.<br/>
[Raspberry_Pi_4B_4GB](https://malnapc.hu/raspberry-pi-4-model-b-4gb) <br/>
You can check the official vendors for your country [here](https://www.raspberrypi.org/products/raspberry-pi-4-model-b/?variant=raspberry-pi-4-model-b-1gb)

![Pi4](images/9.jpg)

### Camera
You can buy camera for the Pi from the same stores. I advise to get a case for the Pi ([eBay](https://www.ebay.com/itm/Clear-Acrylic-Case-Enclosure-Box-With-Camera-Bracket-For-Raspberry-Pi-4-Model-B/383352368782?hash=item594194ee8e:g:t7QAAOSwJ2teDutU)), one that also has a case for the camera, otherwise it will be pretty clumsy<br/>
Be aware that a case for the Pi 3 will not fit the Pi 4!<br/>
[Raspberry Pi camera](https://malnapc.hu/yis/raspberry-pi/kamera)

### Ultrasonic sensor
You can order ultrasonic sensor from [eBay](https://www.ebay.com/sch/i.html?_from=R40&_trksid=m570.l1313&_nkw=ultrasonic+sensor&_sacat=0). They work by sending out a short burst of ultrasonic sound from one side, it bounces of the object in front of it and the other side of sensor picks up. It measures the time between sending the signal out and receiving it. We know the speed of sound, so we can calculate the distance of the object. To mount it on the car you may need a bracket like [this](https://www.ebay.com/sch/i.html?_from=R40&_trksid=m570.l1313&_nkw=ultrasonic+sensor+bracket&_sacat=0)

![Ultrasonic_sensor](images/6.jpg)

## Building the car
This is how I built it. If you have different hardware or would like to attach more sensors you may have to alter the assembly process
1. Wire up the motors to the controller. You can wire two motors to one controller. Use the sketch below. When you are done, I advise you to check if it works correctly: take a jumper cable, connect one end to a 5V pin on your microcontroller, the other end to one of the *IN* pins on the L298N. On of the motors should start spinning.

![motor_wire](images/10.png)

2. Assemble the car chassis but don't put the top plate on just yet. I made it so that the motors are mounted to the underside of the bottom plate. This way I had more space between the two plates
3. Mount the motor controllers and batteries the to top of the bottom plate, so that they will be in the space between the two plates. The batteries should be at the very front and/or at the very end of the plate. Should you change the batteries later, this way you can get to them.
4. Have all the jumpers coming from the L298N to the microcontroller plugged in to the L298N. Once you put the top plate on, you won't be able reach them to plug these in
5. Mount the breadboard and the microcontroller to the top of the top plate
6. As put the top plate on place, lead all the jumpers, coming from the L298N, through the holes on the top plate, so that they reach the GPIO pins on the microcontroller
7. If they are too short you can plug them in the breadboard and from there take another jumper to the GPIO pin
8. You don't have to use exactly those GPIO pins on the microcontroller that I used. For the GND obviously use any GND on the board. For the ones that come from the L298N IN pins, you can use any PWM enabled GPIO pin on the board
9. Wire them up something like this:

![L298N_to_Pi](images/11.png)

10. Mount the ultrasonic sensor to the front of the car chassis

![Ultrasonic_to_Pi](images/19.png)

## The software

- **NOTE**: at the time of writing this it needs a lot of refactoring
- The first step is to import all the necessary libraries. Only the Wheels class is self made, all the others are readily available trough pip install
```Python
import RPi.GPIO as GPIO
import time
import bluetooth
import cv2
import enum
import numpy as np
from wheels import Wheel
```

- Then there is a function that checks the distance with the car's ultrasonic sensor and return the distance
```Python
def check_distance():
```

- This part is needed to establish bluetooth connection with another device
- As it is now, it is a blocking function, it won't go further until it connected
```Python
server_socket = bluetooth.BluetoothSocket(bluetooth.RFCOMM)
port = 1
server_socket.bind(("",port))
server_socket.listen(1)
client_socket,address = server_socket.accept()
client_socket.setblocking(0)
print ("Accepted connection from ",address)
client_socket.send("Connected")
```

- In the next part we create the four wheel objects and set the GPIO pins up
```Python
#Setting up GPIO pins
frontRight = Wheel(36, 32, 0)
frontLeft = Wheel(40, 38, 0)
rearRight = Wheel(35, 37, 0)
rearLeft = Wheel(31, 33, 0)
```

- Then we open the Pi's camera. We send a message to the phone if it was succesful
```Python
#Opening camera
cap = cv2.VideoCapture(0)
    
if cap.isOpened() == False:
    print("Cannot open camera")
else:
    client_socket.send("\nCamera good")
```

- Then we start listening for commands from the bluetoot connection
- In this form the receiving function throws an error if there is no incoming data. We just simply pass on that
- You can set up the receiving function so that it's a blocking function and it won't go further until it received a new command
- In this case we obviously don't want that
```Python
while True:
    try:
        data = client_socket.recv(1024)
        print (data)
    except:
        pass
```
- After receiving the data we first check that tha car is not too close to a wall. If it is, we don't let it to move any further forward, only backward
```Python
if check_distance() <= 15 and data != b'stop':
        frontRightForwPWM.ChangeDutyCycle(0)
        ...
```

- Then we check all the normal commands and change the duty cycles of the PWM controllers accordingly
```Python
elif (data == b'w'):
        if frontRight.dutyCycle < 100 and frontLeft.dutyCycle < 100 and drive == "manual":
            frontRight.dutyCycle += 10
```

- In autonomuos mode we read one frame from the camera. We work this one frame one, control the car accordingly and continue. In the next cycle we read a new frame and work with that
```Python
elif (data == b'autodrive' or drive == "autonomous"):
        drive = "autonomous"
        ret, frame = cap.read()
        height = frame.shape[0]
        width = frame.shape[1]
```

- To this section we only get if the presses **exit**
- In this case we close the connection
```Python
client_socket.close()
server_socket.close()
```