	Private Sub PerformTextFileRead()
	
	  Dim fileext As String
	  fileext = Ext.Text
	  Dim dirpath As String
	  dirpath = Dir.Text
	  Dim r As TextFileReader
	  Set r = New TextFileReader
	  Call r.Init(dirpath, fileext)
	  Dim result As ArrayList
	  Set result = r.Run()
	  Dim i As Integer
	  For i = 0 To result.count - 1
	    Worksheets.add after:=Worksheets(Worksheets.count)
	    Worksheets(Worksheets.count).Activate
	    ActiveSheet.Name = result(i)(0)
	    Call FillIntoSheet(result(i)(1))
	  Next i
	  Call result.Clear
	
	End Sub
	
	Private Sub PerformNotMatch()
	
	  Dim maxrowcount As String
	  maxrowcount = NotMatchRow.Text
	  Dim rowcount As Integer
	  rowcount = CInt(maxrowcount)
	  Dim maxcolcount As String
	  maxcolcount = NotMatchColumn.Text
	  Dim colcount As Integer
	  colcount = CInt(maxcolcount)
	  Dim keyword As String
	  keyword = NotMatchKeyword.Text
	  Dim s As Worksheet
	  Set s = Application.ActiveWorkbook.ActiveSheet
	  Dim pms As PartialMatchSearch
	  Set pms = New PartialMatchSearch
	  Dim result As ArrayList
	  Set result = pms.SheetRun(keyword, rowcount, colcount, s)
	  Dim minuslist As ArrayList
	  Set minuslist = New ArrayList
	  Dim i As Integer
	  For i = 0 To result.count - 1
	    If (minuslist.count > 0) Then
	      Dim j As Integer
	      For j = 0 To minuslist.count - 1
	        If (minuslist(j) = result(i)) Then
	          GoTo FOR_I_BREAK
	        End If
	      Next j
	    End If
	    Call minuslist.add(result(i))
	FOR_I_BREAK:
	  Next i
	
	  Dim k As Integer
	  For k = 1 To rowcount
	    Dim l As Integer
	    For l = 0 To minuslist.count - 1
	      If (k = minuslist(l)) Then
	        GoTo FOR_L_BREAK
	      End If
	    Next l
	    Dim target As Range
	    Set target = s.Rows(k)
	    target.Hidden = True
	FOR_L_BREAK:
	  Next k
	
	End Sub
	
	Private Sub PerformRunRegexReplace()
	
	  Dim maxrowcount As String
	  maxrowcount = RegexReplaceRow.Text
	  Dim rowcount As Integer
	  rowcount = CInt(maxrowcount)
	  Dim maxcolcount As String
	  maxcolcount = RegexReplaceColumn.Text
	  Dim colcount As Integer
	  colcount = CInt(maxcolcount)
	  Dim keyword As String
	  keyword = RegexReplaceKeyword.Text
	  Dim replacement As String
	  replacement = RegexReplaceReplacement.Text
	  Dim g As Grepper
	  Set g = New Grepper
	  Dim result As ArrayList
	  Set result = g.RegexRepl(keyword, replacement, rowcount, colcount)
	  Worksheets.add after:=Worksheets(Worksheets.count)
	  Worksheets(Worksheets.count).Activate
	  Dim i As Integer
	  For i = 0 To result.count - 1
	    ActiveSheet.Cells(i + 1, 1).Value = result(i)(0)
	    ActiveSheet.Cells(i + 1, 2).Value = result(i)(1)
	    ActiveSheet.Cells(i + 1, 3).Value = result(i)(2)
	    ActiveSheet.Cells(i + 1, 4).Value = result(i)(3)
	  Next i
	  Call result.Clear
	
	End Sub
	
	Private Sub PerformRunSheetRegexReplace()
	
	  Dim maxrowcount As String
	  maxrowcount = SheetRegexReplaceRow.Text
	  Dim rowcount As Integer
	  rowcount = CInt(maxrowcount)
	  Dim maxcolcount As String
	  maxcolcount = SheetRegexReplaceColumn.Text
	  Dim colcount As Integer
	  colcount = CInt(maxcolcount)
	  Dim keyword As String
	  keyword = SheetRegexReplaceKeyword.Text
	  Dim replacement As String
	  replacement = SheetRegexReplaceReplacement.Text
	  Dim g As Grepper
	  Set g = New Grepper
	  Dim result As ArrayList
	  Set result = g.RegexReplSheet(keyword, replacement, rowcount, colcount)
	  Worksheets.add after:=Worksheets(Worksheets.count)
	  Worksheets(Worksheets.count).Activate
	  Dim i As Integer
	  For i = 0 To result.count - 1
	    ActiveSheet.Cells(i + 1, 1).Value = result(i)(0)
	    ActiveSheet.Cells(i + 1, 2).Value = result(i)(1)
	    ActiveSheet.Cells(i + 1, 3).Value = result(i)(2)
	  Next i
	  Call result.Clear
	
	End Sub
