```html
<!DOCTYPE html>
<html>
  <head>
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.2.1/jquery.min.js"></script>
    <script>
      var dragMover = function() {
        this.x = 0;
        this.y = 0;
        this.apply = function() {
          var e = document.getElementsByClassName("drag-and-drop");
          for (var i = 0; e.length > i; ++i) {
            e[i].addEventListener('mousedown', e => this.mouseDown(e), false);
          }
        }
        this.mouseDown = function(e) {
          console.log("mouseDown");
          e.currentTarget.classList.add("drag");
          this.x = e.pageX - e.currentTarget.offsetLeft;
          this.y = e.pageY - e.currentTarget.offsetTop;
          document.body.addEventListener('mousemove', e => this.mouseMove(e), false);
          document.body.addEventListener('mouseleave', e => this.mouseLeave(e), false);
          e.currentTarget.addEventListener('mouseup', e => this.mouseUp(e), false);
        }
        this.mouseMove = function(e) {
          console.log("mouseMove");
          e.preventDefault();
          document.getElementsByClassName("drag")[0].style.top = e.pageY - this.y + "px";
          document.getElementsByClassName("drag")[0].style.left = e.pageX - this.x + "px";
        }
        this.mouseLeave = function(e) {
          console.log("mouseLeave");
          document.body.removeEventListener('mousemove', e => this.mouseMove(e), false);
          document.body.removeEventListener('mouseleave', e => this.mouseLeave(e), false);
          document.getElementsByClassName("drag")[0].removeEventListener('mouseup', e => this.mouseUp(e), false);
          document.getElementsByClassName("drag")[0].classList.remove("drag");
        }
        this.mouseUp = function(e) {
          console.log("mouseUp");
          document.body.removeEventListener('mousemove', e => this.mouseMove(e), false);
          document.body.removeEventListener('mouseleave', e => this.mouseLeave(e), false);
          document.getElementsByClassName("drag")[0].removeEventListener('mouseup', e => this.mouseUp(e), false);
          document.getElementsByClassName("drag")[0].classList.remove("drag");
        }
      }
      $(document).ready(function() {
        var dm = new dragMover();
        dm.apply();
      });
    </script>
    <style type="text/css">
    <!--
      .drag-and-drop {
        cursor: move;
        position: absolute;
        z-index: 1000;
        width: 100;
        height: 100%;
        border: medium solid #ff00ff;
      }
      .drag {
        z-index = 1001;
      }
      .page-base {
        border: medium solid #00ffff;
      }
    -->
    </style>
  </head>
  <body>
    <div class="page-base">
      <div class="drag-and-drop">test</div>
    </div>
  </body>
</html>
```