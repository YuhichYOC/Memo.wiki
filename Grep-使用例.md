	Option Explicit
	
	Private Sub CommandButton1_Click()
	
	On Error GoTo ERROR_TRAP
	
	  If (CheckBox1.Value) Then
	    Call RunSheet
	  Else
	    Call Run
	  End If
	
	  Exit Sub
	
	ERROR_TRAP:
	
	  MsgBox Err.Description
	
	End Sub
	
	Private Sub Run()
	
	  Dim keyword As String
	  keyword = TextBox1.Text
	  Dim maxrowcount As String
	  maxrowcount = TextBox2.Text
	  Dim rowcount As Integer
	  rowcount = CInt(maxrowcount)
	  Dim maxcolcount As String
	  maxcolcount = TextBox3.Text
	  Dim colcount As Integer
	  colcount = CInt(maxcolcount)
	  Dim g As Grepper
	  Set g = New Grepper
	  Dim result As ArrayList
	  Set result = g.Run(keyword, rowcount, colcount)
	  Worksheets.add after:=Worksheets(Worksheets.count)
	  MoveToLastSheet
	  Dim i As Integer
	  For i = 0 To result.count - 1
	    ActiveSheet.Cells(i + 1, 1).Value = result(i)(0)
	    ActiveSheet.Cells(i + 1, 2).Value = result(i)(1)
	    ActiveSheet.Cells(i + 1, 3).Value = result(i)(2)
	  Next i
	  Call result.Clear
	
	End Sub
	
	Private Sub RunSheet()
	
	  Dim keyword As String
	  keyword = TextBox1.Text
	  Dim maxrowcount As String
	  maxrowcount = TextBox2.Text
	  Dim rowcount As Integer
	  rowcount = CInt(maxrowcount)
	  Dim maxcolcount As String
	  maxcolcount = TextBox3.Text
	  Dim colcount As Integer
	  colcount = CInt(maxcolcount)
	  Dim g As Grepper
	  Set g = New Grepper
	  Dim result As ArrayList
	  Set result = g.RunSheet(keyword, rowcount, colcount)
	  Worksheets.add after:=Worksheets(Worksheets.count)
	  MoveToLastSheet
	  Dim i As Integer
	  For i = 0 To result.count - 1
	    ActiveSheet.Cells(i + 1, 1).Value = result(i)(0)
	    ActiveSheet.Cells(i + 1, 2).Value = result(i)(1)
	  Next i
	  Call result.Clear
	
	End Sub
	
	Private Sub MoveToLastSheet()
	
	  Dim count As Integer
	  count = Worksheets.count
	  Dim target As Worksheet
	  Set target = Worksheets(count)
	  target.Activate
	
	End Sub