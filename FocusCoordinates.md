	Option Explicit
	
	Private rix As Integer
	Private cix As Integer
	
	Private rcount As Integer
	Private ccount As Integer
	
	Public Sub Init(ByVal arg As Range)
	  rix = 1
	  cix = 1
	  rcount = arg.Rows.count
	  ccount = arg.Columns.count
	End Sub
	
	Public Sub ResetThis()
	  rix = 1
	  cix = 1
	End Sub
	
	Public Sub SeekEnd()
	  rix = rcount
	  cix = ccount
	End Sub
	
	Public Function GetRowCount() As Integer
	  GetRowCount = rcount
	End Function
	
	Public Function GetColCount() As Integer
	  GetColCount = ccount
	End Function
	
	Public Function GetRix() As Integer
	  GetRix = rix
	End Function
	
	Public Function GetCix() As Integer
	  GetCix = cix
	End Function
	
	Public Sub MoveV()
	
	  If (rix < rcount) Then
	    rix = rix + 1
	  Else
	    rix = 1
	    cix = cix + 1
	  End If
	
	End Sub
	
	Public Sub MoveVR()
	
	  If (rix > 1) Then
	    rix = rix - 1
	  Else
	    rix = rcount
	    cix = cix - 1
	  End If
	
	End Sub
	
	Public Sub MoveH()
	
	  If (cix < ccount) Then
	    cix = cix + 1
	  Else
	    cix = 1
	    rix = rix + 1
	  End If
	
	End Sub
	
	Public Sub MoveHR()
	
	  If (cix > 1) Then
	    cix = cix - 1
	  Else
	    cix = ccount
	    rix = rix - 1
	  End If
	
	End Sub
	
	Public Sub MoveV2H(ByVal arg As Boolean)
	
	  If (arg) Then
	    If (cix < ccount) Then
	      cix = cix + 1
	    Else
	      cix = 1
	      rix = rix + 1
	    End If
	  Else
	    If (cix > 1) Then
	      cix = 1
	    End If
	    rix = rix + 1
	  End If
	
	End Sub