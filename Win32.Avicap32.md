Namespace: [Win32](https://github.com/charonn0/WinLib/wiki/Win32-Module).AviCap32

##External Methods
    Protected Soft Declare Function capCreateCaptureWindow Lib "Avicap32" Alias "capCreateCaptureWindowW" (WindowName As WString, Style As Integer, X As Integer, Y As Integer, Width As Integer, Height As Integer, Parent As Integer, ID As Integer) As Integer
	Protected Soft Declare Function capGetDriverDescription Lib "Avicap32" Alias "capGetDriverDescriptionW" (DriverIndex As UInt16, DriverName As Ptr, NameLen As Integer, DriverVersion As Ptr, VersionLen As Integer) As Boolean