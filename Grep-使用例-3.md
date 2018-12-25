	Private Sub PageTextFileReadResize(ByVal w As Integer)
	
	On Error GoTo ERROR_TRAP
	
	  Call ShLabel(CExt, w, 0)
	  Call ShText(Ext, w, 0)
	  Call ShLabel(CDir, w, 1)
	  Call ShText(Dir, w, 1)
	  Call ShButton(RunRead, w, CSng(2))
	
	  Exit Sub
	
	ERROR_TRAP:
	
	  Dim msg As String
	  msg = "PageTextFileReadResize"
	  msg = msg & vbCrLf
	  msg = msg & Err.Description
	  MsgBox msg
	
	End Sub
	
	Private Sub PageNotMatchResize(ByVal w As Integer)
	
	On Error GoTo ERROR_TRAP
	
	  Call ShLabel(CNotMatchRow, w, 0)
	  Call ShText(NotMatchRow, w, 0)
	  Call ShLabel(CNotMatchColumn, w, 1)
	  Call ShText(NotMatchColumn, w, 1)
	  Call ShLabel(CNotMatchKeyword, w, 2)
	  Call ShText(NotMatchKeyword, w, 2)
	  Call ShButton(RunNotMatch, w, CSng(3))
	
	  Exit Sub
	
	ERROR_TRAP:
	
	  Dim msg As String
	  msg = "PageNotMatchResize"
	  msg = msg & vbCrLf
	  msg = msg & Err.Description
	  MsgBox msg
	
	End Sub
	
	Private Sub PageRegexReplaceResize(ByVal w As Integer)
	
	On Error GoTo ERROR_TRAP
	
	  Call ShLabel(CRegexReplaceRow, w, 0)
	  Call ShText(RegexReplaceRow, w, 0)
	  Call ShLabel(CRegexReplaceColumn, w, 1)
	  Call ShText(RegexReplaceColumn, w, 1)
	  Call ShLabel(CRegexReplaceKeyword, w, 2)
	  Call ShText(RegexReplaceKeyword, w, 2)
	  Call ShLabel(CRegexReplaceReplacement, w, 3)
	  Call ShText(RegexReplaceReplacement, w, 3)
	  Call ShButton(RunRegexReplace, w, CSng(4))
	
	  Exit Sub
	
	ERROR_TRAP:
	
	  Dim msg As String
	  msg = "PageRegexReplaceResize"
	  msg = msg & vbCrLf
	  msg = msg & Err.Description
	  MsgBox msg
	
	End Sub
	
	Private Sub PageSheetRegexReplaceResize(ByVal w As Integer)
	
	On Error GoTo ERROR_TRAP
	
	  Call ShLabel(CSheetRegexReplaceRow, w, 0)
	  Call ShText(SheetRegexReplaceRow, w, 0)
	  Call ShLabel(CSheetRegexReplaceColumn, w, 1)
	  Call ShText(SheetRegexReplaceColumn, w, 1)
	  Call ShLabel(CSheetRegexReplaceKeyword, w, 2)
	  Call ShText(SheetRegexReplaceKeyword, w, 2)
	  Call ShLabel(CSheetRegexReplaceReplacement, w, 3)
	  Call ShText(SheetRegexReplaceReplacement, w, 3)
	  Call ShButton(RunSheetRegexReplace, w, CSng(4))
	
	  Exit Sub
	
	ERROR_TRAP:
	
	  Dim msg As String
	  msg = "PageSheetRegexReplaceResize"
	  msg = msg & vbCrLf
	  msg = msg & Err.Description
	  MsgBox msg
	
	End Sub
	
	Private Sub ShLabel(ByVal arg As MSForms.Label, ByVal w As Integer, ByVal l As Integer)
	  arg.Width = w - 10
	  arg.Left = 5
	  arg.Height = 12
	  arg.Top = 12 + (42 * l)
	End Sub
	Private Sub ShText(ByVal arg As MSForms.TextBox, ByVal w As Integer, ByVal l As Integer)
	  arg.Width = w - 10
	  arg.Left = 5
	  arg.Height = 18
	  arg.Top = 30 + (42 * l)
	End Sub
	Private Sub ShButton(ByVal arg As MSForms.CommandButton, ByVal w As Integer, ByVal l As Single)
	  arg.Width = w - 10
	  arg.Left = 5
	  arg.Height = 24
	  If ((l Mod 1) > 0) Then
	    arg.Top = 30 + (42 * Int(l))
	  Else
	    arg.Top = 12 + (42 * l)
	  End If
	End Sub
	Private Sub ShCheck(ByVal arg As MSForms.CheckBox, ByVal w As Integer, ByVal l As Integer)
	  arg.Width = w - 10
	  arg.Left = 5
	  arg.Height = 18
	  arg.Top = 12 + (42 * l)
	End Sub
	
	Private Sub PerformRunGrep()
	
	  Dim maxrowcount As String
	  maxrowcount = GrepRow.Text
	  Dim rowcount As Integer
	  rowcount = CInt(maxrowcount)
	  Dim maxcolcount As String
	  maxcolcount = GrepColumn.Text
	  Dim colcount As Integer
	  colcount = CInt(maxcolcount)
	  Dim keyword As String
	  keyword = GrepKeyword.Text
	  Dim g As Grepper
	  Set g = New Grepper
	  Dim result As ArrayList
	  Set result = g.Run(keyword, rowcount, colcount)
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
	
	Private Sub PerformRunGrepRegex()
	
	  Dim maxrowcount As String
	  maxrowcount = GrepRow.Text
	  Dim rowcount As Integer
	  rowcount = CInt(maxrowcount)
	  Dim maxcolcount As String
	  maxcolcount = GrepColumn.Text
	  Dim colcount As Integer
	  colcount = CInt(maxcolcount)
	  Dim keyword As String
	  keyword = GrepKeyword.Text
	  Dim g As Grepper
	  Set g = New Grepper
	  Dim result As ArrayList
	  Set result = g.RegexRun(keyword, rowcount, colcount)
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
	
	Private Sub PerformRunSheetGrep()
	
	  Dim maxrowcount As String
	  maxrowcount = SheetGrepRow.Text
	  Dim rowcount As Integer
	  rowcount = CInt(maxrowcount)
	  Dim maxcolcount As String
	  maxcolcount = SheetGrepColumn.Text
	  Dim colcount As Integer
	  colcount = CInt(maxcolcount)
	  Dim keyword As String
	  keyword = SheetGrepKeyword.Text
	  Dim g As Grepper
	  Set g = New Grepper
	  Dim result As ArrayList
	  Set result = g.RunSheet(keyword, rowcount, colcount)
	  Worksheets.add after:=Worksheets(Worksheets.count)
	  Worksheets(Worksheets.count).Activate
	  Dim i As Integer
	  For i = 0 To result.count - 1
	    ActiveSheet.Cells(i + 1, 1).Value = result(i)(0)
	    ActiveSheet.Cells(i + 1, 2).Value = result(i)(1)
	  Next i
	  Call result.Clear
	
	End Sub
	
	Private Sub PerformRunSheetRegex()
	
	  Dim maxrowcount As String
	  maxrowcount = SheetGrepRow.Text
	  Dim rowcount As Integer
	  rowcount = CInt(maxrowcount)
	  Dim maxcolcount As String
	  maxcolcount = SheetGrepColumn.Text
	  Dim colcount As Integer
	  colcount = CInt(maxcolcount)
	  Dim keyword As String
	  keyword = SheetGrepKeyword.Text
	  Dim g As Grepper
	  Set g = New Grepper
	  Dim result As ArrayList
	  Set result = g.RegexRunSheet(keyword, rowcount, colcount)
	  Worksheets.add after:=Worksheets(Worksheets.count)
	  Worksheets(Worksheets.count).Activate
	  Dim i As Integer
	  For i = 0 To result.count - 1
	    ActiveSheet.Cells(i + 1, 1).Value = result(i)(0)
	    ActiveSheet.Cells(i + 1, 2).Value = result(i)(1)
	  Next i
	  Call result.Clear
	
	End Sub
