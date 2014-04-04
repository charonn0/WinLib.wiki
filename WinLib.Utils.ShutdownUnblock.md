#[WinLib](https://github.com/charonn0/WinLib/wiki/WinLib-Module).[Utils](https://github.com/charonn0/WinLib/wiki/WinLib.Utils).ShutdownUnblock

##Method Signature
    Protected Function ShutdownUnblock() As Boolean

##Return value
Returns `True` on success.

##Notes
Unblocks system shutdown after a previous call to `ShutdownBlock`. 

##See also
* [WinLib.Utils.ShutdownInitiate](https://github.com/charonn0/WinLib/wiki/WinLib.Utils.ShutdownInitiate)
* [WinLib.Utils.ShutdownAbort](https://github.com/charonn0/WinLib/wiki/WinLib.Utils.ShutdownAbort)
* [WinLib.Utils.ShutdownBlock](https://github.com/charonn0/WinLib/wiki/WinLib.Utils.ShutdownBlock)
* [WinLib.Utils.ShutdownBlockQuery](https://github.com/charonn0/WinLib/wiki/WinLib.Utils.ShutdownBlockQuery)
* [ShutdownBlockReasonDestroy function on MSDN](http://msdn.microsoft.com/en-us/library/windows/desktop/aa376878%28v=vs.85%29.aspx)