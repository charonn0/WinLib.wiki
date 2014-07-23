#[WinLib](https://github.com/charonn0/WinLib/wiki/WinLib-Module).FormatError

##Method Signature
```vbnet
    Protected Function FormatError(ErrorNumber As Integer) As String
```
##Parameters
|Name|Type|Comment|
|----|----|-------|
|ErrorNumber|Integer|A Win32 error number|

##Return value
A string containing the system message for the Win32 error number.

##See also
* [WinLib.GetLastError](https://github.com/charonn0/WinLib/wiki/WinLib.GetLastError)
* [FormatMessage function on MSDN](http://msdn.microsoft.com/en-us/library/windows/desktop/ms679351%28v=vs.85%29.aspx)