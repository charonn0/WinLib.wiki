# [WinLib](https://github.com/charonn0/WinLib/wiki/WinLib).[MessageMonitor](https://github.com/charonn0/RB-libcURL/wiki/WinLib.MessageMonitor).Constructor

##Method Signatures
```vbnet
 Sub Constructor()
 Sub Constructor(HWND As Integer) 
```

##Notes
Creates a new instance of `MessageMonitor` and [subclasses](http://msdn.microsoft.com/en-us/library/windows/desktop/bb773183%28v=vs.85%29.aspx) the window/control specified by the handle `HWND`. If you do not specify a handle, your application's front-most window will be used ([Window(0)](http://docs.xojo.com/index.php/Window_Method)).
