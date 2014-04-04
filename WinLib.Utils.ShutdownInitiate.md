#[WinLib](https://github.com/charonn0/WinLib/wiki/WinLib-Module).[Utils](https://github.com/charonn0/WinLib/wiki/WinLib.Utils).ShutdownInitiate

##Method Signature
    Protected Function ShutdownInitiate(Message As String = "", Reboot As Boolean = False, Timeout As Integer = 0, ForceQuit As Boolean = False, Reason As Integer = - 1) As Boolean

##Parameters
|Name|Type|Comment|
|----|----|-------|
|Message|`String`|The human-readable reason for shutting down (Optional)|
|Reboot|`Boolean`|If `True`, reboot instead of shutting down (Optional)|
|TimeOut|`Integer`|The length of time, in seconds, to wait before shutting down (Optional)|
|ForceQuit|`Boolean`|If `True`, unresponsive processes are killed (Optional)|
|Reason|`Integer`|The major and minor shutdown reason code (Optional)|

##Return value
Returns `True` on success.

##Notes
Shuts down, reboots, or logs off the computer with extended options. Returns `0` on success, or a Win32 error code on error.

##See also
* [WinLib.Utils.ExitWindows](https://github.com/charonn0/WinLib/wiki/WinLib.Utils.ExitWindows)
* [WinLib.Utils.ShutdownAbort](https://github.com/charonn0/WinLib/wiki/WinLib.Utils.ShutdownAbort)
* [WinLib.Utils.ShutdownBlock](https://github.com/charonn0/WinLib/wiki/WinLib.Utils.ShutdownBlock)
* [WinLib.Utils.ShutdownUnblock](https://github.com/charonn0/WinLib/wiki/WinLib.Utils.ShutdownUnblock)
* [WinLib.Utils.ShutdownBlockQuery](https://github.com/charonn0/WinLib/wiki/WinLib.Utils.ShutdownBlockQuery)
* [InitiateSystemShutdown function on MSDN](http://msdn.microsoft.com/en-us/library/windows/desktop/aa376873%28v=vs.85%29.aspx)
* [InitiateSystemShutdownEx function on MSDN](http://msdn.microsoft.com/en-us/library/windows/desktop/aa376874%28v=vs.85%29.aspx)