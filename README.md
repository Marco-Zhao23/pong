<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Pong</title>
  <style>
    :root {
      color-scheme: dark;
      --bg: #0b1220;
      --panel: #131d33;
      --text: #dbe7ff;
      --accent: #6ee7ff;
      --danger: #ff7b7b;
    }

    body {
      margin: 0;
      min-height: 100vh;
      display: grid;
      place-items: center;
      background: radial-gradient(circle at top, #1b2b50, var(--bg));
      color: var(--text);
      font-family: Inter, system-ui, -apple-system, Segoe UI, Roboto, Helvetica, Arial, sans-serif;
    }

    .wrap {
      width: min(95vw, 900px);
      display: grid;
      gap: 12px;
      justify-items: center;
    }

    .hud {
      width: 100%;
      background: color-mix(in oklab, var(--panel) 82%, black);
      border: 1px solid #28406f;
      border-radius: 12px;
      padding: 10px 14px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      box-sizing: border-box;
      font-size: 0.95rem;
    }

    .score {
      font-weight: 700;
      letter-spacing: 0.08em;
      color: var(--accent);
    }

    .controls {
      opacity: 0.9;
      text-align: right;
    }

    canvas {
      width: 100%;
      max-width: 900px;
      aspect-ratio: 16 / 9;
      background: #050912;
      border: 2px solid #2c4b88;
      border-radius: 12px;
      box-shadow: 0 0 24px rgb(0 0 0 / 35%);
    }

    .status {
      color: var(--danger);
      min-height: 1.25rem;
      font-weight: 600;
    }
  </style>
</head>
<body>
  <main class="wrap">
    <div class="hud">
      <div class="score" id="score">0 : 0</div>
      <div class="controls">Start: Enter/Click · P1: W/S · P2: ↑/↓ · Space: Pause · R: Restart</div>
    </div>
    <canvas id="pong" width="900" height="506" aria-label="Pong game canvas" tabindex="0"></canvas>
    <div id="status" class="status" aria-live="polite"></div>
  </main>

  <script>
    const canvas = document.getElementById('pong');
    const ctx = canvas.getContext('2d');
    const scoreEl = document.getElementById('score');
    const statusEl = document.getElementById('status');

    const paddle = {
      width: 14,
      height: 92,
      speed: 8,
    };

    const left = { x: 26, y: canvas.height / 2 - paddle.height / 2, dy: 0, score: 0 };
    const right = {
      x: canvas.width - 26 - paddle.width,
      y: canvas.height / 2 - paddle.height / 2,
      dy: 0,
      score: 0,
    };

    const ball = {
      x: canvas.width / 2,
      y: canvas.height / 2,
      radius: 9,
      vx: 0,
      vy: 0,
      baseSpeed: 5,
      speedStep: 0.35,
      maxSpeed: 11,
    };

    const keys = new Set();
    const targetScore = 10;
    let paused = true;
    let gameOver = false;
    let waitingToStart = true;

    function resetBall(direction = Math.random() > 0.5 ? 1 : -1) {
      ball.x = canvas.width / 2;
      ball.y = canvas.height / 2;
      const angle = (Math.random() * 0.9 - 0.45);
      ball.vx = Math.cos(angle) * ball.baseSpeed * direction;
      ball.vy = Math.sin(angle) * ball.baseSpeed;
    }

    function resetMatch() {
      left.score = 0;
      right.score = 0;
      left.y = right.y = canvas.height / 2 - paddle.height / 2;
      paused = true;
      gameOver = false;
      waitingToStart = true;
      statusEl.textContent = 'Press Enter, Space, or click the canvas to start.';
      updateScore();
      resetBall();
    }

    function updateScore() {
      scoreEl.textContent = `${left.score} : ${right.score}`;
    }

    function clampPaddles() {
      left.y = Math.max(0, Math.min(canvas.height - paddle.height, left.y));
      right.y = Math.max(0, Math.min(canvas.height - paddle.height, right.y));
    }

    function handleInput() {
      left.dy = 0;
      right.dy = 0;
      if (keys.has('w')) left.dy -= paddle.speed;
      if (keys.has('s')) left.dy += paddle.speed;
      if (keys.has('ArrowUp')) right.dy -= paddle.speed;
      if (keys.has('ArrowDown')) right.dy += paddle.speed;

      left.y += left.dy;
      right.y += right.dy;
      clampPaddles();
    }

    function collidePaddle(p) {
      return (
        ball.x + ball.radius >= p.x &&
        ball.x - ball.radius <= p.x + paddle.width &&
        ball.y + ball.radius >= p.y &&
        ball.y - ball.radius <= p.y + paddle.height
      );
    }

    function reflectFromPaddle(p, towardRight) {
      const relativeIntersect = (ball.y - (p.y + paddle.height / 2)) / (paddle.height / 2);
      const bounce = Math.max(-1, Math.min(1, relativeIntersect));
      const speed = Math.min(
        ball.maxSpeed,
        Math.hypot(ball.vx, ball.vy) + ball.speedStep
      );
      const angle = bounce * (Math.PI / 3);
      ball.vx = Math.cos(angle) * speed * (towardRight ? 1 : -1);
      ball.vy = Math.sin(angle) * speed;
      if (towardRight) {
        ball.x = p.x + paddle.width + ball.radius;
      } else {
        ball.x = p.x - ball.radius;
      }
    }

    function pointScored(player) {
      if (player === 'left') left.score += 1;
      if (player === 'right') right.score += 1;
      updateScore();

      if (left.score >= targetScore || right.score >= targetScore) {
        paused = true;
        gameOver = true;
        const winner = left.score > right.score ? 'Player 1' : 'Player 2';
        statusEl.textContent = `${winner} wins! Press R to restart.`;
      } else {
        resetBall(player === 'left' ? 1 : -1);
      }
    }

    function updateBall() {
      ball.x += ball.vx;
      ball.y += ball.vy;

      if (ball.y - ball.radius <= 0) {
        ball.y = ball.radius;
        ball.vy *= -1;
      }
      if (ball.y + ball.radius >= canvas.height) {
        ball.y = canvas.height - ball.radius;
        ball.vy *= -1;
      }

      if (ball.vx < 0 && collidePaddle(left)) reflectFromPaddle(left, true);
      if (ball.vx > 0 && collidePaddle(right)) reflectFromPaddle(right, false);

      if (ball.x + ball.radius < 0) pointScored('right');
      if (ball.x - ball.radius > canvas.width) pointScored('left');
    }

    function drawNet() {
      ctx.strokeStyle = '#2e426f';
      ctx.lineWidth = 3;
      ctx.setLineDash([10, 14]);
      ctx.beginPath();
      ctx.moveTo(canvas.width / 2, 0);
      ctx.lineTo(canvas.width / 2, canvas.height);
      ctx.stroke();
      ctx.setLineDash([]);
    }

    function draw() {
      ctx.clearRect(0, 0, canvas.width, canvas.height);
      drawNet();

      ctx.fillStyle = '#f8fafc';
      ctx.fillRect(left.x, left.y, paddle.width, paddle.height);
      ctx.fillRect(right.x, right.y, paddle.width, paddle.height);

      ctx.beginPath();
      ctx.arc(ball.x, ball.y, ball.radius, 0, Math.PI * 2);
      ctx.fillStyle = '#6ee7ff';
      ctx.fill();

      if (paused && !gameOver) {
        ctx.fillStyle = 'rgb(5 9 18 / 70%)';
        ctx.fillRect(0, 0, canvas.width, canvas.height);
        ctx.fillStyle = '#dbe7ff';
        ctx.textAlign = 'center';
        ctx.font = '700 42px system-ui, sans-serif';
        ctx.fillText(waitingToStart ? 'Press Enter/Space to Start' : 'Paused', canvas.width / 2, canvas.height / 2);
        if (waitingToStart) {
          ctx.font = '500 24px system-ui, sans-serif';
          ctx.fillText('or click/tap the game area', canvas.width / 2, canvas.height / 2 + 40);
        }
      }
    }


    function startRound() {
      if (!gameOver) {
        waitingToStart = false;
        paused = false;
        statusEl.textContent = '';
      }
    }

    function frame() {
      handleInput();
      if (!paused) updateBall();
      draw();
      requestAnimationFrame(frame);
    }

    window.addEventListener('keydown', (event) => {
      if (['ArrowUp', 'ArrowDown', 'Enter', ' ', 'r', 'R', 'w', 'W', 's', 'S'].includes(event.key)) {
        event.preventDefault();
      }

      if (event.key === ' ' || event.key === 'Enter') {
        if (waitingToStart) {
          startRound();
        } else if (!gameOver && event.key === ' ') {
          paused = !paused;
          statusEl.textContent = paused ? 'Game paused.' : '';
        }
        return;
      }

      if (event.key.toLowerCase() === 'r') {
        resetMatch();
        return;
      }

      keys.add(event.key.length === 1 ? event.key.toLowerCase() : event.key);
    });

    window.addEventListener('keyup', (event) => {
      keys.delete(event.key.length === 1 ? event.key.toLowerCase() : event.key);
    });

    canvas.addEventListener('pointerdown', () => {
      if (waitingToStart) startRound();
      canvas.focus();
    });

    resetMatch();
    requestAnimationFrame(frame);
  </script>
</body>
</html>
