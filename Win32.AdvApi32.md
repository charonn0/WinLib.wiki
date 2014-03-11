Namespace: [Win32](https://github.com/charonn0/WinLib/wiki/Win32-Module).AdvApi32

##External Methods
    Protected Declare Function AbortSystemShutdown Lib "AdvApi32" Alias "AbortSystemShutdownW" (MachineName As WString) As Boolean
    Protected Declare Function AdjustTokenPrivileges Lib "AdvApi32" (tHandle As Integer, disableAllPrivs As Boolean, newState As Ptr, buffLength As Integer, prevPrivs As Ptr, ByRef retLen As Integer) As Boolean
    Protected Declare Function CloseServiceHandle Lib "AdvApi32" (ServiceHandle As Integer) As Boolean
    Protected Declare Function ControlService Lib "AdvApi32" (ServiceHandle As Integer, Control As Integer, ByRef Status As SERVICE_STATUS) As Boolean
    Protected Declare Function CryptAcquireContext Lib "AdvApi32" Alias "CryptAcquireContextW" (ByRef provider as Integer, container as Integer, providerName as WString, providerType as Integer, flags as Integer) As Boolean
    Protected Declare Function CryptCreateHash Lib "AdvApi32" (Provider as Integer, Algorithm as Integer, Key as Integer, flags as Integer, ByRef hashHandle as Integer) As Boolean
    Protected Declare Sub CryptDestroyHash Lib "AdvApi32" (HashHandle As Integer)
    Protected Declare Function CryptGetHashParam Lib "AdvApi32" (hashHandle as Integer, type as Integer, value as Ptr, ByRef length as Integer, flags as Integer) As Boolean
    Protected Declare Function CryptHashData Lib "AdvApi32" (hashHandle as Integer, data as Ptr, length as Integer, flags as Integer) As Boolean
    Protected Declare Function DecryptFile Lib "AdvApi32" Alias "DecryptFileW" (FilePath As WString, Reserved As Integer) As Boolean
    Protected Soft Declare Function EncryptFile Lib "AdvApi32" Alias "EncryptFileW" (FilePath As WString) As Boolean
    Protected Declare Function GetServiceDisplayName Lib "AdvApi32" Alias "GetServiceDisplayNameW" (SCManager As Integer, ServiceName As WString, DisplayName As Ptr, ByRef ServiceNameSize As Integer) As Boolean
    Protected Declare Function GetServiceKeyName Lib "AdvApi32" Alias "GetServiceKeyNameW" (SCManager As Integer, DisplayName As WString, ServiceName As Ptr, ByRef ServiceNameSize As Integer) As Boolean
    Protected Declare Function GetUserName Lib "AdvApi32" Alias "GetUserNameW" (buffer As Ptr, ByRef buffSize As Integer) As Boolean
    Protected Declare Function InitiateSystemShutdown Lib "AdvApi32" Alias "InitiateSystemShutdownW" (MachineName As WString, Message As WString, TimeOut As Integer, ForceAppsClosed As Boolean, RebootAfterShutdown As Boolean) As Boolean
    Protected Declare Function InitiateSystemShutdownEx Lib "AdvApi32" Alias "InitiateSystemShutdownExW" (MachineName As WString, Message As WString, TimeOut As Integer, ForceAppsClosed As Boolean, RebootAfterShutdown As Boolean, Reason As Integer) As Boolean
    Protected Declare Function LookupPrivilegeValue Lib "AdvApi32" Alias "LookupPrivilegeValueW" (sysName As WString, privName As WString, Luid As Ptr) As Boolean
    Protected Declare Function LookupPrivilegeValue Lib "AdvApi32" Alias "LookupPrivilegeValueW" (sysName As WString, privName As WString, ByRef Luid As TOKEN_PRIVILEGES) As Boolean
    Protected Declare Function OpenProcessToken Lib "AdvApi32" (handle As Integer, access As Integer, ByRef tHandle As Integer) As Boolean
    Protected Declare Function OpenSCManager Lib "AdvApi32" Alias "OpenSCManagerW" (MachineName As WString, DatabaseName As WString, DesiredAccess As Integer) As Integer
    Protected Declare Function OpenService Lib "AdvApi32" Alias "OpenServiceW" (SCManager As Integer, ServiceName As WString, DesiredAccess As Integer) As Integer
    Protected Declare Function QueryServiceConfig Lib "AdvApi32" Alias "QueryServiceConfigW" (SCManager As Integer, DataBuffer As Ptr, BufferSize As Integer, ByRef NeededSize As Integer) As Boolean
    Protected Declare Function QueryServiceStatus Lib "AdvApi32" (ServiceHandle As Integer, ByRef Status As SERVICE_STATUS) As Boolean
    Protected Declare Function SaferiIsExecutableFileType Lib "AdvApi32" (FilePath As WString, OmitEXE As Boolean) As Boolean
    Protected Declare Function StartService Lib "AdvApi32" Alias "StartServiceW" (ServiceHandle As Integer, NumServiceArgs As Integer, ServiceArguments As Ptr) As Boolean