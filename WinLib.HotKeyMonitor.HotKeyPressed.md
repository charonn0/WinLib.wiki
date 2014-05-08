#[WinLib](https://github.com/charonn0/WinLib/wiki/WinLib-Module).[MessageMonitor](https://github.com/charonn0/WinLib/wiki/WinLib.HotKeyMonitor).HotKeyPressed

##Event Signature
    Event Function HotKeyPressed(Identifier As Integer, KeyString As String) As Boolean

##Parameters
|Name|Type|Comment|
|----|----|-------|
|Identifier|`Integer`|The unique identifier of the hotkey combo|
|KeyString|`String`|A representation of the key combo (e.g. `"Control+Alt+A"`)|

##Return Value
Return 0 to continue the transfer, or non-zero to abort.

##Notes
Raised when a hotkey combo is pressed.