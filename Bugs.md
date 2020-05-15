Having converted the code base to C#, it is now necessary to identify and familiarise ourselves with the current game play bugs. Some minor code fixes were necessary in order to get the code into a running state, these have been detailed at the end of this document.
### Identified Game Play Bugs
* When placing ships before the match starts, they appear 3 squares below where the player clicks.
* Sometimes when you hit the random button it just says “There is already a ship at [x,x]” and doesn't update/remove this statement
* The direction buttons to change which way the ship is facing do not work properly when clicked.
* The game does not take turns, it lets the player take multiple shots in a row before the computer responds and vice versa. 
* When you type in your initials for the leader board it only allows displays 2 characters at a time instead of 3.
* Opening audio is very loud and not very user friendly

### Initial Compilation Errors and their fixes
* **CS0738** Player.cs: line 11

> _'Player' does not implement interface member 'IEnumerable<Ship>.GetEnumerator()'. 'Player.GetEnumerator()' cannot implement 'IEnumerable<Ship>.GetEnumerator()' because it does not have the matching return type of 'IEnumerator<Ship>'._

`public class Player : IEnumerable<Ship>` --> `public class Player : IEnumerable`

* **CS0236** Player.cs: Line 15

> _A field initializer cannot reference the non-static field, method, or property 'Player._Ships'_

`private SeaGrid _playerGrid = new SeaGrid(_Ships);` --> `private SeaGrid _playerGrid;
public Player(BattleShipsGame controller){_playerGrid = new SeaGrid(_Ships);…}`

* **CS0236** SeaGrid.cs: Line 18

> _A field initializer cannot reference the non-static field, method, or property 'SeaGrid.Width'_

`private Tile[,] _GameTiles = new Tile[Width, Height];` --> `private Tile[,] _GameTiles;
public SeaGrid(Dictionary<ShipName, Ship> ships){_GameTiles = new Tile[Width, Height];…}`

* **CS0535** SeaGrid.cs, Adapter.cs
>_'SeaGrid' does not implement interface member 'ISeaGrid.Item'_

26: `TileView Item { get; } ` --> `TileView this[int row, int column] { get;  }`

70: `public TileView get_Item(int x, int y) {return _GameTiles [x, y].View;}` --> `public TileView this[int x, int y]{get { return _GameTiles[x,y].View; }}`

40: `public TileView get_Item(int x, int y){var result = _MyGrid.get_Item(x, y);…}` --> `public TileView this[int x, int y]{get{var result = _MyGrid[x, y];…}}`

151: `while (… EnemyGrid.get_Item(row, column) …);` --> `while (… EnemyGrid[row, column] …);`

* **CS0136** GameResources.cs: Line 250, 257, 264, 271
>_A local or parameter named 'obj' cannot be declared in this scope because that name is used in an enclosing local scope to define a local or parameter_

`Font obj;foreach (var obj in _Fonts.Values)` --> `foreach (Font obj in _Fonts.Values)`

* **CS0403** MyNamespace.Static.1.Designer.cs: 168,132
>_Cannot convert null to type parameter 'T' because it could be a non-nullable value type. Consider using 'default(T)' instead._

`if (m_ThreadStaticValue is null)` --> `if (m_ThreadStaticValue == null)`
