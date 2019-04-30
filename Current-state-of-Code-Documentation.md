# Current state of code documentation
src/DeploymentController.vb     Useful

src/DiscoveryController.vb	Useful

src/EndingGameController.vb	Useful

src/GameController.vb	Useful

src/GameLogic.vb	Useful

src/GameResources.vb	Useful

src/GameState.vb	Useful

src/HighScoreController.vb	Useful

src/MenuController.vb	Useful

src/UtilityFunctions.vb	Useful

src/Model/AIHardPlayer.vb	Useful

src/Model/AIMediumPlayer.vb	Useful

src/Model/AIOption.vb	Useful

src/Model/AIPlayer.vb	Useful

src/Model/AttackResult.vb	Useful

src/Model/BattleShipsGame.vb	Useful

src/Model/Direction.vb	Useful

src/Model/ISeaGrid.vb	Useful

src/Model/Player.vb	Useful

src/Model/ResultOfAttack.vb	Useful

src/Model/SeaGrid.vb	Useful

src/Model/SeaGridAdapter.vb	Useful

src/Model/Ship.vb	Useful

src/Model/ShipName.vb	Useful

src/Model/Tile.vb	Useful

src/Model/TileView.vb	Useful

## Function of un-commented code

**GameController.vb:**
* PlayHitSequence (line 112): If the player hits enemy ship, explosion animation and hit audio is played
* PlayMissSequence (line 122): If the player misses, then a splash animation and miss audio sound is played

**GameResources.vb:**
* LoadFonts (line 6): Loads all the fonts
* LoadImages (line 13): Loads all the image files
* LoadSounds (line 39): Loads all the sound audio files
* LoadMusic (line 49): Loads all the music audio files
* ShowLoadingScreen (line 142): Draws the Loading Screen
* PlaySwinIntro (line158): Loads the Swin Game Intro animation and audio
* ShowMessage (line 176): Draws a message to the screen
* EndLoadingScreen (line198): Clears the Intro screen, refreshes the screen and loads menu
* NewFont (line 212): Adds font to the list
* NewImage (line 216): Adds image to the list
* NewTransparentColorImage (line 220): Adds color to the list
* NewSound (line 228): Adds sound audio file to the list
* NewMusic (line 232): Adds music files to the list
* FreeFonts (line 236): *
* FreeImages (line 243): *
* FreeSounds (line 250):  *
* FreeMusic (line257):  *
* FreeResources (line 264): Calls, freefonts, freemusic, freeimages, freesounds functions

**UtilityFunctions.vb:**
* AddExplosion (line 214: Adds an explosion animation
* AddSplash (line 218): Adds a splash animation
* AddAnimation (line 224): Adds the splash animation
* UpdateAnimations (line 242): Triggers the application to update with the new positions
* DrawAnimations (line 257): *
* DrawAnimationSequence (line 263): Triggers the update animation and re-draws the screen

**Player.vb:**
* Hits (line 117): The number of hits the player has made
* Score (line 134): The total score of the player
* RandomizeDeployment (line 201): Will randomly place ships for the player

**Ship.vb:**
* Column (line 67): The column location of the ship
* Direction (line 73): The direction of the ship
* Hit (line 105): Updates the hit total if a ship gets hit
* IsDestroyed (line 119): Does a check to see if the number of hits is equal to the size of the ship.

_*Note: Functions marked with “ * ”, means unsure of the function action._
