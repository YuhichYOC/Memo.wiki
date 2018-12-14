	Option Explicit
	
	Private enumEnd As Integer
	Private i As Integer
	
	Public Sub Init()
	
	  enumEnd = Application.ActiveWorkbook.Sheets.count
	  i = 1
	
	End Sub
	
	Public Function GetSheet() As Worksheet
	
	  Set GetSheet = Application.ActiveWorkbook.Sheets(i)
	
	End Function
	
	Public Function GetSheetIndex() As Integer
	
	  GetSheetIndex = i
	
	End Function
	
	Public Function ForEach() As Boolean
	
	  If (i >= enumEnd) Then
	    ForEach = True
	  Else
	    ForEach = False
	    i = i + 1
	  End If
	
	End Function