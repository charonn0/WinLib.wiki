# [WinLib](https://github.com/charonn0/WinLib/wiki/WinLib-Module).MessageMonitor

##Class Declaration
```vbnet
    Class MessageMonitor
    Implements WinLib.Win32Object
```
##Notes
This class allows RB applications to capture Window Messages sent by the system to a window or control.
Window Messages are used to inform applications of user actions, events, and other useful things. For example
the `WM_PAINT` message tells a window to repaint itself and `WM_HOTKEY` indicates that a global hotkey combo was pressed. See the [HotKeyMonitor](https://github.com/charonn0/WinLib/wiki/WinLib.HotKeyMonitor) class for using Hotkeys. For more information, refer to the [Window Message documentation on MSDN](http://msdn.microsoft.com/en-us/library/windows/desktop/ff381405%28v=vs.85%29.aspx).

By default, all window messages are immediately passed on to the RB framework for normal processing. Use the 
[AddMessageFilter](https://github.com/charonn0/WinLib/wiki/WinLib.MessageMonitor.AddMessageFilter) method to specify which window messages you would like to receive. Return `True` from the [WindowMessage event](https://github.com/charonn0/WinLib/wiki/WinLib.MessageMonitor.WindowMessage) to prevent the message from being passed on to the framework.

Each `MessageMonitor` instance must belong to a window or a control. If no window/control is specified to the 
[Constructor](https://github.com/charonn0/WinLib/wiki/WinLib.MessageMonitor.Constructor) (specifically, the handle property of the Window/Control) then your app's frontmost window will be used (AKA [Window(0)](http://docs.realsoftware.com/index.php/Window_Method))

Each instance can handle any number of message types, but can only have one owning window/control.

Avoid performing any lengthy actions directly in the `WindowMessage` event. Otherwise Windows (the OS) may report that the application is "Not Responding."

This class implements the [Win32Object](https://github.com/charonn0/WinLib/wiki/WinLib.Win32Object) interface.

##Event Definitions
* [WindowMessage](https://github.com/charonn0/WinLib/wiki/WinLib.MessageMonitor.WindowMessage)

##Methods
* [AddMessageFilter](https://github.com/charonn0/WinLib/wiki/WinLib.MessageMonitor.AddMessageFilter)
* [Close](https://github.com/charonn0/WinLib/wiki/WinLib.MessageMonitor.Close)
* [Constructor](https://github.com/charonn0/WinLib/wiki/WinLib.MessageMonitor.Constructor)
* [Destructor](https://github.com/charonn0/WinLib/wiki/WinLib.MessageMonitor.Destructor)
* [Handle](https://github.com/charonn0/WinLib/wiki/WinLib.MessageMonitor.Handle)
* [LastError](https://github.com/charonn0/WinLib/wiki/WinLib.MessageMonitor.LastError)
* [RemoveMessageFilter](https://github.com/charonn0/WinLib/wiki/WinLib.MessageMonitor.RemoveMessageFilter)
* [Reparent](https://github.com/charonn0/WinLib/wiki/WinLib.MessageMonitor.Reparent)
* [WndProc](https://github.com/charonn0/WinLib/wiki/WinLib.MessageMonitor.WndProc)

##Properties
* [MessageFilter](https://github.com/charonn0/WinLib/wiki/WinLib.MessageMonitor.MessageFilter)

##Shared Properties
* [mWndProcs](https://github.com/charonn0/WinLib/wiki/WinLib.MessageMonitor.mWndProcs)
* [Subclasses()](https://github.com/charonn0/WinLib/wiki/WinLib.MessageMonitor.Subclasses)
* [WndProcs](https://github.com/charonn0/WinLib/wiki/WinLib.MessageMonitor.WndProcs)

##Shared Methods
* [DefWindowProc](https://github.com/charonn0/WinLib/wiki/WinLib.MessageMonitor.DefWindowProc)
* [Subclass](https://github.com/charonn0/WinLib/wiki/WinLib.MessageMonitor.Subclass)
* [UnSubclass](https://github.com/charonn0/WinLib/wiki/WinLib.MessageMonitor.UnSubclass)