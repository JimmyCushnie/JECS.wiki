Currently, SUCC comes in two versions: Standalone (`master` branch) and Unity (`unity` branch).

## Standalone

### Default Files

To use a [Default File](https://github.com/JimmyCushnie/SUCC/wiki/Additional-DataFile-Functionality#default-files) in standalone, you send the `DataFile` constructor a string with the complete text of the default file.

### Default Path

In standalone, the [Default Path](https://github.com/JimmyCushnie/SUCC/wiki/Utilities#defaultpath) is the same as [System.AppContext.BaseDirectory](https://docs.microsoft.com/en-us/dotnet/api/system.appcontext.basedirectory?view=netframework-4.7.2) unless you change it.

## Unity

### Default Files

[Default Files](https://github.com/JimmyCushnie/SUCC/wiki/Additional-DataFile-Functionality#default-files) in Unity use [TextAssets](https://docs.unity3d.com/Manual/class-TextAsset.html). You send the `DataFile` constructor a string with the name of a `.txt` file in any folder called "[Resources](https://docs.unity3d.com/ScriptReference/Resources.html)" inside your project's `Assets` folder.

### Default Path

In Unity, the [Default Path](https://github.com/JimmyCushnie/SUCC/wiki/Utilities#defaultpath) follows these rules unless you change it:

* in the editor, it refers to a folder called `Game` next to your project's `Assets` folder
* in Windows, Mac and Linux builds, it refers to the same directory as the built executable
* in WebGL, it's the string `GameData` - see the next section

### WebGL Support

The Unity SUCC version has full support for saving data in WebGL. It is mainly so that if you build a desktop game using SUCC, you don't need to change that code if you want to have a WebGL version.

The only way for a Unity program to locally save/load data in WebGL is with [PlayerPrefs](https://docs.unity3d.com/ScriptReference/PlayerPrefs.html). SUCC will use [PlayerPrefs.SetString](https://docs.unity3d.com/ScriptReference/PlayerPrefs.SetString.html) to save its data, where the key is the path of the `DataFile` and the value is the raw text of that file.