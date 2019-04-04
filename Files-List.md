### Files List

The following is a list of the files in the Battleship game, along with a detailed description of what each file is responsible for:

* **DeploymentController.vb:** 
This module is responsible for how the player will be able to deploy their own battleships. It will allow the player to select various ships, deploy the ships, change the direction of the ships, randomise their deployment and end their deployment turn

* **DiscoveryController.vb:** 
In this module, players will be able to click the location in which they want to attack the enemy. 

* **EndingGameController.vb:** 
This module handles the drawing of the end game screen. It will display the win or lose state and any input during this screen will bring up the High Score screen.

* **GameController.vb:** 
This will handle how the game is played. The module will begin by creating a game based on the AI setting chosen by the player. It will allow the player to click on the attacking grid and switch to the AI to attack. Once there is input, the module will redraw the grid and display the current state of the game. 

* **GameLogic.vb:** 
This module is responsible for loading everything in the game

* **GameResources.vb:** 
This module stores all the Game Media files for the game. These files include the Images, Fonts, Sounds and Music.

* **GameState.vb:** 
This module represents the current state of the gameplay. It will control the player’s actions and the player’s view. For example, the player is viewing the Game Menu, or whether the player is viewing the High Score screen.

* **HighscoreController.vb:** 
This will display and collect the high score data. It will read the input of the player when they input their name for the High Score. The data is then saved to the High Score text file.

* **MenuController.vb:** 
This module is responsible for handling all the drawing and the user interaction from all the menus within the game. The menus include the main menu, game menu and the settings menu.

* **UtilityFunctions.vb:** 
This file contains all the utility methods for the player’s interaction with the mouse.
