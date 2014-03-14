#[Win32](https://github.com/charonn0/WinLib/wiki/Win32-Module).PROCESS_QUERY_LIMITED_INFORMATION

##Method Signature
    Function PROCESS_QUERY_LIMITED_INFORMATION() As Integer

##Return value
|OS|Value|Comment|
|----|----|-------|
|2000, XP, 2003|`&h400`|Same as [`PROCESS_QUERY_INFORMATION`](https://github.com/charonn0/WinLib/wiki/Win32-Module#wiki-constants)|
|Vista, 7, 8, 8.1|`&h1000`|The actual value of `PROCESS_QUERY_LIMITED_INFORMATION`|

##Notes
If running on Vista or newer this method returns `PROCESS_QUERY_LIMITED_INFORMATION`.

However, this value is not supported on XP or older so the older `PROCESS_QUERY_INFORMATION` value is returned on these systems instead.

##See also
* [Process security and access rights on MSDN](http://msdn.microsoft.com/en-us/library/windows/desktop/ms684880%28v=vs.85%29.aspx)