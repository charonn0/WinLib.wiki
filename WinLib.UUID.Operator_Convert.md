#[WinLib](https://github.com/charonn0/WinLib/wiki/WinLib-Module).[UUID](https://github.com/charonn0/WinLib/wiki/WinLib.UUID).Operator_Convert

##Method Signature
    Function Operator_Convert() As String

##Return value
[Overloads the conversion operator](http://docs.xojo.com/index.php/Operator_Convert) (`=`) and returns the string representation of the UUID.

    Dim guid As UUID = UUID.NewUUID
    Dim s As String = guid ' convert

##See also
* [`UuidToString` function on MSDN](http://msdn.microsoft.com/en-us/library/windows/desktop/aa379352%28v=vs.85%29.aspx)
