```vba
Option Explicit

Public Sub run(ByVal ex As StructuredException)
  Dim i_e As StructuredException
  Set i_e = New StructuredException
On Error GoTo ERROR_TRAP
  Dim re As RangeEnumerator
  Set re = New RangeEnumerator
  Call re.init(Application.Selection)
  Do
    re.GetCell().EntireRow.RowHeight = re.GetCell().EntireRow.RowHeight + 12
    If (re.IsEndV()) Then
      GoTo BREAK_POINT
    End If
  Loop While (Not re.ForEachV())
BREAK_POINT:
  Exit Sub
ERROR_TRAP:
  Call i_e.setError(Err, "RowHeightPlus::run")
  Call ex.setInnerException(i_e)
  Error 1
End Sub
```