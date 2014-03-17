#[WinLib](https://github.com/charonn0/WinLib/wiki/WinLib-Module).[UUID](https://github.com/charonn0/WinLib/wiki/WinLib.UUID).FromString

##Method Signature
    Shared Function FromString(UUIDString As String) As WinLib.UUID

##Notes
This method creates a UUID object from the passed UUID string, and returns it.

    Dim guid As UUID = UUID.FromString("e840eec9-b15c-4ff9-a41d-4bb0804efe44")
