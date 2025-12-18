# dynamic.html<!DOCTYPE html>
<html>
    <head>
        <tittle>
            Dynamic website Example
        </tittle>
    </head>
    <body>
        <h2>
            Dynamic website Example
        </h2>
        <lable>Enter your name:</lable>
        <input type="text" id="username">
        <button onclick="showMessage()">submit</button>
        <p id="output"></p>
        <script>
            function showMessage() {
                var name = document.getElementById("username").value;
                doccument.getElementById("output").innerHTML="Hello " + name + "! Welcome to our dynamic website.";
            }
        </script>
    </body>
</html> 
