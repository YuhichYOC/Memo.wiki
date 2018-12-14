	Option Explicit
	
	Private re As RangeEnumerator
	
	Public Sub Init(ByVal arg As Range)
	  Set re = New RangeEnumerator
	  Call re.Init(arg)
	End Sub
	
	Public Sub Cut()
	
	  Call re.ResetThis
	  Dim c As Range
	  Dim cl As Range
	  Do
	    If (Not re.IsStartH()) Then
	      Set c = re.GetCell()
	      If (c.Value = "") Then
	        Set cl = re.GetCellWithOffset(-1, 0)
	        If (cl.Value = " ") Then
	        ElseIf (cl.Value = "  ") Then
	        ElseIf (re.GetCellWithOffset(-1, 0).Value <> "") Then
	          c.Value = " "
	        End If
	      End If
	    End If
	  Loop While (Not re.ForEachH())
	
	End Sub
	
	Public Sub Remove()
	
	  Call re.ResetThis
	  Dim c As Range
	  Do
	    Set c = re.GetCell()
	    If (c.Value = " ") Then
	      c.Value = ""
	    ElseIf (c.Value = "  ") Then
	      c.Value = ""
	    ElseIf (c.Value = "   ") Then
	      c.Value = ""
	    End If
	  Loop While (Not re.ForEachH())
	
	End Sub