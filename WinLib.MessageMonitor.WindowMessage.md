#[WinLib](https://github.com/charonn0/WinLib/wiki/WinLib-Module).[MessageMonitor](https://github.com/charonn0/WinLib/wiki/WinLib.MessageMonitor).WindowMessage

##Event Signature
    Event Function WindowMessage(HWND As WindowRef, Message As Integer, WParam As Ptr, LParam As Ptr) As Boolean

##Notes
This event is raised by the [WndProc](https://github.com/charonn0/WinLib/wiki/WinLib.MessageMonitor.WndProc) method. 

Raised for every window message matching any message ID added to the filter using [AddMessageFilter](https://github.com/charonn0/WinLib/wiki/WinLib.MessageMonitor.AddMessageFilter) and not subsequently removed with [RemoveMessageFilter](https://github.com/charonn0/WinLib/wiki/WinLib.MessageMonitor.RemoveMessageFilter)

The values of `WParam` and `LParam` vary depending on the specific `Message` ID number and even may be `Nil`. `HWND` is a handle to the parent window.

##See also
* [WndProc](https://github.com/charonn0/WinLib/wiki/WinLib.MessageMonitor.WndProc)
* [DefWindowProc](https://github.com/charonn0/WinLib/wiki/WinLib.MessageMonitor.DefWindowProc)
