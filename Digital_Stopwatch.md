[Home](Home)

# Breadboard Picture
![](https://github.com/johnelwart/Projects/blob/main/Embedded%20Systems%20Projects/Lab2-Stopwatch/Breadboard.jpg)

# Circuit Schematic
I used NI MultiSim to create the circuit schematic. The input and output probes represent the inputs and output going to and from the arduino board and does not contain the circuitry for the board itself. The shift registers are not a default component in MultiSim and therefore had create my own components using the component wizard. These do not have any circuitry or SPICE code behind them and therefore the circuit would not simulate.

![](https://github.com/johnelwart/Projects/blob/main/Embedded%20Systems%20Projects/Lab2-Stopwatch/Schematic.png)
[Link](https://github.com/johnelwart/Projects/blob/main/Embedded%20Systems%20Projects/Lab2-Stopwatch/Schematic.png)

# Description
*** The lab report was written by my lab partner ***

## Contents
* [Introduction](#Introduction)
* [How It Works](#How-It-Works)
  * [Hardware](#Hardware)
  * [Software](#Software)
  * [Pushbuttons](#Pushbuttons)
  * [Display Subroutine](#Display-Subroutine)
  * [Software Debounce 1](#Software-Debounce-1)
  * [Software Debounce 2](#Software-Debounce-2)
  * [Extras](#Extras)
  * [Delays](#Delays)
* [Conclusion](#Conclusion)
* [Source Code](#Source-Code)

## Introduction
The goal of this lab was to create a microcontroller-based stopwatch using two seven-segment LED displays and two eight-bit shift registers, which is controlled by two pushbutton switches. One of the switches acts as a start/stop mechanism, beginning and ending the counting of the stopwatch, while the other switch acts as a reset mechanism and allows for toggling between the two different modes (100 millisecond increments and 1 second increments). We used several loops to generate the delays necessary to implement the two modes, as well as sample inputs when debouncing our switches.

## How It Works
### Hardware
The hardware phase consisted mainly of three parts. First, we had to ensure that we had I/O ports on the microcontroller connected to the correct pins (SRCLK, RCLK, and SER) on each shift register, and that all pins on the shift register were properly connected to voltage or ground, as shown in the Lab 2 lecture slides. Next, we had to ensure that the output pins on the shift registers were properly wired to the input pins on the digital displays. We included 1k resistors between each shift register output and digital display input so to limit the amount of current flowing into the LEDs. Lastly, we had to wire the pushbutton switches to input ports on the microcontroller. We used two LEDs to ensure that the buttons were properly wired between voltage and ground.

### Software
Our software implementation begins by configuring three output lines and two input lines on the microcontroller. Once the I/O lines are configured, we load registers R16 and R18 with the 8-bit binary string which represents 0 on the digital displays. Then we call our display subroutine, which displays the contents of R16 to the right LED display and R18 to the left LED display. More detail on the display subroutine will be provided later. We also load the registers R19 and R20 with the value 0. R19 will act as flag indicating whether the display is paused. R20 indicates what mode we are in (a value of 0 corresponds to the tenth second mode).

Next, we enter our main loop, which we labeled start. The first thing we do in start is check whether either of the two buttons are being pressed using the commands SBIS and SBIC. If button one is pressed, we jump to our debounce1 tag. Likewise, if button two is pressed, we jump to our debounce 2 tag. For now, all I’ll say is that the debounce1 tag is responsible for pausing the displays and the debounce2 tag is responsible for resetting the displays or toggling between modes. I will go into specific implementation details on these two later. After sampling the I/O lines, we compare R19 to the immediate value 0. If the two are equal, pushbutton one hasn’t been pressed yet, so we branch back to start. This looping will continue until pushbutton one is pressed, kicking off the counter.

### Pushbuttons
Once pushbutton one has been pressed and the loop has been broken, we first use the SBRS and SBRC instructions with R20 to determine the length of the delay that should be used. If the first bit of R20 is cleared, we call the 100-millisecond delay. Otherwise, if the first bit of R20 is set, we use the 1 second delay and load the MSB of R18 with 1 (more on this later). We then enter a series of 10 cpi and breq instructions. Each of these cpi instructions compares the contents of R16 against an immediate value between 0 and nine. After each cpi instruction is a breq instruction which branches to a corresponding case_XA tag, where X is a number between 0 and nine. Each one of these case_XA tags loads R16 with X+1 and then jumps back to start. For example, right after breaking out of the initial loop, R16 contains the value corresponding to 0, so we jump to the case_0A tag where we load R16 with the value corresponding to 1 and then jump back to start. There is one case that differs from the rest; namely case_9A. Inside of case_9A, we first load R18 with the value corresponding to zero, and then define a series of 10 cpi and breq instructions, identical to the first except that we are now comparing the contents of R18 to the immediate value and branching to the corresponding case_XB tag. Each of these case_XB tags loads R18 with the binary pattern corresponding to X+1 and then jumps back to start. Because we call the display subroutine at the beginning of start, these cases effectively allow us to count from 00 to 99 on the LED displays. There is one exception to the load and branch pattern in the case_XB tags; namely case_9B. Inside of case_9B, we load R19 with 0, load R16 and R18 with the patterns corresponding to 0 on the displays, call the display subroutine, delay for a second, and then jump to another tag called blinkAtEnd, which is responsible for making the displays blink on and off once they reach 99. We achieve this by simply loading the pattern corresponding to 0 in both R16 and R18, calling the display subroutine, delaying for a second, loading the pattern corresponding to 9 in both R16 and R18, calling the display subroutine, delaying for a second and then jumping back to blinkAtEnd. This concludes our main loop (start). I will now go into the implementation details of the subroutine display, and the tags debounce1, and debounce2.

### Display Subroutine
The first thing that we do in the display subroutine is ensure that the mode represented by R20 is in accordance with the pattern in R18. If we are in mode 1 (1 second increment), there should be no decimal point on the display, so we clear the MSB of R18. We then use a looping structure to shift the bits in R18 one-by-one into the shift register via the SER line. Once all the bits of R18 have been shifted into the shift register, we use a similar looping structure to shift all the bits of R16 into the shift register. We then pop all the registers that were used from the stack and return.

### Software Debounce 1
The debounce1 tag is responsible for debouncing (removing the noise from) the signal produced when pushbutton one is pressed. We achieve this by using a looping structure to take ten samples of the data on button one’s input line and storing the results. We use a 1 millisecond delay to space out the samples a little bit. If, after the ten samples are taken, the I/O register was set more than it was cleared, the button probably wasn’t pressed, so we jump back to start. Otherwise, we wait until button one is released (using SBIC and SBIS), before inverting whatever value was previously in R19 and then jumping back to start. Since R19 is that flag that dictates whether to count or halt, inverting R19 either pauses or resumes the counter.

### Software Debounce 2
The debounce2 tag is responsible for debouncing the signal produced when pushbutton two is pressed. It is also responsible for distinguishing between a reset (button two pressed for less than one second) and a mode toggle (button two is pressed for one second or more). We achieved this by first creating a looping structure very similar to that in debounce1. This structure samples 10 times (with a 1 millisecond delay between each sample), storing each sample. If the I/0 register is cleared more than it is set, but button hasn’t been pushed, so we jump back to start. Otherwise, we enter a second looping structure which takes 100 samples (with a 10-millisecond delay between each). If at any point during these 100 samples, button two is released, we do not want to toggle between modes, so we exit the looping structure by jumping to the buttonTwoPressed tag, where R16 and R18 are loaded with the patterns corresponding to 0, the display subroutine is called, and we jump back to start. If button two is not released during the 100 samples, we jump to the tag buttonTwoHeld where R16 and R18 are loaded with the pattern corresponding to zero, potentially including the decimal point, depending on what the contents of R20 are. R20 is then inverted, and we jump back to start.

### Extras
As an extra feature, we also added an animation that gets displayed whenever the timer mode is toggled. This animation is handled in the animation subroutine. Essentially, we are just repeatedly loading different patterns into R16 and R18 and calling the 10-millisecond delay. That covers our display and animation subroutines, as well as our debounce1 and debounce2 tags. I will now go into the implementation of our various delay subroutines.

### Delays
Our fundamental delay subroutine, upon which all the other delay subroutines are built is called delay. This subroutine generates a delay of 10 millisecond by utilizing three nested looping structures, each of which loops a specific number of time and doesn’t perform any operations. This subroutine is inspired by the subroutine which we worked on in Lab 1. We employ the same basic strategy in our delay_1ms subroutine, which creates a delay of 1 millisecond.

We use the delay subroutine to define two other subroutines called delay_tenth and delay_tenth_end. The delay_tenth subroutine causes a delay of a tenth of a second by calling delay ten times within a looping structure. Within the looping structure, we also add SBIS and SBIC instructions followed by calls to debounce1 and debounce2, so that buttons one and two remain responsive during the delay. The delay_tenth_end subroutine is identical to delay_tenth, except that it doesn’t check the I/O register for button one. This is because when the counter overflows, we don’t want button one to do anything.

We use the delay_tenth and delay_tenth_end subroutines to define two other subroutines called delay_second and delay_second_end. The delay_second subroutine causes a delay of a second by calling the delay_tenth subroutine ten times within a looping structure. Within the looping structure, we also add SBIS and SBIC instructions followed by calls to debounce1 and debounce2, so that buttons one and two remain responsive during the delay. The delay_second_end subroutine is identical to delay_second, except that it doesn’t check the I/O register for button one. This is because when the counter overflows, we don’t want button one to do anything.

## Conclusion
From this lab, we’ve gained more experience with programming in AVR Assembly Language. We learned how to use common instructions such as ldi, inc, dec, sbr, and cbr to modify the contents of registers. We learned how to use instructions such as sbrc, sbrs, sbic, and sbis to control the flow of a program, depending on the contents of genral purpose and I/O registers. We also learned how to utilize subroutines and a tagging structure to implement conditional and iterative logic in an assembly program. We also gained experience interfacing hardware components with software and resolving issues that come along with that. Specifically, we learned how to debounce a signal resulting from a button push.

## Source code
[Click Here](https://github.com/johnelwart/Projects/blob/main/Embedded%20Systems%20Projects/Lab2-Stopwatch/LabTwo_main.asm)