<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>MATH JET: ULTIMATE COSMOS</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@400;900&display=swap');

        body { margin: 0; background: #000; overflow: hidden; touch-action: none; font-family: 'Orbitron', sans-serif; color: white; }
        #game-container { position: relative; width: 100vw; height: 100vh; background: radial-gradient(circle at center, #00081a 0%, #000 100%); }

        /* Screens */
        .overlay {
            position: absolute; top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(0,0,0,0.85); display: flex; flex-direction: column;
            align-items: center; justify-content: center; z-index: 200; backdrop-filter: blur(15px);
        }

        .game-title { 
            font-size: 4rem; text-align: center; color: #fff; 
            text-shadow: 0 0 20px #0cf, 0 0 40px #00f; 
            animation: glow 2s infinite alternate; margin: 0;
        }

        @keyframes glow { from { text-shadow: 0 0 10px #0cf; } to { text-shadow: 0 0 30px #0cf, 0 0 60px #00f; } }

        .menu-btn {
            background: rgba(0, 242, 255, 0.1); color: #0cf; border: 2px solid #0cf;
            padding: 15px 50px; font-family: 'Orbitron'; cursor: pointer; transition: 0.3s;
            margin-top: 25px; letter-spacing: 3px; font-weight: 900;
        }
        .menu-btn:hover { background: #0cf; color: #000; box-shadow: 0 0 40px #0cf; transform: scale(1.1); }

        /* HUD */
        #ui { 
            position: absolute; top: 20px; left: 20px; z-index: 10; padding: 20px; 
            background: rgba(0, 20, 40, 0.6); border-left: 5px solid #0cf; border-radius: 0 20px 20px 0; 
            backdrop-filter: blur(10px); box-shadow: 0 0 20px rgba(0,242,255,0.2);
        }
        .stat { font-size: 16px; margin-bottom: 8px; color: #0cf; text-shadow: 0 0 5px #0cf; }
        .hp-container { width: 220px; height: 10px; background: rgba(255,255,255,0.1); border-radius: 10px; overflow: hidden; border: 1px solid #0cf; }
        .hp-fill { height: 100%; width: 100%; background: linear-gradient(90deg, #0cf, #00f); transition: 0.3s; box-shadow: 0 0 10px #0cf; }

        /* Boss Gauge */
        #boss-container { position: absolute; top: 20px; left: 50%; transform: translateX(-50%); width: 60%; z-index: 10; display: none; }
        .boss-hp-bg { height: 15px; background: rgba(255,0,0,0.1); border: 2px solid #f00; box-shadow: 0 0 15px #f00; border-radius: 5px; }
        .boss-hp-fill { height: 100%; width: 100%; background: linear-gradient(90deg, #f00, #ff5500); transition: 0.1s; }
        .boss-label { color: #f00; font-size: 12px; text-align: center; margin-top: 8px; letter-spacing: 4px; font-weight: 900; }

        /* Controls */
        #mobile-controls { 
            position: absolute; bottom: 40px; width: 100%; display: none; 
            justify-content: space-between; padding: 0 50px; box-sizing: border-box; pointer-events: none; 
        }
        .btn { 
            width: 85px; height: 85px; background: rgba(255,255,255,0.05); border: 2px solid rgba(0,242,255,0.5);
            border-radius: 50%; display: flex; align-items: center; justify-content: center; 
            pointer-events: auto; backdrop-filter: blur(5px); font-size: 28px; color: #fff;
        }
        #btn-fire { width: 110px; height: 110px; background: rgba(0,242,255,0.2); border-color: #0cf; color: #0cf; font-weight: 900; box-shadow: 0 0 20px rgba(0,242,255,0.3); }

        /* Quiz */
        #quiz-overlay { 
            display: none; position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%); 
            background: rgba(0,10,30,0.98); border: 3px solid #0cf; padding: 40px; z-index: 300; 
            text-align: center; border-radius: 20px; width: 85%; max-width: 450px; box-shadow: 0 0 100px #00f;
        }
        #answer-input { 
            background: #000; border: 2px solid #0cf; color: #fff; padding: 15px; 
            width: 100%; text-align: center; font-family: 'Orbitron'; margin: 20px 0; box-sizing: border-box; font-size: 20px;
        }
    </style>
</head>
<body>

<div id="game-container">
    <div id="start-screen" class="overlay">
        <h1 class="game-title">MATH JET<br><span style="font-size:0.4em; color:#0cf;">ULTIMATE COSMOS</span></h1>
        <p style="color: #0cf; letter-spacing: 5px; margin-top: 15px;">60 FPS / SECTOR-X EDITION</p>
        <button class="menu-btn" onclick="startGame()">INITIATE MISSION</button>
    </div>

    <div id="game-over-screen" class="overlay" style="display:none;">
        <h1 style="color: #ff0055; font-size: 4rem; text-shadow: 0 0 30px #ff0055;">CORE BREACHED</h1>
        <p style="font-size: 20px; letter-spacing: 2px;">SECTOR CLEARED: <span id="final-lvl">1</span></p>
        <p>FINAL SCORE: <span id="final-score">0</span></p>
        <button class="menu-btn" onclick="location.reload()">RE-INITIALIZE</button>
    </div>

    <div id="ui" style="display:none;">
        <div class="stat" style="font-weight: 900;">SECTOR: <span id="current-lvl">1</span></div>
        <div class="stat">SCORE: <span id="score">0</span> / 100</div>
        <div class="stat" id="weapon-display" style="color: #ff0; font-size: 11px;">WEAPON: LVL 1 NORMAL</div>
        <div class="hp-container"><div id="player-hp-bar" class="hp-fill"></div></div>
    </div>

    <div id="boss-container">
        <div class="boss-hp-bg"><div id="boss-hp-bar" class="boss-hp-fill"></div></div>
        <div class="boss-label">SIGMA-X CORE: LEVEL <span id="boss-lvl-display">1</span></div>
    </div>

    <div id="quiz-overlay">
        <h2 style="color:#0cf; margin:0; letter-spacing: 5px;">SYSTEM EVOLUTION</h2>
        <p style="color: #aaa; font-size: 12px;">SOLVE TO UPGRADE WEAPON SYSTEM</p>
        <div id="question" style="margin: 20px 0; font-size: 22px; font-weight: 900;"></div>
        <input type="text" id="answer-input" placeholder="ENTER KEYCODE..." autocomplete="off">
        <button class="menu-btn" onclick="checkAnswer()">EXECUTE UPGRADE</button>
    </div>

    <div id="mobile-controls">
        <div class="ctrl-group"><div class="btn" id="btn-up">▲</div><div class="btn" id="btn-down">▼</div></div>
        <div class="btn" id="btn-fire">FIRE</div>
    </div>

    <canvas id="gameCanvas"></canvas>
</div>

<script>
    const canvas = document.getElementById('gameCanvas');
    const ctx = canvas.getContext('2d');
    canvas.width = window.innerWidth;
    canvas.height = window.innerHeight;

    // --- Audio ---
    const audioCtx = new (window.AudioContext || window.webkitAudioContext)();
    function playSfx(freq, type, duration, vol) {
        if(audioCtx.state === 'suspended') return;
        const osc = audioCtx.createOscillator();
        const gain = audioCtx.createGain();
        osc.type = type; osc.frequency.setValueAtTime(freq, audioCtx.currentTime);
        osc.connect(gain); gain.connect(audioCtx.destination);
        gain.gain.setValueAtTime(vol, audioCtx.currentTime);
        gain.gain.exponentialRampToValueAtTime(0.01, audioCtx.currentTime + duration);
        osc.start(); osc.stop(audioCtx.currentTime + duration);
    }

    // --- Core Logic ---
    let score = 0, playerHP = 100, gameActive = false, bossActive = false, weaponLvl = 1;
    let bossHP = 150, bossMaxHP = 150, bossSpeed = 3, bossYDir = 1, currentWeapon = "NORMAL", lastFire = 0;
    const player = { x: 120, y: canvas.height/2, w: 80, h: 45, velY: 0 };
    const bullets = [], enemies = [], stars = [], particles = [], keys = {};

    const problems = [
        { q: "A = {1, 2}, n(A) = ?", a: "2" },
        { q: "ถ้า P=T, ~P=?", a: "F" },
        { q: "T ∧ T ได้ค่าอะไร? (T/F)", a: "T" },
        { q: "{ } ⊂ {1, 2} (ใช่/ไม่)", a: "ใช่" },
        { q: "ตรรกศาสตร์ T ∨ F = ?", a: "T" },
        { q: "|-25| = ?", a: "25" }
    ];

    // Background Stars
    for(let i=0; i<100; i++) stars.push({x: Math.random()*canvas.width, y: Math.random()*canvas.height, s: Math.random()*3, v: Math.random()*1.5});

    function startGame() {
        audioCtx.resume();
        document.getElementById('start-screen').style.display = 'none';
        document.getElementById('ui').style.display = 'block';
        document.getElementById('mobile-controls').style.display = 'flex';
        gameActive = true;
        requestAnimationFrame(gameLoop);
    }

    function createParticle(x, y, color, count=5) {
        for(let i=0; i<count; i++) particles.push({ x, y, vx: (Math.random()-0.5)*6, vy: (Math.random()-0.5)*6, life: 1, color });
    }

    function spawnBoss() { 
        bossActive = true; 
        bossMaxHP = 150 + (weaponLvl * 100); 
        bossHP = bossMaxHP;
        bossSpeed = 3 + (weaponLvl * 1);
        boss = { x: canvas.width - 250, y: canvas.height/2 - 60, w: 120 + (weaponLvl * 10), h: 120 + (weaponLvl * 10) }; 
        document.getElementById('boss-container').style.display='block'; 
        document.getElementById('boss-lvl-display').innerText = weaponLvl;
        playSfx(100, 'sawtooth', 0.8, 0.2);
    }

    function fire() {
        const now = Date.now();
        if(now - lastFire < 120) return;
        lastFire = now;
        playSfx(400 + (weaponLvl*50), 'square', 0.1, 0.05);

        const bX = player.x + 80, bY = player.y + 22;
        if(currentWeapon === "DRAGON BREATH") {
            bullets.push({ x: bX, y: bY-150, s: 22, w: 250, h: 300, type: "DRAGON" });
        } else if(weaponLvl >= 4) { // Triple Laser
            [-0.25, 0, 0.25].forEach(v => bullets.push({ x: bX, y: bY, s: 30, w: 1000, h: 8, type: "LASER", vy: v }));
        } else if(weaponLvl === 3) { // Mega Laser
            bullets.push({ x: bX, y: bY-6, s: 30, w: 1000, h: 15, type: "LASER" });
        } else if(weaponLvl === 2) { // Triple Spread
            [-0.15, 0, 0.15].forEach(v => bullets.push({ x: bX, y: bY, s: 20, w: 30, h: 6, vy: v }));
        } else { // Normal Double
            bullets.push({ x: bX, y: bY-12, s: 18, w: 25, h: 5 });
            bullets.push({ x: bX, y: bY+12, s: 18, w: 25, h: 5 });
        }
    }

    function update() {
        if(!gameActive) return;

        // Player Logic
        if (keys['ArrowUp']) player.velY -= 1.5;
        if (keys['ArrowDown']) player.velY += 1.5;
        player.velY *= 0.9; player.y += player.velY;
        player.y = Math.max(0, Math.min(canvas.height - player.h, player.y));

        createParticle(player.x, player.y+22, "#0cf", 2);
        if(keys['Space']) fire();

        // Bullets Logic
        bullets.forEach((b, i) => {
            b.x += b.s; if(b.vy) b.y += b.vy * 12;
            if(b.x > canvas.width) bullets.splice(i, 1);
            if(b.type === "DRAGON") {
                enemies.forEach((en, ei) => { createParticle(en.x, en.y, "#ff0", 10); enemies.splice(ei, 1); score += 10; });
            }
        });

        // Enemies Logic
        enemies.forEach((en, i) => {
            en.x -= en.s;
            if(en.x < -50) { enemies.splice(i, 1); playerHP -= 15; updateHP(); }
            bullets.forEach((b, bi) => {
                if(b.x > en.x-20 && b.x < en.x+40 && b.y > en.y && b.y < en.y+50) {
                    createParticle(en.x, en.y, "#f0f", 8);
                    playSfx(150, 'sawtooth', 0.2, 0.05);
                    score += 10; enemies.splice(i, 1);
                    if(b.type !== "LASER" && b.type !== "DRAGON") bullets.splice(bi, 1);
                    if(score >= 100 && !bossActive) spawnBoss();
                }
            });
        });

        // Boss AI Scaling
        if(bossActive) {
            boss.y += bossSpeed * bossYDir;
            if(boss.y < 50 || boss.y > canvas.height - boss.h - 50) bossYDir *= -1;
            
            // Boss Dash Attack at Lvl 3+
            if(weaponLvl >= 3 && Date.now() % 4000 < 40) { boss.x -= 150; setTimeout(()=> boss.x += 150, 600); }

            bullets.forEach((b, bi) => {
                if(b.x > boss.x && b.y > boss.y && b.y < boss.y + boss.h) {
                    bossHP -= (b.type === "LASER" ? 1.5 : 2.5);
                    if(b.type !== "LASER" && b.type !== "DRAGON") bullets.splice(bi, 1);
                    document.getElementById('boss-hp-bar').style.width = (bossHP/bossMaxHP*100) + "%";
                    if(bossHP <= 0) triggerQuiz();
                }
            });
        }
        document.getElementById('score').innerText = score;
    }

    function draw() {
        ctx.fillStyle = "#000"; ctx.fillRect(0,0,canvas.width, canvas.height);
        
        // Background Stars Parallax
        ctx.fillStyle = "#fff";
        stars.forEach(s => { ctx.fillRect(s.x, s.y, s.s, s.s); s.x -= s.v; if(s.x<0) s.x=canvas.width; });

        // Particles FX
        particles.forEach((p, i) => {
            ctx.fillStyle = p.color; ctx.globalAlpha = p.life;
            ctx.fillRect(p.x, p.y, 4, 4); p.x += p.vx; p.y += p.vy; p.life -= 0.03;
            if(p.life <= 0) particles.splice(i, 1);
        }); ctx.globalAlpha = 1;

        // Player Ship Design
        ctx.shadowBlur = 20; ctx.shadowColor = "#0cf";
        ctx.fillStyle = "#ff0055"; ctx.beginPath();
        ctx.moveTo(player.x, player.y+10); ctx.lineTo(player.x+65, player.y); ctx.lineTo(player.x+85, player.y+22);
        ctx.lineTo(player.x+65, player.y+45); ctx.lineTo(player.x, player.y+35); ctx.fill();
        ctx.fillStyle = "#0cf"; ctx.fillRect(player.x+50, player.y+18, 18, 10);
        ctx.shadowBlur = 0;

        // Enemies (Numbers)
        enemies.forEach(en => { 
            ctx.fillStyle = "#f0f"; ctx.font = "900 48px Orbitron"; 
            ctx.shadowBlur = 15; ctx.shadowColor = "#f0f";
            ctx.textAlign = "center";
            ctx.fillText(en.value, en.x, en.y+45); 
            ctx.shadowBlur = 0;
        });

        // Boss Σ Design
        if(bossActive) {
            ctx.strokeStyle = "#f00"; ctx.lineWidth = 6; 
            ctx.shadowBlur = 20; ctx.shadowColor = "#f00";
            ctx.strokeRect(boss.x, boss.y, boss.w, boss.h);
            ctx.fillStyle = "#fff"; ctx.font = `${boss.w/1.5}px Orbitron`;
            ctx.textAlign = "center";
            ctx.fillText("Σ", boss.x + boss.w/2, boss.y + boss.h/1.3);
            ctx.shadowBlur = 0;
        }

        // Bullets
        bullets.forEach(b => {
            if(b.type === "DRAGON") {
                let g = ctx.createLinearGradient(b.x, b.y, b.x+b.w, b.y);
                g.addColorStop(0, "rgba(255,100,0,0.8)"); g.addColorStop(1, "transparent");
                ctx.fillStyle = g; ctx.shadowBlur = 40; ctx.shadowColor = "#f90";
            } else {
                ctx.fillStyle = b.type === "LASER" ? "#fff" : "#0cf";
                if(b.type === "LASER") { ctx.shadowBlur = 25; ctx.shadowColor = "#0cf"; }
            }
            ctx.fillRect(b.x, b.y, b.w, b.h); ctx.shadowBlur = 0;
        });
    }

    function gameLoop() { update(); draw(); if(gameActive) requestAnimationFrame(gameLoop); }

    function updateHP() {
        document.getElementById('player-hp-bar').style.width = playerHP + "%";
        if(playerHP <= 0) { 
            gameActive = false; playSfx(50, 'sawtooth', 1.5, 0.3);
            document.getElementById('game-over-screen').style.display='flex'; 
            document.getElementById('final-score').innerText = score;
            document.getElementById('final-lvl').innerText = weaponLvl;
        }
    }

    function triggerQuiz() { 
        gameActive = false; 
        let p = problems[Math.floor(Math.random()*problems.length)]; 
        currentProb = p; 
        document.getElementById('question').innerText = p.q; 
        document.getElementById('quiz-overlay').style.display='block'; 
        document.getElementById('answer-input').value = "";
        setTimeout(()=> document.getElementById('answer-input').focus(), 100);
    }

    function checkAnswer() {
        const val = document.getElementById('answer-input').value.trim();
        if(val.toUpperCase() === currentProb.a.toUpperCase()) {
            if(Math.random() < 0.01) currentWeapon = "DRAGON BREATH";
            else if(weaponLvl < 10) weaponLvl++; // เก่งขึ้นได้ถึง Sector 10
            
            document.getElementById('current-lvl').innerText = weaponLvl;
            document.getElementById('weapon-display').innerText = `WEAPON: LVL ${weaponLvl} ${currentWeapon}`;
            document.getElementById('quiz-overlay').style.display='none'; 
            document.getElementById('boss-container').style.display='none';
            score = 0; playerHP = 100; updateHP(); bossActive = false; gameActive = true;
            playSfx(880, 'sine', 0.6, 0.1);
            requestAnimationFrame(gameLoop);
        } else {
            playSfx(100, 'sine', 0.4, 0.2);
            alert("KEY CODE INVALID - TRY AGAIN");
        }
    }

    // Input
    window.addEventListener('keydown', e => { if(e.code==='Space'||e.code==='ArrowUp'||e.code==='ArrowDown') e.preventDefault(); keys[e.code] = true; });
    window.addEventListener('keyup', e => keys[e.code] = false);

    const setupBtn = (id, key) => {
        const b = document.getElementById(id);
        b.addEventListener('pointerdown', (e) => { e.preventDefault(); keys[key] = true; });
        b.addEventListener('pointerup', (e) => { e.preventDefault(); keys[key] = false; });
        b.addEventListener('pointerleave', (e) => { e.preventDefault(); keys[key] = false; });
    };
    setupBtn('btn-up', 'ArrowUp'); setupBtn('btn-down', 'ArrowDown'); setupBtn('btn-fire', 'Space');

    setInterval(() => { 
        if(gameActive && !bossActive) enemies.push({ x: canvas.width, y: Math.random()*(canvas.height-120)+50, value: Math.floor(Math.random()*9)+1, s: 5 + (weaponLvl*0.5) }); 
    }, 1100);

    window.onresize = () => { canvas.width = window.innerWidth; canvas.height = window.innerHeight; };
</script>

</body>
</html>
