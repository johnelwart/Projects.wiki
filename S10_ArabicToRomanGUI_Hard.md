[Home](Home)

![](https://github.com/johnelwart/Projects/blob/main/Java%20Projects/S10_ArabicToRomanGUI_Hard/ArabicToRomanUML.png)

### Problem Statement
The object is to create a program that uses 2 text windows to convert Arabic numbers to roman numerals and vice versa.

### Developer Documentation
The "ArabicToRoman" class is the backbones of the GUI project, it contains the constructor name the JFrame "Arabic to Roman" as well as the two JTextAreas named "arabicNumber" and "romanNumeral". It also specifies the text style of each text area and adds a key listener to each area. The keyPressed, keyReleased, and keyTyped are used to handle any key event that the key listeners pick up on. For this project I only used the keyReleased method. Inside the method, the program first checks if the key that was released is a valid key to add to the output, if it is the program continues, if it isn't, its ignored. The program then checks if the input was "backspace" if it is, the method deletes a character from the string, if its not, the program continues to the else portion. If the key pressed is a valid character for the program, its added onto the input string, validated, and then passed into the convert function. If the input was typed into the arabicNumber area (left) its outputted on the right and vice versa if the input is from romanNumeral (right). Note that either Arabic numbers or roman numerals can be entered in either one despite the names. The validate method takes in the input from a text area as a parameter and converts it into a character array. That character array is then run through a series of conditionals to check if it contains any invalid sequence of characters. Examples would be "XXXX" should be "XL", "IXI" Should be 10, or "VM" should be corrected to "MV". the input string is manipulated throughout the function if any of these conditions apply and then returned to the keyReleased method. The convert method converts the input string to a character array and checks if the first digit is a number. If it is, it puts the value of each digit into its own variable based on how many digits are in the string. The variables then go through conditional statements to correctly assign them with the right roman numeral. The output for the roman equivalent is reached by concatenating parts throughout the program. If the input is a roman numeral, the character sting goes through conditionals that add onto a variable which accounts for the special cases such as CD equaling 400. The output string is then assigned the value of outputNum and passed back into keyReleased to be set on the opposite text area.

The "ArabicToRoman" class simply creates and defines properties of the JFrame and also sets it visible so it shows up on the screen.

### User Documentation
The user of this program can enter Arabic numbers (1, 2, 3, 4...) or roman numeral (I, V, X...) into either text area and the program will do the rest of the work for them. The values have to be between 0 and 3999 however.

### Source code
[Source Code](https://github.com/johnelwart/Projects/tree/main/Java%20Projects/S10_ArabicToRomanGUI_Hard/src)