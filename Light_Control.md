[Home](Home)

# Breadboard Picture
![](https://github.com/johnelwart/Projects/blob/main/Embedded%20Systems%20Projects/Lab4-LightMonitor/Breadboard.jpg)

# Circuit Schematic
I used NI MultiSim to create the circuit schematic. The input and output probes represent the inputs and output going to and from the arduino board and does not contain the circuitry for the board itself.

![](https://github.com/johnelwart/Projects/blob/main/Embedded%20Systems%20Projects/Lab4-LightMonitor/Lab4Schematic.png)
[Link](https://github.com/johnelwart/Projects/blob/main/Embedded%20Systems%20Projects/Lab4-LightMonitor/Lab4Schematic.png)

# Description
*** The lab report was written by my lab partner ***

## Contents
* [Introduction](#Introduction)
* [How It Works](#How-It-Works)
  * [Hardware](#Hardware)
  * [Software](#Software)
  * [The Start Sequence](#The-Start-Sequence)
  * [The Display Loop](#The-display-Loop)
  * [The Main Loop](#The-Main-Loop)
  * [cwDisplay & ccwDisplay](#cwDisplay-and-ccwDisplay)
  * [Displaying Strings and Data to the LCD](#Displaying-Strings-and-Data-to-the-LCD)
  * [Strobing the LCD](#Strobing-the-LCD)
  * [Initializing the LCD](#Initializing-the-LCD)
  * [Writing Commands to the LCD](#Writing-Commands-to-the-LCD)
  * [The Interrupt Service Routines](#The-Interrupt-Service-Routines)
  * [Generating Delays](#Generating-Delays)
* [Conclusion](#Conclusion)
* [Source Code](#Source-Code)

## Introduction
The goal of this lab was to create a brightness-adjustable LED source, capable of turning
on and off, as well as dimming and brightening when on. The design was to be implemented
using a rotary pulse generator to control the brightness, a push button switch to toggle the LEDs
on and off, and a liquid crystal display to display a message indicating whether the LEDs are on
or off, and the duty cycle of the pulse-with modulated signal controlling the brightness. All user-
driven functionality was to be interrupt-driven, meaning that a turn of the RPG or a push of the
push button should trigger an interrupt service routine that would update the output
accordingly. Other functional specification included the following:
- The default duty cycle at the start of program execution should be 50%
- The duty cycle should be adjustable between 2% and 100% (in 2% increments)
- A clockwise rotation of the RPG should increase the duty cycle, while a
counterclockwise rotation should decrease it
- The pulse width modulation signal should operate at a fixed 10 kHz frequency
- The duty cycle should be adjustable only when the LEDs are turned on
Additionally, the PWM signal controlling the brightness of the LEDs was to be generated using
one of the on-board 8-bit timer/counters and the waveform generation functionality built into
the microcontroller. All delays necessary for this lab were generated using the other on-board 8-
bit timer/counter.

## How It Works
The planning for this project consisted of two fundamental phases: hardware and
software.
### Hardware
The hardware phase consisted mainly of three parts. First, we had to ensure that we
had I/O ports on the microcontroller connected to the correct pins (RS, E, and D0-D3) on the
LCD, and that all pins on the LCD were properly connected to voltage and ground, as shown in
the LCD lecture slides. Then, we had to wire the pushbutton switch, as well as pins A and B of
the rotary pulse generator, to input ports on the microcontroller. We also had to wire a BJT and
two LEDs to an output pin on the microcontroller, allowing us to adjust the brightness of the
LEDs. We included current-limiting resistors in front of the BJT and each of the LEDs. Finally, we
had to include capacitors on each terminal of the RPG, as well as the push button switch to
debounce the signals that they produce.

### Software
Our software implementation begins by configuring the three interrupt service routines
needed for this lab. The I/O pin to which the pushbutton switch is wired (PD2) has two
corresponding interrupts available, INT0 and PCINT18. We decided to use INT0 as the interrupt
that gets triggered on a button push, since we can specify its trigger condition. As can be seen in
the figure below, the address corresponding to INT0 is 0x0002, so we associate that address with a call to
our interrupt service routine labeled toggleLEDs. When INT0 is triggered, we will jump to that
routine. More details will be provided on the implementation of this ISR later. The pins to which
terminals A and B of the RPG are wired (PD7 and PC5, respectively) are associated with the
PCINT23 and PCINT13 interrupts. PCINT23 is contained within the PCINT2 group of interrupts
and PCINT13 is contained within the PCINT1 group of interrupts. As can be seen in the table, the
addresses corresponding to PCINT1 and PCINT2 are 0x0008 and 0x000A, respectively. For this
reason, we associate 0x0008 with our interrupt service routine labeled clockwise, and 0x000A
with our interrupt service routine labeled counterclockwise. More details will be provided on
the implementation of these ISRs later.

![](https://github.com/johnelwart/Projects/blob/main/Embedded%20Systems%20Projects/Lab4-LightMonitor/Interrupts.png)

### The Start Sequence
The first part of our program is denoted by a start tag. The purpose of this “start
sequence” is primarily to take care of all the preliminary tasks that must be completed before
the main loop can start executing.

The first thing we do is start the pulse-width modulation signal which will be used to
control the brightness of the LEDs later. To do this, we first need to initialize the built-in
timer/counter TCNT2 to zero by writing the value 0 to TCNT2. Then, we configure PD3 as an
output. We do this because PD3 is associated with the OC2B signal, which is the output signal
that our PWM will generate. Next, we load OCR2A with the value 200. This effectively specifies
the TOP value to which the counter will count before resetting to zero. This is necessary to
achieve the fixed 10kHz signal required by the lab. Next, we load OCR2B with the value 100. The value in OCR2B specifies the
timer/counter tick that will cause the PWM signal to flip from high to low. Thus, by setting
OCR2B to 100, we are effectively creating a signal with a duty cycle of 50%, which is one of the
design specifications for the lab. Next, we activate the fast PWM mode with non-inverting
output by loading TCCR2B with the hex value 0x23. To enable fast PWM mode, bits WGM01 and WGM00 need to be set, hence the 3 in 0x23. To
activate the non-inverting output, bit COM0B1 needs to be set, hence the 2 in 0x23. Finally, we
set the pre-scaler to 8 by loading TCCR2B with the hex value 0x02.

Once the PWM signal is configured, we move onto configuring the three interrupts
needed for this lab. To begin, we load EICRA with the hex value 0x03, configuring INT0 to trigger
on a rising edge. We then enable INT0 by loading EIMSK with the hex value 0x01. To enable the
PCINT13 and PCINT23 interrupts, we load PCMSK1 and PCMSK2 with the hex values 0x20 and
0x80, respectively. We then load PCICR with 0x06, enabling all PCINT1 and PCINT2 interrupts.

Next, we configure pins zero through three on port C as outputs, so that we can write
data to the LCD, and pins eleven through thirteen on port B as outputs as well so that we can
write control signals to the LCD.

Next, we load r16 and r17 both with zero. These registers will be used to store the
remainder and result of our division subroutine, respectively. We also load r18, the dividend, to
50, because we want to initially have a duty cycle of 50. We also load our RPG flag, r20, with
zero, indicating that the RPG hasn’t been turned, our LCD display flag with one, indicating that
the LCD should be updated, and our LED flag with zero, indicating that the LEDs are off initially.
Finally, we call our LCDInit subroutine, which initializes the LCD, and then enter the display loop.
More details will be provided on the implementation of LCDInit later.


### The Display Loop
The primary purpose of the display loop is to update the information on the LCD each
time the user interacts with the circuit. The first thing we do within the display loop is clear the
LCD screen by writing 0x01 to the LCD as a command, utilizing the writeCommand subroutine.
More details on the implementation of this subroutine later. We then set the RS line back high
so that we can write characters. We then display the first part of the message, “DC= “, using the
displayString subroutine. Next, we use the divide subroutine to ‘break’ the duty cycle value held
in r18 into its ones component and tens component by dividing it by 10. The ones component
(the remainder) is stored in r17, and the tens component (the result) is stored in r16. Each of
these components is written to the LCD individually. We then send the rest of the message, up
until “LEDs: “ to the LCD using the displayString subroutine. Finally, we check the value of our
LED flag, r22. If r22 has the value 0x01, the LEDs are on, so we send the string “ON” to the LCD
and enable the PWM signal. Otherwise, the LEDs are off, so we send the string “OFF” to the LCD
and disable the PWM signal, turning the LEDs off. Once the display loop is done executing it runs
right back into the main loop, where the program spends most of the time.


### The Main Loop
Since this program is interrupt-driven no code needs to be written to detect user
interaction. Thus, our main loop is very short compared to past labs. There are only three things
which happen inside of the main loop. First, the value of the display flag, r21, is checked. If r21
contains 0x01, the LCD needs to be updated, so we branch back up to the display loop. Second,
it checks the value of the RPG flag, r20. If r20 contains 0x01, the RPG has been rotated
clockwise, so we branch to cwDisplay, which handles the rotation. If r20 contains 0x02, the RPG
has been rotated counterclockwise, so we branch to ccwDisplay, which handles the rotation.
Third, we branch back to the start of the main loop.


### cwDisplay and ccwDisplay
Within the main loop, if the RPG flag, r20, contains the values 0x01 or 0x02, a branch is
taken to either cwDisplay or ccwDisplay. These two code segments handle all the logic needed
to process a clockwise or counterclockwise rotation, respectively. Note that these are not the
actual interrupt service routines for the RPG terminals, but rather helper functions that process
a rotation of the RPG. Within cwDisplay, the first thing that we do is halt the program until the
RPG has returned to ‘state 00’, where the dial is back at a detent. We do this using two mini-
loops. The first loop samples terminal A, only proceeding when it has gone high, and the second
loop samples terminal B, only proceeding when it has gone back high. Next, we subtract two
from the duty cycle value stored in r18, since we want a 2% decrement with each turn. Then, we
decrement the transition threshold stored in OCR2B by four, since 2% of 100 is equivalent to 4%
of 200. We then delay for 100 milliseconds, load the RPG flag with 0x00 to indicate that the
rotation has been processed, and jump back up to the display loop to update the LCD display.

The ccwDisplay code segment is identical to cwDisplay in every way, except that it adds
to r18 and OCR2B, instead of subtracting. Also, the order of the two mini loops is reversed, so
that it waits for terminal B to go back high and then terminal A to go back high.


### Displaying Strings and Data to the LCD
All the writing to the LCD is handled within two subroutines in our program, namely
displayString and displayData. These two subroutines are very similar; the key difference is that
displayString is used to send several characters, while displayData is used to send only one
character. Before displayString is called, within the display loop r30 and r31 are loaded with the
upper and lower nibbles of the character at the specified location. Also, r24 is loaded with the
value corresponding to the number of characters which should be written to the LCD. The first
thing that happens inside of displayData is that r0 is loaded with the Z register. Then, the upper
and lower nibbles of r0 are swapped, and the bottom four bits are sent out to the LCD. Next, we
‘strobe’ the LCD using the LCDStrobe subroutine (more on this later), and delay for one
millisecond. Again, the upper and lower nibbles of r0 are swapped, the bottom four bits are
written to the LCD, it is strobed, and we delay. Then, we increment the Z register pointer pair,
decrement r24, and repeat again until r24 is zero. Once r24 is zero, we reset the display flag,
r21, to zero, indicating that the data has been written, and return.

The displayData subroutine is very similar to displayString, except that it only sends one
character; there is no loop. It simply swaps the nibbles of r31, writes the bottom four bits to the
LCD, strobes the LCD, delays for one millisecond, repeats once, and then returns.


### Strobing the LCD
To display a character on the LCD, it must be ‘strobed’ after the character is sent.
Strobing entails setting the enable line high, delaying for at least 230 nanoseconds, setting the
Enable line low, and then delaying for two milliseconds. This is exactly what we do inside of the
LCDStrobe subroutine, which gets called every time a nibble is written to the LCD.


### Initializing the LCD
Before any data can be written to the LCD, it first needs to be initialized at the start of
the program. This initialization process is handled within our LCDInit subroutine. The first thing
that our LCDInit subroutine does is delays for 100 milliseconds. We then set the RS and E lines
low and write the command 0x03, setting the LCD in 8-bit mode. We then delay for five
milliseconds, write the command 0x03 again, delay for one millisecond, and then write the
command 0x03 one more time. We then delay for one millisecond, write the command 0x02,
setting the device to 4-bit mode, and delay for five milliseconds. We then write the series of
commands 0x28, 0x08, 0x01, 0x06, and 0x0C, to set the interface, enable display/cursor, clear
and home, set the cursor move direction, and turn on display, respectively. After each of the five
commands, we call the writeCommand subroutine, which writes the command to the LCD.


### Writing Commands to the LCD
Since we are using the four-bit mode of the LCD, the eight-bit commands need to be
written in two separate parts. This is handled by the writeCommand subroutine. The first thing
that this subroutine does is sets the RS line low to signal that we want to write commands and
not characters. We then swap the upper and lower nibbles of r29, where the command is being
stored, and send the bottom four bits out to the LCD. We then strobe the LCD and repeat once
again.


### The Interrupt Service Routines
One of the major design specifications of this lab was that the user-interaction had to be
handled by interrupt service routines. There are three ways that users could interact with this
circuit. Specifically, they can press the pushbutton, rotate the RPG clockwise and rotate the RPG
counterclockwise. We decided to implement each of these three interactions within its own ISR.

The toggleLEDs interrupt service routine gets called whenever the user presses the
pushbutton switch. In general, interrupt service routines should be as short as possible, so we
decided to offload all the LCD display code to a helper function outside of the toggleLEDs. The
only responsibilities of toggleLEDs is to turn the LEDs either on (if they were off) or off (if they
were on), flip the value in the LED on/off indicator, r22 (0x01 → 0x00, 0x00 → 0x01), and set the
value of the display flag (r21) to 0x01, so that the message on the LCD will be updated after
returning to the main loop.

The clockwise interrupt service routine gets called whenever the RPG is rotated
clockwise. Like toggleLEDs, we wanted to make this ISR as short as possible, so once again most
of the logic needed to update the LCD is offloaded to a helper subroutine. The only thing that
clockwise does is sets the RPG flag (r20) to 0x01, to indicate that there has been a clockwise
rotation. That is, assuming that the LEDs are on, and the current DC value is somewhere
between 2% and 100%. If any of those conditions are false, r20 does not get set to 0x01, so the
duty cycle is never changed, and the LCD is never updated.

The counterclockwise interrupt service routine gets called whenever the RPG is rotated
counterclockwise. This ISR is identical to clockwise, except that it sets r20 to 0x02, indicating
that there has been a counterclockwise rotation.


### Generating Delays
To generate the delays required for this lab, we one of the timer/counters built into the
microcontroller. This is handled by the timer subroutine, which, in conjunction with the
timerLoop subroutine, can generate delays of variable length by looping a variable number of
times. When called, the timerLoop subroutine first sets the pre-scaler of TCNT0 to 64 by loading
TCCR0B with the value 0x03. It then calls the timer subroutine, decrements the contents of the
counter register, R27, and branches back to timerLoop if R27 is greater than zero. Since the
number of times that the timer subroutine is called is directly proportional to the initial value of
R27, we can generate delays of variable length by simply loading R27 with different values
before calling timerLoop.

Inside of the timer subroutine, we first stop TCNT0 by loading TCCR0B with the value
0x00. We then reset the overflow flag, TOV0, load TCNT0 with the value in R28 (specifying the
number to start counting from), start the counter once again, and then wait until the overflow
flag is set. In the case of the timerLoop subroutine, R28 contains the value zero, so TCNT0 will
start counting from zero each time it is reset. The justification for this starting value, as well as
the pre-scaler value chosen is shown in the figure below.

![](https://github.com/johnelwart/Projects/blob/main/Embedded%20Systems%20Projects/Lab4-LightMonitor/TimerCalc.png)

As stated above, we wanted to create a timer subroutine which causes a delay of 1
millisecond. We chose one millisecond because it is a value that can be easily extended to meet
various other delay requirements within our program. For example, to generate the five-
millisecond delay required for the LCD initialization, we just need to call the timer subroutine
five times. To create a one-millisecond delay, we just need to call the timer subroutine one time.
Using a 16 MHz clock source, the pre-scaler 64 produces a delay closest to the desired 1
millisecond. Therefore, we chose to use the pre-scaler 64 in our timerLoop subroutine, which we
activated by loading TCCR0B with 0x03. For our purposes, the full delay of 1.024 milliseconds
was close enough to the desired 1 millisecond that we decided to just start TCNT0 at zero,
effectively configuring it to produce a delay of 1 millisecond.

## Conclusion
From this lab, we’ve gained using liquid crystal displays to display information.
Specifically, we learned how to initialize the 1602A LCD by writing various commands with
specific length delays in between. We learned what it means to strobe the LCD, and the
importance of strobing when writing information to it. We learned how to manipulate 8-bit
registers to transmit four bits of data at a time. We also learned how to use commands to clear
the LCD, manipulate the position of the cursor of the LCD, etc.

We also gained experience using an onboard eight-bit timer/counter and the built-in
waveform generation functionality go generate a square wave with a specific frequency and
duty cycle. We learned how this square wave could be used to power a pair of LEDs, and how
we could change the brightness of the LED by manipulating the duty cycle of the wave.

Additionally, we gained experience writing interrupt-driven programs. We learned how
each I/O pin on the microcontroller has one or more associated interrupts. We learned that
there are two types of interrupts, hardware driven interrupts, which can be set to trigger under
different conditions, and pin change interrupts. We learned how each of the pin change
interrupts belong to one of three groups of interrupts, and the importance of placing interrupts
on different ports to avoid trigger conflicts. We learned how to configure the interrupts using
the registers PCMSK1, PCMSK2, PCMSK3, PCICR, EIMSK, and EICRA. We learned how to find the
program address of a specific interrupt and how to associate that interrupt with a specific
interrupt service routine. We also learned the importance of the global interrupt flag, and how it
can be used to disable and enable interrupts.

## Source Code
[Click here](https://github.com/johnelwart/Projects/blob/main/Embedded%20Systems%20Projects/Lab4-LightMonitor/main.asm)