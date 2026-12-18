<!DOCTYPE html>

<html lang="ar" dir="rtl">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1">

<title>سباق السيارات</title>

<style>

body {

  margin: 0;

  background: #111;

  color: white;

  text-align: center;

  font-family: Arial;

}

h2 { color: #00ff88; }

canvas {

  background: #444;

  width: 95%;

  max-width: 400px;

  border: 3px solid white;

}

button {

  padding: 15px 35px;

  margin: 10px;

  font-size: 22px;

  border: 0;

  border-radius: 12px;

  background: #00cc77;

}

</style>

</head>

<body>

<h2>🏎️ سباق السيارات</h2>

<p>النقاط: <span id="score">0</span></p>

<canvas id="game" width="350" height="550"></canvas>

<div>

<button onclick="move(-1)">⬅️</button>

<button onclick="move(1)">➡️</button>

</div>

<button onclick="restart()">ابدأ اللعبة</button>

<script>

const canvas = document.getElementById("game");

const ctx = canvas.getContext("2d");

let player = 1;

let enemy = {x: 1, y: -100};

let score = 0;

let speed = 4;

let running = false;

let road = [55, 150, 245];

function drawCar(x, y, color) {

  ctx.fillStyle = color;

  ctx.fillRect(x + 10, y, 45, 75);

  ctx.fillStyle = "black";

  ctx.fillRect(x + 4, y + 12, 8, 18);

  ctx.fillRect(x + 53, y + 12, 8, 18);

  ctx.fillRect(x + 4, y + 48, 8, 18);

  ctx.fillRect(x + 53, y + 48, 8, 18);

  ctx.fillStyle = "white";

  ctx.fillRect(x + 17, y + 5, 30, 12);

}

function draw() {

  ctx.clearRect(0, 0, 350, 550);

  ctx.fillStyle = "#555";

  ctx.fillRect(0, 0, 350, 550);

  ctx.strokeStyle = "white";

  ctx.setLineDash([30, 25]);

  ctx.lineWidth = 4;

  ctx.beginPath();

  ctx.moveTo(117, 0);

  ctx.lineTo(117, 550);

  ctx.moveTo(233, 0);

  ctx.lineTo(233, 550);

  ctx.stroke();

  ctx.setLineDash([]);

  drawCar(road[player], 440, "#00ccff");

  drawCar(road[enemy.x], enemy.y, "red");

  enemy.y += speed;

  if (enemy.y > 550) {

    enemy.y = -100;

    enemy.x = Math.floor(Math.random() * 3);

    score += 10;

    speed += 0.2;

    document.getElementById("score").textContent = score;

  }

  if (enemy.x === player && enemy.y > 365 && enemy.y < 515) {

    running = false;

    alert("انتهت اللعبة! نقاطك: " + score);

  }

}

function move(direction) {

  if (running) {

    player = Math.max(0, Math.min(2, player + direction));

  }

}

function loop() {

  if (!running) return;

  draw();

  requestAnimationFrame(loop);

}

function restart() {

  player = 1;

  enemy = {x: Math.floor(Math.random()*3), y: -100};

  score = 0;

  speed = 4;

  running = true;

  document.getElementById("score").textContent = 0;

  loop();

}

</script>

</body>

</html>