[Home](Home)

![](https://github.com/johnelwart/Projects/blob/main/Java%20Projects/S5_Scoreboard_Hard/ScoreboardUML.png)

### Problem Statement
The goal of this project is to design a scoreboard that can keep track of scores from different sports using polymorphism.

### Developer Documentation
The Scoreboard and game classes hold instance variables that are printed out to the scoreboard. These variables include items like the team names, the scores for each team during the game, the current period, etc. The classes also contain methods that are unique to each sport such as processing the choice entered by the user or checking if the game is over at a certain point as well as methods that are not unique to each sport and can function the same regardless of which sport is chosen. In scoreboard, this includes the addScore method that adds points to the score for whichever team is specified and getWinningTeam which determines the result of the game when the game ends and returns the winning team or indicates if its a tie. Each of the sport classes contain their own specific String arrays that contain the choices that are to be printed out by the main class as well as an array of ScoringMethods that lists all the scoring methods and how many points they are worth. Each of these arrays are passed to the Game class when the constructor is called to for the specific sport class. These classes also implement the abstract methods listed in Game. ScoringMethod simply has a constructor that sets the amount of points as an instance variable and also has a getter method to get the number of points for each ScoringMethod object. ScoreboardTest is where all the printing to the screen occurs and also allows the user to interact with the program.

### User Documentation
This program is very simple to operate. When the program begins, it asks the user to enter the home team name as well as the away team name. After those values are entered, it provides a numbered list of the sports that are supported by the program and asks the user to choose an option from the list by entering the number of the sport they wish to choose. After they all the game info the chosen sport begins and the list of choices for that respective game is printed to the screen in the same format as the sport choices. input from the user is also read in the same way as the sport choice. The program continues until the final period of play is ended where the program prints out the final score as well as the winner of the game.

### Source code
[Source Code](https://github.com/johnelwart/Projects/tree/main/Java%20Projects/S5_Scoreboard_Hard/src)