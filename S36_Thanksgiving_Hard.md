[Home](Home)

![](https://github.com/johnelwart/Projects/blob/main/Java%20Projects/S36_Thanksgiving_Hard/ThanksgivingUML.png)

### Problem Statement
The goal of this project is to create an algorithm to optimize the enjoyment of each food based of the stomach capacity provided.

### Developer Documentation
This project has a total of 5 classes to it. Starting with Food.java, this class contains the instance variables for each Food item. Each Food instance has a stomach volume, enjoyment value, and name. The class also has getters for each of the instance variables to be used in other classes. The ThanksgivingComparator class contains a compare method that takes in two Food objects and finds the volume to enjoyment ratio for each of the objects then compares the two ratios to sort the ArrayList created in the Thanksgiving class in descending order. Moving on the the Thanksgiving class mentioned earlier, this class has a method called "findMax" which takes in an array of Food objects and the total capacity from main or the test cases. The method creates an ArrayList and adds each element from the array to the ArrayList. The ArrayList is then sorted using the compare method mentioned earlier in descending order by their volume to enjoyment ratio. The method then goes through the list and decides how much of each food to optimize enjoyment by subtracting that foods capacity from the total capacity until its less than that food type. In this loop it also adds that foods enjoyment to the total enjoyment and prints out the food that is  added. The method returns the total enjoyment calculated by the program. The ThanksgivingMain class contains the driver method that has the user enter values for each food item and the total stomach capacity. It then calls the "findMax" method using the food array it creates and the stomach capacity enters to find the optimized enjoyment.

### User Documentation
This program asks the user to enter a volume and enjoyment value for each food item and then the total stomach capacity. Once all the required info is entered, the program does the rest of the work behind the scenes and outputs the optimized enjoyment level.

### Source code
[Source code](https://github.com/johnelwart/Projects/tree/main/Java%20Projects/S36_Thanksgiving_Hard/src)

[Test code](https://github.com/johnelwart/Projects/tree/main/Java%20Projects/S36_Thanksgiving_Hard/Test)