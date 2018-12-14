	<!DOCTYPE html>
	<html>
	  <head>
	    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.2.1/jquery.min.js"></script>
	    <script>
	      $(document).ready(function() {
	        $("#test").click(function() {
	          ajaxQuery();
	        });
	        $("#mathtest").click(function() {
	          mathfunc();
	        });
	      });
	
	      function mathfunc() {
	        var c = $("#keyword").val();
	        var elm = new Element(c);
	        elm.parse();
	        var ret = elm.evaluate();
	        alert(ret);
	      }
	
	      var Element = function(arg) {
	        if (!(this instanceof Element)) {
	          return new Element(arg);
	        }
	        this.condition = arg;
	        this.value = 0;
	        this.leftSide = null;
	        this.rightSide = null;
	        this.operator = "";
	      }
	
	      Element.prototype.parse = function() {
	        var cutpos = this.cutPosition();
	        if (-1 === cutpos) {
	          this.value = parseFloat(this.condition);
	        } else {
	          this.operator = this.condition.substring(cutpos, cutpos + 1);
	          this.leftSide = new Element(this.condition.substring(0, cutpos));
	          this.leftSide.parse();
	          this.rightSide = new Element(this.condition.substring(cutpos + 1, this.condition.length));
	          this.rightSide.parse();
	        }
	      }
	
	      Element.prototype.cutPosition = function() {
	        for (var i = this.condition.length - 1; i > 0; i--) {
	          if ("+" === this.condition.substring(i, i + 1)) {
	            return i;
	          }
	          if ("-" === this.condition.substring(i, i + 1)) {
	            return i;
	          }
	        }
	        for (var j = this.condition.length - 1; j > 0; j--) {
	          if ("*" === this.condition.substring(j, j + 1)) {
	            return j;
	          }
	          if ("/" === this.condition.substring(j, j + 1)) {
	            return j;
	          }
	        }
	        return -1;
	      }
	
	      Element.prototype.setValue = function(arg) {
	        this.value = arg;
	      }
	      Element.prototype.getValue = function() {
	        return this.value;
	      }
	
	      Element.prototype.setLeft = function(arg) {
	        this.leftSide = arg;
	      }
	      Element.prototype.getLeft = function() {
	        return this.leftSide;
	      }
	
	      Element.prototype.setRight = function(arg) {
	        this.rightSide = arg;
	      }
	      Element.prototype.getRight = function() {
	        return this.rightSide;
	      }
	
	      Element.prototype.setOperator = function(arg) {
	        this.operator = arg;
	      }
	      Element.prototype.getOperator = function() {
	        return this.operator;
	      }
	
	      Element.prototype.evaluate = function() {
	        if (!this.operator) {
	          return this.value;
	        }
	        var leftValue = this.leftSide.evaluate();
	        var rightValue = this.rightSide.evaluate();
	        if ("+" === this.operator) {
	          return leftValue + rightValue;
	        }
	        if ("-" === this.operator) {
	          return leftValue - rightValue;
	        }
	        if ("*" === this.operator) {
	          return leftValue * rightValue;
	        }
	        return leftValue / rightValue;
	      }
	
	      function ajaxQuery() {
	        var queryaddress = $("#site").val() + encodeKeyWord();
	        $.ajax({
	          url: queryaddress,
	          type: 'GET',
	          dataType: 'html',
	        })
	        .done(function(data) {
	          console.log("success");
	          $("#ret").html(data);
	          $("#ret").addClass('wrapper');
	        })
	        .fail(function(data) {
	          console.log("failure");
	        })
	        .always(function(data) {
	        });
	      }
	
	      function encodeKeyWord() {
	        var keywordinput = $("#keyword").val();
	        var returnvalue = encodeURI(keywordinput);
	        return returnvalue;
	      }
	
	      function we() {
	        $.ajax({
	          url: 'http://weather.livedoor.com/forecast/json/v1?city=400010',
	          type: 'GET',
	          dataType: 'json',
	        })
	        .done(function(data) {
	          console.log("success");
	        })
	        .fail(function(data) {
	          console.log("failure");
	        })
	        .always(function(data) {
	        });
	      }
	
	      function duck() {
	        $.ajax({
	          url: 'https://duckduckgo.com/' + $("#keyword").text(),
	          type: 'GET',
	          dataType: 'html',
	        })
	        .done(function(data) {
	          console.log("success");
	          return getTitle($(data).get());
	        })
	        .fail(function(data) {
	          console.log("failure");
	        })
	        .always(function(data) {
	        });
	      }
	
	      function getTitle(arg) {
	        var arrayitem = [ 1, 2, 3, 4, 5, 6, 7, 8 ];
	        var test = arrayitem.filter(function(a) { if (a % 2 === 0) { return a; } });
	        for (var i = 0; i < arg.length; ++i) {
	          if (arg[i].nodeName === "TITLE") {
	            return arg[i].innerHTML;
	          }
	        }
	        return "";
	      }
	    </script>
	  </head>
	  <div class="head">
	  <div style="text-align: center;">
	    <span>
	      <div>
	        <span style="display: inline-block; width: 15%;">検索サイト</span>
	        <input type="text" style="width: 30%; background-color: #ffffff; border: 1px solid #7f9db9;" id="site" />
	      </div>
	      <div>
	        <span style="display: inline-block; width: 15%;">検索ワード</span>
	        <input type="text" style="width: 30%; background-color: #ffffff; border: 1px solid #7f9db9;" id="keyword" />
	      </div>
	      <div>
	        <button style="background-color: #666666; border: 1px solid #222222;" id="test">ajax</button>
	        <button style="background-color: #666666; border: 1px solid #222222;" id="mathtest">math</button>
	      </div>
	      <div id="ret">
	      </div>
	    </span>
	  </div>
	</html>