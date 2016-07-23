#Zip.Add
Compress a list of files into a Zip file.

Parameters: OutFilename, Files

```lua
Zip.Add("C:\\temp\\file.zip", {"C:\\temp\\file1.txt", "C:\\temp\\file2.txt"})
```

#Zip.Extract
Extract a list of files from a Zip file.

Parameters: Filename, Files, OutFolder

```lua
Zip.Extract("C:\\temp\\file.zip", {"file1.txt", "file2.txt"}, "C:\\temp")
```

#Zip.GetContents
Returns the list of files within a given Zip file.

Parameters: Filename, IncludeFolderNames

```lua
result_table = Zip.GetContents("C:\\temp\\file.zip", true)
```
