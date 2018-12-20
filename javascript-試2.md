	<!DOCTYPE html>
	<html>
	  <head>
	    <script>
	      function read(e) {
	        var infile = e.target.files;
	        var reader = new FileReader();
	        reader.readAsText(infile[0]);
	        reader.onload = settext;
	      }
	      function settext(e) {
	        var ttext = document.getElementById("t");
	        ttext.value = e.target.result;
	        texttolist(e.target.result);
	      }
	      function pageloaded() {
	        var objective = document.getElementById("f");
	        objective.addEventListener("change", read, false);
	      }
	      function texttolist(arg) {
	        var testarray = arg.split(/\r\n|\r|\n/);
	        var ztext = document.getElementById("z");
	        for (i = 0; i < testarray.length; ++i) {
	          ztext.value = ztext.value + testarray[i];
	          if (0 < i) {
	            ztext.value = ztext.value + "\r\n";
	          }
	        }
	      }
	
	      var TextReader = function() {
	        if (!(this instanceof TextReader)) {
	          return new Reader();
	        }
	        this.filePath = "";
	        this.fullText = "";
	        this.textLines = null;
	        this.contentSize = 0;
	      }
	
	      TextReader.prototype.Run = function(arg) {
	        this.filePath = arg;
	        var r = new FileReader();
	        r.readAsText(this.filePath);
	        r.onload = Fill;
	      }
	
	      TextReader.prototype.Fill = function(e) {
	        this.fullText = e.target.result;
	        this.textLines = this.fullText.split(/\r\n|\r|\n/);
	        this.contentSize = this.textLines.length;
	      }
	
	      TextReader.prototype.getFilePath = function() {
	        return this.filePath;
	      }
	
	      TextReader.prototype.getFullText = function() {
	        return this.fullText;
	      }
	
	      TextReader.prototype.getTextLines = function() {
	        return this.textLines;
	      }
	
	      TextReader.prototype.getContentSize = function() {
	        return this.contentSize;
	      }
	
	    </script>
	  </head>
	  <body onload="pageloaded();">
	    <div style="width:80%; height:20%">
	      <input style="width:80%" type="file" id="f">
	    </div>
	    <div style="width:80%; height:40%">
	      <textarea style="width:80%; height:20%" id="t"></textarea>
	    </div>
	    <div style="width:80%; height:40%">
	      <textarea style="width:80%; height:20%" id="z"></textarea>
	    </div>
	  </body>
	</html>
