#[WinLib](https://github.com/charonn0/WinLib/wiki/WinLib-Module).[Utils](https://github.com/charonn0/WinLib/wiki/WinLib.Utils).ShutdownAbort

##Method Signature
    Protected Function ShutdownAbort() As Boolean

##Return value
Returns `True` on success. 

##Notes
This method aborts a shutdown/logoff that was initiated by `ShutdownInitiate` (but not `ExitWindows`). 

##See also
* [WinLib.Utils.ShutdownInitiate](https://github.com/charonn0/WinLib/wiki/WinLib.Utils.ShutdownInitiate)
* [WinLib.Utils.ShutdownAbort](https://github.com/charonn0/WinLib/wiki/WinLib.Utils.ShutdownAbort)
* [WinLib.Utils.ShutdownBlock](https://github.com/charonn0/WinLib/wiki/WinLib.Utils.ShutdownBlock)
* [WinLib.Utils.ShutdownUnblock](https://github.com/charonn0/WinLib/wiki/WinLib.Utils.ShutdownUnblock)
* [WinLib.Utils.ShutdownBlockQuery](https://github.com/charonn0/WinLib/wiki/WinLib.Utils.ShutdownBlockQuery)
* [AbortSystemShutdown function on MSDN](http://msdn.microsoft.com/en-us/library/windows/desktop/aa376630%28v=vs.85%29.aspx)