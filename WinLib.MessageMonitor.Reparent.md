#[WinLib](https://github.com/charonn0/WinLib/wiki/WinLib).[MessageMonitor](https://github.com/charonn0/WinLib/wiki/WinLib.MessageMonitor).Reparent

##Method Signature
```vbnet
    Protected Sub Reparent(NewParentWindow As WindowRef)
```vbnet
##Parameters
|Name|Type|Comment|
|----|----|-------|
|NewParentWindow|[WindowRef](https://github.com/charonn0/WinLib/wiki/WinLib.WindowRef)|A reference to the new parent window|

##Notes
Unsubclasses the previous parent and subclasses the `NewParentWindow`. 