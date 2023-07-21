[Home](Home)

# Contents
* [Hardware Used](#hardware-used)
* [Hardware](#hardware)
* [Software](#software)
  * [Java Code](#java-code)
  * [Arduino Code](#arduino-code)
* [Hardware Schematics](#hardware-schematics)
  * [Transmitter](#transmitter)
  * [Receiver](#receiver)
* [Breadboard Pictures](#breadboard-pictures)
  * [Transmitter](#transmitter-picture)
  * [Receiver](#receiver-picture)
* [Design Process and Experimentation](#design-process-and-experimentation)
  * [Hardware Design Process](#hardware-design-process)
  * [Software Design Process](#software-design-process)
* [Project Retrospective](#project-retrospective)
* [Test Plan](#test-plan)
* [Source Code](#source-code)

# Hardware Used
| Item   | Quantity | Data Sheet| Description      |
|--------|:--------:|-----------|------------------|
|DS18B20|1|[Click here](https://datasheets.maximintegrated.com/en/ds/DS18B20.pdf)|Temperature Sensor|
|HC-06|1|[Click here](https://www.etechnophiles.com/wp-content/uploads/2020/10/HC-06-Datasheet.pdf)|Bluetooth Slave   |
|HC-05|1|[Click here](https://components101.com/sites/default/files/component_datasheet/HC-05%20Datasheet.pdf)|Bluetooth Master  |
|LCD 1602|1|[Click here](https://www.openhacks.com/uploadsproductos/eone-1602a1.pdf)|Liquid Crystal Display |
|DPDT Switch|1|[Click here](https://www.digikey.com/en/datasheets/apeminc/apem-inc-slide_switches)|Power switch |
|Push button|1|[Click here](https://components101.com/sites/default/files/component_datasheet/Push-Button.pdf)|Display toggle |

# Hardware
The overall hardware design was rather simple. The main functionality of the hardware
was to read in temperature data from the Dallas DS18B20 sensor and display it on our LCD.
Along with the LCD, the Dallas DS18B20 sensor would send its data to our HC-06 Bluetooth
chip which would be transmitted to the HC-05 module on our second circuit through the
Bluetooth connection. The LCD was controlled by a simple push button. When the push button
was held down, the LCD would display the current temperature in degrees Fahrenheit and
Celsius, updating every 2 seconds. Immediately when the button is released, the LCD would no
longer display the real-time data. Our circuit also had a switch implemented that when switched
would stop the LCD from displaying any data, the DS18B20 from reading any temperatures, and
the HC06 from transmitting any data. When working with the hardware we had to consider some
important tradeoffs. In terms of robustness, when looking for a design for our “third box” we
were mostly interested in a metal box so we would be sure that our “third box” could withstand a
fall. However, there were concerns with Bluetooth transmission interference from the metal box.
After further consideration and research we ultimately went with a tough and “impact resistant”
plastic box that had a tight fit enclosure to keep our circuit safe. When determining how to mount
the circuit inside the “third box” we looked into a few different methods. One being to simply
use screws and the other, a combination of zip ties. After inspecting our breadboard further we
discovered the peel and stick ability of the breadboard. By simply peeling off the strip of paper
on the bottom of the breadboard, we revealed its sticky mountable side. This made fastening our
breadboard inside our “third box” simple, safe, and easy. Another important design consideration
was the function of the switch in our circuit. The switch needed to stop the Dallas DS18B20
sensor from reading in data, the LCD from displaying anything, and the HC-06 Bluetooth chip
from transmitting any data. To do this, we simply wired a switch to control a simple node on our
breadboard. From there, we ran power from each component through this common node and then
through a 10kOhm resistor to ground. This way, when the switch was flipped, the circuit
components would lose their power through this load resistor to ground rather than continue to
be supplied. Some other ways this could have been done would be to use a pin on our
ATMega328p as the supply to our power rails and then set this pin low when our switch is
flipped.

# Software
## Java Code
The interface we designed our system around was JavaFX in Java. We chose this
interface because we were easily able to design a graph that satisfied all of the listed design
criteria. The first step in creating our web interface was to create and initialize all of the
components that we would load onto our JavaFX front scene. The scene is used to display all
individual components and make sure that they are all active and interactive as long as the
window is open. We created our class for all of the components to be initialized and assigned in a
class named “Hello Application”. Hello Application extends application. This allowed us to
access the JavaFX properties to create our individual components. We created an assortment of
JavaFX objects such as text fields and buttons for the user to interact with the GUI (Graphical
User Interface) and to satisfy the necessary design requirements (See Figure 1) for code snippets
of our object definitions.

The first object, “WINDOW_SIZE” is set to 300 because that is the graph's data point
limit for a given time. The next object is a string named “currUnit” and is set to "\u00B0F"
because this is the ASCII code for the degree symbol that is displayed following the temperature
value on our graph. Next is a boolean object named “isF” that is used to determine if the desired
unit for temperature is degrees Fahrenheit or degrees Celsius. True displays Fahrenheit, and
false displays Celsius. The next object is a “TempBufferReading” which is an object that was
created to read in data from a local computer disc text file. This text file contains the most recent
temperature data from our micro controller. Next is a set of JavaFX objects called “TextFields”
and “Labels” which are used to display real time data strings to our GUI. We also have multiple
buttons that are used to submit data from our GUI to the back end. Moving forward we have a
“BorderPane” object that is used to configure where we want our components to be physically
located on our GUI. Next, we defined two “NumberAxis” objects that represent how our data
will be displayed to the graph. For example, units, axis names, and spacing. We imported this
from the “chart.NumberAxis” library. The last object created is an array list of doubles named
“xDataPoints” that is used to hold our specific X and Y coordinates.

```java
public class HelloApplication extends Application {
    final int WINDOW_SIZE = 300; // Setting how many data points we want to keep track of
    public String currUnit = "\u00B0F"; // Default unit is F, ASCII code for the degree symbol
    public boolean isF = true; // Boolean to remind us what the current unit is
    public TempBufferReading buffer = new TempBufferReading(); // Buffer object to read data from a file
    public TextField text = new TextField();
    public Label currMinDisplay = new Label(); // All JavaFX components
    public Label currMaxDisplay = new Label();
    public Label currPhoneDisplay = new Label();
    public TextField minUpdate = new TextField();
    public TextField maxUpdate = new TextField();
    public TextField phoneUpdate = new TextField();
    public static final String ACCOUNT_SID = System.getenv("TWILIO_ACCOUNT_SID"); // Twilio verification setup
    public static final String AUTH_TOKEN = System.getenv("TWILIO_ACCOUNT_AUTH");
    public static final String PHONE = System.getenv("TWILIO_ACCOUNT_PHONE");
    public boolean textSent = false;
    public Button updateButton = new Button();
    public Button button = new Button();
    BorderPane layout = new BorderPane();
    FlowPane information = new FlowPane(Orientation.VERTICAL); // Organizing components
    final NumberAxis xAxis = new NumberAxis();
    final NumberAxis yAxis = new NumberAxis();
    List<Double> xDataPoints = new ArrayList<Double>();
    public double currMax = 90.0; // Default temperature values and phone number
    public double currMin = 50.0;
    public String currPhone = "5632759872";
    private ScheduledExecutorService scheduledExecutorService;
    public HelloApplication() throws 
    }
```

**Figure 1:** Object definitions


Going down the source code, next is the first critical function, sending text messages to a
specified cellular phone. This function takes in two strings that are used to customize the
message that will be sent to the specified phone number. All that is needed after initialization of a
Twilio object, is the number to send to and what you want the message to be. This function,
“sendMessage”, is only called when the current temperature is above or below the set
temperature limits. The actual handling of using Twilio to send a text message is located in
another class called “Example”. This is where the Twilio object is actually created and initialized
with our dedicated authorization parameters.

The next very critical function implemented in our code is “switchUnits”. This is where
all values are recalculated depending on if we want to display the current temperature in Celsius
or Fahrenheit. First the function explicitly changes the visual bounce of the Y axis from 122 - 50
degrees F, to 50-10 degrees C depending on what should be displayed. Next the actual data
points in xDataPoints all are modified from C to F or F to C using the appropriate formula.
However, since these data points are doubles, some very nasty data points arise from
multiplication and division for converting. Figure 2 expresses our solution.

```java
double val = (5.0 / 9.0) * (currMin - 32.0);
val = val * 100;
val = Math.round(val);
currMin = val / 100;
```

**Figure 2:** Temperature data calculations


A temporary double is created to hold our current temperature value that we want to
convert. In this case, our “currMin” value is being converted from F to C. The first line actually
completes the conversion, but this may result in a really long double that we only want to be
rounded to two decimal places. We then multiply “val” to shift our decimal place two spaces to
the right. Now “Math.round” is called on this value to round to the nearest whole number.
Finally, we divide this whole number by 100 to shift our decimal place two spaces to the left.
Thus, resulting in our original conversion value with only two decimal places. The only
downside to this process is that the stage where we round to the nearest whole number may result
in some loss of data. For example, value 45.446 will be translated to 45.45. This loses a bit of
resolution, but adds to a more friendly reading to be displayed to the graph. After all conversions
are done, all text fields on the graph are updated with the correct units.

The next function that is implemented is “updateButtonPushed”. This function is called
whenever the “Update” button on the GUI is pressed. This can update either the current
minimum temperature limit, maximum temperature limit, or the phone number that is to be
texted. However, certain inputted values should be refused. For example, “asdie” can not be
inputted to our new current max temperature. This function checks all of that with a regular
expression parse checking. Our “regex” expression that we are checking new min and max
temperature inputs on is “[0-9]+”. This check ensures only digits 0-9 are inputted in the text box.
If there are no digits, then the internal values are not updated. The only checking done with the
cell phone number input is checking its length to equal 10. Only phone numbers with length of
10 are accepted and updated internally.

The next implemented function is “checkLimits”. This function works hand in hand with
the “sendMessage” function described above. Now the current temperature is being compared to
what the max and min temperature limits are, and sends the appropriate text message if the
current temperature is above the max, or below the min set temperature limit. Figure 3 below
shows a snippet of this simple but crucial function.

```java
public void checkLimits(){ // Function used to tell when to send a text message
    if ((xDataPoints.get(xDataPoints.size() -1) > currMax) && (!textSent) && (xDataPoints.get(xDataPoints.size() -1) != -200.0)){
        sendMessage(currPhone, "TEMPERATURE HAS EXCEEDED MAX LIMIT");
        textSent = true;
        }

    if ((xDataPoints.get(xDataPoints.size() -1) < currMin) && (!textSent) && (xDataPoints.get(xDataPoints.size() -1) != -200.0)) {
        sendMessage(currPhone, "TEMPERATURE HAS EXCEEDED MIN LIMIT");
        textSent = true;
        }

    if (textSent){
        if ((xDataPoints.get(xDataPoints.size() -1) < currMax) && (xDataPoints.get(xDataPoints.size() -1) > currMin) ) {
            textSent = false;
            }
        }
    }
```

**Figure 3:** Function for checking temperature limits


The first two if statements are checking the current temperature with the current min and
max set temperatures and responding accordingly. The third if statement makes sure that the
program does not keep sending text messages over and over when the current temperature is
outside of the limits. Boolean “textSent” is also used to justify when messages have been sent.
When a text message is sent, “textSent” gets set to true. Now in the third if statement, we only go
in if “textSent” is set to true (after a message has been sent). The nested if statement then checks
to see if the current temperature is within the min and max limits. If the current temperature is
back within these limits, “textSent” is set back to false. This allows for another text message to
be sent when the current temperature goes outside of the limits again. Implementing this was a
design choice, making sure the current phone number set was not just getting spammed with text
messages for when the current temperature was outside the min and max limits.

Now that all of the helper functions have been covered, next is the main function that sets
all of the declared objects and components. There is also a nested thread within this main
function that runs every one second to live update the graph. By default, when first running this
application, the current unit is set to Fahrenheit as depicted in Figure 4.

```java
yAxis.setAutoRanging(false); // Configuring axis information
xAxis.setAutoRanging(false);
xAxis.setLowerBound(-300.
xAxis.setUpperBound(0.0);
xAxis.setAnimated(false); // axis animations are removed
yAxis.setLabel("Temperature in " + currUnit);
yAxis.setTickUnit(5);
xAxis.setForceZeroInRange(true);
yAxis.setLowerBound(50.0);
yAxis.setUpperBound(122.0);
yAxis.setAnimated(false); // axis animations are removed
```

**Figure 4:** Main body for declaring objects and components


First the Y-axis and X-axis autoranging are set to false. This ensures that we have a set
range of values that are always shown in the graph (-50 to 122) for Fahrenheit and (-10 to 50) for
Celsius. Next the X-axis bound limits are set to -300 and 0. This ensures that the X-axis will not
display data outside of this time limit, and always show values from 0 to 300 seconds. The
animations were set to false just for personal preference. This is not meant to be an extravagant
display, including animations would only slow down the program itself.

Now that the graph is set up to the specifications, the next step is to create the thread that
will continuously run and update the overall state of the program. The creation of that thread is
shown below in Figure 5.

```java
// setup a scheduled executor to periodically put data into the chart
ScheduledExecutorService scheduledExecutorService;
scheduledExecutorService = Executors.newSingleThreadScheduledExecutor();
scheduledExecutorService.scheduleAtFixedRate(() -> { // Creating thread to independently run every second
      Platform.runLater(() -> {

                                    ...

}, 0, 1, TimeUnit.SECONDS); // Runs thread every one second
```


**Figure 5:** Function for continuously updating program state


The above code successfully creates a thread that will run every one second. Within this
thread is where the flow of the software is implemented. In order, the constantly running thread
follows the following steps. First it checks to see how much data we have stored in the
“xDataPoints” array. If there are more than 300 data points, the oldest data points are deleted to
get rid of old data. Next the thread reads in the current temperature as a string from a file buffer
that the Bluetooth module is constantly writing to. The thread then converts the current
temperature to the appropriate double depending on if the current unit is in Celsius or Fahrenheit.
The next step is to take this current temperature value and add it to our “xDataPoints” array to be
displayed to the line graph. However, there is a catch, the temperature sensor will send certain
error codes for different scenarios. The two error codes we would receive were either “-127.0”
which meant that the sensor was unplugged, or “85” signifying that our USB connection was still
being established. To avoid improper data being added to the graph, we added the following
value checking below in Figure 6.

```java
if ((tempTemp.contains("-127")) || tempTemp.contains("85")) { // Setting custom message for when temperature sensor throws error
     text.setText("Current Temperature: NO DATA PROVIDED");
     series.getData().add(new XYChart.Data<>(0, -200.0));
     xDataPoints.add(-200.0);
     }
```

**Figure 6** Value checking for improper data


This simply checks to see if our current reading from our file buffer matches any of the
error codes. If it did, “NO DATA PROVIDED” would be displayed to where the current
temperature is supposed to be displayed.

After the thread has completed the steps for converting and displaying the correct data,
the final function it calls is “checkLimits” which is described above. The thread then continues to
run until the application is closed, constantly updating our live line chart.

Finally, outside of the thread, are all of our created components being added to the screen.
This process is shown below in Figure 7.

```java
information.setVgap(10.0);
information.getChildren().addAll(button, currMinDisplay, minUpdate, currMaxDisplay, maxUpdate,  currPhoneDisplay, phoneUpdate, updateButton);
layout.setCenter(lineChart); // Adding all components to window with configurations
layout.setLeft(information);
layout.setTop(text);
Scene scene = new Scene(layout, 1000, 800);
primaryStage.setScene(scene);
// show the stage
primaryStage.show();
```

**Figure 7:** Adding components to the screen

## Arduino Code
For this project we employed Bluetooth communication between the “third box” with the
temperature sensor and the computer that had the temperature data displayed on it. To do this we
had to use two different Bluetooth modules that were each driven by their own arduino. Because
of this we had to have two different source code files.

The arduino that powered the HC-05 Bluetooth module acted as the receiver or master for
the Bluetooth connection and the code that was loaded on the micro controller was rather simple.
The setup of this program includes setting the baud rate or data rate to 9600 bits per second
which is generally the standard value used as well as creating a Bluetooth serial object to use the
SoftwareSerial libraries methods and create a variable to receive one character from the
Bluetooth modules RX pin and print it to the serial monitor. Once everything was set up, the
program would continuously look for data on the RX pin of the Bluetooth module and. If there
was any available, print the data to the serial monitor one character at a time.

The second arduino that drove the HC-06 Bluetooth module along with the LCD,
temperature sensor, button, and switch had far more code behind it. The HC-06 in this case acted
as the receiver or the slave to the HC-05 and the two were configured so that they would only
pair to each other by using the AT commands PAIR, LINK, and BIND on the HC-05. The setup
of the HC-06 Bluetooth module is identical to that of the HC-05 module, however, there is also
setup code for the temperature sensor, serial monitor, and LCD. Pin 7 on the Arduino is
configured to be an input for determining if the button is pressed or not. During the setup, data is
also pulled from the temperature sensor in an effort to make the startup process more seamless.
Immediately in the main loop the “millis()” method is called and the value is stored in the
“currMS” long variable. This is taken for the purpose of determining when a half second has
passed and a new temperature reading needs to be taken. This is determined by subtracting the
previous “millis()” value stored in the “prevMS” long variable from the new “currMS” value and
comparing it to the fixed interval we set, in this case 500ms. If the value is greater than the
interval then the temperatures are taken and the program moves to the next conditional statement
where it checks if the button is pushed. If the button is not pushed then the code sends serial data
to the Bluetooth of the current temperature for transmission to the other circuit and exits the loop.
If the button is pushed the previous data is displayed from the last time the button was pushed or,
if the sensor is unplugged, an error is displayed to the LCD. After the previous data is displayed
the temperatures are read again to ensure they are accurate and up to date and new strings
containing the most recent data are created and displayed or, if the sensor is unplugged, displays
an error to the LCD. Before exiting the loop, the most recent data is sent to the Bluetooth module
for transmission to the other circuit.

The transmitter code also has two helper functions. One called “printToLCD” which
takes two strings from the user and uses “setCursor” and “print” from the LCD library to display
the two strings to the LCD. The second is called “getTemps”. This function requests
temperatures asynchronously in an effort to speed the program up and make it more responsive
to the button push. These functions were created to make the code cleaner by not having repeated
blocks of code in multiple places.

# Hardware Schematics
## Transmitter

![image](https://user-images.githubusercontent.com/83149412/193703214-7fe4d3b2-c5b7-4dfd-8255-80b4d28d6e66.png)

## Receiver

![image](https://user-images.githubusercontent.com/83149412/193703268-c3f270b3-fcae-42b2-b151-ef1fa3f8ee3c.png)

# Breadboard Pictures
## Transmitter Picture

![image](https://user-images.githubusercontent.com/83149412/193703349-199a6e66-e69b-49a2-9b3d-da024ca26156.png)

## Receiver Picture

![image](https://user-images.githubusercontent.com/83149412/193703373-fe21dbfe-e913-4fb4-ba16-05c1a23b9c82.png)

# Software Flow Diagram

![image](https://user-images.githubusercontent.com/83149412/193703483-d2a0b24c-85c9-46db-8067-26d2386204cb.png)

# Design Process and Experimentation
## Hardware Design Process
The Bluetooth functionality was tricky to get working the way we needed it to. After
some brief research we decided to go with the HM-10 Bluetooth module to hopefully
communicate between the circuit and one of our laptops. However, we found that the module
would pair to a laptop but it wouldn't be connected meaning data transfer was not possible. We
then attempted to use the HC-06 module by itself and reached the same conclusion as the HM-10
that data transfer just isn't possible with just that module. After learning that a Windows security update killed compatibility with Bluetooth modules like the HC-06 and HM-10, we decided to
just use a wired connection since we had the system working that way already. We then noticed
that the HC-05 and HC-06 modules can be connected to each other using the 05 as the master
device and the 06 as the slave device and decided to give that a try. We finally had some success
with that configuration and were able to make the “third box” completely wireless and still
communicate with the computer running the graph software in the same way that we were able to
with the USB connected directly to the laptop.

## Software Design Process
Right from the beginning we had no idea what we wanted to run our software on. The
very first idea was to program an application in a language called Ruby, and then deploy the code
to Heroku. This initial idea seemed promising because in other classes we just created a very
simple application with Ruby and Heroku and it seemed very promising. Right away, however,
we ran into trouble rendering pages and getting a graph that would live update to display. More
specifically, we wanted to implement design elements from a source called Bootstrap. This
resource allowed easy integration with complex components. In Bootstrap, there are many graph
elements that seemed very promising to add to our design. Upon further investigation, the time it
took to learn how to do this effectively seemed too cumbersome for our time frame.

Majority of us have had previous experience with the application JavaFX. Java is a very
common and familiar language that we have no problem with programming. The only question
was to see if it was possible to integrate a live updating line chart in JavaFX. After research and
investigation, we discovered it was very possible according to GitConnected.com. This site
provided step by step instructions to set up the skeleton of thread that would run and update a
line chart live.

Now that we had our finalized program to run and how we were going to display a graph,
the only other parts of the project we had to figure out in the software was how to text and how
to communicate with the com port on the computer where our slave Bluetooth device was
sending data.

After very heavy research and investigation, the most efficient and practical process for
receiving the data from the second Bluetooth device was with a local disk buffer. The application
PuTTY provided this function reliably and fast. With a few steps of setup, such as selecting what
file to write to and what com port to receive data from, PuTTY would continuously write to a file
on the local disk with the values it was receiving from the com port. The only downside with
PuTTY, is that once the connection with the com port was interrupted for any reason, the
program would stop. This was a problem with our initial hardware design of just simply plugging
our “third” box into the laptop, but once the second slave Bluetooth device was integrated, there
was constant connection to the com port. This resulted in PuTTY never shutting down.

Finally, after asking around and a quick YouTube tutorial, we satisfied the texting
requirements with Twilio.com. This service allowed us to create a free trial and free number.
There was not a lot of involvement with this setup, but Twilio worked perfectly for what we
needed, and it is a great tool overall.

# Project Retrospective
In the end our project turned out as good as we were hoping for. We were able to fulfill
all but one of the requirements laid out in the project description, that being the virtual button
that toggles the LCD from the line chart GUI. Wireless communication is the biggest area we
could improve on given more time. While we were able to get it working using the two Bluetooth
modules connected to the two different arduinos there were/are better options on how to do it.
Options such as an Arduino board with WiFi built in to it instead of having a separate module
for communication. Another would be a Raspberry Pi, which was something we considered
using however they were a victim of the chip shortage and sold out everywhere or were marked
up in price by a significant amount.

As mentioned in the previous paragraph, the one requirement we were not able to get
working was the virtual button. In the future, to make sure that we meet all the specified
requirements of a project, when we research what software or hardware to use we should make
sure that it's possible to fulfill all the requirements using that combination and if it's not then look
for other options or consider other options that have already been found.

Each team member played a critical role in the design and implementation of the project.
We split our team into two main sections, software and hardware. One group of two (John and
Mitch) tackled the hardware design and the implementation of the two Bluetooth modules and the
Arduino code that went along with it. The other two members, (Isaac and Pamela), integrated the
entire GUI in JavaFX. Both teams followed the “Driver and Passenger” method, meaning one
member would basically work at a time but with the other constantly looking over their shoulder.
This allowed for less mistakes to slip by and better collaboration because two pairs of eyes is
always better than one. The role of driver and passenger would continue to switch, to not allow
any team member to do all of the work. It was very important that each group still understood
what the other was working on and designing, as this plays a critical role in ensuring that our
designs could work hand-in-hand. As far as work load goes, our team was very good at
communicating times that we were all available to work together. Our group avoided any
member working extensively while others were not. We found a way to work together as much
as possible to ensure equal contribution.

For project management, our group used an agile approach. We would start with a plan
then design and develop that plan. After the design and development stage we would move
forward to the testing and deploy stage where we would analyze our design and see if it fits the
necessary criteria. After deploying the design we moved to review where we would reflect on
how our design did or did not satisfy the necessary requirements. If changes were needed, we
would roll back to the develop and design stage and repeat the process.

Referring to Figure 13 - 14 it was clear that we deviated from our original projections.
After running into a few issues with hardware and software, we had to make some changes in the
later weeks of the design process. As a group we learned a lot about time management and
understanding that initial design will not always be the best design. Having to integrate new
hardware in the later weeks of this project was a barrier for us but we were able to work together
to successfully integrate what was needed.

![image](https://user-images.githubusercontent.com/83149412/193703914-fb732c81-e47c-436c-89e6-a8139416f327.png)

**Figure 13:** Original Gantt Chart projections

![image](https://user-images.githubusercontent.com/83149412/193703954-85bd7f49-f793-4f2d-8ffe-fded27e16658.png)

**Figure 14:** Actual Gantt Chart

# Test Plan

|Test Number|Test Description|Test Requirements|Test Results|Notes on Results|
|:-:|--------------------------------|-----------------------------------------|:--:|-------------------------------------------|
|1|The “third box” should be physically robust, meaning it can withstand a fall from workbench height.|The “third box” should remain intact other than possibly a disconnected temperature sensor when dropped from 6 feet. All cables inside the “third box” should remain intact and the “third box” should resume operation as normal.| Pass|After dropping our “third box” from 6 feet, all components remained connected and intact. Device resumed normal operation with no user interference. Testing was not performed for heights taller than 6 feet.|
|2|The “third box” should have a display button|Button should be a press and hold style button for displaying temperature data in Degree Celsius to the LCD.|Pass|When holding down the button on the “third box” the temperature data in Degrees Celsius was displayed to the LCD. Degrees Fahrenheit was also displayed as an added bonus.|
|3|The “third box” should include an on/off switch.|The switch should function as an on/off switch, and when off, the thermometer system should not display temperatures and temperature data should not be available from the internet. When on, the system should return to normal operation with minimal delay and the following functions should be available. The momentary contact button should display the temperature data in Celsius to the LCD, the display should be clearly readable in all lighting, the display should be off when the button is not held down, an error message should display on the LCD if the temperature sensor is unplugged or not working.|Pass|When switched to the off position, temperature data was not available from the internet and was not displayed anywhere. When on, the system resumed normal operation with minimum delay. The correct temperature appeared on the display in Celsius with the press and hold of the button with no noticeable delay and the display was clear to the user in all lighting. When the temperature sensor is unplugged the user is notified via each display. The LCD display did not display temperature data when the button was not held down. Our switch also stopped all other components from functioning to reserve battery life.|
|4|Available data to the web interface when the “third box” switch is on.|The real time temperature in Celsius and Fahrenheit (changed via a switch) should be displayed and updated once every second.|Pass|Our web interface successfully switched between C and F and displayed the corrected temperature in real time, updating every 1 second.|
|5|Available data to the web interface when the temperature sensor is unplugged|When the temperature sensor is unplugged from the “third box” an error message on the web interface should display telling the user “Unplugged Sensor”. Real time temperatures should not be available.|Pass|When the temperature sensor is unplugged, our web interface displayed a data error message to the user and did not display any temperature data.|
|6|Available data to the web interface when the “third box” switch is off.|If the “third box” switch is off then a message for no available data should appear to the user instead of the real time temperature data.|Pass|When the “third box” switch is off, our web interface notifies the user of the data error and does not display any temperature data.|
|7|Virtual Button|The web interface should have a virtual button that can toggle the “third box” LCD display. The button response should be less than 1 second.|Fail|We were not able to set up the virtual button to toggle the LCD temperature display on the “third box” due to a two-way communication error with our Bluetooth modules.|
|8|Available data to the web interface when the “third box” switch is on.|When the computer is connected to the internet and the switch on the “third box” is on, a graph of the past temperature readings from the “third box” should be displayed on the computer screen. The graph should contain data from the past 300 seconds and be available within 10 seconds of the software being started.|Pass|Our web interface was able to display the past 300 seconds of temperature data from the “third box” within 10 seconds of start up via a graphical interface.|
|9|Web Graph specifications|The graph should display the temperature in Celsius and Fahrenheit. There should also be a mechanism for the user to switch between the two units. The top of the graph corresponds to 50 degrees C (122 degrees F) and the bottom, 10 degrees C(50 degrees F). These limits should always appear.|Pass|Our graph was able to toggle between degrees C and F while continuously displaying the required temperature limits at the top and bottom of the graph.|
|10|Graph updating requirements|The graph should scroll horizontally with the latest temperature being displayed on the right side of the screen updating every 1 second with past values displayed on the left of the graph. The graph should have X and Y axis labels.|Pass|Our web graph was able to horizontally update the temperature every 1 second with past data on the left and new data on the right. The X and Y axis were labeled with their respective data descriptions.|
|11|Graph scalability|The total time recorded displayed on the graph should be 300 seconds. The X-axis should be labeled “seconds ago from current time”|Pass|Our graph was horizontally, vertically, and diagonally scalable with the computer mouse.|
|12|X-axis labeling|The total time recorded displayed on the graph should be 300 seconds. The X-axis should be labeled “seconds ago from current time”|Pass|Our graph displayed the total time range and correctly labeled the graphs X-axis.
|13|Missing data|The graph should clearly display missing data if data is missing.|pass|Our graph had clear gaps wherever data was not available.
|14|If the “third box” is switched from off to on when software is running.|When the “third box” is switched from off to on, the temperature data should be available to the web interface within 10 seconds of being switched on.|Pass|Our graph began updating temperature data within 10 seconds of the “third box” being switched from off to on.|
|15|Text message requirements|There should be an interface where you can enter any 10 digit phone number and when a user set temperature max and minimum is exceeded, the phone number should receive a text message notifying the user that their limits have been exceeded.|Pass|When the user enters a phone number and sets the temperature limits they are sent a text message immediately after their limit(s) are exceeded. Also, when a phone number not consisting of 10 numbers is entered, the current phone number is not updated. The temperature limits also must be a series of numbers and not letters. If letters are entered, nothing will change. The user will only receive one text message when their limit is exceeded. They will not receive another text until they go back into a satisfactory state and then exceed the limit again.|
|16|Total range of operation testing|The temperature sensor should display a temperature ranging from -10 to 63 degrees C, and should adjust quickly to warm objects such as a warm hand and to cold objects such as a water-ice mixture.|Pass|Our temperature sensor was placed in a warm hand and our temperature data reflected a steady increase in temperature. When placed in a water-ice mixture, the temperature declines quickly.|

# Source Code
* [Java Code](https://github.com/johnelwart/Projects/tree/main/Senior%20Design%20Projects/Lab1-WirelessThermometer/JavaFXLab1/src/main/java/com/example/lab1)
* [Arduino Transmitter Code](https://github.com/johnelwart/Projects/tree/main/Senior%20Design%20Projects/Lab1-WirelessThermometer/ArduinoLab1/Lab1)
* [Arduino Receiver Code](https://github.com/johnelwart/Projects/tree/main/Senior%20Design%20Projects/Lab1-WirelessThermometer/ArduinoLab1/ReceiverCode)