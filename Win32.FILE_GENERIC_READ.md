#[Win32](https://github.com/charonn0/WinLib/wiki/Win32).FILE_GENERIC_READ

##Method Signature
```vbnet
    Function FILE_GENERIC_READ() As Integer
```
##Notes
Returns 
[`STANDARD_RIGHTS_READ`](https://github.com/charonn0/WinLib/wiki/Win32#wiki-constants), [`FILE_READ_DATA`](https://github.com/charonn0/WinLib/wiki/Win32#wiki-constants), [`FILE_READ_ATTRIBUTES`](https://github.com/charonn0/WinLib/wiki/Win32#wiki-constants), [`FILE_READ_EA`](https://github.com/charonn0/WinLib/wiki/Win32#wiki-constants) and [`SYNCHRONIZE`](https://github.com/charonn0/WinLib/wiki/Win32#wiki-constants) combined using `BitOr`.

##See also
* [File access rights constants on MSDN](http://msdn.microsoft.com/en-us/library/windows/desktop/gg258116%28v=vs.85%29.aspx)