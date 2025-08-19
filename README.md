# Naughty999
Just play!!
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Flappy Bird — Vanilla JS (Single File)</title>
  <style>
    :root {
      --bg1: #87ceeb;
      --bg2: #e0f7ff;
      --pipe: #3cb371;
      --pipe-dark: #2e8b57;
      --ground: #d2b48c;
      --ui: #0f172a;
      --accent: #f59e0b;
    }
    * { box-sizing: border-box; }
    html, body {
      height: 100%;
      margin: 0;
      font-family: system-ui, -apple-system, Segoe UI, Roboto, Ubuntu, Cantarell, Noto Sans, Arial, "Apple Color Emoji", "Segoe UI Emoji";
      background: linear-gradient(180deg, var(--bg2), var(--bg1));
      color: var(--ui);
    }
    .wrap {
      min-height: 100%;
      display: grid;
      grid-template-rows: auto 1fr auto;
      place-items: center;
      gap: 16px;
      padding: 16px;
    }
    h1 { font-size: clamp(18px, 2.2vw, 24px); margin: 4px 0 0; }
    .canvas-shell {
      position: relative;
      width: min(92vw, 520px);
      aspect-ratio: 3/4;
      border-radius: 16px;
      overflow: hidden;
      box-shadow: 0 10px 30px rgba(0,0,0,.18);
      background: linear-gradient(180deg, var(--bg2), var(--bg1));
    }
    canvas { width: 100%; height: 100%; display: block; }
    .overlay {
      position: absolute; inset: 0; display: grid; place-items: center;
      pointer-events: none;
    }
    .panel {
      pointer-events: auto;
      background: rgba(255,255,255,.85);
      backdrop-filter: blur(6px);
      border-radius: 16px;
      box-shadow: 0 10px 30px rgba(0,0,0,.15);
      padding: 16px 20px;
      text-align: center;
    }
    .row { display: flex; gap: 12px; justify-content: center; align-items: center; flex-wrap: wrap; }
    .btn {
      border: none; border-radius: 999px; padding: 10px 16px; font-weight: 700;
      background: var(--ui); color: #fff; cursor: pointer; transition: transform .06s ease;
    }
    .btn:active { transform: translateY(1px) scale(.98); }
    .hud { position: absolute; top: 8px; left: 8px; right: 8px; display: flex; justify-content: space-between; font-weight: 800; }
    .tag { background: rgba(255,255,255,.75); border-radius: 999px; padding: 6px 10px; }
    footer { font-size: 12px; opacity: .7; }
    kbd { background: #111; color: #fff; border-radius: 6px; padding: 2px 6px; font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace; font-size: 12px; }
  </style>
</head>
<body>
  <div class="wrap">
    <h1>Flappy Bird — HTML5 Canvas</h1>
    <div class="canvas-shell" id="shell">
      <canvas id="game" width="480" height="640" aria-label="Flappy Bird game canvas"></canvas>
      <div class="hud">
        <div class="tag">Score: <span id="score">0</span></div>
        <div class="tag">Best: <span id="best">0</span></div>
      </div>
      <div class="overlay" id="overlay">
        <div class="panel" id="panel">
          <h2 id="title">Tap / Press to Start</h2>
          <p id="subtitle">Controls: <kbd>Space</kbd> / <kbd>↑</kbd> / tap to flap · <kbd>P</kbd> to pause</p>
          <div class="row">
            <button class="btn" id="startBtn">Start</button>
            <button class="btn" id="pauseBtn">Pause</button>
            <button class="btn" id="restartBtn">Restart</button>
          </div>
        </div>
      </div>
    </div>
    <footer>
      Built with vanilla HTML/CSS/JS. No libraries required.
    </footer>
  </div>

  <script>
    (function(){
      const canvas = document.getElementById('game');
      const ctx = canvas.getContext('2d');
      const scoreEl = document.getElementById('score');
      const bestEl = document.getElementById('best');
      const overlay = document.getElementById('overlay');
      const titleEl = document.getElementById('title');
      const subtitleEl = document.getElementById('subtitle');
      const startBtn = document.getElementById('startBtn');
      const restartBtn = document.getElementById('restartBtn');
      const pauseBtn = document.getElementById('pauseBtn');

      const W = canvas.width;
      const H = canvas.height;

      // Game constants
      const G = 0.48; // gravity
      const FLAP = -7.5; // flap impulse
      const PIPE_GAP_BASE = 150; // base pipe gap
      const PIPE_WIDTH = 70;
      const PIPE_SPEED = 2.6;
      const PIPE_SPAWN_MS = 1500;
      const GROUND_H = 60;

      // Game state
      let bird, pipes, score, best, running=false, paused=false, lastSpawn=0, lastTime=0, started=false, gameOver=false;

      best = Number(localStorage.getItem('flappyBest')||0);
      bestEl.textContent = best;

      function reset(){
        bird = {
          x: W*0.28,
          y: H*0.45,
          r: 14,
          vy: 0,
          rot: 0
        };
        pipes = [];
        score = 0;
        scoreEl.textContent = score;
        lastSpawn = 0; lastTime = 0;
        running = false; paused = false; started = false; gameOver = false;
        showOverlay(true, 'Tap / Press to Start', 'Controls: Space / ↑ / tap to flap · P to pause');
      }

      function start(){
        if (running || gameOver) return;
        started = true; running = true; paused = false; hideOverlay();
        lastTime = performance.now();
        requestAnimationFrame(loop);
      }

      function flap(){
        if (!started) start();
        if (!running || paused) return;
        bird.vy = FLAP;
      }

      function togglePause(){
        if (!running || gameOver) return;
        paused = !paused;
        if (paused){
          showOverlay(true, 'Paused', 'Press P or tap Resume to continue');
        } else {
          hideOverlay();
          lastTime = performance.now();
          requestAnimationFrame(loop);
        }
      }

      function end(){
        running = false; gameOver = true;
        best = Math.max(best, score);
        localStorage.setItem('flappyBest', String(best));
        bestEl.textContent = best;
        showOverlay(true, 'Game Over', 'Press Restart to try again');
      }

      function showOverlay(show=true, title='', subtitle=''){
        overlay.style.display = show ? 'grid' : 'none';
        if (title) titleEl.textContent = title;
        if (subtitle) subtitleEl.textContent = subtitle;
      }
      function hideOverlay(){ showOverlay(false); }

      function spawnPipe(){
        const difficultyBoost = Math.min(60, Math.floor(score/5)*4); // gradually reduce gap
        const gap = PIPE_GAP_BASE - difficultyBoost;
        const margin = 40;
        const minTop = margin;
        const maxTop = H - GROUND_H - margin - gap;
        const top = Math.floor(minTop + Math.random()*(maxTop - minTop));
        pipes.push({ x: W + PIPE_WIDTH, top: top, gap: gap, passed:false });
      }

      function update(dt){
        // Bird physics
        bird.vy += G; // gravity
        bird.y += bird.vy;
        bird.rot = Math.atan2(bird.vy, PIPE_SPEED*10);

        // Ground collision
        const floorY = H - GROUND_H - bird.r;
        if (bird.y > floorY){ bird.y = floorY; end(); }
        if (bird.y < bird.r){ bird.y = bird.r; bird.vy = 0; }

        // Pipes
        for (let i=0;i<pipes.length;i++){
          pipes[i].x -= PIPE_SPEED;
        }
        // Remove offscreen pipes
        while (pipes.length && pipes[0].x + PIPE_WIDTH < 0){ pipes.shift(); }

        // Scoring & collisions
        for (const p of pipes){
          const inRange = bird.x + bird.r > p.x && bird.x - bird.r < p.x + PIPE_WIDTH;
          const topBottom = [p.top, p.top + p.gap];
          if (inRange){
            if (bird.y - bird.r < topBottom[0] || bird.y + bird.r > topBottom[1]){
              end();
            }
          }
          if (!p.passed && p.x + PIPE_WIDTH < bird.x){
            p.passed = true;
            score++;
            scoreEl.textContent = score;
          }
        }
      }

      function draw(){
        // Sky
        const grad = ctx.createLinearGradient(0,0,0,H);
        grad.addColorStop(0,'#e0f7ff');
        grad.addColorStop(1,'#87ceeb');
        ctx.fillStyle = grad;
        ctx.fillRect(0,0,W,H);

        // Background clouds (simple)
        ctx.globalAlpha = 0.25;
        for (let i=0;i<6;i++){
          const cx = (i*120 + (Date.now()/30) % (W+240)) - 120;
          const cy = 60 + (i%3)*40;
          drawCloud(cx, cy, 24+ (i%3)*8);
        }
        ctx.globalAlpha = 1;

        // Pipes
        for (const p of pipes){ drawPipe(p); }

        // Ground
        drawGround();

        // Bird
        drawBird();
      }

      function drawCloud(x,y,r){
        ctx.fillStyle = 'white';
        ctx.beginPath();
        ctx.arc(x, y, r, 0, Math.PI*2);
        ctx.arc(x+r*0.9, y+2, r*0.8, 0, Math.PI*2);
        ctx.arc(x-r*0.9, y+6, r*0.7, 0, Math.PI*2);
        ctx.fill();
      }

      function drawPipe(p){
        ctx.fillStyle = getComputedStyle(document.documentElement).getPropertyValue('--pipe');
        ctx.strokeStyle = getComputedStyle(document.documentElement).getPropertyValue('--pipe-dark');
        ctx.lineWidth = 4;
        // Top pipe
        ctx.fillRect(p.x, 0, PIPE_WIDTH, p.top);
        ctx.strokeRect(p.x+1.5, 1.5, PIPE_WIDTH-3, p.top-3);
        // Bottom pipe
        const bh = H - GROUND_H - (p.top + p.gap);
        ctx.fillRect(p.x, p.top + p.gap, PIPE_WIDTH, bh);
        ctx.strokeRect(p.x+1.5, p.top + p.gap + 1.5, PIPE_WIDTH-3, bh-3);
        // Lips
        ctx.fillRect(p.x-6, p.top-16, PIPE_WIDTH+12, 16);
        ctx.fillRect(p.x-6, p.top + p.gap, PIPE_WIDTH+12, 16);
      }

      function drawGround(){
        ctx.fillStyle = getComputedStyle(document.documentElement).getPropertyValue('--ground');
        ctx.fillRect(0, H-GROUND_H, W, GROUND_H);
        // simple stripes
        ctx.globalAlpha = .15;
        ctx.fillStyle = '#000';
        for (let i=0;i<W;i+=20){ ctx.fillRect(i, H-GROUND_H, 10, GROUND_H); }
        ctx.globalAlpha = 1;
      }

      function drawBird(){
        ctx.save();
        ctx.translate(bird.x, bird.y);
        ctx.rotate(Math.max(-0.6, Math.min(0.8, bird.rot)));
        // body
        ctx.fillStyle = getComputedStyle(document.documentElement).getPropertyValue('--accent');
        ctx.beginPath();
        ctx.arc(0,0,bird.r,0,Math.PI*2);
        ctx.fill();
        // wing
        ctx.fillStyle = '#fef3c7';
        ctx.beginPath();
        ctx.arc(-4, 2, bird.r*0.55, 0, Math.PI*2);
        ctx.fill();
        // eye
        ctx.fillStyle = 'white';
        ctx.beginPath();
        ctx.arc(6,-4, bird.r*0.35, 0, Math.PI*2);
        ctx.fill();
        ctx.fillStyle = '#111';
        ctx.beginPath();
        ctx.arc(7,-4, bird.r*0.16, 0, Math.PI*2);
        ctx.fill();
        // beak
        ctx.fillStyle = '#ef4444';
        ctx.beginPath();
        ctx.moveTo(bird.r*0.6, -1);
        ctx.lineTo(bird.r*1.3, 2);
        ctx.lineTo(bird.r*0.6, 5);
        ctx.closePath();
        ctx.fill();
        ctx.restore();
      }

      // Main loop
      function loop(now){
        if (!running || paused) return;
        const dt = Math.min(32, now - lastTime);
        lastTime = now;
        // spawn pipe
        lastSpawn += dt;
        if (lastSpawn > PIPE_SPAWN_MS){ spawnPipe(); lastSpawn = 0; }
        update(dt/16.6667);
        draw();
        requestAnimationFrame(loop);
      }

      // Inputs
      window.addEventListener('keydown', (e)=>{
        if (e.code === 'Space' || e.code === 'ArrowUp'){ e.preventDefault(); flap(); }
        if (e.code === 'KeyP'){ togglePause(); }
        if (gameOver && (e.code === 'Enter' || e.code === 'Space')){ reset(); start(); }
      }, {passive:false});

      const shell = document.getElementById('shell');
      shell.addEventListener('pointerdown', ()=>{ if (gameOver){ reset(); start(); } else { flap(); } });

      startBtn.addEventListener('click', ()=>{ start(); });
      restartBtn.addEventListener('click', ()=>{ reset(); start(); });
      pauseBtn.addEventListener('click', ()=>{ togglePause(); });

      // Init
      reset();
      draw();
    })();
  </script>
</body>
</html>
