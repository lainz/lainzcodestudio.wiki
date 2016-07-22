#Debug.Clear
Clears the contents of the debug window.

```lua
Debug.Clear()
```

#Debug.Print
Appends text to the bottom of the debug window.

```lua
Debug.Print("Hello debug window")
```

#Debug.SendToFile
Saves the debug window content to a text file.

Parameters: Filename, Overwrite

```lua
Debug.SendToFile("C:\\temp\\debug.txt", true)
```

#Debug.ShowWindow
Shows or hides the debug window.

```lua
-- show the window
Debug.ShowWindow(true)

-- hide the window
Debug.ShowWindow(false)
```