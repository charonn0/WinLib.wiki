#[WinLib](https://github.com/charonn0/WinLib/wiki/WinLib-Module).[Utils](https://github.com/charonn0/WinLib/wiki/WinLib.Utils).ShutdownBlockQuery

##Method Signature
    Protected Function ShutdownBlockQuery(OwnerWindow As Window = Nil) As String

##Parameters
|Name|Type|Comment|
|----|----|-------|
|OwnerWindow|`Window`|The window that owns the block. (Optional)|

##Return value
The reason string for the block, if any.

##Notes
Returns the reason for the block owned by `OwnerWindow` or an empty string.

`OwnerWindow` identifies the block, and there may be more than one block active at any given moment. If you do not pass a window then your application's frontmost window will be used (AKA `Window(0)`. 

##See also
* [WinLib.Utils.ShutdownInitiate](https://github.com/charonn0/WinLib/wiki/WinLib.Utils.ShutdownInitiate)
* [WinLib.Utils.ShutdownAbort](https://github.com/charonn0/WinLib/wiki/WinLib.Utils.ShutdownAbort)
* [WinLib.Utils.ShutdownBlock](https://github.com/charonn0/WinLib/wiki/WinLib.Utils.ShutdownBlock)
* [WinLib.Utils.ShutdownBlockQuery](https://github.com/charonn0/WinLib/wiki/WinLib.Utils.ShutdownBlockQuery)
* [ShutdownBlockReasonQuery function on MSDN](http://msdn.microsoft.com/en-us/library/windows/desktop/aa376879%28v=vs.85%29.aspx)