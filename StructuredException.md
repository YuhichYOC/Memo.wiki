```vba
Option Explicit

Private code As Integer
Private message As String
Private caught As String
Private i_e As StructuredException

Public Sub Init()
  Set i_e = Nothing
End Sub

Public Sub setError(ByVal e As ErrObject, ByVal arg As String)
  code = e.Number
  message = e.Description
  caught = arg
End Sub

Public Sub setInnerException(ByVal arg As StructuredException)
  Set i_e = arg
End Sub

Public Function toString() As String
  Dim ret As String
  ret = ""
  ret = ret + Str(code)
  ret = ret + vbCrLf
  ret = ret + message
  ret = ret + vbCrLf
  ret = ret + caught
  ret = ret + vbCrLf
  ret = ret + "--------------------------------------"
  ret = ret + vbCrLf
  If (Not i_e Is Nothing) Then
    ret = ret + i_e.toString
  End If
  toString = ret
End Function
```