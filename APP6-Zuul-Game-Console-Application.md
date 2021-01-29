# App06: Zuul Game Console Application
*[Start by creating a GitHub repository by Using This BlueJ Template](https://github.com/BNU-CO452/App06-Zuul)*    
*[Start by creating a GitHub repository by Using This IntelliJ Ultimate IDEA Template](https://github.com/BNU-CO452/IJ-App06-Zuul2)*
## Description (10 Marks)
*The student should replace this description with a full description of the completed game* 
   
This game is based on the classic console based game  *Colossal Cave Adventure* by Will Crowther (1975) see
* [Colossal Cave Adventure Play Through](https://www.youtube.com/watch?v=O3etkSoHrR8&ab_channel=GladeSwope)   
* [Colossal Cave Adventure Short Play](https://www.youtube.com/watch?v=sfGrPM5Bxeo&ab_channel=FridayNightArcade)   
* [Colossal Cave Adventure Clone GitHub Repo](https://www.youtube.com/watch?v=UFu1WGJP6rQ&ab_channel=RedHatDeveloper)  
* [GitHub Repository](https://github.com/tvall43/open-adventure)   
* [Play the Game](https://www.amc.com/shows/halt-and-catch-fire/exclusives/colossal-cave-adventure)
## User Requirements
You have been tasked with creating a new small version of Zuul to use as proof of concept.  
For this purpose you game should contain a minimum of 8 rooms for individual programmers,  12 rooms for a team of two and 16 rooms for a team of 3.  
The game prototype must include the following new features:-
1. Add a Player object with energy and a score.
2. A set of Items that the player can pick up and use (minimum of 3 individually, 5 teams of 2, 7 teams of 3)
3. A Map object that contains a set of interconnected rooms
4. An increased set of recognised command words (minimum of 4 individually, 6 teams of 2, 8 teams of 3)
5. A clear single objective.
## Example Zuul Rooms
![Zuul Starting Rooms](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/Zuul-00.jpg)
## Example of Game Requirements
The game consists off 16 rooms and it is a similar game to the classic Calossal Cave Adventure and the objective is to find all the items that are hidden in the rooms. The player gathers points for each item they find, all the items give different points and the main objective is to escape from the map through the woods which is the final room.
### Item List
1. Axe
2. Burger
3. Drink
4. Torch
5. Backpack
6. Bandages
7. Gun

## Software Design
### UML Use Case Diagram (20 Marks for 10 use cases)
*The student should add a use case diagram summarising the functionality of the game* 
![Use Case Diagram](https://github.com/galimir2/App06-ZuulGame/blob/master/app6%20uml%20user%20diagram.JPG)  
### UML Class Diagram (20 marks for 10 classes)
*The student should replace this class diagram with a class diagram of their completed game* 
The design must be an extension of this basic design.   
![Basic Design](https://github.com/galimir2/App06-ZuulGame/blob/master/app%206%20diagram.png)
*The student should include a more detailed Class Diagram *
## Black Box Testing (40 marks for 20 Black Box Tests)
*Each member of the team must product at least 10 Black Box tests and a minimum of 20 in total*
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|    
| 01 | North from home  | "Go North" from home  | Enter Outside | You will go north and enter outside | It works |    
| 02 | East from Outside | "Go East" from outside  | Enter Park | you will go east and enter the park | It works |    
| 03 | Wrong Direction | "Go south" from home | No door | There is no door! | It works | 
| 04 | Look for item | "Look" | Items in room | You found the axe | It works | 
| 05 | Take item | "Take" | You have picked up the axe | You will pick up the axe | It works | 
| 06 | Statistic change | "Your Statistics" | Score should change | Your score has changed | It works | 
| 07 | Take item | "Take" | You have picked up the axe | You will pick up the axe | It works | 
| 08 | West from Park | "Go West" from Park | Go back outside | You went back outside | It works | 
| 09 | Take item | "Take" | You have picked up the axe | You will pick up the axe | It works | 
| 10 | Help | "help" | "Your command words are" | You will get a list of commands | It works | 
| 11 | Introduction | "Welcome to the Zombie Apocalypse..." | The introduction should pop up  | The introduction showed up when the game was run | It works | 
| 12 | Wrong command | "hello" | Error message | "I don't know what you mean..." | It works | 
| 13 | Go without direction | "Go" | Should ask you where | "Go where?" | It works | 
| 14 | Pick command | "Pick" | A wrong command comes up in help list | Wrong command was displayed | It works | 
| 15 | Functional Rooms | "Look" | Tells you that there are no items | Items in room: None | It works | 
| 16 | Take | "Take" | You have picked up nothing | You won't pick up an item and the score will not change | It works | 
| 17 | Functional Rooms | "Go North, East, South, West" | All the rooms should be working | You are able to go in all the rooms | It works |
| 18 | Ending message | "Exit" | Ending message should show up | Ending message shows up | It works | 
| 19 | Running the game | "VOID Run" | The game should start | You will start the game | It works | 
| 20 | Quitting the game | "Quit" | The game should close | The game closes | It works | 
[Testing.txt](https://github.com/galimir2/App06-ZuulGame/blob/master/App06-ZuulGame/Testing.txt) 
## Game Walkthroughs (Testing 40% of total)
*To test the game each member of the team must produce one example walkthrough of playing the game such as the one shown below.
These walkthroughs should include*
1. Going into each of the rooms
2. Winning the game
3. Loosing the game
4. Picking up each item
5. Using each item
6. Using each command word
7. Updating the player status and score
   
![Example Game](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/Zuul-01.jpg)
## Programming Issues (20 marks for 10 issues)
*Each member of the team must have posted at least 3 issues and a total of 10 issues*
1. Health doesn't change.
2. Was displaying null instead of the item change.
3. Points were not adding to the score as you progress through the game.
4. Rooms weren't changing.
5. Direction problems (North, South, East, West)
6. Items were not getting picked up, it was still in the room after leaving.
7. Command word take was not working.
8. Ending wasn't working, game carried on.
9. Failed ending wasn't working, carried on the last room but you can't move.
10. Map wasn't working, didn't show up when asked to.
## Application Evaluation (10 Marks for 5 improvements)
*An evaluation with list of at least 5 ways the game can be improved or extended.*
1. Maybe have a more advanced storyline for the user to enjoy.
2. Add monsters into the game to make it more fun.
3. Add the command word "drop items" so that the user can decide what items they do or do not have in their inventory.
4. Add a lock command on certain rooms so that you need to go through the game a specific way to make it harder. 
5. Add a more advanced map to make it easier for the user to read.