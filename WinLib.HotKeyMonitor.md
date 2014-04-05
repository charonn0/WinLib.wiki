# [WinLib](https://github.com/charonn0/WinLib/wiki/WinLib-Module).HotKeyMonitor

##Class Declaration
    Global Class HotKeyMonitor
    Inherits WinLib.MessageMonitor

##Notes
Inherits [WinLib](https://github.com/charonn0/WinLib/wiki/WinLib-Module).[MessageMonitor](https://github.com/charonn0/WinLib/wiki/WinLib.MessageMonitor)

This class allows you to detect specified keyboard shortcuts no matter what application has keyboard input.

For example:

     Dim hotkey As New HotKeyMonitor()
     Dim hotkeyID As Integer = HotKey.RegisterKey("a", MOD_CONTROL, MOD_ALT)

The above snippet would raise the `HotKeyPressed` event whenever the global hotkey combo `Ctrl`+`Alt`+`a` is pressed.

Each instance of the `HotKeyMonitor` class can handle an arbitrary number of hotkey combinations, each being uniquely identifiable by their hotkeyID number. A global hotkey combo can be registered to only one application at a time, and only the most recent application to register the combo will be notified.

If you no longer want to receive notifications for a particular HotKey, pass its ID number (the return value from `RegisterKey`) to the `UnregisterKey` method. 


##Event Definitions
* [HotKeyPressed](https://github.com/charonn0/WinLib/wiki/WinLib.HotKeyMonitor.HotKeyPressed)

##Methods
* [Constructor](https://github.com/charonn0/WinLib/wiki/WinLib.HotKeyMonitor.Constructor)
* [Destructor](https://github.com/charonn0/WinLib/wiki/WinLib.HotKeyMonitor.Destructor)
* [RegisterKey](https://github.com/charonn0/WinLib/wiki/WinLib.HotKeyMonitor.RegisterKey)
* [UnregisterKey](https://github.com/charonn0/WinLib/wiki/WinLib.HotKeyMonitor.UnregisterKey)

##Properties
* [KeyIDs()](https://github.com/charonn0/WinLib/wiki/WinLib.ClipboardMonitor.KeyIDs)

##See also
* [RegisterHotKey function on MSDN](http://msdn.microsoft.com/en-us/library/windows/desktop/ms646309%28v=vs.85%29.aspx)
