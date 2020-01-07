# Self-driving car
## Table of contents
- [The task](##the-task)
- [The hardware](##the-hardware)

## The task
As a sophomore computer engineering student at [Széchenyi István University](https://admissions.sze.hu/welcome), I took a course called *Microelectromechanical systems". Basically it was about microcontrollers, sensors and all the basic hardware around the world IoT. For the end of the semester, as a big homework, we had to do a project. It could be anything involving Arduino, Raspberry, ESP32 etc. Of course we had to consult with our teacher beforehand, but I don't remember anybody's idea turned down. The goal was to get to know one of these systems and start using them. At the end the more features you could complete and the more complicated they are (e.g. communication with other devices, collecting, storing and querying data, sending email or push notification to phone) the better grade you got.</br>
The project I choose was to build a small RC like car with a Raspberry Pi on top and a camera attached to it, that could drive autonomously, following a well-visible line on the floor. Other than that, it should be a simple RC car that I can control from my phone, so no extra remote control is needed. I also planned an ultrasonic sensor on the front of the car so that when it is in autonomous mode, it cannot hit the wall by any accident.

## The hardware
### Chassis
For the base of the car I ordered a chassis made from hard plastic with four wheels and four dc motors. This set, with all of it's parts is, in my opinion, the most popular for these kind of projects. It is easy to assemble, it comes with all the screws and nuts for that, however you will need a small screwdriver. The motors are brushed DC motors but they are said to be long lasting. I ordered the four-wheel-drive(4WD) version, which is a bit overkill for this project, the two-wheels-drive(2WD) version would have been enough. If you are planning to build something like this and you want a lot of different sensors on your car, you may run out of GPIO ports if you go with the 4WD, so my advice is to choose the 2WD unless you really need the 4WD.</br>

![car chassis](images/1.jpg)

It also comes with a AA battery case. Batteries are not included but you can use it to power the motors. The case has two wires leading from it. One red(+) and one black(-). If you put 4 AA batteries in it they will connected in serial and since they are 1.5V each, you'll get ~6V in total. It is **NOT** advised to connect this directly to the motors. You will need a motor controller (see next section)

![battery case](images/2.jpg)

I ordered this set from a hungarian website because this way I got is faster, but if you are not in a hurry check out eBay, Aliexpress or Banggood. They have better prices but it takes longer for you to get it.
[Hungarian website](https://www.vigvari.hu/tlista_altalanos_kereso)
[eBay 4WD](https://www.ebay.com/sch/i.html?_from=R40&_trksid=m570.l1313&_nkw=car+dc+motor+chassis+4wd&_sacat=0&LH_TitleDesc=0&_osacat=0&_odkw=car+dc+motor+chassis)
[ebay 2WD](https://www.ebay.com/sch/i.html?_from=R40&_trksid=m570.l1313&_nkw=car+dc+motor+chassis&_sacat=0&LH_TitleDesc=0&_osacat=0&_odkw=rc+chassis)

### Motor controller

