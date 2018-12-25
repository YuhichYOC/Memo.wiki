	Public Function RegexRun(ByVal keyword As String _
	                       , ByVal rowcount As Integer _
	                       , ByVal colcount As Integer _
	                       ) As ArrayList
	
	  Dim se As SheetEnumerator
	  Set se = New SheetEnumerator
	  Call se.Init
	  Dim ret As ArrayList
	  Set ret = New ArrayList
	  Dim s As Worksheet
	  Dim r As Object
	  Set r = CreateObject("VBScript.RegExp")
	  r.Pattern = keyword
	  Do
	    ' シート列挙
	    Set s = se.GetSheet()
	    Dim re As RangeEnumerator
	    Set re = New RangeEnumerator
	    Call re.Init(s.Range(s.Cells(1, 1), s.Cells(rowcount, colcount)))
	    Dim c As Range
	    Do
	      ' セル列挙
	      Set c = re.GetCell()
	      If (r.Test(c.Value)) Then
	        Dim add As ArrayList
	        Set add = New ArrayList
	        Call add.add(s.Name)
	        Call add.add(re.GetRix())
	        Call add.add(c.Value)
	        Call ret.add(add)
	      End If
	    Loop While (Not re.ForEachH())
	  Loop While (Not se.ForEach())
	  Set RegexRun = ret
	
	End Function
	
	Public Function RegexRunSheet(ByVal keyword As String _
	                            , ByVal rowcount As Integer _
	                            , ByVal colcount As Integer _
	                            ) As ArrayList
	
	  Dim ret As ArrayList
	  Set ret = New ArrayList
	  Dim re As RangeEnumerator
	  Set re = New RangeEnumerator
	  Call re.Init(Range(Cells(1, 1), Cells(rowcount, colcount)))
	  Dim r As Object
	  Set r = CreateObject("VBScript.RegExp")
	  r.Pattern = keyword
	  Dim c As Range
	  Do
	    Set c = re.GetCell()
	    If (r.Test(c.Value)) Then
	      Dim add As ArrayList
	      Set add = New ArrayList
	      Call add.add(re.GetRix())
	      Call add.add(c.Value)
	      Call ret.add(add)
	    End If
	  Loop While (Not re.ForEachH())
	  Set RegexRunSheet = ret
	
	End Function
