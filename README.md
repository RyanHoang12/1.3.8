# 1.3.8

BACKLOG:

Day 1:
  Completed the TODO's on the starter file for JavaCraps


Day 2:
  Scanner Initialization and input handling: Initialized Scanner input = new Scanner(System.in) on line 10 and used Math.random for the dice, casting it into an int.
  
  <img width="645" height="78" alt="image" src="https://github.com/user-attachments/assets/8a55a532-d491-43a0-8c74-0fd751ba5715" />
  
  <img width="546" height="90" alt="image" src="https://github.com/user-attachments/assets/bd842c42-8c9e-4408-b9a8-b6febfdb5d1b" />

Day 3: 
  Completed logic for Substring end index for first initial, and substring with random start and + 3 for mastery check, using Math.random multiply by length
  
  <img width="585" height="122" alt="image" src="https://github.com/user-attachments/assets/76919442-e14c-4749-a3b5-4ceaa3504cea" />

  <img width="837" height="136" alt="image" src="https://github.com/user-attachments/assets/29695094-3ce1-4216-bc9f-d35e90d532a8" />


# How do you play Craps?
First, everyone rolls two dice. The Highest roller sets the bet amount, and all other betters must match the bet. On the Come Out Roll, The Roller bets on "Pass", which is either a 7 or an 11. All others bet on "Crap", aiming for a 2, 3, or 12. If the first roll is not any of those mentioned numbers, the rolled number becomes "The Point". Pass bets win if the Roller now rolls the Point before hitting a 7, while Crap bets hit if the Roller hits a 7 before the Point.

# When does a Player Win?
A player either wins on the come out roll from hitting a 7 or an 11, or from rolling the point before rolling a 7.

# What code components are necessary to build the game?
Scanner object is needed, Math.random for the dice, and if statements to check if the dice rolled the right numbers. 

# Where does DeMorgan's law apply to this logic? 
DeMorgan's law checks if the currentRoll isn't the point and currentRoll isn't 7. We use DeMorgan's through !(a||b) rather than (!a && !b).




  

