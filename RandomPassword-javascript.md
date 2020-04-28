```html
<!DOCTYPE html>
<html>
  <head>
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.2.1/jquery.min.js"></script>
    <script>
      $(document).ready(function() {
        $("#run").click(function() {
          test01();
        });
      });

      function test01() {
        var array = RandomPassword_get(10);
        alert(array);
      }

      function RandomPassword_get(length) {
        var ret = "";
        do {
          var adds = nextChar();
          if (20 === adds) {
            continue;
          }
          ret = ret.concat(String.fromCharCode(adds));
        } while (length > ret.length);
        return ret;
      }

      function nextChar() {
        var addc = new Uint8Array(1);
        window.crypto.getRandomValues(addc);
        if (47 < addc[0] && addc[0] < 58) {
          return addc[0];
        }
        else if (64 < addc[0] && addc[0] < 91) {
          return addc[0];
        }
        else if (96 < addc[0] && addc[0] < 123) {
          return addc[0];
        }
        return 20;
      }
    </script>
  </head>
  <div class="head">
  <div style="text-align: center;">
    <span>
      <div>
        <button style="background-color: #666666; border: 1px solid #222222;" id="run">run</button>
      </div>
      <div id="ret">
      </div>
    </span>
  </div>
</html>
```