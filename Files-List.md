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

### Files list from Battleships/src/Model 

Program Files Description 

   * ** AIHardPlayer.vb** – Code controlling the AI when set on Hard difficulty 

    inherits functionality from AIplayer.  

    Functions as a more difficult AI, two states, searching for a ship or found a ship(in which it targets the found ship). 

    Randomly targets within the grid if as long as it hasn’t hit that tile already 

    Knows the source and direction of a shot target. 

    Knows if a ship should be destroyed but isn’t that its multiple ships. 

   * ** AIMediumPlayer.vb** – Code controlling the AI when set on Medium difficulty 

    Inherits functionality from AIplayer 

    Attempts to find ship randomly in grid. 

    If ship found, it will try an destroy it, but doesn’t know direction. 

   * ** AIOption.vb** – AI difficulty setting control enum 

    Enum class for different AI levels – Easy, Medium, Hard 

    * **AIPlayer.vb** – AI overall functionality independent of difficulty 

    Baseline AI player, easy mode default. 

    Inherits to a different class depending on AIoption selected 

    * **AttackResult.vb** – Shows the result after an attack action has been made 

    Row, column where attack occurred and result of this attack. 

   * ** BattleShipsGame.vb** – Controls the starting of game, verify that ships are deployed legally and swaps turns between players 

    Initialises game start variables, i.e players and their deployment locations 

    Allows swapping of turns between players. 

   ***  Direction.vb** – Lists enum’s of direction ships can be orientated  

    LeftRight position orientation 

    UpDown position orientation 

    * **ISeaGrid.vb** – grid interface, allows opponents to see and attack each other. 

    Read-only interface allows each player to see and attack opponent. 

    * **Player.vb** – the player controlled interface, can see a grid of its ships and grid of enemy, whats been hit and missed etc. 

    Possesses _playergrid and _enemygrid 

    Checks ship deployed status and status in the game. 

    Deployment of ships. 

    Enumeration over ships player has. 

    * **ResultOfAttack.vb** – enum list results of attack definitions 

    Hit, Miss, Destroyed, ShotAlready, GameOver 

    * **SeaGrid.vb** – Grid where ships are deployed 

    Grid inistialisation 

    Allows ships to be placed and moves on grid. 

    Viewable through the Iseagrid as readonly 

    Combines with SeaGridAdapter to hide the position of ships 

   * ** SeaGridAdapter.vb** – allows for change in the sea grid 

    Makes enemy ships not visible to player by changing ship location in SeaGrid to a sea tile instead of a ship tile 

   * ** Ship.vb** – ships objects, control information it knows about itself, position, hits etc 

    ShipName.vb – list of ship name enumerators/definitions and corresponding size 

    None=0, Tug=1, Submarine=2, Destroyer=3, Battleship=4, AircraftCarrier=5 

    * **Tile.vb** – tile that knows its position, if it has a ship and if it has been shot
 Tile class gets used by SeaGrid to initialise board, all tiles know their position and their state as defined in TileView. 

    ***TileView.vb** – list of states a tile can be in, sea, ship, hit, miss. 

 