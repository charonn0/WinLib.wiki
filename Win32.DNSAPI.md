Namespace: [Win32](https://github.com/charonn0/WinLib/wiki/Win32).DNSAPI

##External Methods
```vbnet
    Protected Declare Function DnsQuery Lib "DNSAPI" Alias "DnsQuery_A" (hostname As CString, type As Int16, options As Integer, reserved1 As Integer, ByRef result As Ptr, reserved As Integer) As Integer
Protected Declare Sub DnsRecordListFree Lib "DNSAPI" (listPtr As Integer, freeType As Integer)
```