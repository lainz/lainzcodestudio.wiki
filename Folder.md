#Folder.Create
Creates a new folder on the system.

```lua
Folder.Create("C:\\temp")
```

#Folder.Delete
Deletes a folder from the system. The folder must be empty to be deleted.

```lua
Folder.Delete("C:\\temp")
```

#Folder.DeleteTree
Deletes a folder and all of its contents (files and subfolders) from the system.

```lua
Folder.DeleteTree("C:\\temp")
```

#Folder.DoesExist
Returns true if the folder exists or false if not.

```lua
result_boolean = Folder.DoesExist("C:\\temp")
```

#Folder.Find
Searches for folders on the system.

Parameters: StartFolder, Folder, Recurse

```lua
result_table = Folder.Find("C:\\temp", "test", false)
```

#Folder.GetCurrent
Returns the working directory of the application.

```lua
result_string = Folder.GetCurrent()
```

#Folder.Rename
Renames a folder on the system.

Parameters: OldName, NewName

```lua
Folder.Rename("C:\\temp", "C:\\test")
```

#Folder.SetCurrent
Sets the application working directory.

```lua
Folder.SetCurrent("C:\\temp")
```