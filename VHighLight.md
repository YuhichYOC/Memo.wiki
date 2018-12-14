	Option Explicit
	
	Private re As RangeEnumerator
	
	Public Sub Init(ByVal arg As Range)
	  Set re = New RangeEnumerator
	  Call re.Init(arg)
	End Sub
	
	Public Sub Paint()
	
	  Call re.ResetThis
	  Dim c As Range
	  Do
	    If (Not re.IsStartV()) Then
	      Set c = re.GetCell()
	      If (c.Value = "") Then
	      ElseIf (c.Value = " ") Then
	      ElseIf (c.Value = re.GetCellTopV().Value) Then
	        Call PaintInteriorRed(c)
	      End If
	    End If
	  Loop While (Not re.ForEachV())
	
	End Sub
	
	Private Sub PaintInteriorRed(ByVal arg As Range)
	  arg.Interior.ColorIndex = 3
	End Sub