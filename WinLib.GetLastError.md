#[WinLib](https://github.com/charonn0/WinLib/wiki/WinLib-Module).GetLastError

##Method Signature
    Protected Function GetLastError() As Integer

##Notes
Returns the most recent Win32 error code for the application. Equivalent to `Win32.Kernel32.GetLastError`

##See also
* [WinLib.FormatError](https://github.com/charonn0/WinLib/wiki/WinLib.FormatError)