	Option Explicit
	
	Public Function Run(ByVal keyword As String _
	                  , ByVal rowcount As Integer _
	                  , ByVal colcount As Integer _
	                  ) As ArrayList
	
	  Dim se As SheetEnumerator
	  Set se = New SheetEnumerator
	  Call se.Init
	  Dim ret As ArrayList
	  Set ret = New ArrayList
	  Dim s As Worksheet
	  Do
	    Set s = se.GetSheet()
	    Dim re As RangeEnumerator
	    Set re = New RangeEnumerator
	    Call re.Init(s.Range(s.Cells(1, 1), s.Cells(rowcount, colcount)))
	    Dim c As Range
	    Do
	      Set c = re.GetCell()
	      If (InStr(c.Value, keyword) > 0) Then
	        Dim add As ArrayList
	        Set add = New ArrayList
	        Call add.add(s.Name)
	        Call add.add(re.GetRix())
	        Call add.add(c.Value)
	        Call ret.add(add)
	      End If
	    Loop While (Not re.ForEachH())
	  Loop While (Not se.ForEach())
	  Set Run = ret
	
	End Function
	
	Public Function RunSheet(ByVal keyword As String _
	                       , ByVal rowcount As Integer _
	                       , ByVal colcount As Integer _
	                       ) As ArrayList
	
	  Dim ret As ArrayList
	  Set ret = New ArrayList
	  Dim re As RangeEnumerator
	  Set re = New RangeEnumerator
	  Call re.Init(Range(Cells(1, 1), Cells(rowcount, colcount)))
	  Dim c As Range
	  Do
	    Set c = re.GetCell()
	    If (InStr(c.Value, keyword) > 0) Then
	      Dim add As ArrayList
	      Set add = New ArrayList
	      Call add.add(re.GetRix())
	      Call add.add(c.Value)
	      Call ret.add(add)
	    End If
	  Loop While (Not re.ForEachH())
	  Set RunSheet = ret
	
	End Function