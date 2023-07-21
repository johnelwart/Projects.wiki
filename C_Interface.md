[Home](Home)

# Breadboard Picture

![](https://github.com/johnelwart/Projects/blob/main/Embedded%20Systems%20Projects/Lab5-SignalLogging/Breadboard.jpg)

# Circuit Schematic
I used NI MultiSim to create the circuit schematic. The input and output probes represent the inputs and output going to and from the arduino board and does not contain the circuitry for the board itself. The MAX518 IC does not have any circuitry behind it and therefore would not provide any signal if this circuit were to be simulated. Its also worth noting that the OUT0 and OUT1 are not connected to any of the pins on the arduino and are connected to a multimeter to test the outputs from those pins. the capacitors are also not connected to ground in the actual circuit but if they were to be used they would be connected there.

![](https://github.com/johnelwart/Projects/blob/main/Embedded%20Systems%20Projects/Lab5-SignalLogging/Schematic.png)

[Link](https://github.com/johnelwart/Projects/blob/main/Embedded%20Systems%20Projects/Lab5-SignalLogging/Schematic.png)

# Description
*** The lab report was written by my lab partner ***

## Contents
* [Introduction](#introduction)
* [How It Works](#how-it-works)
  * [Hardware](#hardware)
  * [Software](#software)
  * [The Main Function](#the-main-function)
  * [USART Initialization](#usart-initialization)
  * [ADC Initialization](#adc-initialization)
  * [I2C Initialization](#i2c-initialization )
  * [Receiving Characters With USART](#receiving-characters-with-usart)
  * [Transmitting Characters With USART](#transmitting-characters-with-usart)
  * [Implementing the G Function](#implementing-the-g-function)
  * [Implementing the M Function](#implementing-the-m-function)
  * [Implementing the S Function](#implementing-the-s-function)
  * [Implementing the W Function](#implementing-the-w-function)
  * [Libraries Used](#libraries-used)
* [Conclusion](#conclusion)
* [Source Code](#source-code)

## Introduction
The goal of this lab was to build a remotely controllable analog signal/data logging
system, capable of generating a specific output voltage (between zero and five volts), as well as
measure an external voltage at specific points in time. The design was to be implemented using
the analog-to-digital converter built into the microcontroller, an external MAX518 digital-to-
analog converter, and a variable resistance potentiometer. The analog-to-digital converter was to
be used to take either a single measurement, or several measurements at regular intervals, of an
external voltage, and the potentiometer was to be wired such that the voltage seen by the ADC
could be varied by changing the resistance. The digital-to-analog converter was to be used to
generate an output voltage (on either one of its two output pins) of a specified magnitude or create a waveform with a chosen frequency and for a chosen number of cycles.

Additionally, the design was to include an RS232 interface (9600 8N1) that would be
connected to a laptop/lab computer. All functions of the circuit should be triggered by means of
command-line commands entered by the user in the Arduino IDEs Serial Monitor interface.
These commands should follow the format laid out in the table below.

![](https://github.com/johnelwart/Projects/blob/main/Embedded%20Systems%20Projects/Lab5-SignalLogging/Table.png)
![image](https://user-images.githubusercontent.com/83149412/236111329-01fdbd40-55fa-4435-9607-96515c4bc212.png)


This project was to be implemented with the C programming language. All delays
necessary for this lab were generated using the _delay_ms() from the C built-in library
util/delay.h.

## How It Works
The circuit was programmed with the source code linked below. The function of
all design specifications was thoroughly tested, and an oscilloscope was used to ensure that the
microcontroller was effectively communicating with the DAC. A multimeter was used to ensure
that the voltages output from the DAC were within a reasonable error of the desired voltages
entered by the user, and that the voltage measurements being displayed on the screen were within
a reasonable error of the actual voltage at the ADC input. The pictures below show a command being
entered into the Arduino IDE to set the voltage on OUT1 to 3.45 volts, and a multimeter reading
taken on OUT1 after running the command. The following table specifies several of the major
design specifications required for this lab.

![](https://github.com/johnelwart/Projects/blob/main/Embedded%20Systems%20Projects/Lab5-SignalLogging/Command.png)

![](https://github.com/johnelwart/Projects/blob/main/Embedded%20Systems%20Projects/Lab5-SignalLogging/Test.png)

The planning for this project consisted of two fundamental phases: hardware and software.

### Hardware
The hardware phase for this lab was relatively simple. To implement the first two
functions (G and M), no peripheral components were needed. After configuring the ADC in
software, we simply needed to wire the ADC input (we used PC0) to either power or ground, and
make sure that the proper voltage was returned to the output window in the Arduino IDE. To test
the M function, we would simply toggle the ADC input between power and ground between
measurements and make sure that the change was reflected in the output window. After
implementing and verifying the functionality of the G and M functions, we added the
potentiometer, wiring the fixed pins to power and ground, and the variable pin to the ADC input.
This allowed us to vary the measurement voltages by simply turning the potentiometer dial.

To implement the S and W functions, we needed to wire the DAC to the microcontroller. This
was relatively straightforward since the DAC only has eight pins. Pins 2 and 7 of the DAC are
wired to ground and power, respectively. Pins 5 and 6, representing AD1 and AD0, the two
address bits, were also grounded. Effectively, this assigns the DAC an address of 00, which will
be used by the microcontroller when transmitting data. SCL, the serial clock (pin 3) and SDA, the
serial data were wired to the SCL and SDA pins on the microcontroller (PC5 and PC4,
respectively). That leaves just OUT0 (pin 1) and OUT1 (pin 8). These two pins aren’t connected
to anything other than decoupling capacitors to stabilize the output voltages.

### Software
The brunt of the work for this lab involved the software implementation. What follows is
a high-level description of each of the important components of our software implementation.

### The Main Function
The first code that gets executed when this program is run is that which resides within the
main function. The main function is relatively straightforward; it only has two purposes.
First, it must initialize the USART, ADC, and I2C by calling the functions USART_Init(),
ADC_Init(), and i2c_init(). These three functions will be discussed in more detail later. Once
initializations have been performed, the function enters an infinite loop, where the function
USART_Receive() is called. This function uses an RS232 interface to receive and return a
character typed into the command line by the user. Once the character is received, it is compared
against the characters ‘G’, ‘M’, and ‘S’, and appropriate actions are taken if a match is made. The
function then proceeds to the next iteration, and the next, and the next, until the program is
terminated.

### USART Initialization
Before any communication between the microcontroller and the computer controlling the
program, the USART must first be initialized. For the ATMega328P, USART initialization
consists of setting the baud rate, setting the frame format, and enabling the transmitter and/or
receiver. Within our program, we set the baud rate to 9600, enable both the receiver and the transmitter, and set the USART to 10-bit mode (8 data, 2 stop). Our USART_Init function was taken from the ATMega328P data sheet (section 20.5, page 185).

### ADC Initialization
Like the USART, the ADC must also be configured before it can be used. For this lab,
configuration of the ADC only involves setting the values of two registers, ADMUX and
ADCSRA. Diagrams of each of these registers can be seen in figures 5 and 6, respectively.

![](https://github.com/johnelwart/Projects/blob/main/Embedded%20Systems%20Projects/Lab5-SignalLogging/ADMUX.png)

![](https://github.com/johnelwart/Projects/blob/main/Embedded%20Systems%20Projects/Lab5-SignalLogging/ADCSRA.png)

![](https://github.com/johnelwart/Projects/blob/main/Embedded%20Systems%20Projects/Lab5-SignalLogging/ADC%20Data.png)

ADMUX is responsible for setting the reference voltage level, selecting which analog
inputs are connected to the ADC, and how the conversion results are presented in the ADC data
register. In our initialization, we load ADMUX with the binary value 01000000. Enabling the
REFS0 bit (with REFS1 disabled) sets the voltage reference to 𝑉𝑐𝑐 (with an implied external
capacitor at the AREF pin). Clearing ADLAR configures the presentation of the ADC data
register to match the format of figure 7. Clearing MUX3, MUX2, MUX1, and MUX0 sets PC0
(ADC0) as the analog input pin.

ADCSRA, the ADC control and status register A, is responsible for enabling/disabling
various features of the ADC. The ADEN bit enables the ADC when set and turns it off when
cleared. The ADSC bit needs to be set to start each conversion (in single conversion mode) or to
start the first conversion (in free running mode). The ADATE bit enables auto triggering of the
ADC (positive edge) when set. The ADIF bit is set after an ADC conversion is completed and the
data registers are updated. The ADIE bit activates the ADC conversion complete interrupt when
set. The bits ADPS2, ADPS1, and ADPS0 determine the ADC pre-scaler. In our initialization, we
load ADCSRA with the binary value 10000111, enabling the ADC by setting ADEN, and
selecting a pre-scaler of 128. Later on, we will set the ADSC bit to initiate conversions.

### I2C Initialization 
For all matters related to I2C communication, we used Peter Fleury’s I2C master library
(which can be found here: [Link](http://www.peterfleury.epizy.com/doxygen/avr-gcc-libraries/group__pfleury__ic2master.html?i=1)). This library comes complete with function to
initialize I2C, start communication, transmit data, receive data, end communication, and more.
After downloading the library, the only change that needed to be made was that F_CPU in
twinmaster.c needed to be changed from 4000000UL to 16000000UL, since the clock on the
ATMega328P is 16MHz. To initialize I2C, we simply call the library function i2c_init().

### Receiving Characters With USART
To receive characters from the Arduino terminal, we included a function called
USART_Receive(). This function simply waits for data to be loaded into the receive buffer by
checking the RXC0 bit. Once the buffer is loaded with data, it reads and returns the character.
This function was provided in section 20.7.1 on page 189 of the ATMega328P data sheet.

### Transmitting Characters With USART
To transmit characters to the Arduino terminal, we included a function called
USART_Transmit(). This function simply waits for the USART transmit buffer to be empty by
checking the UDRE0 bit. Once the buffer is empty, it loads the buffer with the desired character.
This function was provided in section 20.6.2 on page 186 of the ATMega328P data sheet.

Once we had a function capable of transmitting a single character to the computer, we
were able to define a function which could transmit entire strings of characters. We (aptly) called
this function sendString, which takes in an array of characters and repeatedly calls
USART_Transmit(), passing in each character of the string.

### Implementing the G Function
Since this project is supposed to implement three functions, we decided to modularize the
program by defining specific functions that would be called when either ‘G’, ‘M’, or ‘S’ is read in
within the main function. Whenever the main function reads in a ‘G’, it makes a call to a function
called getVoltage(), whose purpose is to make a single voltage reading on the ADC analog input
and send a message to the computer screen containing information about the measurement.

To accomplish this, the function first needs to load ADCSRA with the binary value
11000111. This will set the ADSC bit, which was previously cleared, initiating the start of a single conversion. Then, we must wait until the new ADSC value takes hold. Once this happens,
we can read the value of the ADC data registers (ADCH:ADCL) into a float variable. Once we
have the ADC value, we can use the equation shown below to solve for the voltage reading,
𝑉𝐼𝑁.

![](https://github.com/johnelwart/Projects/blob/main/Embedded%20Systems%20Projects/Lab5-SignalLogging/ADC.png)

Once we have a floating-point value for the voltage, we can convert it to a string and send
to the Arduino terminal to be displayed.

### Implementing the M Function
Whenever an ‘M’ character is read in the main function, a call is made to the function
readM(). This function first reads in the comma which follows the ‘M’ and discards it. It then
reads in and stores the next two characters of the input string. Assuming the correct format, the
character following the comma is guaranteed to be a digit, and the next character after that may
either be a comma or a digit. If the first character is not a comma, both characters are digits, so
we convert them both from characters to the corresponding ints, use them to calculate the number
of intervals, and then read in the next character (which will be a comma). If instead the first
second character read in is a comma, we convert the first digit from a character to an int, which
represents the number of intervals. We then read in the next two characters and use the exact
same logic to compute the (one or two digit) interval length value. We then make a call to the
function getVoltageMultiple, passing in the number of intervals and the length of the intervals.
The getVoltageMultiple function is simply a for loop which iterates numIntervals number of
times, where numIntervals is the number of intervals passed in as a parameter. At each iteration,
we send a message to the Arduino IDE of the form “t = <current time>, v = <ADC voltage
measurement> V”, and then delay an amount of time specified by lengthIntervals parameter.

### Implementing the S Function
Whenever an ‘S’ character is read in the main function, a call is made to the function
readS(). This function first reads in the comma following the ‘S’ and discards it. It then reads in
and stores the next character, which should be the DAC channel number (0 or 1) whose voltage
will be set, assuming proper formatting of the command. We then read in and discard the next
character, which should be a comma. Finally, we read in the remaining four characters, which
should be a digit, followed by a period, followed by two digits. We display a message of the form
“DAC channel <channel number> set to <voltage> V”, where voltage is represented as a decimal
number of the form n.nn. We then convert the three voltage digits from characters to ints,
calculate the floating-point voltage value, convert the channel number from a char to an int, and
pass the channel number and the floating-point voltage value to the talkToDAC function. The talkToDAC function utilizes Peter Fleury’s AVR I2C library to communicate with the DAC. We first use the library’s i2c_start() function to initiate communication with the DAC. We pass in the binary value 01011000 as a parameter, which
specifies the address of the DAC in bits 1 and 2. Next, we call the library’s i2c_write() function,
passing in either 00000000 or 00000001, depending on which output channel needs to be set. We
then use the function specified in Table 1 of the MAX518 data sheet to calculate the value which
needs to be written to the DAC to produce the desired output voltage. We use the i2c_write()
function to send that command, and then we use the i2c_stop() function to end communication.

### Implementing the W Function
Disclaimer: This function was not part of the project when I took the course. It was part of the lab when I was a Teaching Assistant for the course and I wrote the code for it just to make sure I knew how to do it.

When a 'W' is read in the main function, a call is made to the function readW(). Inside the function, it follows the same process at reading in the parameters as the previous functions. It discards the comma after the 'W', then reads the single channel character. It then discards the next comma and processes the two frequency characters, either 10 or 20 Hz. It then discards the final comma and reads the number of waveforms the user desires. After the data is processed and checked for errors, a message with the form "Generating <number of waves> sine wave cycles with f=<frequency> Hz on DAC channel <channel number> is sent back to the serial monitor to confirm to the user that it received the data and the createWaveform function is called. The createWaveform uses the 64 digital values in the voltage array to set the DAC for a uniform amount of time creating the sine wave. To do this, it gets the period of the sine wave by diving 1 by the frequency. Then, it takes that result and divides it by 64 representing the 64 DAC values per wave. Finally it multiplies it by one million and casts the result to an integer to get a clean value that can be used to loop over the _delay_us(1) function from util\delay.h C library. For example: If the frequency passed in is 10Hz, 1 divided by 10Hz is 0.1 seconds, 0.1 seconds divided by 64 values is about 1.563 ms per value, finally 1.563 ms per cycle multiplied by 1,000,000 casted to an integer is 1,563. The _delay_us(1) function will be looped over 1,563 to create a 1.563 ms delay each time a new DAC value is loaded. The same process is used for 20Hz. Once the delay is determined, the code to set the DAC to the correct voltage at the correct channel (See [Implementing the S Function](#Implementing-the-S-Function)) is looped over by two for loops. The outer loop is the number of waves the user desires, the inner loop is to loop through all 64 values in the voltage array. Once the loops complete, the function transmits "Done" to the serial monitor to inform the user that the waveform has finished.

### Libraries Used
To build this project, many libraries built into the C programming language were used.
We used the avr/io.h library to interact with the microcontroller. We used the string.h library to
convert floating-point values into strings via the dtostrf() function. We used the util/delay.h
library to create delays in program execution, via the _delay_ms() function. We also used an
external library created by Peter Fleury which defined functions for I2C interactions, which we
used to communicate the microcontroller with the DAC.

## Conclusion
From this lab, we gained experience using the analog-to-digital converter built into the
ATMega328P to read an analog voltage and convert it to a digital representation. More
specifically, we learned how to initialize the ADC by manipulating the ADMUX and ADCSRA
registers. We learned about the different modes offered by the ADC, including single conversion
mode and free-running mode, and how the ADSC bit in ADCSRA can be used to initiate a
conversion.

We also gained experience using Maxim’s MAX518 digital-to-analog converter to
convert a digital signal, represented by eight bits, into an analog output voltage. More
specifically, we learned how to assign a specific address to the MAX518 by connecting pins AD1
and AD0 to either power or ground. In our case, we grounded both pins, effectively assigning our
DAC an address of 00. We learned how to communicate between the microcontroller and the
DAC using an I2C interface. We learned how to initiate communication by pulling the SDA line
low. We learned how to convey information by sending bytes and then waiting for an
acknowledgement signal from the DAC. Finally, we learned how to terminate communication by
letting the SDA line go high once again.

Additionally, we learned how to use the RS232 serial communication interface
(implemented with the universal synchronous-asynchronous receiver-transmitter built into the
microcontroller) to send information between the microcontroller and our lab computer. We
learned how to initialize the USART by setting the baud rate, enabling the receiver and
transmitter, and setting the frame format. We learned how to send data from the microcontroller
to the lab computer by waiting for the transmission buffer to become empty, and then writing the
data into the buffer. Finally, we learned how to receive data from the lab computer to the
microcontroller by waiting for the transmission buffer to become populated, and then reading in
the contents of the transmission buffer.

## Source Code
[Click here](https://github.com/johnelwart/Projects/blob/main/Embedded%20Systems%20Projects/Lab5-SignalLogging/main.c)