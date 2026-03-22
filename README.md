<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Baseball Challenge</title>

<style>
    body {
        margin: 0;
        font-family: Arial, sans-serif;
        background: linear-gradient(135deg, #1e3c72, #2a5298);
        color: white;
        text-align: center;
    }

    header {
        padding: 2rem;
        font-size: 2rem;
        font-weight: bold;
    }

    #gameContainer {
        margin: auto;
        margin-top: 20px;
        background: white;
        width: 800px;
        height: 500px;
        border-radius: 10px;
        position: relative;
        color: black;
        padding-top: 10px;
    }

    canvas {
        background: #d4f1c5;
        border: 3px solid #333;
        display: block;
        margin: auto;
    }

    #info {
        margin-top: 10px;
        font-size: 1.2rem;
    }

    #message {
        font-size: 1.5rem;
        margin-top: 10px;
        font-weight: bold;
    }
</style>
</head>

<body>

<header>⚾ Baseball Level Challenge</header>

<div id="gameContainer">
    <canvas id="gameCanvas" width="700" height="350"></canvas>

    <div id="info">
        Level: <span id="level">1</span> |
        Runs: <span id="runs">0</span> / 5
    </div>

    <div id="message"></div>
</div>

<script>
const canvas = document.getElementById("gameCanvas");
const ctx = canvas.getContext("2d");

let level = 1;
let runs = 0;
let ball = { x: 350, y: 50, radius: 10, speedY: 2 };
let bat = { x: 300, y: 300, width: 100, height: 15 };
let ballMoving = true;

document.addEventListener("mousemove", (e) => {
    const rect = canvas.getBoundingClientRect();
    bat.x = e.clientX - rect.left - bat.width / 2;
});

function resetBall() {
    ball.x = Math.random() * 600 + 50;
    ball.y = 0;
    ball.speedY = 2 + level * 0.5;
}

function drawBall() {
    ctx.beginPath();
    ctx.arc(ball.x, ball.y, ball.radius, 0, Math.PI * 2);
    ctx.fillStyle = "red";
    ctx.fill();
}

function drawBat() {
    ctx.fillStyle = "brown";
    ctx.fillRect(bat.x, bat.y, bat.width, bat.height);
}

function update() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);

    drawBall();
    drawBat();

    if (ballMoving) {
        ball.y += ball.speedY;
    }

    // Hit detection
    if (
        ball.y + ball.radius >= bat.y &&
        ball.x >= bat.x &&
        ball.x <= bat.x + bat.width
    ) {
        runs++;
        document.getElementById("runs").textContent = runs;
        document.getElementById("message").textContent = "Nice hit!";
        resetBall();

        if (runs >= 5) {
            levelUp();
        }
    }

    // Missed ball
    if (ball.y > canvas.height) {
        document.getElementById("message").textContent = "Missed!";
        resetBall();
    }

    requestAnimationFrame(update);
}

function levelUp() {
    level++;
    runs = 0;

    if (level > 20) {
        document.getElementById("message").textContent =
            "🏆 You beat all 20 levels!";
        ballMoving = false;
        return;
    }

    document.getElementById("level").textContent = level;
    document.getElementById("runs").textContent = runs;
    document.getElementById("message").textContent =
        "Level Up! Pitching is faster now.";

    resetBall();
}

resetBall();
update();
</script>

</body>
</html>
