	Option Explicit
	
	Private dirpath As String
	Private fileext As String
	Private ret As ArrayList
	
	Public Sub Init(ByVal arg1d As String, ByVal arg2e As String)
	  dirpath = arg1d
	  fileext = arg2e
	  Set ret = New ArrayList
	End Sub
	
	Public Function Run() As ArrayList
	
	  Dim targetfiles As ArrayList
	  Set targetfiles = EnumerateFiles()
	  Dim i As Integer
	  For i = 0 To targetfiles.count - 1
	    Dim add As ArrayList
	    Set add = New ArrayList
	    Call add.add(CutFirstDot(targetfiles(i)))
	    Call add.add(TextFileToList(targetfiles(i)))
	    Call ret.add(add)
	  Next i
	  Set Run = ret
	
	End Function
	
	Private Function EnumerateFiles() As ArrayList
	
	  Dim flist As ArrayList
	  Set flist = New ArrayList
	  Dim d As String
	  d = dirpath & "\" & "*." & fileext
	  Dim F As String
	  F = Dir(d)
	  Do While (F <> "")
	    Call flist.add(F)
	    F = Dir()
	  Loop
	  Set EnumerateFiles = flist
	
	End Function
	
	Private Function CutFirstDot(ByVal arg1n As String) As String
	
	  CutFirstDot = Left(arg1n, InStr(1, arg1n, ".") - 1)
	
	End Function
	
	Private Function TextFileToList(ByVal arg1f As String) As ArrayList
	
	  Dim llist As ArrayList
	  Set llist = New ArrayList
	  Dim F As String
	  F = dirpath & "\" & arg1f
	  Open F For Input As #1
	  Dim b As String
	  Do Until EOF(1)
	    Line Input #1, b
	    Call llist.add(b)
	  Loop
	  Close #1
	  Set TextFileToList = llist
	
	End Function