	Option Explicit
	
	Private Sub CommandButton1_Click()
	
	On Error GoTo ERROR_TRAP
	
	  Call Run
	
	  Exit Sub
	
	ERROR_TRAP:
	
	  MsgBox Err.Description
	
	End Sub
	
	Private Sub Run()
	
	  Dim fileext As String
	  fileext = TextBox1.Text
	  Dim dirpath As String
	  dirpath = TextBox2.Text
	  Dim r As TextFileReader
	  Set r = New TextFileReader
	  Call r.Init(dirpath, fileext)
	  Dim result As ArrayList
	  Set result = r.Run()
	  Dim i As Integer
	  For i = 0 To result.count - 1
	    Worksheets.add after:=Worksheets(Worksheets.count)
	    Call MoveToLastSheet
	    ActiveSheet.Name = result(i)(0)
	    Call FillIntoSheet(result(i)(1))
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
	
	Private Sub FillIntoSheet(ByVal arg As ArrayList)
	
	  Dim i As Integer
	  For i = 0 To arg.count - 1
	    ActiveSheet.Cells(i + 1, 1).Value = arg(i)
	  Next i
	  Call arg.Clear
	
	End Sub