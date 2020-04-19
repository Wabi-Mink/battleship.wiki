The following details the steps taken to convert the Battleships' .vb code C#. 

### Open .vb base code as a visual studio project 
In order to use Visual Studio's tools, we needed to open a new project that uses the code provided.
> File -> New -> Project From Existing Code...

Select _Visual Basic_ from the drop down menu and then provide the file location as necessary.
### Update references to SwinGame.dll
It was necessary to re-reference the SwinGame.dll file for many of the functions to work.
> Project -> Add References... -> Browse -> locate SwinGame.dll -> OK
If this is successful, SwinGame.dll should be visible under references in the Solution Explorer.

### Install .vb to/from C# converter extension on Visual Studio

> Tools -> Extensions and Updates... -> Online -> Search (Ctrl+E) _Code Converter C# to/from VB.NET -> Download

After the download was completed, Visual Studio needed to be restarted.

### Convert code using .vb to/from C# converter extension
After reopening the _battleships_ project, we had to right click on _battleships_ in the solution explorer and select _Convert to C#_




