The following is a copy/paste from my manual. It lacks formatting and images.


Kevin Bagnato

March 20, 2020

CMPS 366

Dr. Kumar

5 Crowns: Java Android Manual

Bug Report
-	The game state is obscured during the first serialization. The subsequent attempts will work correctly (i.e. the first game to be loaded needs to be loaded twice) 
-	Card information disappears after serialization (e.g. a help description would be “You should  draw from the discard pile to use it in a book of  s.”
 
Features
Missing:
-	Rounds (besides 1) do not begin with the winner of the previous round.
-	The round loser cannot make a move after the round winner goes out. The console prints “One last move is offered” but the round ends and the Next Round button available.
-	Points are not added to players’ score due to rounds not properly ending
-	The game does not end after the last round due to rounds not properly ending

Extra:
-	The serialization activity shows a list of all the saved games in internal memory. They can be viewed before loading or deleting.

 
Class Descriptions

There are three activities - Main, CoinToss, and Serialize - which make up the view for the app. They each have a corresponding controller file. The model is comprised of the remaining classes.

Assembler

This class acts as the brains for the players by determining the best possible books/runs. It includes static functions for determining if a given hand (vector of cards) is a book or run; to get all possible books and runs from a given hand; to sort the given hand prioritized by face or by suit; to get the best set of assemblies with the lowest possible score of the remaining hands; to get the hand returned in order of the best assemblies followed by the remaining cards. 

Card

This class represents a single playing card with a suit, face, and wildcard status. It is Parcelable to be passed between activities, although that functionality is no longer used.

CardDealer

This class is used to set up the Cards in a Round. It creates two complete Decks and deals the client a random card when asked.

CoinTossActivity

This is the controller for the Coin Toss activity. It will randomly ‘flip’ a coin and present the user with two buttons (aside from Start Game) to predict the outcome. The result (user is correct/incorrect) is added to the intent to start the game.

Computer

This class is a child of the Player class. The Computer overrides drawCard and discardCard using logic from the Assembler to make its decision. It has an extra class variable to store the reasoning behind its last move). 

Deck

This class creates a full set of Cards based on the Deck’s constant set of suits, minimum and maximum faces. It builds out a full deck and can update the wildcard status of each card.

FiveCrowns

This is used for developing the model’s code in Eclipse.
Game
This class, which serves as the model, manages the Players and the Round to play through a complete game. Its only functionality is to load the next round since most game processing has been moved to the controller. Like Card, it is Parcelable although this functionality is not currently implemented. 
Human
This is a child of the Player class. It contains simple help methods which return a string instructing the user which choices the Assembler suggests.

MainActivity

This class serves as the controller. It maintains the state of the game with boolean flags (e.g. userIsSelectingPile) and by enabling/disabling buttons appropriately. It listens for events and, when appropriate, processes game logic by telling the model to update (e.g. when the discard card is clicked, it will determine if the user should be drawing a card and continue with the game is so). It will update the View when the model changes. This class will also set the first player returned from the Coin Toss activity and load games returned from the Serialization activity.

Player

This class represents a single Player by maintaining a score and a hand of Cards. It has functionality to pick up and put down from given piles; to determine if they can go out; to go out entirely; to offer help to its children classes.

Round

This class coordinates a full round between players and card piles.

SerializeActivity

This class is the controller for the Serialization Activity. It displays a list of games beginning with the current game and followed by the games saved in internal memory. The current game can be saved and the loaded games can be saved or returned to the Main Activity.

 
Project Log

October 23
-	Install Android Studio, establish virtual device, run ‘Hello World’ program (45m).

October 24
-	Draft app GUI on MS Paint (10m)
 
All Decks will have horizontal scrolling enabled.
The Log of Game Messages will have vertical scrolling. 

October 25
Learning how to build an app with https://codelabs.developers.google.com/codelabs/build-your-first-android-app/#4

October 26
Continue working on first project to understand Android. 
Tip: Using the bias attribute instead of margins or padding results in a nicer layout on different screen sizes and orientations.

October 27
Continue learning Java Android by adding more buttons and functions to my first app 
https://codelabs.developers.google.com/codelabs/build-your-first-android-app/#7
(30m)

Attend Sunday lecture to begin building Java model. In Eclipse (Java, not Android) we build Card, Deck with shuffle, CardDealer, Player, Round
I will create a CardDealer object rather than creating 2 decks, 
Round can now create 2 Players and deal the appropriate amount of Cards to each player.
Initialize discard and draw piles
Step user through game
(5 hrs)
Document methods (20m).

November 3
Finish building My First App from the link below (15m). Now that I have a rough idea on making an app, my next step is to create the view for my project. Before implementing images, I’ll work on the visual console output.
-	Start app in landscape by default by adding a definition to my main activity (10m)
-	Review Java code from Sunday lecture and debug null pointer exception. (5m)


November 4
Correct “Player” and “Computer” in round.toString (it was previously swapped) (10m)
Add “Next Player” to round.toString (5m)
Create Round.decalreRoundWinner which will calculate the sum of the values of the Cards in the next player’s hand
-	Create Player.getPointsInHand() which is self descriptive (10m). Call it to return from Player.play. Test method (5m).
-	Create Card.getValue which returns 1-13, 20, or 50 as it should (10m)
Working on assemble()
-	Create Player.assemble which takes a vector of integers which will be assembled (15m)
-	Create Human.assemble which asks the user for a list of integers (10m)
-	Create Card.isJoker() (5m)
-	In Player.assemble, check if the cards in the given list are a book (10m)
-	In Player.assemble write pesudocode for run (20m)
TODO validates all input (they currently all expect integers)

November 6
Finish the ‘run’ portion of Player.assemble (15m)
Create book and run methods with code from assemble (5m)
Found new issues in run() - when checking the next card, I look at hands(i+1) - this is not the same as the next index in cardsList (which holds the indices of cards to check) (15m).
Restructure run, it now works as it should (45m)
Looking ahead, I’ll need to use assemble to somehow flag the cards in hand that they are part of a book or run. When I write goOut, it’ll use these flags to print them as assembled
Create Round.serialize() which asks the user to save/load/continue(5m)
Create Round.save() which uses FileReader to save the toString string in a user-given file with help from here.https://stackabuse.com/reading-and-writing-files-in-java/ (10m)
Create Round.load() which uses FileWrite but still needs to be completed (5m).

November 14
Meet with peers to grasp a better understanding of Java Android (activities, layouts, etc) (60m).
Create first event listener, showing a toast when the discard pile is clicked. (20m).

November 15
Begin working on Serialize
	Create serialize activity with save, load, back buttons (10 m)
	Add event listeners to switch between main and serialize activities (30m).

November 16
Create custom card PNGs in Photoshop (70m)
Add 3S, card back to app as image buttons to see it in on-screen (30m)

November 17
Learn how to dynamically change the ImageButtons to display a given card (30m).
Create draw pile and discard pile with labels which change when clicked (30m).
Begin researching Fragments, which will be used to create UI of the Player’s hands, draw pile, and discard pile. (25m).

November 18
Fix app crashing on startup due to buttons being declared outside of their method’s scopes (25m).
Being working on Controller.java to update the model including card piles, round number, and players hand (60m). It crashes when ran.

November 19
Fix app crash - the buttons must be defined in the function they are used, not outside. (20m).
Destroy Controller.java and create Game in MainActivity - now it can update the cards in each player’s hand and the draw/discard piles based on the model (60m).
 
The Cards are populated when ‘Test!’ is clicked. Cards in hands can be scrolled horizontally.
Meet with peers before class, get tutored for help with 5 Crowns (30m).
	
November 23
Put in a few days of work without logging anything. (4 hrs). I combined the View and the Controller, creating the Game during onCreate. Created updateBoard which dynamically updates the hands, draw and discard piles with ladders of getters (e.g. game.getRound().getDrawPile().toString() for the scrollable list of cards).
‘New Game’ will start the CoinTossActivity, randomly deciding heads or tails which the user chooses. The result is returned to the MainActivity.
 
The app initially displays the card backs.
Add containers (ConstraintLayout) to the MainActivity to contain the computer, human, draw piles. (20m).
Add update Jokers images and add to deck to code (20m).

November 24
Reorganize UI (60m)
Add Move and Help buttons (10m).
Draw and Discard Piles are printed to the console when printed (10m).
Add safeguards to prevent app crashing when the piles are printing before the game is instantiated. (5m).
Create Computer class with card selection logic from previous project (45m).

Populate SerializeActivity by passing the string as an extra with the intent (25m).
Try to move game.play() into the move onClick listener (30m)

November 26
Create Next Round button which deals cards and creates a new Round. (25m).
Update UI with more containers (20m).
Limit rounds to 13 (10m).
Create Round.move() and rotate players (30m)

November 27
Computer will draw and discard cards to the top of the discard pile (15m).
Add container for buttons, convert from Table or Constraint (20m).
Create unique IDs for the human’s cards in hand, print ID when clicked. (60m).

Need to find a way to print computer’s reasonings to the console

December 4
Minor code cleanup over the last week. (~60m total)
Major code cleanup. (25m)

December 5
Current problem is my loops in game.play() -> round.play() -> player.play(). I need to break up player.play, which contains Draw, Drop, and Go Out. These should be separate functions in order for this event-driven program to operate properly. Instead of having a Move button, I will have Draw and Drop buttons, which will be enabled/disabled when appropriate. The Computer player will move automatically, opposed to when Move is clicked. (thinking out loud here)

Diagram (25m)

 

 
Establish flags, userIsSelectingPile and userIsSelectingCard to let the onClick listeners know what stage the round is in. The user can now successfully pick a Card by clicking either pile. Players alternate by clicking the Move button. (45m).
The user now selects and drops a Card. Player’s alternate, beginning their turn when the user clicks Move. Sometimes the cards in the human hand are not updated (60m).

January 9
I created a function to remove books from a hand (jokers/wildcards excluded) in my CPP project and am bringing it to my app
•	convert code from cpp to java (30m)
•	replace old code for going out (30m)
Organizing the timing of buttons, i.e. when Help, Go Out are enabled during gameplay (20m)

January 17
Program MainActivity.goOut to start a new round if the user can successfully go out (10m).
Update remove runs to match CPP code (20m)
Update deck sort to bubble jokers to the end (15m).
Add Jokers to removeBooks (it was already in removeRuns) (5m).
Moved code from Player::goOut to Player::assembly which returns the smallest deck and goOut returns a boolean if the hand from assembly is empty (30m).
Create Human::helpDraw and helpDrop which return a String to test functionality. Still need to implement ’AI’ for the computer and help (10m).
Fix bug where help deletes cards from the user’s hand (it was creating an alias of the hand, not a copy) (15m).
Make Player::assemble static so we can use it without being attached to a player (5m)
In order to print assemblies I’ll need to get them from the Player. This means creating assemblyToString along with removeBooks/RunsToString (which is awful code policy but it doesn’t need to be perfect it just needs to work).
Implement decision making for helpDraw and helpDrop (20m).
Fix bug where assembly logic gets stuck in an infinite loop (15m).
Print when computer goes out (10m).
Work on serialization by hardcoding but run into wall when trying to add a Game to an intent (20m).

February 10
Update Java files with new CPP code (3 hrs)
Update MainActivity to be compatible with new backend (1 hr)
Program crashes when trying to make a move, specifically discarding. Update algorithm. Program enters infinite loop (20 m).

February 13
Move Java code to eclipse to figure out bugs. Assembly code doesn’t translate seamlessly because my CPP code would modify the hand passed by reference, so I create getAllAssembles to go along with removeAllAssemblies.
get[First/All][Books/Runs] is now working properly by making the object passed final. Change remove[First/All]... to use getters and delete what is found (30m).
Find that the sort methods are removing Cards from the hand. I was creating an alias, so now they work off a dynamic copy of the hand
Remember the missing features of the app: serialization, manually sorting the hand. I’ll attempt to implement the recursive assembly algorithm Dr Kumar taught me the other day
Implement getAllAssemblies from scratch, there’s some duplicates but it works (1hr)
Try to make sense of the recursive algorithm (30m)
Improve getAllAssemblies by including jokers regardless of location (60m)

February 14
Implement a hardcoded serialization loading method. Implement case 1 (60m);
Implement hardcoded serial2 (10m).
Computer’s cards disappear when the Computer moves, that ain’t good

Feburrary 22
Haven’t updated the log
Algorithm for finding cheapest does not work because the scope of the cheapestChild cannot grasp recursive returns. I might have to make a Tree object, populate it entirely, then search through it for the cheapest assembly (1 hr)

February 24
I now have a completed Assembler class which can take a given Vector<Card> and determine the best assemblies. It can return itself (containing a vector of assemblies and the remaining cards) or the total hand with assemblies in order. This will be used for the computer’s assembly and discarding.

March 2
Research Parcelable (1hr)

March 3
Working on serialization 
Loading: Implement Parcelable for Game (30m) - hit error when trying to bundle Card
Saving: Create pop-up that asks the user for a filename (15m), fix code to create file of the same name in internal storage (60m).
The activity now loads a list of the files saved in the internal directory (45m).
Dynamically create a button for each file in a scrolling view (15m).
Map button IDs to savedGames, proof by toast (20m).

March 6
Outline new serialization look and outline simpler code (30m)

March 7
Overhaul serialization (3 hrs)
•	Fix vectors that store the files, games, and buttons 
•	Fix user selecting game 
•	Parse string to game

March 8
Make dedicated button for current game (was previously first in savedGame list) (20m)
Code cleanup (15m)
Create load(), hit error when reading in array of custom objects

March 9
Resort to passing Game by string and parsing back and forth. Move code to Eclipse to debug parsing methods (1 hr)
Successfully load new game from string returned from serialization intent (30m). Filename is printed to the screen
 
How to Run the Program
The app can be installed by downloading the APK file to the Android device and manually installing it (the system’s developer options must allow this). 
Screenshots:
 
The app will initially show a game with the backs of playing cards. The only enabled buttons are New Game (which will take the user to the Coin Toss activity) and Serialize (which will take the user to the Serialize activity). 
The Serialize Activity has a list of saved games, topped with the current game. From here the user can save a game or load a game. 
The user is prompted to enter the name of the game before saving.
 

 
The Coin Toss activity has options that are disabled once a choice is made. The result of the coin toss is displayed: either “You called it! You will go first.” or “Sorry! You will go second.” The result is returned to the main activity.
Both players hands are horizontally scrollable. The round number and the next player are displayed below the scrollable console. Next Round is only enabled once a round is completed. The game is played in turns by the user clicking Move. 
The Computer will make its move and print its logic to the console (e.g “CPU: picking from draw pile because it's a joker.”). 
 

The user will be prompted by the console to move and will make a choice by clicking either the Draw or Discard Pile. Next the console will prompt the user to select a card to drop, which the user will choose by clicking. Go Out is enabled only at this point, before the user finishes their turn by clicking Move for the computer.
Help will print a message to the console.   

