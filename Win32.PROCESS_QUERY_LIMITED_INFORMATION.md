#[Win32](https://github.com/charonn0/WinLib/wiki/Win32-Module).PROCESS_QUERY_LIMITED_INFORMATION

##Method Signature
    Function PROCESS_QUERY_LIMITED_INFORMATION() As Integer

##Return value
|OS|Value|Comment|
|----------------|
|2000, XP, 2003|`&h400`|Same as PROCESS_QUERY_INFORMATION| |
|Vista, 7, 8, 8.1|`&h1000`|The actual value of `PROCESS_QUERY_LIMITED_INFORMATION`|

Returns 
[WS_EX_WINDOWEDGE](https://github.com/charonn0/WinLib/wiki/Win32-Module#wiki-constants), [WS_EX_TOOLWINDOW](https://github.com/charonn0/WinLib/wiki/Win32-Module#wiki-constants), and [WS_EX_TOPMOST](https://github.com/charonn0/WinLib/wiki/Win32-Module#wiki-constants) combined using `BitOr`.

##See also
* [Extended window styles on MSDN](http://msdn.microsoft.com/en-us/library/windows/desktop/ff700543%28v=vs.85%29.aspx)