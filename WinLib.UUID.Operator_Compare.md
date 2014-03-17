#[WinLib](https://github.com/charonn0/WinLib/wiki/WinLib-Module).[UUID](https://github.com/charonn0/WinLib/wiki/WinLib.UUID).Operator_Compare

##Method Signature
    Function Operator_Compare(OtherUUID As UUID) As Integer

##Return value
Returns an integer representing the equality of the passed UUID to the instance.

|Value|Meaning|
|-----|-------|
|`–1`|The instance is less than `OtherUUID`|
|`0`|The instance is equal to `OtherUUID`|
|`1`|The instance is greater than `OtherUUID`|

##See also
* [`UuidCompare` function on MSDN](http://msdn.microsoft.com/en-us/library/windows/desktop/aa379201%28v=vs.85%29.aspx)
