After converting the code base to C# some minor code fixes became necessary to fix in order to get the code into a running state, these have been detailed as follows:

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
