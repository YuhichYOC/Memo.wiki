```vba
Option Explicit

Public Sub Run(ByVal ex As StructuredException)
  Dim i_e As StructuredException
  Set i_e = New StructuredException
On Error GoTo ERROR_TRAP
  Dim se As SheetEnumerator
  Set se = New SheetEnumerator
  Call se.Init
  Do
    se.GetSheet().Activate
    se.GetSheet().Range("A1").Select
  Loop While (Not se.ForEach())
  Exit Sub
ERROR_TRAP:
  Call i_e.Init(Err.Number, Err.Description, "FocusA1::Run")
  Call ex.setInnerException(i_e)
End Sub

Public Sub RunZoom85(ByVal ex As StructuredException)
  Dim i_e As StructuredException
  Set i_e = New StructuredException
On Error GoTo ERROR_TRAP
  Dim se As SheetEnumerator
  Set se = New SheetEnumerator
  Call se.Init
  Do
    se.GetSheet().Activate
    se.GetSheet().Range("A1").Select
    Application.ActiveWindow.Zoom = 85
  Loop While (Not se.ForEach())
  Exit Sub
ERROR_TRAP:
  Call i_e.Init(Err.Number, Err.Description, "FocusA1::RunZoom85")
  Call ex.setInnerException(i_e)
End Sub
```