#[WinLib](https://github.com/charonn0/WinLib/wiki/WinLib-Module).[UUID](https://github.com/charonn0/WinLib/wiki/WinLib.UUID).Operator_Convert

##Method Signature
    Function Operator_Convert() As String

##Return value
Returns the string representation of the UUID.

    Dim guid As UUID = UUID.NewUUID
    Dim s As String = guid ' convert