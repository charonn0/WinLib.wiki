#[WinLib](https://github.com/charonn0/WinLib/wiki/WinLib-Module).[Utils](https://github.com/charonn0/WinLib/wiki/WinLib.Utils).ExitWindows

##Method Signature
    Protected Function ExitWindows(Mode As Integer, Reason As Integer, ForceIfHung As Boolean) As Integer

##Parameters
|Name|Type|Comment|
|----|----|-------|
|Mode|`Integer`|The exit mode (see notes)|
|Reason|`Integer`|The reason code (see notes)|
|ForceIfHung|`Boolean`|Kills unresponsive processes|

##Return value
Returns 0 on success, or a Win32 error number.

##Notes
Calls the `ExitWindowsEx` Win32 function. 

`Mode` may be any of the exit modes supported by the `ExitWindowsEx` function; refer to MSDN for details. The `EWX_LOGOFF`, `EWX_REBOOT`, and `EWX_SHUTDOWN` constants are supported by all Windows versions.

`Reason` may be any of major and minor reason code specified on MSDN combined using a bitwise `Or` operation.

##See also
* [WinLib.Utils.ShutdownInitiate](https://github.com/charonn0/WinLib/wiki/WinLib.Utils.ShutdownInitiate)
* [WinLib.Utils.ShutdownAbort](https://github.com/charonn0/WinLib/wiki/WinLib.Utils.ShutdownAbort)
* [WinLib.Utils.ShutdownBlock](https://github.com/charonn0/WinLib/wiki/WinLib.Utils.ShutdownBlock)
* [WinLib.Utils.ShutdownUnblock](https://github.com/charonn0/WinLib/wiki/WinLib.Utils.ShutdownUnblock)
* [WinLib.Utils.ShutdownBlockQuery](https://github.com/charonn0/WinLib/wiki/WinLib.Utils.ShutdownBlockQuery)
* [ExitWindowsEx function on MSDN](http://msdn.microsoft.com/en-us/library/windows/desktop/aa376868%28v=vs.85%29.aspx)