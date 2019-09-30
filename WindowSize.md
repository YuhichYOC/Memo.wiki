```vba
Option Explicit

Public Sub run(ByVal ex As StructuredException)
  Dim i_e As StructuredException
  Set i_e = New StructuredException
On Error GoTo ERROR_TRAP
  Call size900x500(i_e)
  Exit Sub
ERROR_TRAP:
  Call i_e.setError(Err, "WindowSize::run")
  Call ex.setInnerException(i_e)
  Error 1
End Sub

Private Sub size800x400(ByVal ex As StructuredException)
  Dim i_e As StructuredException
  Set i_e = New StructuredException
On Error GoTo ERROR_TRAP
  Dim c As Integer
  c = Application.Windows.count
  Dim i As Integer
  Dim w As Window
  For i = 1 To c
    If (Application.Windows.Item(i).Caption = "PERSONAL.XLSB") Then
      GoTo CONTINUE_POINT
    End If
    Set w = Application.Windows.Item(i)
    w.Width = 800
    w.Height = 400
CONTINUE_POINT:
  Next
  Exit Sub
ERROR_TRAP:
  Call i_e.setError(Err, "WindowSize::size800x400")
  Call ex.setInnerException(i_e)
  Error 1
End Sub

Private Sub size900x500(ByVal ex As StructuredException)
  Dim i_e As StructuredException
  Set i_e = New StructuredException
On Error GoTo ERROR_TRAP
  Dim c As Integer
  c = Application.Windows.count
  Dim i As Integer
  Dim w As Window
  For i = 1 To c
    If (Application.Windows.Item(i).Caption = "PERSONAL.XLSB") Then
      GoTo CONTINUE_POINT
    End If
    Set w = Application.Windows.Item(i)
    w.Width = 900
    w.Height = 500
CONTINUE_POINT:
  Next
  Exit Sub
ERROR_TRAP:
  Call i_e.setError(Err, "WindowSize::size800x400")
  Call ex.setInnerException(i_e)
  Error 1
End Sub
```