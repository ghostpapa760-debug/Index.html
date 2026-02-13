# Index.html
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Ghost Papa Hacker App</title>

<style>
body {
    margin:0;
    padding:0;
    background:black;
    color:#00ff00;
    font-family:monospace;
    text-align:center;
    overflow:hidden;
}

canvas {
    position:fixed;
    top:0;
    left:0;
    z-index:-1;
}

h1 {
    margin-top:80px;
    font-size:28px;
    text-shadow:0 0 10px #00ff00;
}

button {
    padding:15px 30px;
    margin-top:30px;
    border:none;
    background:#00ff00;
    color:black;
    font-size:16px;
    cursor:pointer;
    border-radius:5px;
}

button:hover {
    background:#00cc00;
}
</style>
</head>

<body>

<canvas id="matrix"></canvas>

<h1>💀 Ghost Papa Hacker App 💀</h1>
<p>System Ready...</p>

<button onclick="alert('Access Granted 🔥')">Access</button>

<script>
var canvas = document.getElementById("matrix");
var ctx = canvas.getContext("2d");

canvas.height = window.innerHeight;
canvas.width = window.innerWidth;

var letters = "010101HACKERPAPA";
letters = letters.split("");

var fontSize = 14;
var columns = canvas.width / fontSize;

var drops = [];
for (var x = 0; x < columns; x++)
    drops[x] = 1;

function draw() {
    ctx.fillStyle = "rgba(0, 0, 0, 0.05)";
    ctx.fillRect(0, 0, canvas.width, canvas.height);

    ctx.fillStyle = "#0F0";
    ctx.font = fontSize + "px monospace";

    for (var i = 0; i < drops.length; i++) {
        var text = letters[Math.floor(Math.random() * letters.length)];
        ctx.fillText(text, i * fontSize, drops[i] * fontSize);

        if (drops[i] * fontSize > canvas.height && Math.random() > 0.975)
            drops[i] = 0;

        drops[i]++;
    }
}

setInterval(draw, 33);
</script>

</body>
</html>
