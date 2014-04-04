#[WinLib](https://github.com/charonn0/WinLib/wiki/WinLib-Module).[Utils](https://github.com/charonn0/WinLib/wiki/WinLib.Utils).SetPrivilege

##Method Signature
    Protected Function SetPrivilege(Privilegename As String, Enabled As Boolean) As Boolean

##Parameters
|Name|Type|Comment|
|----|----|-------|
|PrivilegeName|`String`|A security token constant|
|Enabled|`Boolean`|Enable or disable the privilege|

##Return value
Returns `True` on success.

##Notes
Modifies the security token of the application, enabling or disabling the specified privilege.

##See also
* [List of privilege name constants on MSDN](http://msdn.microsoft.com/en-us/library/windows/desktop/bb530716%28v=vs.85%29.aspx)