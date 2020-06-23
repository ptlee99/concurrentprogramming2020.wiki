Project Progress Report
-------------------------------------------
Week: **Week 7** 

Progress:
1. Brainstorming with team members, understanding the question and requirement, plan the project, distribution of tasks.
2. Create GitHub and update the Wiki.
3. Arrange the date with Mahirah to have further discussion. 

-----------------------------------------------------
Week: **Week 8**

Progress:
1. Discuss with Mahirah, derive the class, object, and variable needed in the program.
2. Research suitable data structure and technic to use in the project.
3. Discuss the Class Diagram with Mahirah.
4. Discuss and distribute the Class with Mahirah for coding. 
5. Draw the Class Diagram.

Issues encountered and solution:
1. Lack of knowledge regarding the data structure. We have no idea which data structure should be used in the program. After research, we decided to use HashSet with synchronizing. 

About HashSet:
- no duplicate values
- unorder collection
- not thread-safe. Use synchronize concurrent access to HashSet in a multi-threaded environment. 

-------------------------------------------------------------
Week: **Week 9**

Progress:
1. Working on Points class.
2. Complete for Points class.
3. Scanner and generate random points in main program.
4. Complete the GameTimer class.
5. Update Class Diagram.
6. Complete the Coordinate class.

Issues encountered and solution:
Issues 1: HashSet 
- HashSet can only keep one data (e.g. integer/float) but we need to keep (x,y). 
- Solution: Create own class (Coordinate) to keep value x and value y.
- overriding the equals() and hashCode() in HashSet
- Solution: By reading the documentation regarding HashSet, the method hashCode() will always be loaded first to verify the variable's value. If the variable's value duplicated means the data may exist in the Set. The equals() method load to verify the value of the object. This is because hashCode() is verifying the object location not value. Benefit on fast searching. Thus, in the Coordinate class, the equals() method will verify value of X and Y. 

Issue 2: Random 
- Random class can only create float between 0 to 1 (nextFloat)
- Solution: Use .nextFloat*MAX_X or MAX_Y. This can set the boundary of X and Y to ensure that the created point will not out from the Grid. However, in this case, we assume that X and Y always a positive value. 

Issue 3: Data Type for HashSet
- HashSet only able to insert one single value into the set. However, coordinate needs the value for X and Y, which are two values.
- Solution: Create a generic class Coordinate which holds two values (x, y).

Issue 4: Long Float number
- The randomly generated float number is too long, needs to round it into 2 decimal places.

-------------------------------------------------------------
Week: **Week 10**

Progress:
1. Continue to find the solution for Issue 4 last week.
2. Follow up the program code with other members.
3. There are some problems during the meeting, update the program code to fix the problem. 
4. Demonstrate and explain the program code/ flow. 

Issues encountered and solution:
Issue 4: Long Float number
"
x = rand.nextFloat()*MAX_X;
x = (float)(Math.round(x*100.0)/100.0);
"
Tested with several test cases. Program code stated above able to produces the expected result (rounded to 2 decimal places). However, if the Max and Min range for the X variable is small, it will cause an error where some of the generated random number is looks the same. Example below may explain the situation:
Generated number without rounded function : (0.1836121, 0.1644879)
Generated number with rounded function: (0.20, 0.20)
Currently solution is continue the progress (building GUI/Interface) without the rounded function or put a wide range of the Max and Min. 

-------------------------------------------------------------
Week: **Week 11**

Progress:
1. Meeting with Mahirah to discuss about the solution to fix Issue 4.
2. Waiting the progress feedback from other team members. 

Issues encountered and solution:
Issue 4: Long Float number
Suggested solution: Use double datatype and test again. (Not tested yet).
Solution: x = (float)(Math.round(x*100.0)/300.0);

-------------------------------------------------------------
Week: **Week 13**

Progress:
1. Meeting with YingShan and discuss the current progress and problems.
2. Update the code for the ResultGUI.
3. Program the Drawing progress of the threads. 

Issues encountered and solution:
Issue 5: Every element in a window (Label, Button, etc) stack together, the interface is unreadable.
Solution: StackPane is used. Change the StackPane to GridPane.

Issue 6: Cannot differentiate the threads.
Solution: Use Random to generate a random number for RGB. Colored the stroke for each player. 

-------------------------------------------------------------
Week: **Week 14**

Progress:
1. Meeting with team members. Final touch up. 