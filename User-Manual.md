# Self-driving car

![Car_gif](images/picar.gif)

## How to use it
- This manual was **designed for inexperienced people**
- So if you are reading this I assume you don't have much experince with computer and no experience with microcontrollers
- So first of all thank the person who lent the car for you and try not to drop it or drive it off the stairs
- Look around the car and check that there are no damaged parts, specially wires, no wire-end is dangling free and nothing looks broken
- Now make sure the batteries are not dead and are properly seated
- There should be two 9V batteries on the car: both are between the two big, flat plates of the chassis. One on the front, one on the back
- I hope you know what a 9V battery looks like
- There are two red thingy between the two plates: these are the motor controllers
- The wires from the batteries should be connected to these controllers. One battery should have two wires coming out of it. One battery should be connected to each motor controller
- If the batteries are good, a small red light should come up on each of the motor controllers
- There is a green board on the top of the car, that looks like a small computer. Like the insides of a computer. It is beacuse it is in fact a small computer
- The two 9V batteries will power the wheels but you'll need something else to power the board
- **NOTE:** My advice is not to plug in the power cable (described in the next steps) before downloading and setting up the app on your phone
- Chances are you got a power adaptor too, with the car. It is a wall plug so plug it in a wall outlet
- If not, you will need a power bank and a cable for that. The cable should be that one end fits in the power bank (usually USB type A) and the other end goes in the board
- On the board there is only one power inlet (see pic below). It is a USB type-C port. Plug the other end of the power cable here. If doesn't fit, please don't force it. You may have the wrong type of cable

![power_in](images/12.jpg)

- There are two very small LEDs on the board. One red and one green, next to each other and next to the USB-C port. When you plug the power cable in, both LEDs should turn on. The red should stay on consistently. The green, for the first 20-30sec, should flash randomly, than it should go out. If it's something else, e.g they flash in a particular pattern, something is wrong with a board. Please give the car back to the one you received from

## Download and set up the app
- There several different apps you can use to control the car, the following is just one of them
- This app is for android but there are versions for iOS
- Download [this app](https://play.google.com/store/apps/details?id=nextprototypes.BTSerialController)
- This app lets you send an receive text based data via bluetooth

![Android_app](images/13.jpg)

- You can type in any text at the bottom row and hit **send** next or you can configure the buttons to immediately send any command
- You can set up the buttons in any order you like but to command it sends should be the same as I'll tell you becuase the car only responds to these commands
- Click **PREFERENCE** in the upper right corner
- Scroll down to the **OPTION** section
- Set **DISPLAY TYPE** to **+TERMINAL LOG**. This way you can see the messages the car sends back to your phone

![Display_type](images/14.jpg)

- Scroll a bit more down until you see the **9 BUTTON MODE** option. You can enable it, if you don't want to see the 4x4, small buttons on the right. It's up to you

![9_button_mode](images/17.jpg)

- The next three options, Text box, Sent Data and Prevent sleep, is advised to be enabled
- Scroll a bit more down, select **TERMINAL PREFERENCE**
- Hex Address should be Off, and both NewLine Code set to LF

![Terminal_preference](images/15.jpg)

- Go back one page and scroll all the way down. Set **NewLine Code** to **CR+LF**

![NewLine_Code](images/16.jpg)

- Go back to the top, find the **BUTTON** section
- You can set the names of buttons (these will be written on them) as I did, as you can see in the picture, but it's commands that are important
- If you click either the **Name** or the **Command**, first you will see a layout of the buttons. The buttons are referenced by numbers 1-9 or 1-25 depending on how you set it earlier
- Scroll down to change the name/command of the button
- In the Command section, the **ASCII-HEX** should be set to ASCII and the **STOP COMMAND** to send after releasing the button
- Below them are as follows:
- Button1 to **tankl** -> This makes the car turn 180° left, whilst not moving forward or backward. This is called a tank turn
- Button2 to **w** -> This increases the cars power output (at with it the speed) by 10%, until it reaches 100%
- Button3 to **tankr** -> Same as tankl but in the opposite direction
- Button4 to **a** -> Make the car turn left if it is already moving
- Button5 to **stop** -> Stops the car
- Button6 to **d** -> Make the car turn right if it is already moving
- Button7 to **autodrive** -> This initializes to autodrive mode. In this mode the car will follow the line on the floor using it's camera. Press stop to stop the car and swithc back to manual mode
- Button8 to **s** -> This slows down the car by 10% if it's already moving forward or increasingly make it go backward
- Button9 to **exit** -> With this button you can exit the application

![Commands](images/18.jpg)

## Connect to the car
- After doing an initial inspection on the car, as I said at the beginning, and plugging in the power cable to the correct plug
- Turn on your phones bluetooth and open the app
- Click **CONNECT** in the top row, next to PREFERENCE
- Select the **raspberry pi**
- After a few seconds you should get connected. You should get a message (in the middle of the screen) that says *Connected, Camera good*
- It means everything is working fine
- Now you can control the car

## Controlling the car
- Use the buttons as they were described in the previous section to control the car
- Have fun but be responsible
- Please don't wreck the car
- Don't drink and drive