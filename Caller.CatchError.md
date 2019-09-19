```vba
Option Explicit

Public Sub Run_FocusA1_Run()
  Dim ex As StructuredException
  Set ex = New StructuredException
  Call ex.Init
On Error GoTo ERROR_TRAP
  Dim fa1 As FocusA1
  Set fa1 = New FocusA1
  Call fa1.Run(ex)
  Exit Sub
ERROR_TRAP:
  Call ex.setError(Err, "Caller::Run_FocusA1_Run")
  MsgBox ex.toString
End Sub

Public Sub Run_FocusA1_RunZoom85()
  Dim ex As StructuredException
  Set ex = New StructuredException
  Call ex.Init
On Error GoTo ERROR_TRAP
  Dim fa1 As FocusA1
  Set fa1 = New FocusA1
  Call fa1.RunZoom85(ex)
  Exit Sub
ERROR_TRAP:
  Call ex.setError(Err, "Caller::Run_FocusA1_RunZoom85")
  MsgBox ex.toString
End Sub

Public Sub Run_FocusA1_RunNG()
  Dim ex As StructuredException
  Set ex = New StructuredException
  Call ex.Init
On Error GoTo ERROR_TRAP
  Dim fa1 As FocusA1
  Set fa1 = New FocusA1
  Call fa1.RunNG(ex)
  Exit Sub
ERROR_TRAP:
  Call ex.setError(Err, "Caller::Run_FocusA1_RunNG")
  MsgBox ex.toString
End Sub
```