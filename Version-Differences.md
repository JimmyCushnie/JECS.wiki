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
* in standalone builds, it refers to the same directory as the built executable

### Platform Support

SUCC for Unity supports Windows, Mac OS, and Linux builds.

Versions of SUCC before v1.1 supported WebGL, but this has been deprecated.