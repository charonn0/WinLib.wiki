#[WinLib](https://github.com/charonn0/WinLib/wiki/WinLib-Module).[Utils](https://github.com/charonn0/WinLib/wiki/WinLib.Utils).ShutdownBlock

##Method Signature
    Protected Function ShutdownBlock(Reason As String, OwnerWindow As Window = Nil) As Boolean

##Parameters
|Name|Type|Comment|
|----|----|-------|
|Reason|`String`|A human-readable reason for blocking system shutdown|
|OwnerWindow|`Window`|The window that owns the block. (Optional)|

##Return value
Returns `True` on success.

##Notes
Blocks system shutdown for the specified reason. The user may override a block. This feature is available only on Windows Vista and newer. Does not block shutdowns not initiated by `ShutdownInitiate`.

`OwnerWindow` identifies the block, and there may be more than one block active at any given moment. If you do not pass a window then your application's frontmost window will be used (AKA `Window(0)`.

##See also
* [WinLib.Utils.ShutdownInitiate](https://github.com/charonn0/WinLib/wiki/WinLib.Utils.ShutdownInitiate)
* [WinLib.Utils.ShutdownAbort](https://github.com/charonn0/WinLib/wiki/WinLib.Utils.ShutdownAbort)
* [WinLib.Utils.ShutdownUnblock](https://github.com/charonn0/WinLib/wiki/WinLib.Utils.ShutdownUnblock)
* [WinLib.Utils.ShutdownBlockQuery](https://github.com/charonn0/WinLib/wiki/WinLib.Utils.ShutdownBlockQuery)
* [ShutdownBlockReasonCreate function on MSDN](http://msdn.microsoft.com/en-us/library/windows/desktop/aa376877%28v=vs.85%29.aspx)/aa376874%28v=vs.85%29.aspx)