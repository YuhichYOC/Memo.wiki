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
	    If (Not re.IsStartH()) Then
	      Set c = re.GetCell()
	      If (c.Value = "") Then
	        Dim avalue As String
	        avalue = re.GetCellWithOffset(-1, 0).Value
	        If (avalue <> "") Then
	          c.Value = avalue
	        End If
	      End If
	    End If
	  Loop While (Not re.ForEachH())
	
	End Sub
	
	Public Sub Remove()
	
	  Call re.SeekEnd
	  Dim c As Range
	  Do
	    If (Not re.IsStartH()) Then
	      Set c = re.GetCell()
	      If (c.Value <> "") Then
	        Dim avalue As String
	        avalue = re.GetCellWithOffset(-1, 0).Value
	        If (c.Value = avalue) Then
	          c.Value = ""
	        End If
	      End If
	    End If
	  Loop While (Not re.ForEachHR())
	
	End Sub