#[WinLib](https://github.com/charonn0/WinLib/wiki/WinLib).[MessageMonitor](https://github.com/charonn0/WinLib/wiki/WinLib.MessageMonitor).WndProc

##Method Signature
```vbnet
    Protected Function WndProc(HWND as Integer, msg as Integer, wParam as Ptr, lParam as Ptr) As Boolean
```
##Notes
This method is called by [DefWindowProc](https://github.com/charonn0/WinLib/wiki/WinLib.MessageMonitor.DefWindowProc) and raises the [WindowMessage](https://github.com/charonn0/WinLib/wiki/WinLib.MessageMonitor.WindowMessage) event. It should not be called by subclasses.

##See also
* [WindowMessage](https://github.com/charonn0/WinLib/wiki/WinLib.MessageMonitor.WindowMessage) event
* [DefWindowProc](https://github.com/charonn0/WinLib/wiki/WinLib.MessageMonitor.DefWindowProc) shared method