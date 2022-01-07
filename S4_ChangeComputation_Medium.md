[Home](Home)

![](https://github.com/johnelwart/Projects/blob/main/Java%20Projects/S4_ChangeComputation_Med/ChangeTestUML.png)

### Problem Statement
The purpose of this program is to allow the user to input the amount they paid in USD and the program tells the cashier how much change to give in Euros. The program must also display how many of each bill/coin to give.

### Developer Documentation
The "Change" class takes input from the user for an items price and how many of each bill they paid with. To calculate the total amount the customer paid with, the method calcTotalAmt is called. Inside the method, each parameter that represents the number of each bill is multiplied by its respective value. At the end of the method, the total amount is returned to the main program and is used to confirm that the customer paid enough to cover the items price. If they didn't, the program asks the user to re-enter the amount of each bills. Once the customer pays enough, the change in USD is calculated and that value (if there is any) is passed into the calcChange method. The calcChange converts the value passed in into Euros and then calculates how many of each bill is to be given back as change by storing the values in an integer array and returning that to the main function for it to print out. I casted the euroChange double to an int to get rid of the extra decimal places that doubles contain so all the conditional values are multiplied by 100.

The "ChangeTest" Class simply runs some tests by inputting programmer defined numbers into either of the methods and checks if it is equal to the value expected by the programmer. ChangeTest tests both calcTotalAmount and calcChange.

### User Documentation
This program is very simple for the user to run. The only input it needs from the user is the total price of the item the customer is wanting to buy and how many of each bills the customer paid with. After that information is entered, the program does the rest of the work for the user.

### Source code
[Source Code](https://github.com/johnelwart/Projects/tree/main/Java%20Projects/S4_ChangeComputation_Med/src)