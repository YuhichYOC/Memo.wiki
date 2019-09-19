```vba
Option Explicit

Public Sub Run(ByVal ex As StructuredException)
  Dim i_e As StructuredException
  Set i_e = New StructuredException
  Call i_e.Init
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
  Call i_e.setError(Err, "FocusA1::Run")
  Call ex.setInnerException(i_e)
  Error 1
End Sub

Public Sub RunZoom85(ByVal ex As StructuredException)
  Dim i_e As StructuredException
  Set i_e = New StructuredException
  Call i_e.Init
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
  Call i_e.setError(Err, "FocusA1::RunZoom85")
  Call ex.setInnerException(i_e)
  Error 1
End Sub

Public Sub RunNG(ByVal ex As StructuredException)
  Dim i_e As StructuredException
  Set i_e = New StructuredException
  Call i_e.Init
On Error GoTo ERROR_TRAP
  Dim se As SheetEnumerator
  Set se = New SheetEnumerator
  Call se.Init
  Do
    se.GetSheet().Activate
    se.GetSheet().Range("A1").Select
    Application.ActiveWindow.Zoom = 85
  Loop While (Not se.ForEach())
  Dim hoge As Variant
  hoge = se.GetSheet()         ' エラー発生
  Exit Sub
ERROR_TRAP:
  Call i_e.setError(Err, "FocusA1::RunNG")
  Call ex.setInnerException(i_e)
  Error 1
End Sub
```