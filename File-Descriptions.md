# Source
**DeploymentController.vb** – controls the player’s actions during the deployment phase.

**DiscoveryController.vb** – to handle the battle phase.

**EndingGameController.vb** – responsible for managing the interactions at the end of a game.

**GameController.vb** – responsible for controlling the game, managing user input, and displaying the current state of the game.

**GameLogic.vb** – main game logic.

**GameResources.vb** – stores all of the Games Media Resources, such as Images, Fonts, Sounds, Music.

**GameState.vb** – the state of the Battleships gameplay. This is used to control the actions and view displayed to the player.

**HighScoreController.vb** – controls displaying and collecting high score data.

**MenuController.vb** – handles the drawing and user interactions from the menus in the game. These include the main menu, the game menu, and the settings menu.

**UtilityFunctions.vb** – includes a number of utility methods for drawing and interacting with the Mouse.

# Model
**AIHardPlayer.vb** – a type of player. This AI will know directions of ships when it has found 2 ship tiles and will try to destroy that ship. If that ship is not destroyed it will shoot the other way. The ship still not destroyed, then the AI knows it has hit multiple ships. Then it will try to destroy all around tiles that have been hit.

**AIMediumPlayer.vb** – a type of AIPlayer where it will try and destroy a ship if it has found a ship

**AIPlayer.vb** – a type of player. It can randomly deploy ships, it also has the functionality to generate coordinates and shoot at tiles.

**AIOption.vb** – difficulty selection handler

**AttackResult.vb** – gives the result after a shot has been made.

**BattleShipsGame.vb** – controls a big part of the game. It will add the two players to the game and make sure that both players' ships are all deployed before starting the game. It also allows players to shoot and swap turns between players. It will also check if players are destroyed.

**Direction.vb** – ship orientation.

**ISeaGrid.vb** – defines the read-only interface of a Grid. This allows each player to see and attack their opponent's grid.

**Player.vb** – has its own _PlayerGrid, and can see an _EnemyGrid, it can also check if all ships are deployed and if all ships are destroyed. A Player can also attach.

**ResultOfAttack.vb** – attack result.

**SeaGrid.vb** – the grid upon which the ships are deployed.

**SeaGridAdapter.vb** – allows for the change in a sea grid view. Whenever a ship is presented it changes the view into a sea tile instead of a ship tile.

**Ship.vb** – has all the details about itself. For example the shipname, size, number of hits taken, and the location. It’s able to add tiles, remove, hits taken, and if it's deployed and destroyed.

**ShipName.vb** – different types of ships.

**Tile.vb** – knows its location on the grid, if it is a ship and if it has been shot before.

**TileView.vb** – the different views that the tiles can display.
