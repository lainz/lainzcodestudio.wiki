#FTPWI.Download
Downloads a file from an FTP size.

Parameters: URL, FileName, UserName, Password, Port

```lua
FTPWI.Download("ftp://ftp.myftpsite.com/updates/myfile.txt", "C:\\temp\\myfile.txt", "anonymous", "guest@", 21)
```

#FTPWI.GetFileSize
Gets the size of a file located on an FTP site.

Parameters: URL, UserName, Password, Port

```lua
result_bytes = FTPWI.GetFileSize("ftp://ftp.myftpsite.com/updates/myfile.txt", "anonymous", "guest@", 21)
```