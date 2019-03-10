SUCC supports saving [Arrays](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/arrays/), [Lists](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1?view=netframework-4.7.2), [HashSets](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.hashset-1?view=netframework-4.7.2), and [Dictionaries](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2?view=netframework-4.7.2). If there's another collection type you'd like to see SUCC support, please [open an issue](https://github.com/JimmyCushnie/SUCC/issues/new) for it.

## Array

[Arrays](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/arrays/) are saved, ordered, as list nodes.

```csharp
var array = new string[] { "string 1", "string 2", "string 3" };
var file = new DataFile("test");
file.Set("array", array);
```

```
array:
    - string 1
    - string 2
    - string 3
```

## List

[Lists](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1?view=netframework-4.7.2) are saved the same way as arrays.

## HashSet

[HashSets](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.hashset-1?view=netframework-4.7.2) are saved the same way as arrays and lists, but their contents are not in a particular order.

## Dictionary

SUCC has two ways of saving [Dictionaries](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2?view=netframework-4.7.2). First, there's the standard way, using the keys of the dictionary as keys in the file.

```CSHARP
var tools = new Dictionary<string, string>
{
    ["digging"] = "shovel",
    ["hitting"] = "hammer",
    ["succing"] = "vacuum",
};

var file = new DataFile("test");
file.Set("tools", tools);
```

```
tools:
    digging: shovel
    hitting: hammer
    succing: vacuum
```

However, sometimes the keys of a dictionary can't be used as keys in the file, because they are [invalid SUCC keys](https://github.com/JimmyCushnie/SUCC/wiki/File-Structure#key-lines) or [complex types](https://github.com/JimmyCushnie/SUCC/wiki/Complex-Types). When that happens, dictionaries are serialized as an array of key/value pairs.

```csharp
var opinions = new Dictionary<int, string>
{
    [-1] = "not bad",
    [0] = "can't be beat for simplicity",
};

var file = new DataFile("test");
file.Set("opinions", opinions);
```

```
opinions:
    -
        key: -1         # "-1" would be an invalid SUCC key because it begins with "-".
        value: not bad
    -
        key: 0
        value: can't be beat for simplicity
```

You can force dictionaries to always be saved in array mode, even if they would work in the standard way, with [FileStyle.AlwaysArrayDictionaries](https://github.com/JimmyCushnie/SUCC/wiki/File-Style#alwaysarraydictionaries).