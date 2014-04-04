#[WinLib](https://github.com/charonn0/WinLib/wiki/WinLib-Module).[Utils](https://github.com/charonn0/WinLib/wiki/WinLib.Utils).ShutdownUnblock

##Method Signature
    Protected Function ShutdownUnblock(OwnerWindow As Window = Nil) As Boolean

##Parameters
|Name|Type|Comment|
|----|----|-------|
|OwnerWindow|`Window`|The window that owns the block. (Optional)|

##Return value
Returns `True` on success.

##Notes
Unblocks system shutdown after a previous call to `ShutdownBlock`.

`OwnerWindow` identifies the block, and there may be more than one block active at any given moment. If you do not pass a window then your application's frontmost window will be used (AKA `Window(0)`. 

##See also
* [WinLib.Utils.ShutdownInitiate](https://github.com/charonn0/WinLib/wiki/WinLib.Utils.ShutdownInitiate)
* [WinLib.Utils.ShutdownAbort](https://github.com/charonn0/WinLib/wiki/WinLib.Utils.ShutdownAbort)
* [WinLib.Utils.ShutdownBlock](https://github.com/charonn0/WinLib/wiki/WinLib.Utils.ShutdownBlock)
* [WinLib.Utils.ShutdownBlockQuery](https://github.com/charonn0/WinLib/wiki/WinLib.Utils.ShutdownBlockQuery)
* [ShutdownBlockReasonDestroy function on MSDN](http://msdn.microsoft.com/en-us/library/windows/desktop/aa376878%28v=vs.85%29.aspx)