[Home](Home)

![](https://github.com/johnelwart/Projects/blob/main/Java%20Projects/21-14_PostFixEval_Hard/PostFixUML.png)

### Problem Statement
The goal of this project is to create a simple calculator using stacks. The program reads the values into a stringBuffer to process using the operation provided.

### Developer Documentation
The PostFixEvaluator class provides the creation of the stack to hold the integers and operations typed by the user. It also contains the functions for each of the operators specified in the problem description as well as a few different commands the user can type in such as "inspect" to view the current elements of the stack as well as "clear" to wipe the stack clean of everything in it currently. The user can also end the program using "end". The class also contains the processLine method which is where the appropriate operation or command method is called based on user input. The PostFixTest class prints to the output window and also passes the line entered by the user that contains the values and operations entered by the user into the processLine function and prints out the result once its done.

### User Documentation
When the user runs this program, the instructions on how to use this program are printed out at the top on how to use the program and what they can do with it. The inputs should be entered as x-value [space] y-value [space] operation and once the enter key is hit the program calculates the total and prints the result to the screen. The user can enter "clear" to clear the stack, "inspect" to see the current values on the stack, and "end" to end the program.

### Source code
[Source Code](https://github.com/johnelwart/Projects/tree/main/Java%20Projects/21-14_PostFixEval_Hard/src)