	Option Explicit
	
	Private Sub RunGrep_Click()
	
	On Error GoTo ERROR_TRAP
	
	  If (GrepRegex.Value) Then
	    PerformRunGrepRegex
	  Else
	    PerformRunGrep
	  End If
	
	  Exit Sub
	
	ERROR_TRAP:
	
	  Dim msg As String
	  msg = "UserForm_Activate"
	  msg = msg & vbCrLf
	  msg = msg & Err.Description
	  MsgBox msg
	
	End Sub
	
	Private Sub RunSheetGrep_Click()
	
	On Error GoTo ERROR_TRAP
	
	  If (SheetGrepRegex.Value) Then
	    PerformRunSheetRegex
	  Else
	    PerformRunSheetGrep
	  End If
	
	  Exit Sub
	
	ERROR_TRAP:
	
	  Dim msg As String
	  msg = "UserForm_Activate"
	  msg = msg & vbCrLf
	  msg = msg & Err.Description
	  MsgBox msg
	
	End Sub
	
	Private Sub RunRead_Click()
	
	On Error GoTo ERROR_TRAP
	
	  PerformTextFileRead
	
	  Exit Sub
	
	ERROR_TRAP:
	
	  Dim msg As String
	  msg = "UserForm_Activate"
	  msg = msg & vbCrLf
	  msg = msg & Err.Description
	  MsgBox msg
	
	End Sub
	
	Private Sub RunNotMatch_Click()
	
	On Error GoTo ERROR_TRAP
	
	  PerformNotMatch
	
	  Exit Sub
	
	ERROR_TRAP:
	
	  Dim msg As String
	  msg = "UserForm_Activate"
	  msg = msg & vbCrLf
	  msg = msg & Err.Description
	  MsgBox msg
	
	End Sub
	
	Private Sub RunRegexReplace_Click()
	
	On Error GoTo ERROR_TRAP
	
	  PerformRunRegexReplace
	
	  Exit Sub
	
	ERROR_TRAP:
	
	  Dim msg As String
	  msg = "UserForm_Activate"
	  msg = msg & vbCrLf
	  msg = msg & Err.Description
	  MsgBox msg
	
	End Sub
	
	Private Sub RunSheetRegexReplace_Click()
	
	On Error GoTo ERROR_TRAP
	
	  PerformRunSheetRegexReplace
	
	  Exit Sub
	
	ERROR_TRAP:
	
	  Dim msg As String
	  msg = "UserForm_Activate"
	  msg = msg & vbCrLf
	  msg = msg & Err.Description
	  MsgBox msg
	
	End Sub
	
	Private Sub UserForm_Activate()
	
	On Error GoTo ERROR_TRAP
	
	  Dim w As Integer
	  w = Width
	  Dim h As Integer
	  h = Height
	  MultiPage1.Top = 0
	  MultiPage1.Left = 0
	  MultiPage1.Width = w
	  MultiPage1.Height = h
	
	  Call PageGrepResize(w)
	  Call PageSheetGrepResize(w)
	  Call PageTextFileReadResize(w)
	  Call PageNotMatchResize(w)
	  Call PageRegexReplaceResize(w)
	  Call PageSheetRegexReplaceResize(w)
	
	  Exit Sub
	
	ERROR_TRAP:
	
	  Dim msg As String
	  msg = "UserForm_Activate"
	  msg = msg & vbCrLf
	  msg = msg & Err.Description
	  MsgBox msg
	
	End Sub
	
	Private Sub UserForm_Resize()
	
	On Error GoTo ERROR_TRAP
	
	  Dim w As Integer
	  w = Width
	  Dim h As Integer
	  h = Height
	  MultiPage1.Top = 0
	  MultiPage1.Left = 0
	  MultiPage1.Width = w
	  MultiPage1.Height = h
	
	  Call PageGrepResize(w)
	  Call PageSheetGrepResize(w)
	  Call PageTextFileReadResize(w)
	  Call PageNotMatchResize(w)
	  Call PageRegexReplaceResize(w)
	  Call PageSheetRegexReplaceResize(w)
	
	  Exit Sub
	
	ERROR_TRAP:
	
	  Dim msg As String
	  msg = "UserForm_Resize"
	  msg = msg & vbCrLf
	  msg = msg & Err.Description
	  MsgBox msg
	
	End Sub
	
	Private Sub PageGrepResize(ByVal w As Integer)
	
	On Error GoTo ERROR_TRAP
	
	  Call ShLabel(CGrepRow, w, 0)
	  Call ShText(GrepRow, w, 0)
	  Call ShLabel(CGrepColumn, w, 1)
	  Call ShText(GrepColumn, w, 1)
	  Call ShLabel(CGrepKeyword, w, 2)
	  Call ShText(GrepKeyword, w, 2)
	  Call ShCheck(GrepRegex, w, 3)
	  Call ShButton(RunGrep, w, CSng(3.5))
	
	  Exit Sub
	
	ERROR_TRAP:
	
	  Dim msg As String
	  msg = "PageGrepResize"
	  msg = msg & vbCrLf
	  msg = msg & Err.Description
	  MsgBox msg
	
	End Sub
	
	Private Sub PageSheetGrepResize(ByVal w As Integer)
	
	On Error GoTo ERROR_TRAP
	
	  Call ShLabel(CSheetGrepRow, w, 0)
	  Call ShText(SheetGrepRow, w, 0)
	  Call ShLabel(CSheetGrepColumn, w, 1)
	  Call ShText(SheetGrepColumn, w, 1)
	  Call ShLabel(CSheetGrepKeyword, w, 2)
	  Call ShText(SheetGrepKeyword, w, 2)
	  Call ShCheck(SheetGrepRegex, w, 3)
	  Call ShButton(RunSheetGrep, w, CSng(3.5))
	
	  Exit Sub
	
	ERROR_TRAP:
	
	  Dim msg As String
	  msg = "PageSheetGrepResize"
	  msg = msg & vbCrLf
	  msg = msg & Err.Description
	  MsgBox msg
	
	End Sub
