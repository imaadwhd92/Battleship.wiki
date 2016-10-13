# Team and Title Details #
 * Malin Anushanga Jayaweera -100061968 

![Malin](wiki/images/Malin.jpg)

 * Imaad Wahid -4324366

![](wiki/images/Imaad.jpg)

 * Chandima Wijebandara -4305817

![](wiki/images/Chandima.jpg)

 * Bexultan Kuandyk - 4325222

![](wiki/images/Beka.jpg)

##:ship:BATTLESHIPS:ship:##
 ![](wiki/images/game.png)
----

# Overview of the Gameplay #


Battleships is a world famous game played with two users. Originally it was a game played on paper with two users on either side.Later it was developed into a board game. The game is played between two users sinking each others ships and points are given according to the number of ships sunk and types of ships.The game is played without knowing the opponents positions.
* Target Platform -Windows 7 and above
* Visual Style - 2D game with animations
* Audio Style - This game consists of game sounds in the gameboard/play screen and sounds in the background & splash-screen

----
# Game Screen and Flow#
*Intro/Splash screen

![](wiki/images/intro.JPG)

*Main Menu*

![](wiki/images/battlships.jpg)

*Settings (you can choose level of the game and change)


![](wiki/images/settings.JPG)

*Types of the game*

![](wiki/images/choose_game.JPG)

*About the game*

![](wiki/images/about.JPG)

* In game screen*

![](wiki/images/gameboard.JPG)

----
##Flowchart##
![](wiki/images/fch.png)
# User Interface #

When the Game is launched the user will be greeted with the battleships opening screen and logo.Next the user will enter the main menu screen with the menu options such as play game, options, high scores and settings (for sounds) and also the "how to play" / game instructions menu.

---- 
# Gameplay #
The game is played by secretly arranging the ships on the primary grid. Each ship is set on a number of squares on the grid, placed either vertically or horizontally. The number of squares a ship occupies depends on the ships size. Only one ship can occupy a square on the grid at a time, overlapping is not allowed. The number and variants of ships are equal for both the players in a game. The users have to drag and drop the ships into squares of the grid. One players ships are hidden from the other player, if the player hits the correct coordinate that their opponent has placed their ship, it will be crossed with red. If one player places the correct coordinate of the opponents ship, that is an attack and the ship will be sunk, you will notice this in the game with an explosion animation in red. The winner will be selected depending on the number of opponents ships they sink and points are given accordingly.


----
# Assets #

**Images**

* Main menu related images
* Game board image
* Images of the ships
* Background images


**Sounds**

* Startup sound
* Menu background sound
* Game effect sounds
* High score sound

#Types of files in the code#

* Deployment Controller:This controls the players' actions during the deployment phase.
* Discovery Controller: Helps handle the battle phase.
* Ending Game Controller: Responsible for managing the interactions at the end of a game
* Game Controller: Responsible for controlling the game, managing user input, and displaying the current state of the game.
* Game Logic: Loads resources, loops the game and helps free resources and close audio to end the program.
* Game Resources: Helps store all the media resources such as images, fonts, sound and music.
* Game State: Represents the state of the game play, controls actions and views the display to the player.
* High Score Controller: Controls displaying and collecting high score data.
* Menu Controller: Handles the drawing and user interactions from the menus in the game, including main menu, game menu and settings menu.
* Utility Functions: Uses a number of utility methods for drawing and interacting with the mouse.
