[Home](Home)

# Contents
* [Hardware Used](#Hardware-Used)
* [Hardware](#Hardware)
* [Hardware Schematics](#Hardware-Schematics)
  * [Transmitter](#Transmitter)
  * [Receiver](#Receiver)
* [Breadboard Pictures](#Breadboard-Pictures)
  * [Transmitter](#Transmitter-Picture)
  * [Receiver](#Receiver-Picture)
* [Software](#Software)
  * [Arduino Code](#Arduino-Code)
  * [Java Code](#Java-Code)
  * [Software Flow Diagram](#Software-Flow-Diagram)
* [Design Process and Experimentation](#Design-Process-and-Experimentation)
  * [Hardware Design Process](#Hardware-Design-Process)
  * [Software Design Process](#Software-Design-Process)
* [Test Plan](#Test-Plan)
* [Project Retrospective](#Project-Retrospective)
* [Source Code](#Source-Code)

# Hardware Used
| Item   | Quantity | Data Sheet | Description |
|--------|:--------:|------------|-------------|
|OP275|1|[Click here](https://www.analog.com/media/en/technical-documentation/data-sheets/OP275.pdf)|The OP275 is a multipurpose operational amplifier. For our design, we have the OP275 configured as a 2nd order single stage Chebyshev High Pass filter.|
|LM311|1|[Click here](https://www.ti.com/lit/ds/symlink/lm311.pdf)|The LM311 is a differential comparator used to signal to the Arduino whether our buzzer pin is logic high or low. Our comparator outputs either 5V or 0V based on the signal that the receiver sees from the transmitter.|
|RPT-34PB3F|1|[Click here](https://fscdn.rohm.com/en/products/databook/datasheet/opto/optical_sensor/photo_transistor/rpt-34pb3f-e.pdf)|The RPT-34PB3F is a photo-transistor that was used to detect our 2.1kHz signal from our transmitter. The output of this photo-transistor was connected to the input of our filter.|
|ICM7555IPAZ|1|[Click here](https://www.renesas.com/us/en/document/dst/icm7555-icm7556-datasheet)|The 555 timer was provided in the transmitter schematic and was used to build our test transmitter for lab.|
|ZVNL110A|1|[Click here](https://www.diodes.com/assets/Datasheets/ZVNL110A.pdf)|This MOSFET was provided in the transmitter schematic and was used to build our test transmitter for lab.

# Hardware
The transmitter design for this lab was provided by the instructor. The transmitter used
for this lab outputs a 2.1kHz signal that we were tasked to build a receiver for that would only
accept that specific frequency by filtering out all other frequencies.

The initial design of our receiver/filter was a 4th order 2 stage butterworth band-pass
filter. While this design allows us to have near 0dB of loss at our design frequency of 2.1kHz and
roughly 50dB of loss at the incandescent lamp frequency of 120Hz, this design seems
unnecessarily complex and expensive. Our goal was to limit our filter to a 2nd order single stage
filter. This way, we could limit our filter to just one IC, namely, the OP275 which is a dual
package op amp IC. With this goal in mind, we opened up Analog Filter Wizard once more and
after playing around with attenuation, filter types, resistor and capacitor sizing, etc., we came to a
final design decision.

Our final design decision was a 2nd order, single stage, high-pass, Chebyshev filter. Our
settings for this filter were as follows. Pass-band of 0dB, pass-band ripple of 3dB at 1.5kHz,
stop-band of -10dB at 1kHz and a supply voltage of +12V and -12V. We chose 12V as our supply
to avoid using a rail splitter since we had +12 and -12V power supplies in the lab. We confirmed
that our OP275 could support this voltage in its datasheet. The reason we chose a Chebyshev
filter was because a Chebyshev filter allows for more dB loss at 120Hz but gives slight
attenuation in our pass-band region. Normally, this attenuation would be a problem if we were
sending multiple bits of data from our transmitter, but in our case we are just sending a single bit
of data, thus we did not have to worry about the effects of attenuation and what it would do to
multiple bits of data. A butterworth filter, while not having any attenuation, did not give us as
good of filtering at our lamp frequency of 120Hz. With our final design, we obtained -49.5dB of
loss at 120Hz and about 2.2dB at our design frequency of 2.1kHz (See Figure 6). After
confirming our design, the next step was to build this simple filter circuit on a breadboard and
begin testing with our transmitter and using the oscilloscope to better analyze our signal at
different points in our circuit (See Figure 1 for design frequency at receiver front end).

Once our circuit was built, we were struggling with getting a good range on our signal.
With our current setup, we were limited to about 9 inches and the ballpark requirement was 3
feet. One of the ways we attempted to increase our range was by increasing the gain of our
amplifier at the output of our filter. Initially, we had a non-inverting amplifier with the output of
the OP275 filter stage being the input to the non-inverting input of our amplifier, with our gain
set to 101 V/V. One risk with increasing gain is that with an increase in gain, comes an increase
in any noise in the circuit. Since our gain was relatively high already, we were worried about the
effects of a large increase. After increasing the gain of our amplifier we did not see an
improvement in range. The scope showed us that our signal was diminishing almost instantly
after 9 inches, with only about 20mV on the output after 9 inches. This was due to saturation of
the voltage. Instead of adjusting our gain, we looked at other ways to improve our signal
strength.

After a failed attempt to increase signal range with a gain adjustment, we looked to the
oscilloscope for answers. When probing at the output of our non-inverting amplifier, we noticed
that our voltage range was -11.3V to 3.50V. This meant that as we moved our receiver further
from our transmitter, we were working down from 3.50V to 0V which is not a large range and
we saturated rather quickly. On the negative end we had a lot more range. To fix this issue, we
set our non-inverting amplifier to an inverting amplifier with a gain of -100 which would
essentially “flip” our signal about the x-axis in order to extend our voltage range for our signal.
Going back to the oscilloscope, we were able to see a large improvement in our signal strength as
we moved our receiver further from the transmitter (See Figure 3).

Now that we had plenty of range out of our circuit, we now needed to improve the effects
the incandescent 120Hz lamp had on our circuit. Initially, the lamp would completely destroy our
signal at about 10 inches from our photo-transistor. The photo-transistor is connected to the input
of our filter and is responsible for receiving the transmission signal. To obtain better filtering of
the 120Hz lamp, we decreased the resistance value that connected the photo-transistor to ground.
With a smaller resistor value, the lamp will not force the circuit to jump to its 5V supply rail and
enter the filter, but rather, the lamp will be more prone to taking the path of least resistance and
grounding out instead of entering the filter. 4.7k seemed to be the right value for our circuit
because if you go too small on that resistor, you will be essentially shorting out your
photo-transistor and you will lose signal range. A takeaway from this portion of the lab was that
you just have to play around with your gain adjustment and photo-transistor bias resistor in order
to get the best results for your filter.

Now that our filter was working to the lab standards, we were ready to send the signal to
the Arduino. In order to get a clean digital output from the hardware side of things, we needed to
do two things: build a peak detection circuit and build a comparator. First was peak detection.
The purpose of the peak detection is to eliminate the negative portion of our sine wave and turn
our sine wave into essentially a saw tooth waveform (See Figure 2). To do this we had to
consider our RC time constant. The RC time constant is 1/f where “f” is our frequency of
2.1kHz. As instructed by the lab TA, we designed our R and C values of our peak detection
circuit to be about 5 times larger than the RC time constant. This ensured we avoided any errors
when transforming our sine waveform into a saw-tooth and allowed for our capacitor to
charge/discharge in plenty of time. The peak detection circuit was simple from there. A Schottky
diode to eliminate the negative voltage followed by a 100nF capacitor to ground and a 47k
resistor to ground.

The next step was to build the comparator circuit, which would turn our now saw-tooth
waveform into just a DC 5V or DC 0V output for the Arduino. In other words, a logic 1 or 0. The
comparator circuit consists of a comparator IC, in our case, the LM311, a voltage divider at the
(-) input of the comparator and finally, the output of the peak detector connected to the (+) input
of the comparator. The LM311, like the OP275, is supplied with a +12V and a -12V, which was
also confirmed to be within safe operating range in the LM311 datasheet. The purpose of the
voltage divider is to act as a threshold for the comparator. In our case, when probing the output
of our peak detector with the scope we noticed that our signal varied from 5.8V to 6.2V, where
5.8V was when the signal was interrupted and 6.2V was when the signal was not interrupted.
The purpose of the comparator is to take our 6.2V, register that as “good”, and output 5V to the
Arduino (See Figure 4). Then, when we interrupt the signal and have 5.8V, it should register that
as “bad” and output 0V to the Arduino. The voltage divider in unison with a pull-up resistor to 5V
on the output does just that. We used two 4.7k resistors for our voltage divider to halve our 12V
supply. This gave us a 6V threshold which is right in the middle of 5.8V and 6.2V. If the signal
coming into the comparator was above 6V, it would output the signal and pull it up to 5V
through a 1k pull-up resistor, If the signal was below 5V (interrupted signal, maybe by a hand or
out of range signal) the comparator would ground the signal and output 0V (See Figure 5). From
there, the output of the comparator would go to a pin on the ATMega328P, which would control
another pin that was connected to an LED/Buzzer.

![image](https://user-images.githubusercontent.com/83149412/201207313-45e2892e-9e79-4310-a0d8-82b4c03de31f.png)

**Figure 1:** Frequency at output of photo-transistor

 
![image](https://user-images.githubusercontent.com/83149412/201207485-be1ae669-c97a-4fec-ba3e-e798f7e9172f.png)

**Figure 2:** Saw-tooth waveform at output of peak detector

![image](https://user-images.githubusercontent.com/83149412/201207594-cecaa5fb-249e-4cc8-a456-226bc2deeca5.png)

**Figure 3:** High voltage at output of inverting amplifier

![image](https://user-images.githubusercontent.com/83149412/201207697-49a9de2b-c0f7-4ab4-9bbc-cfa2051b5066.png)

**Figure 4:** 5V DC at output of comparator when signal is interrupted

![image](https://user-images.githubusercontent.com/83149412/201207807-55a84d9a-fcf0-42e7-92f9-e537cf535d38.png)

**Figure 5:** 0V DC output of comparator when signal is not interrupted

![image](https://user-images.githubusercontent.com/83149412/201208170-4c28e502-a2a0-4d90-8435-43c092b0bc3f.png)

**Figure 6:** Magnitude vs Frequency Response for final filter design

# Hardware Schematics
## Transmitter

![image](https://user-images.githubusercontent.com/83149412/201208472-71939fc0-ff54-4f02-9a7b-1b51e74ba006.png)

**Figure 7:** Hardware design schematic for TX

## Receiver

![image](https://user-images.githubusercontent.com/83149412/201208594-401d4a58-f6e9-4b12-91c2-7b95e77a502e.png)

**Figure 8:** Hardware design schematic for RX

# Breadboard Pictures
## Transmitter Picture

![image](https://user-images.githubusercontent.com/83149412/201208793-644f9219-b4d1-46cb-b2f9-02144ac9f56e.png)

**Figure 9:** Transmitter

## Receiver Picture

![image](https://user-images.githubusercontent.com/83149412/201208923-609d6cdd-f908-4990-802f-01077abfae17.png)

**Figure 10:** Receiver

# Software
## Arduino Code
The software in this lab was minimal compared to the hardware. The only purpose of the
software in this lab was to detect a HIGH or LOW signal from the comparator and deal with it
accordingly. The arduino code for our Atmega328P microcontroller is as follows:

```cpp
void setup() {
    Serial.begin(9600);
    pinMode(A4, INPUT);
    pinMode(2, OUTPUT);
    digitalWrite(2, LOW);
}

void loop() {
    int sensorState = digitalRead(A4);
    if (sensorState == LOW) {
        Serial.write("0");
        digitalWrite(2, LOW);
    } else {
        Serial.write("1");
        digitalWrite(2, LOW);
    }
    delay(300);
}
```

**Figure 11:** Arduino code

In the setup function we set the baud rate to 9600 to correctly communicate and send data
from our microcontroller to the COM port of our laptop. Next, pin A4 on the microcontroller is
set to input because this is the pin that directly reads from the receiver’s comparator. Lastly, pin 2
on the microcontroller is configured as output for the LED.

The loop function simply checks to see if the output from the comparator on the receiver
is set to LOW. If it is, it will send the character “0” to the serial output and turn the LED on. The
character “1” is sent to the serial output and the LED is turned off if the incoming voltage is
HIGH. A constant stream of “1”s signifies there is a connection between the transmitter and
receiver while a stream of “0”s means the connection is lost. Every time this code is looped
through, we have a delay timer of 300 ms. We had to implement some sort of delay so the
microcontroller could fully and successfully send data to the COM port. If the delay was too
short, the code reading in from the COM port may receive invalid data. We noticed that 300 ms
was plenty of time for all operations to complete successfully and to not see a noticeable delay
when sending a text or turning on the LED when the signal was broken.

## Java Code

There are only three main pieces of code that were critical to this lab. Texting, COM port
reading. and string formatting.

Just as our last lab, we utilized the free texting tool Twilio to handle our texting. Once we
had an account created we were easily able to send texts by simply calling the function pasted
below:

```java
public static void sendMessage(String args, String alert) {
     Twilio.init(ACCOUNT_SID, AUTH_TOKEN);
     Date date = Calender.getInstance().getTime();
     DateFormat dateFormat = new SimpleDateFormat("hh:mm a");
     String firstStrDate = dateFormat.format(date);
     DateFormat fateFormat1 = new SimpleDateFormat("MM-dd-yyyy");
     String secondStrDate = dateFormat1.format(date);
     String finalMessage = "Critical Safety Event at" + firstStrDate + " On " + secondStrDate;
     Message message = Message.creator(new PhoneNumber("+1" + args), new PhoneNumber(PHONE), "testing").create();
}
```

**Figure 12:** Sending a text

The first line is initializing a Twilio object with the authorization information provided to
us when we created an account. The message is actually sent with the “Message.creator(...)”
function with parameters of the phone number we wanted to text to and our custom message.

We went a different route with this lab than the last one when it came to serial port
reading. For the last lab, we used a file buffer to read the last line in the file that was constantly
updated by a service called Putty. This was a very inefficient solution and we wanted something
better. This time we used a library called “jSerialComm”. This library allowed us to read data
from a COM port with the code pasted below:

```java
if (event.getEventType() != SerialPort.LISTENING_EVENT_DATA_AVAILABLE)
    return;
byte[] newData = new byte[comPort.bytesAvailable()];
int numRead = comPort.readBytes(newData, newData.length);
String response = new String(newData, 0, numRead);
```

**Figure 13:** Reading the COM port

This library allowed us to put a listener on a specific COM port, and then read in data
from that port when new data arrived from the microcontroller. Now that we have either “1”s or
“0”s being sent to our java code, we can simply just send a text when we read in a “0”, and then
not send a text when we have a stream of “1”s.

Finally, the last step to sending our text was to have it in the right format:

```java
Date date = Calender.getInstance().getTime();
DateFormat dateFormat = new SimpleDateFormat("hh:mm a");
String firstStrDate = dateFormat.format(date);
DateFormat fateFormat1 = new SimpleDateFormat("MM-dd-yyyy");
String secondStrDate = dateFormat1.format(date);
String finalMessage = "Critical Safety Event at" + firstStrDate + " On " + secondStrDate;
```

**Figure 14:** Formatting message

Java easily allows date and time access, which is exactly what we utilized. The first line
creates a calendar object and assigns it the current time and date of the local laptop. The second
line above gets the correct time from our calendar object. The fourth line gets the correct date
from our calendar, and the last line is simply combining all of our strings to be in the correct
order. The final string created is then sent to our texting function to be sent.

## Software Flow Diagram

![image](https://user-images.githubusercontent.com/83149412/201212161-b79a299f-de61-4fe6-8cea-5e89ee0e3a80.png)

**Figure 15:** Software Design Diagram

# Design Process and Experimentation
## Hardware Design Process
Our hardware design process for this lab consisted of initially designing a filter on
Analog Filter Wizard and then building the circuit and testing it. We very quickly realized that
this was not the best approach. Our first design was a 4th order two stage filter which ended up
costing us more money because we needed multiple IC’s. After more design, we were able to
generate a 2nd order single stage filter that cut our costs in half. Next was the choice between a
band-pass, high-pass, Butterworth or Chebyshev filter. We ultimately decided on a Chebyshev
high-pass filter for a few reasons. The first reason was that the band-pass Chebyshev filter did not
give us enough filtering at the 120Hz lamp frequency without having to have multiple stages and
high costs. The band-pass butterworth gave us similar results, bad filtering unless we sacrificed
costs and complexity. The third design we tried was ultimately our final choice. The high-pass
Chebyshev was not complex by any means, it was cheap, and very effective. This choice
however, is not the only good choice. Our group could have, for example, went with a 2nd order
single stage Butterworth filter, but we just would have needed to spend more time adding
hardware components to better our filtering. For our timeline and group design considerations,
our final design was what fit our group best. The experimentation process we followed was a
more troubleshooting focused process. As our filter designing progressed we made sure to
always be using our oscilloscope to work and test through various stages of our filter. The benefit
of this is that we know what to expect at each point in our circuit, and the scope is able to show
us if we are getting what we expect at a given output, input, etc. One critical piece that I feel
would have benefited our overall design and experimentation was a simulation circuit. Our group
did not build our filter in a simulation tool such as LTSpice. Building our circuit in LTSpice
would have helped us have an easier time knowing what to expect at different points in our
circuit. Instead, we had to spend more time thinking and “probing” our circuit in order to
determine what we wanted and what we didn’t. Overall, our group assessed multiple paths for
design and decided on the design that fit us the best. Another design consideration or experiment
we could have done would be to have tried some software filtering. The benefit of software
filtering is you can potentially limit some of the costs that come with hardware design, and you
can save space for instances where you are designing for a PCB. One final experiment we did
during our design process that seemed to be rather helpful, was to always play with our gain and
photo-transistor bias resistor. These two components play a crucial role in determining range and
sensitivity to light so it was necessary to find a sort of happy medium. Although there may have
been better solutions or better design choices, our group learned a great deal about the different
styles of filtering and the different ways to process signals.

## Software Design Process
The software design choices were very simple and straightforward because of the
experience we already had in the first lab. We already knew how to send texts, the only aspect we had to partially research was a better way to read data from a COM port. Once we figured out how to accomplish that task more efficiently, the software process was very straightforward.

The biggest issue we ran into with this lab was getting the texting to work. For some
reason, after we followed the exact same steps we did in the first lab, we kept getting errors
involving “Could not find class at runtime”. It was very strange considering the fact that our
original Lab1 code was exactly the same and it still worked. What did we do? We just reused the
files for our Lab1 code for this lab and it worked perfectly. There were certain dependencies that
existed in our Lab1 code that allowed Twilio to work properly that we couldn’t get working for
our Lab2 structure.

Once we figured out how to send a text and read from the COM port correctly, we
followed the software design flow depicted in Figure 15 above.

# Test Plan
|Test Number|Test Description|Test Requirements|Test Results|Notes on Results|
|:-:|--------------------------------|-----------------------------------------|:--:|-------------------------------------------|
|1|Testing for signal on receiver side using the scope|Output of photo-transistor should be 2.1kHz signal|Pass|Used an oscilloscope to test and confirm|
|2|Use a scope to measure the voltage at the output of the amplifier circuit|Output of inverting amplifier should be a large enough voltage to continue signal processing|Pass|Used an oscilloscope to test and confirm. Voltage was 11.58V|
|3|Use a scope to see the output waveform of the peak detector|Output of peak detector should be a saw-tooth|Pass|Used an oscilloscope to test and confirm|
|4|Use the scope to measure the voltage at the output of the comparator in the on and off states|Output of comparator should be 5V or 0V depending on state of signal|Pass|Just shy of 5V, however the microcontroller could pick it up just fine.|
|5|Interrupt the signal|One text should be sent each time the signal is interrupted|Pass|N/A|
|6|Place our hand in front of the receivers photo-transistor and keep it there for 5 seconds|The LED should turn on each time the signal is interrupted and for the entirety of the interruption|Pass|Placed hand in front of photo-transistor and confirmed that the LED stayed on when hand was there|
|7|Test the range of the receiver by slowly moving it away from the transmitter but keeping it pointed at the transmitter for a clear signal|The receiver should work at a minimum distance of 3 feet|Pass|Distance was over 36 inches with our transmitter and the TA’s|
|8|Perform tests 1-7 with the lamp on and facing the receivers photo-transistor at a distance of 6 inches or less|The receiver should be functional within close proximity of the lamp|Pass|Lamp was able to get within 6 inches and not disrupt the signal.|
|9|Move the receiver beyond its capable range and then move it back within its capable range|The LED should turn on when the receiver is out of range and stay on until it is back in range|Pass|N/A|
|10|Move the receiver out of range|One text should be sent every time the receiver is out of range but not interrupted|Pass|N/A|

# Project Retrospective
The outcome of this lab was a success. We were able to successfully filter the 2.1kHz signal and output a proper 5V or 0V to the Arduino. Along with filtering for the 2.1kHz signal, we were able to filter out noise like the 120Hz lamp and work over a distance of over 3 feet with or without the lamp. Hardware aside, our software worked seamlessly with our circuit. At ranges over 3 feet with or without the lamp, our software was able to send a text message and enable the LED whenever a signal interference occurred at minimal delay. We were able to avoid spam texting a user, and kept the LED on for the entirety of the interference but only sent one text per interference.

One aspect of the lab that we would have hoped to improve on was the lamp filtering. We were able to place the lamp a short 5.5 inches from our photo-transistor and still get a transmission range of over 3 feet. However, in the future we would have liked to have added some software filtering, and gain adjustment to our circuit in order to bring the 120Hz lamp even closer without any interference. Time was the main factor for not reaching this goal.

Our group was split into two teams, namely the hardware team and the software team. We also tried our best to have some overlap so that we all were able to work on different parts of the lab. Mitch and John were responsible for designing and building the test transmitter and the receiver, while Isaac and Pamela were responsible for designing and implementing the texting features in software. Each team member also contributed to the completion of the report. Our project management process was more of a test-driven development style. With receiver design, there are lots of small things to “play” with and test. The oscilloscope was an extremely useful tool for getting up close with our design and getting a sense for what was really happening. After each design iteration, we would test and reflect in order to ensure we were on a steady path to success. The software team used a similar approach by setting up test cases before hardware implementation to ensure that our texting features worked for a variety of cases. (See Figure 16 and Figure 17 for our Gantt Chart projections).

![image](https://user-images.githubusercontent.com/83149412/201214441-e55d8352-eaa4-459e-853c-7022b9b679f7.png)

**Figure 16:** Original Gantt chart projections

![image](https://user-images.githubusercontent.com/83149412/201214547-887dbd9b-73e3-42bb-8cb4-cd5d4afa5a8d.png)

**Figure 17:** Actual Gantt chart

# Source Code
* [Java Code](https://github.com/johnelwart/Projects/tree/main/Senior%20Design%20Projects/Lab2-IR/src)
* [Arduino Code](https://github.com/johnelwart/Projects/blob/main/Senior%20Design%20Projects/Lab2-IR/AtmegaTwilioCode.ino)