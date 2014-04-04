#[WinLib](https://github.com/charonn0/WinLib/wiki/WinLib-Module).[Utils](https://github.com/charonn0/WinLib/wiki/WinLib.Utils).IsAdministrator

##Method Signature
    Protected Function IsAdministrator() As Boolean

##Return value
Returns `True` if the current user is a member of the Administrators group.

##Notes
An administrative user does not necessarily currently posses elevated privileges.

##See also
* [IsUserAnAdmin function on MSDN](http://msdn.microsoft.com/en-us/library/windows/desktop/bb776463%28v=vs.85%29.aspx)