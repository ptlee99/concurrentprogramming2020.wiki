# Project Progress Report
### Date: **Week 7**
Progress:

1. Brainstorming with team members, understanding the question and requirement, plan the project, distribution of tasks.
2. Arrange the date with Lee to have further discussion.

***

### Date: **Week 8**
Progress:
1. Discuss with Lee Peh Ting on the classes, methods and variables needed in the project.
2. Research suitable data structure to use in the project.
3. Discuss the Class Diagram with Lee Peh Ting such as the multiplicity and association.

**Issues encountered and solution:**

**Issues:** 
1. Difficulty in choosing a suitable data structure to store the points to the player
2. HashSets upon research is not thread safe

**Solutions:** 
1. Discuss all the advantages and disadvantages of all the available data structures that can be used and choose the best
2. Search the Internet on how to make HashSets thread safe


***

### Date: **Week 9**
Progress:
1. Worked on the Player class.
2. Added a conditional statement to compare variable n and t in Game2 class (Driver class). 
3. Added Player object in Game2 and Thread Pool to create a thread of players.
4. Added a getter in the GameTimer class to get if the time is up or not.

**Issues encountered and solution:**

**Issues:** 
1. Cannot stop the thread when the attempt is 20 and above
2. Unable to determine if the coordinate points from the available hash set once the coordinate is taken.
3. Multiple ConcurrentModificationException error during the execution of the code.
4. Difficult to stop executing the code once the game time is up.
5. Difficult to end the game when one thread finishes first.

**Solutions:** 
1. Separate the condition of the while loop; the attempt condition is in the while loop meanwhile the game time condition is added in the if statement inside the while loop.
2. Use Iterator to loop through the coordinates and check the coordinates to the pointTaken set. If the coordinates cannot be added into the set, the player takes the point by adding it to their own playerPoints set.
3. Add a try catch in the pickPoint method.
4. Define a GameTimer object in the run method of Player and set up a getter to determine if the time is up in the GameTimer class and call the method in an if statement.
5. Use Interrupt in the run method of the Player class.

***
### Date: **Week 10**
Progress:
1. Updated the Player class.
2. Updated the Game2 class (Driver class).
3. Demo the partially done code to all the team members to elicit feedback. 

**Issues encountered and solution:**

**Issues:** 
none

**Solutions:** 
none

***
### Date: **Week 11**
Progress:
1. Meeting with Lee to discuss about the solution to fix the long float number in the Points class.
2. Waiting the progress feedback from other team members.

**Issues encountered and solution:**

**Issues:** 
none

**Solutions:** 
none

***

### Date: **Week 12**
Progress:
1. Waiting the progress feedback from other team members.

**Issues encountered and solution:**

**Issues:** 
none

**Solutions:** 
none

***
### Date: **Week 13**
Progress:
1. View the completed code.
2. Discuss with Lee on how to distinguish players' edges.
3. Record part of the submission video and submit to the group leader for editing.

**Issues encountered and solution:**

**Issues:** 
1. Unsure how to set the colors to different players.

**Solutions:** 
1. Use random to generate random colors for each players' edges.