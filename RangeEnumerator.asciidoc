	Option Explicit
	
	Private r As Range
	Private fc As FocusCoordinates
	
	Public Sub Init(ByVal arg As Range)
	  Set r = arg
	  Set fc = New FocusCoordinates
	  Call fc.Init(arg)
	End Sub
	
	Public Sub ResetThis()
	  Call fc.ResetThis
	End Sub
	
	Public Sub SeekEnd()
	  Call fc.SeekEnd
	End Sub
	
	Public Function IsStartV() As Boolean
	  If (fc.GetRix() = 1) Then
	    IsStartV = True
	  Else
	    IsStartV = False
	  End If
	End Function
	
	Public Function IsEndV() As Boolean
	  If (fc.GetRix() = fc.GetRowCount()) Then
	    IsEndV = True
	  Else
	    IsEndV = False
	  End If
	End Function
	
	Public Function IsStartH() As Boolean
	  If (fc.GetCix() = 1) Then
	    IsStartH = True
	  Else
	    IsStartH = False
	  End If
	End Function
	
	Public Function IsEndH() As Boolean
	  If (fc.GetCix() = fc.GetColCount()) Then
	    IsEndH = True
	  Else
	    IsEndH = False
	  End If
	End Function
	
	Public Function GetRix() As Integer
	  GetRix = fc.GetRix()
	End Function
	
	Public Function GetCix() As Integer
	  GetCix = fc.GetCix()
	End Function
	
	Public Function ForEachH() As Boolean
	
	  Call fc.MoveH
	  If (fc.GetRix() > fc.GetRowCount()) Then
	    ForEachH = True
	  Else
	    ForEachH = False
	  End If
	
	End Function
	
	Public Function ForEachHR() As Boolean
	
	  Call fc.MoveHR
	  If (fc.GetRix() < 1) Then
	    ForEachHR = True
	  Else
	    ForEachHR = False
	  End If
	
	End Function
	
	Public Function ForEachV() As Boolean
	
	  Call fc.MoveV
	  If (fc.GetCix() > fc.GetColCount()) Then
	    ForEachV = True
	  Else
	    ForEachV = False
	  End If
	
	End Function
	
	Public Function ForEachVR() As Boolean
	
	  Call fc.MoveVR
	  If (fc.GetCix() < 1) Then
	    ForEachVR = True
	  Else
	    ForEachVR = False
	  End If
	
	End Function
	
	Public Function ForEachV2H(ByVal arg As Boolean) As Boolean
	
	  Call fc.MoveV2H(arg)
	  If (fc.GetRix() > fc.GetRowCount()) Then
	    ForEachV2H = True
	  Else
	    ForEachV2H = False
	  End If
	
	End Function
	
	Public Function GetCell() As Range
	  Set GetCell = r.Cells(fc.GetRix(), fc.GetCix())
	End Function
	
	Public Function GetCellWithOffset(ByVal addx As Integer, ByVal addy As Integer) As Range
	  Set GetCellWithOffset = r.Cells(fc.GetRix() + addy, fc.GetCix() + addx)
	End Function
	
	Public Function GetCellTopH() As Range
	  Set GetCellTopH = r.Cells(fc.GetRix(), 1)
	End Function
	
	Public Function GetCellTopV() As Range
	  Set GetCellTopV = r.Cells(1, fc.GetCix())
	End Function