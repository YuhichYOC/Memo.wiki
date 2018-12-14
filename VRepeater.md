	Option Explicit
	
	Private re As RangeEnumerator
	
	Public Sub Init(ByVal arg As Range)
	  Set re = New RangeEnumerator
	  Call re.Init(arg)
	End Sub
	
	Public Sub Fill()
	
	  Call re.ResetThis
	  Dim c As Range
	  Do
	    If (Not re.IsStartV()) Then
	      Set c = re.GetCell()
	      If (c.Value = "") Then
	        Dim avalue As String
	        avalue = re.GetCellWithOffset(0, -1).Value
	        If (avalue <> "") Then
	          c.Value = avalue
	        End If
	      End If
	    End If
	  Loop While (Not re.ForEachV())
	
	End Sub
	
	Public Sub Remove()
	
	  Call re.SeekEnd
	  Dim c As Range
	  Do
	    If (Not re.IsStartV()) Then
	      Set c = re.GetCell()
	      If (c.Value <> "") Then
	        Dim avalue As String
	        avalue = re.GetCellWithOffset(0, -1).Value
	        If (c.Value = avalue) Then
	          c.Value = ""
	        End If
	      End If
	    End If
	  Loop While (Not re.ForEachVR())
	
	End Sub
	
	Public Sub Whiteout()
	
	  Call re.ResetThis
	  Dim c As Range
	  Do
	    If (Not re.IsStartV()) Then
	      Set c = re.GetCell()
	      If (c.Value = re.GetCellWithOffset(0, -1).Value) Then
	        c.Font.ColorIndex = 2
	      End If
	    End If
	  Loop While (Not re.ForEachV())
	
	End Sub