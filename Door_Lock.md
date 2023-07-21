[Home](Home)

# Breadboard Picture

![](https://github.com/johnelwart/Projects/blob/main/Embedded%20Systems%20Projects/FinalProject-KeypadDoorLock/Breadboard.jpg)

# Circuit Schematic
I used NI MultiSim to create the circuit schematic. The input and output probes represent the inputs and output going to and from the arduino board and does not contain the circuitry for the board itself.

![](https://github.com/johnelwart/Projects/blob/main/Embedded%20Systems%20Projects/FinalProject-KeypadDoorLock/Schematic.png)

[Link](https://github.com/johnelwart/Projects/blob/main/Embedded%20Systems%20Projects/FinalProject-KeypadDoorLock/Schematic.png)

# Description
*** The lab report was written by my lab partner ***

## Contents
* [Introduction](#introduction)
  * [Motivation & Background](#motivation-and-background)
  * [Goals & Specifications](#goals-and-specifications)
* [Implementation](#implementation)
  * [Overview](#overview)
  * [Hardware Description](#hardware-description)
  * [Software Description](#software-description)
    * [The Main Function](#the-main-function)
    * [Password Prompt Screen](#password-prompt-screen)
    * [Menu Screen](#menu-screen)
    * [The Alarm](#the-alarm)
    * [Option A: Relock](#option-a-relock)
    * [Option B: Change Password](#option-b-change-password)
    * [Option C: Change Lock Time](#option-c-change-lock-time)
    * [Option D: Change Volume](#option-d-change-volume)
    * [Rotating the Servo](#rotating-the-servo)
    * [Control Flow Diagram](#control-flow-diagram)
  * [Experimental Methods](#experimental-methods)
  * [Results](#results)
  * [Discussion of Results](#discussion-of-results)
* [Conclusion](#conclusion)
* [Source Code](#source-code)

## Introduction
### Motivation and Background
Anybody who has ever lived in an apartment or house with an old-fashioned cylinder
lock has probably forgotten their keys and been locked out at some point. Our project aims to
address the inconvenience of needing to remember keys when leaving home. Our idea was to
create a password-protected electronic door lock system, which would allow the user to unlock
their door by typing in the correct four-digit password. The lock would also double as a home
security system, activating an audio alarm after three incorrect password attempts. Additionally,
once unlocked, the system will automatically re-lock after ten seconds, in case the user forgot to
lock the door behind them. Additional features include the ability to change the password, adjust
the time before auto-lock, and adjust the volume of the alarm.

### Goals and Specifications
Our initial goal (in a nutshell) was to create an electronic password-protected lock which,
when unlocked, allowed the user to change the password and reactivate the lock. A complete
description of our initial goals is laid out in the bullets below.

* When powered on, the LCD should prompt the user to enter a password.
* If the password entered is correct, a servo motor will rotate in one direction.
* If the password entered is incorrect, an error message will be displayed on an LCD.
* After a certain number of incorrect password attempts, the keypad will be disabled, and a pair of LEDs will flash.
* To reactivate the keypad and turn off the LEDs, the user will need to press ‘D’ and enter the correct password.
* When the lock is unlocked, the user will have the option to re-lock the lock.
* When the lock is unlocked, the user will have the option to change the password.

As we started began implementing our initial design, we realized that there were other
features which could be added to enhance the functionality of the lock and allow the user more
options for personalization. Some of the additional features which we thought of included
creating an inactivity timeout, which would cause the lock to reactivate after a period of
inactivity, creating a function to allow the user to change the duration of the inactivity period
which would cause the timeout, including a buzzer which sounds after three incorrect password guesses are entered, and creating a function that allows the user to change the volume of the buzzer. A complete description of the final features of our project are laid out below. these bullets also include many of the low-level implementation details which were missing from Above.

* When powered on, the LCD will prompt the user to enter a password.
* On the password prompt screen, the user will be able to enter any
characters ‘1’-‘9’ or ‘A’-‘D’ by clicking on the corresponding keypad
key.
* Any time the user is prompted for input, the ‘*’ key can be pressed to
backspace.
* Any time the user is prompted for input, the ‘#’ key can be pressed to
“enter” the input.
* The user will only be able to enter four characters on the password
prompt screen.
* If the password entered on the password prompt screen is incorrect, a
red LED will flash.
* If the password entered on the password prompt screen is incorrect, a
message will be displayed on the LCD.
* After three consecutive incorrect passwords are entered, a buzzer will
sound, the LCD will “freeze” on a message saying that the alarm has
been activated, and a red LED will be activated.
* To deactivate the alarm, the user will need to enter the correct
password and click ‘#’. The buzzer sound, the red LED, and the alarm
activated message will be retained until this happens.
* The buzzer sound, the red LED, and the alarm activated message will
be retained until the correct password is entered. Once this happens, the
password prompt will be displayed again.
* When the correct password is entered on the password prompt screen, a
green LED will flash, the servo motor will rotate 90 degrees
counterclockwise, and a new “menu” screen will be displayed.
* The menu screen will display four different feature functions to the
user (two at a time because the LCD has two rows).
* Within the menu, if no key is pressed for a specified amount of time,
the lock will automatically reactivate.
* Whenever the lock is reactivated, an animated “Locking...” message
will be displayed to the LCD, the servo will rotate 90 degrees
clockwise, and a red LED will be activated until the servo is fully
rotated. Once the servo is fully rotated, the red LED will be
deactivated, and a green LED will flash.
* The user will be able to “scroll” through the menu page by clicking the
‘2’ key (to scroll up) and the ‘8’ key (to scroll down).
* Within the menu, if the user presses the ‘A’ key, the lock will be
reactivated, triggering the same series of events that happens when the
lock automatically reactivates.
* Within the menu, the user will be able to change their password by
pressing the ‘B’ key. When the ‘B’ key is pressed the LCD will prompt
the user to enter a new password, and the user will be able to enter a
new four-character password using the keypad.
* Once a new password is entered, the LCD will display a message
stating that the password has been changed and what it was changed to.
The user will then be taken back to the menu screen.
* Within the menu, the user will be able to change the time duration
before the auto-lock activates by pressing ‘C’. When ‘C’ is pressed, the
LCD will display a message prompting the user to enter a new auto-
lock time in seconds.
* After the user enters a new auto-lock time, the LCD will display a
message saying that the auto-lock time has been changed and what it
was changed to. The menu screen will then be displayed once again.
* Within the menu screen, the user will be able to change the volume of
the buzzer by pressing the ‘D’ key. When the ‘D’ key is pressed, the
LCD will display a message prompting the user to press either the ‘1’,
‘2’, or ‘3’ key, depending on the desired volume level.
* After the user presses a desired volume level, the LCD will display a
message stating the new volume level.
* Within the menu, the user will only be able to select options which are
currently displayed on the LCD. For example, if options A and B are
currently being displayed, the user will not be able to select options C
or D.

## Implementation
### Overview
The design for our project incorporates several major hardware components, including an
LCD, a 4x4 membrane memory matrix keypad, a servo motor, an active buzzer, and a five-
volt wall wart power supply. The physical circuit is driven by a C program. The program is
heavily function driven, and the state of the program is controlled using enumerations.
Signals generated by the microcontroller control the LEDs, the active buzzer, the operation of
the LCD, and the servo motor. Data is read from the keypad using eight input lines.

### Hardware Description
Our hardware implementation for this project was fairly straightforward. Pins four
through seven on port D are connected to the top four data lines of the LCD. Pins one through
three on port D are connected to RS, R/W’ and E on the LCD, respectively. Pins one through four
on port B are connected to the columns of the keypad and pins one through four on port C are
connected to the rows. Pin six of port C is connected to the gate of a bipolar junction transistor
through a 4.7k resistor. This transistor controls the amount of current flowing into the active
buzzer, which in turn controls the volume. Higher levels of activation can be achieved by
increasing the duty cycle of the signal produced on PC6. Pin 6 of port B is connected to the signal
input of the servo motor. This output pin will be used to transmit a square wave to the servo,
indicating whether it should rotate clockwise or counterclockwise. Connected to pin eight on port
D and pin five on port B are red and green LEDs, respectively. Between the output pins and the
LEDs are 1k (for the red) and 10k (for the green) current limiting resistors. All peripheral
components are powered by an external five-volt wall wart power supply, instead of the microcontroller. We decided to take this approach as the wall wart can drive more demanding
loads than the microcontroller.

When it came to selecting components, we wanted to try and see if we could come up
with a design that utilized components included in our lab kit. We wanted to somehow
incorporate the LCD into our design, and we knew that we wanted to allow the user to somehow
interact with the LCD using the keypad. Right away, the idea for some sort of password-protected
security system came to mind. We then found out that the kit included a servo motor, which
closely imitates the movement of a deadbolt, so we decided to incorporate that. We also wanted
to include some sort of audio alarm that could be triggered, and the active buzzer in the kit
seemed like the perfect part for that.

### Software Description
On the software side, we took a function-driven approach, where each major stage and
feature of the circuit is controlled by its own function. We decided to control the state of the
circuit using global enumerations. The program has six valid states: passwordScreen (corresponds
to the password prompt screen), menu (corresponds to the menu screen), newPasswordScreen
(corresponds to the screen where the user enters a new password), newTimeScreen (corresponds
to the screen where the user enters a new timeout time), newVolumeScreen (corresponds to the
screen where the user enters a new volume for the buzzer), and alarm (corresponds to the state
entered after the user enters three consecutive incorrect guesses).

### The Main Function
When first powered on, the program begins execution at the main function. The main
function first executes some initialization tasks: the LCD is initialized, the keypad is configured, inputs and outputs are declared the buzzer output line is pulled low, the password prompt screen
is displayed by making a call to the function askForPass() (more on this later), and the servo
motor is set to the lock position by making a call to the servoLock() function (more on this later).
Then, an infinite while loop is entered, which continuously checks the state of the program, and
calls one of three functions, depending on the state. If the current state is passwordScreen, the
function passwordScreenFunc() is called (more on this in a minute). If the current state is menu,
the function menuScreenFunc() is called (more on this later). If the current state is alarm, the
function alarmFunc() is called (more on this later).

### Password Prompt Screen
The function passwordScreenFunc() is responsible for handing the passwordScreen state
of the program. At a high level, its job is to read in the user-entered password, compare it against
the actual password, and send a message to the LCD indicating whether the password entered was
correct. What follows are the implementation details of the function.

At the start of the function, a four-element array (which we’ll refer to as guesses) is
allocated which will store the user-entered guess. The function then enters a while loop which
iterates as long as the state of the program is passwordScreen. Within the while loop, a key is
received from the keypad (using the function KP_GetKey() from the Keypad library). The value
of the key is then checked, and the appropriate course of action is taken.

If the key pressed was Key_F (which corresponds to the ‘#’ key), the guess array is
compared against the actual password. If the two match, a “Password correct” message is sent to
the LCD, the green LED is flashed for one second, and the program state is changed to menu.
This will cause the function menuScreenFunc() to be called during the next pass through the
while loop in the main function. If user-entered password does not match the actual password, a
“Password incorrect” message is sent to the LCD, the red LED is flashed for one second, and a
“incorrect guesses” counter is incremented.

If the key pressed was Key_E, the int used to index the guess array (we’ll refer to as
guessIdx) is decremented, and then the first (guessIdx – 1) elements of guess are displayed. This
effectively “backspaces” the input on the LCD.

If the key pressed wasn’t Key_F or Key_E, it had to have been one one of the numeric or
alphabetic keys. If guessIdx is less than four, display the character to the LCD, set index guessIdx
of the guess array to the character, and increment guessIdx.

If at any point the number of incorrect guesses exceeds two, activate the alarm by
changing the program state to alarm. This will cause the function alarmFunc() to be called during
the next pass through the while loop in the main function.

### Menu Screen
The function menuScreenFunc() is responsible for handling the menu state of the
program. At a high level, this function displays the four feature options to the user (two at a time
since there are only two lines on the LCD), allowing them to interact with each of the features.
What follows are the implementation details of the function.

All the code (except four initialization lines) in the function is contained within a while
loop which iterates as long as the program state is menu. As soon as the program state changes
from menu, the while loop breaks, and the function is exited. In the next level down from the
while loop are contained four if-statements, one for each of the possible screens of the menu.
Screen zero corresponds to the initial screen, which displays the scrolling instructions on the first
line and option A on the second line. Screen one corresponds to the screen one scroll down from
the initial screen, which displays options A and B. Screen two corresponds to the screen one
scroll down from screen one, which displays options B and C. Screen three corresponds to the
screen one scroll down from screen two, which displays options C and D. Each of these four if
statements operate very similarly. They first display the screens corresponding message to the
LCD. Then, a while loop is entered, which iterates until either a valid key is pressed (2, 8, or A
for screen one, 2, 8, A, or B for screen two, 2, 8, B, or C for screen three, and 2, 8, C, or D for
screen four), or until the iterations counter exceeds the maxIterations constant, meaning the
inactivity timeout duration has been exceeded. If the key pressed was 2 or 8, the screen number
variable is decremented or incremented, respectively. If the key pressed was a valid key for that
screen, the function corresponding to the selected feature is called (A: optionA(), B: option(), C:
newTimeFunc(), D: newVolumeFunc()). Each time a valid key is pressed, the nested while loop
is broken, allowing the program to enter to if statement corresponding to the new screen number.
If at any point, the inactivity duration is exceeded (iterations exceeds maxIterations), the function
optionA() is called to reactivate the lock and the program state is changed to passwordScreen.
### The Alarm
The function alarmFunc() is responsible for handling the alarm state of the
program. At a high level, this function turns on a red LED, activates the buzzer, displays an
“alarm activated” message on the LCD, and then waits until the user enters the correct password.
What follows are the implementation details of the function.

The first things that happen inside of the function are a message is displayed to the LCD
stating that the alarm has been activated, the red LED is turned on, and the output line going to
the buzzer is set low. The function then enters a while loop which iterates as long as the program
state is alarm. Once the program state changes from alarm, this while loop is broken, and the
function is exited. Within the while loop, we first deal with the pulse-width modulated signal
which makes the buzzer sound. The output line going to the buzzer is set high, and the program is
delayed for a variable amount of time (five milliseconds if the volume is set to one, seven
milliseconds if the volume is set to two, or ten milliseconds if the volume is set to three). The
output line is then set back low, and again we delay for a variable amount of time (five
milliseconds if the volume is set to one, three milliseconds if the volume is set to two, or zero
milliseconds if the volume is set to three). This will produce a square wave on the output line
with a duty cycle of either 50%, 70%, or 100%, for volume levels one, two, and three,
respectively. We then read in a key and process it in a manner very similar to that in the password
prompt screen. The key difference is that the state of the circuit doesn’t change until the correct
password is entered (the LCD retains the “alarm activated message” and the red LED stays on).
Once the correct password is entered, an “alarm deactivated” message is displayed to the LCD,
the red LED is turned off, a green LED is flashed, the password prompt is displayed on the LCD,
and the state of the program is changed to passwordScreen, allowing us to break from the while
loop and exit the function.

### Option A Relock
The function optionA() is called from the function menuScreenFunc() whenever the A
key is pressed on either screen zero or screen one. This function has three main purposes: display
an animated “Locking...” message on the LCD, flash the red and green LEDs, and then call the
function servoLock() to rotate the servo. The animated message on the LCD is implemented by
first sending the message “Locking”, then “Locking.”, then “Locking..”, then “Locking...”, with
a half-second delay between each. Once the end of the function is reached, it simply returns,
without changing the program state.

### Option B Change Password
The function optionB() is called from the function menuScreenFunc() whenever the B
key is pressed on either screen one or screen two. At a high level, this function is responsible for
reading in a user-input four-character password and making that the password for the lock.
It does this in a manner very similar to that of the password prompt screen. The function contains
a while loop which iterates as long as the program state is newPasswordScreen. Inside the while
loop, a key is read in from the keypad. If the key is Key_F (‘#’), the lock’s password is assigned
whatever the user entered in, a message is displayed stating the new password, and the function
returns. If the key pressed was Key_E (‘*’), the output on the LCD is backspaced once
(implemented the same as in the password prompt screen). If the key pressed was any key other
than Key_F or Key_E, the key is read in and included in the new password (implemented the
same as in the password prompt screen). The function doesn’t return until the ‘#’ key is pressed.
If the user enters less than four characters (say the number of characters entered is n for n < 4),
then the 4-n characters at the end of the password will be set to zero. For example: if the user
enters 12 and then presses enter, the password will be set to 1200.

### Option C Change Lock Time
The function newTimeFunc() is called from the function menuScreenFunc() whenever
the C key is pressed on either screen two or screen three. At a high level, this function is
responsible for changing the time which elapses before the lock auto-locks due to inactivity. This
function operates very similarly to each of the other functions responsible for handing multi-
character user-input (passwordScreenFunc() for example). Most of the function is encapsulted
within a while loop which iterates as long as the program state is newTimeScreen. At each
iteration, it reads in a key from the keypad. If the key pressed is the ‘#’ key, the user-input
characters are converted to integers by subtracting ‘0’ from them, the new inactivity time is
calculated using these integers, a message is displayed on the LCD, indicating the new auto-lock
time, and the function is exited. If the key pressed is the ‘*’ key, the output on the LCD is
backspaced, the same as in newPasswordFunc(). If the key pressed isn’t ‘#’ or ‘*’, it is stored as
input in an array to be processed once the ‘#’ key is pressed.

### Option D Change Volume
The function newVolumeFunc() is called from the function menuScreenFunc() whenever
the D key is pressed on screen three of the menu. At a high level, this function is responsible for
changing the volume of the buzzer that gets activated whenever there are three consecutive
incorrect password attempts. Most of the function is contained within a while loop which iterates
as long as the program state is newVolumeScreen. At each iteration, the program checks if either key ‘1’, key ‘2’ or key ‘3’ was pressed, and sets the global volume variable to 1, 2, or 3,
respectively. It then displays a message indicating the updated volume level and returns.

### Rotating the Servo
To rotate the servo motor one direction or the other, a square wave with specific high-
times and low-times had to be sent on the I/O line connecting the servo to the microcontroller.
This functionality is handled within the functions servoLock() and servoUnlock(). The
servoLock() function generates a 50-cycle square wave which is high for one millisecond and low
for nineteen milliseconds. This causes the servo to rotate 90 degrees clockwise. The

### Control Flow Diagram
Figure 2 details the flow of control for the program. The menu screen can be accessed
from any of the password prompt screens. From the menu screen, A, B, C, or D can be asserted to
return to the password prompt, reset the password, reset the auto-lock timer, or reset the buzzer
volume, respectively.

![](https://github.com/johnelwart/Projects/blob/main/Embedded%20Systems%20Projects/FinalProject-KeypadDoorLock/Figure2.png)

### Experimental Methods
When implementing our design, we took a step-by-step approach, where we implemented
one aspect of the project and verified that it worked exactly as expected before moving onto the
next aspect. We first connected the LCD to the microcontroller and verified that we were able to
write messages to the screen. Then, we connected the keypad to the microcontroller and verified
that we were able to read in the press of a key and display the corresponding character on the
LCD screen. We then created a function that would display a success message on the screen only
when the user entered a four-digit password matching our preset password. We then connected
the servo motor to the microcontroller and verified that we were able to rotate it 90 degrees
clockwise and 90 degrees counterclockwise. We then created a function that allowed the user to
change the password by entering a four-digit password using the keypad. We then verified that
the new password unlocked the circuit, and the old password didn’t. We then implemented
inactivity timeout functionality using counter variables and verified via stopwatch that the
timeout times were within a reasonable error of what we expected. We then implemented a
function which allows the user to change the time that elapses before the circuit times out due to
inactivity. Again, we verified via stopwatch that the actual times before timeout were within a
reasonable error of what we expected. We then incorporated an active buzzer, which would sound
off after three consecutive incorrect password attempts. We verified that the buzzer indeed
sounded off after three attempts. We then implemented a function which allows the user to
change the volume of the buzzer and verified that the buzzer volume increased as expected.

### Results
Figure 3 shows a picture of the hardware of the final circuit. In the top right, the keypad
can be seen. The LCD is in the bottom left, and the power supply is in the bottom right. Just
above the power supply is the servo motor. The active buzzer is the dark circle in the center of the
breadboard.

![](https://github.com/johnelwart/Projects/blob/main/Embedded%20Systems%20Projects/FinalProject-KeypadDoorLock/Figure3.png)

Figures 4 through 7 demonstrate just some of the functionality of the circuit. Figure 4
shows the starting screen of the lock, prompting the user for their password. The second line
informs the user that the asterisk key can be used as a backspace and the pound key is to be used
to enter the password.

![](https://github.com/johnelwart/Projects/blob/main/Embedded%20Systems%20Projects/FinalProject-KeypadDoorLock/Figure4.png)

Figure 5 demonstrates the screen which is displayed if the password entered is incorrect.
Notice the “Password incorrect” message on the LCD and the red LED just below the keypad.

![](https://github.com/johnelwart/Projects/blob/main/Embedded%20Systems%20Projects/FinalProject-KeypadDoorLock/Figure5.png)

Figure 6 demonstrates the screen which is displayed if the password entered is correct.
Notice the “Password correct” message on the LCD and the servo, which is now in the unlocked
position.

![](https://github.com/johnelwart/Projects/blob/main/Embedded%20Systems%20Projects/FinalProject-KeypadDoorLock/Figure6.png)

Figure 7 demonstrates the first menu screen which is displayed after the lock is unlocked.
The top line of the LCD includes instructions for scrolling, and the bottom line displays option A
(re-locking the lock).

![](https://github.com/johnelwart/Projects/blob/main/Embedded%20Systems%20Projects/FinalProject-KeypadDoorLock/Figure7.png)

To achieve different volumes on the active buzzer, we had to feed the gate of the BJT
with signals of varying duty cycles. The lower the duty cycle, the less current would be allowed
through the BJT and into the active buzzer, and the lower the volume would be. To verify that we
were generating waves with appropriate duty cycles, we used the oscilloscope. The results are
included below in figures 8 through 10. Figure 8 shows a square wave with a duty cycle of
roughly 50%, which corresponds to a “low” volume on the buzzer. Figure 9 shows a square wave
with a duty cycle of roughly 70%, which corresponds to a medium buzzer volume, and Figure 10
shows a square wave with a duty cycle of roughly 100%, which corresponds to a high buzzer
volume.

![](https://github.com/johnelwart/Projects/blob/main/Embedded%20Systems%20Projects/FinalProject-KeypadDoorLock/Figure8.png)

![](https://github.com/johnelwart/Projects/blob/main/Embedded%20Systems%20Projects/FinalProject-KeypadDoorLock/Figure9.png)

![](https://github.com/johnelwart/Projects/blob/main/Embedded%20Systems%20Projects/FinalProject-KeypadDoorLock/Figure10.png)

### Discussion of Results
I think it’s safe to say that our final design exceeded both of our expectations. It performs
better than either of us could’ve hoped for. It’s rare that we experience any glitches or weird
behavior when interacting with it, which is great, especially since it is a device that demands a lot
of user interaction. The device is fairly fault tolerant- you can only enter passwords and times of
certain lengths, you can’t scroll off the screen in the menu, you aren’t able to enter any ‘invalid’
passwords.

Not only did we meet all our design goals, but we had extra time to implement more
functionality that we hadn’t planned on implementing in the beginning. In addition to the original
goals, we also implemented the inactivity timeout functionality, the audio buzzer that sounds after
three consecutive incorrect attempts, the ability to change the volume of the buzzer, and the
ability to change the duration of time that elapses before the circuit times out.

Our two largest limitations on this project were time and I/O ports on our
microcontroller. By the end of the project, we only had a couple of I/O ports left for potential
additions to the design. If given just a little more time, there are several other features that we
would’ve liked to have implemented, including the ability to deactivate the timeout and alarm.
One idea for improvement that I would’ve really liked to investigate is making our lock
compatible with mobile devices. For example, I would’ve like to include the option to unlock the
device via your phone, and/or send a notification to your phone when the alarm is activated.

## Conclusion
During this project, we managed to create an electronic password-protected lock and
home-security system, which allows the user to enter their home only after entering the correct
four-digit password. The system comes equipped with numerous features, including automatic re-
locking, alarm activation after three incorrect password attempts, and the ability to reset your
password, the volume of the buzzer, and the time duration before timeout due to inactivity. We
managed to meet and exceed all our initial design goals.

We set out to create a device that would enhance convenience for homeowners/renters by
eliminating the need for physical keys, while also enhancing security. We believe that our work
could benefit any person looking to make their home more safe and secure and/or wants to rid
themselves the hassle of remembering keys every time they leave their home.

## Source Code
[Click here](https://github.com/johnelwart/Projects/blob/main/Embedded%20Systems%20Projects/FinalProject-KeypadDoorLock/main.c)