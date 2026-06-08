<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
    <title>Dino Survival - 4K Survival Game</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            user-select: none;
        }

        body {
            background: linear-gradient(145deg, #0a1f1a 0%, #05100c 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            font-family: 'Courier New', 'Segoe UI', monospace;
            padding: 20px;
        }

        /* Container 4K friendly dengan scaling proporsional */
        .game-container {
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 20px;
            background: rgba(0,0,0,0.35);
            padding: 20px;
            border-radius: 48px;
            backdrop-filter: blur(2px);
            box-shadow: 0 25px 40px rgba(0,0,0,0.5), inset 0 1px 1px rgba(255,255,255,0.1);
        }

        canvas {
            display: block;
            margin: 0 auto;
            border-radius: 28px;
            box-shadow: 0 20px 35px rgba(0,0,0,0.6), 0 0 0 2px #6e4f2e inset, 0 0 0 5px #2d2b1f;
            cursor: pointer;
            background: #2b2118;
        }

        /* Panel informasi modern */
        .info-panel {
            display: flex;
            gap: 35px;
            background: #1e2a22e6;
            backdrop-filter: blur(8px);
            padding: 12px 32px;
            border-radius: 60px;
            border: 1px solid #9c7c54;
            font-weight: bold;
            font-size: 1.6rem;
            letter-spacing: 1px;
            color: #f7ecc7;
            text-shadow: 0 2px 3px black;
        }

        .info-item {
            display: flex;
            align-items: baseline;
            gap: 8px;
            background: #00000066;
            padding: 6px 18px;
            border-radius: 40px;
        }

        .info-label {
            font-size: 1rem;
            opacity: 0.8;
            text-transform: uppercase;
        }

        .info-value {
            font-size: 1.9rem;
            font-weight: bold;
            font-family: monospace;
            color: #ffd966;
        }

        .controls {
            display: flex;
            gap: 25px;
            background: #00000099;
            padding: 12px 30px;
            border-radius: 60px;
            flex-wrap: wrap;
            justify-content: center;
        }

        .key {
            background: #2c2b26;
            border-radius: 14px;
            padding: 6px 16px;
            font-weight: bold;
            font-size: 1.1rem;
            color: #ffd966;
            border-bottom: 3px solid #ffae42;
            font-family: monospace;
        }

        button {
            background: #5a3e2b;
            border: none;
            padding: 8px 24px;
            border-radius: 48px;
            font-weight: bold;
            font-size: 1.2rem;
            color: #fdf8ec;
            cursor: pointer;
            transition: all 0.15s ease;
            font-family: monospace;
            border-bottom: 2px solid #c99e6f;
        }

        button:hover {
            background: #7b583c;
            transform: scale(1.02);
        }

        @media (max-width: 1000px) {
            .info-panel { gap: 15px; padding: 8px 18px; }
            .info-value { font-size: 1.4rem; }
            .info-label { font-size: 0.8rem; }
        }
    </style>
</head>
<body>
<div>
    <div class="game-container">
        <canvas id="gameCanvas" width="1920" height="1080" style="width: 100%; height: auto; max-width: 1920px; aspect-ratio: 1920 / 1080;"></canvas>
        <div class="info-panel">
            <div class="info-item"><span class="info-label">❤️ NYAWA</span><span id="healthValue" class="info-value">100</span></div>
            <div class="info-item"><span class="info-label">🍗 MAKANAN</span><span id="foodValue" class="info-value">100</span></div>
            <div class="info-item"><span class="info-label">⏱️ HARI</span><span id="dayValue" class="info-value">1</span></div>
            <div class="info-item"><span class="info-label">🦴 SKOR</span><span id="scoreValue" class="info-value">0</span></div>
        </div>
        <div class="controls">
            <span class="key">⬅️ ➡️  GERAK</span>
            <span class="key">🔽 TURUN (cepat)</span>
            <span class="key">🔼 ATAS (lompat)</span>
            <span class="key">🔁 R</span>
            <button id="resetBtn">🔄 RESTART</button>
        </div>
        <div style="font-size: 0.85rem; color:#bda47e; text-align:center; margin-top: 6px;">
            ★ Survival dinosaurus: kumpulkan daging (🍖) hindari pemangsa (🐊) & kaktus! ★
        </div>
    </div>
</div>

<script>
    (function(){
        // ---------- CANVAS 4K NATIVE ----------
        const canvas = document.getElementById('gameCanvas');
        const ctx = canvas.getContext('2d');
        
        // Resolusi tetap 1920x1080 (16:9) very crisp, 4K-ready display scaling via CSS
        canvas.width = 1920;
        canvas.height = 1080;
        
        // ---------- GAME STATE ----------
        let gameRunning = true;
        let score = 0;          // poin survival
        let day = 1;
        let health = 100;
        let food = 100;         // makanan menurun seiring waktu
        let frame = 0;
        let gameOverFlag = false;
        
        // Elemen UI
        const healthSpan = document.getElementById('healthValue');
        const foodSpan = document.getElementById('foodValue');
        const daySpan = document.getElementById('dayValue');
        const scoreSpan = document.getElementById('scoreValue');
        
        // ---------- PARAMETER DINOSAURUS ----------
        const GROUND_Y = 870;     // ground level (dari atas canvas)
        const DINO_W = 70;
        const DINO_H = 78;
        let dino = {
            x: 200,
            y: GROUND_Y - DINO_H,
            width: DINO_W,
            height: DINO_H,
            vy: 0,
            gravity: 0.8,
            jumpPower: -13,
            grounded: true,
            // animasi state
            frameIndex: 0
        };
        
        // fitur slide/duck (turun cepat) - dinosaurus merunduk
        let isDucking = false;
        let duckTimer = 0;
        const DUCK_H = 55;      // tinggi pas merunduk
        
        // ---------- OBJEK DUNIA ----------
        let obstacles = [];      // musuh & kaktus / predator
        let foodItems = [];      // item makanan (daging)
        
        // spawn control
        let obstacleSpawnCounter = 0;
        let foodSpawnCounter = 0;
        
        // interval frame-based (update 60fps)
        let lastTimestamp = 0;
        let hungerTimer = 0;     // penurunan makanan per detik
        let dayCounter = 0;      // skor -> hari
        
        // ---------- ASSETS VECTOR (SHAPE DRAWING) ----------
        // Dinosaurus ( T-Rex style keren )
        function drawDino(x, y, w, h, duck, stepAnim) {
            // warna dasar dinosaurus
            let bodyColor = "#4f7942";
            let bellyColor = "#8bb56a";
            let eyeColor = "#f5f2d0";
            if(duck) {
                // bentuk merunduk lebih rendah
                ctx.save();
                ctx.shadowBlur = 0;
                ctx.fillStyle = bodyColor;
                ctx.beginPath();
                ctx.roundRect(x, y+ (DINO_H - DUCK_H), w, DUCK_H, 12);
                ctx.fill();
                ctx.fillStyle = bellyColor;
                ctx.beginPath();
                ctx.roundRect(x+8, y+ (DINO_H - DUCK_H)+8, w-16, DUCK_H-16, 8);
                ctx.fill();
                // mata
                ctx.fillStyle = eyeColor;
                ctx.beginPath();
                ctx.arc(x+w-18, y+ (DINO_H - DUCK_H)+18, 8, 0, Math.PI*2);
                ctx.fill();
                ctx.fillStyle = "#0a0f0a";
                ctx.beginPath();
                ctx.arc(x+w-20, y+ (DINO_H - DUCK_H)+16, 4, 0, Math.PI*2);
                ctx.fill();
            } else {
                // dinosaurus berdiri normal dengan animasi kaki
                ctx.fillStyle = bodyColor;
                ctx.beginPath();
                ctx.roundRect(x, y, w, h, 20);
                ctx.fill();
                // perut
                ctx.fillStyle = bellyColor;
                ctx.beginPath();
                ctx.roundRect(x+10, y+15, w-20, h-30, 12);
                ctx.fill();
                // punggung duri
                ctx.fillStyle = "#3b5c2c";
                for(let i=0;i<4;i++) {
                    ctx.beginPath();
                    ctx.moveTo(x+15+i*14, y-8);
                    ctx.lineTo(x+22+i*14, y+2);
                    ctx.lineTo(x+8+i*14, y+2);
                    ctx.fill();
                }
                // mata besar
                ctx.fillStyle = eyeColor;
                ctx.beginPath();
                ctx.arc(x+w-22, y+28, 12, 0, Math.PI*2);
                ctx.fill();
                ctx.fillStyle = "#111";
                ctx.beginPath();
                ctx.arc(x+w-26, y+26, 5, 0, Math.PI*2);
                ctx.fill();
                ctx.fillStyle = "white";
                ctx.beginPath();
                ctx.arc(x+w-30, y+22, 2, 0, Math.PI*2);
                ctx.fill();
                // kaki animasi ringan
                let legOffset = Math.sin(Date.now() * 0.012 + stepAnim) * 4;
                ctx.fillStyle = "#3e6132";
                ctx.fillRect(x+12, y+h-12, 16, 14);
                ctx.fillRect(x+w-30, y+h-12, 16, 14);
                ctx.fillStyle = "#2d4a23";
                ctx.fillRect(x+10+legOffset, y+h-6, 14, 8);
                ctx.fillRect(x+w-32-legOffset, y+h-6, 14, 8);
            }
            ctx.restore();
        }
        
        // Predator (buaya / komodo)
        function drawPredator(x, y, w, h) {
            ctx.fillStyle = "#5f4c3b";
            ctx.beginPath();
            ctx.roundRect(x, y, w, h, 12);
            ctx.fill();
            ctx.fillStyle = "#3a2a1f";
            ctx.fillRect(x+5, y+5, w-10, 8);
            ctx.fillStyle = "#e6d5a8";
            ctx.beginPath();
            ctx.ellipse(x+w-12, y+h/2+2, 8, 6, 0, 0, Math.PI*2);
            ctx.fill();
            ctx.fillStyle = "#000";
            ctx.beginPath();
            ctx.arc(x+w-14, y+h/2, 3, 0, Math.PI*2);
            ctx.fill();
            // sisik
            for(let i=0;i<3;i++) ctx.fillRect(x+8+i*12, y+h-10, 5, 5);
        }
        
        // Kaktus / rintangan
        function drawCactus(x, y, w, h) {
            ctx.fillStyle = "#2c6e2e";
            ctx.beginPath();
            ctx.roundRect(x, y, w, h, 8);
            ctx.fill();
            ctx.fillStyle = "#1e501f";
            for(let i=0;i<3;i++) ctx.fillRect(x+5+i*6, y-12, 6, 20);
        }
        
        // item makanan (daging panggang)
        function drawMeat(x, y, size) {
            ctx.fillStyle = "#b5651e";
            ctx.shadowBlur = 4;
            ctx.beginPath();
            ctx.ellipse(x+size/2, y+size/2, size/2, size/2.6, 0, 0, Math.PI*2);
            ctx.fill();
            ctx.fillStyle = "#e08541";
            ctx.beginPath();
            ctx.ellipse(x+size/2-2, y+size/2-2, 4, 5, 0, 0, Math.PI*2);
            ctx.fill();
            ctx.fillStyle = "#a55217";
            ctx.fillRect(x+size/3, y+size/2, size/3, 3);
            ctx.shadowBlur = 0;
        }
        
        // Background dinamis dengan elemen 4K lanskap
        function drawBackground() {
            // langit gradien
            let grad = ctx.createLinearGradient(0, 0, 0, GROUND_Y);
            grad.addColorStop(0, "#142b26");
            grad.addColorStop(0.7, "#3e5c47");
            ctx.fillStyle = grad;
            ctx.fillRect(0, 0, canvas.width, GROUND_Y+40);
            // gunung
            ctx.fillStyle = "#36553b";
            ctx.beginPath();
            ctx.moveTo(0, GROUND_Y-40);
            ctx.lineTo(200, GROUND_Y-150);
            ctx.lineTo(450, GROUND_Y-70);
            ctx.lineTo(700, GROUND_Y-190);
            ctx.lineTo(1000, GROUND_Y-100);
            ctx.lineTo(1400, GROUND_Y-210);
            ctx.lineTo(1800, GROUND_Y-80);
            ctx.lineTo(1920, GROUND_Y-60);
            ctx.lineTo(1920, GROUND_Y);
            ctx.lineTo(0, GROUND_Y);
            ctx.fill();
            // tanah
            ctx.fillStyle = "#6f4f37";
            ctx.fillRect(0, GROUND_Y, canvas.width, canvas.height-GROUND_Y);
            ctx.fillStyle = "#8b6946";
            for(let i=0;i<30;i++) {
                ctx.fillRect(i*70, GROUND_Y-6, 25, 12);
            }
            // bayangan dinamis
            ctx.fillStyle = "#00000033";
            ctx.fillRect(0, GROUND_Y+4, canvas.width, 12);
        }
        
        // helper roundRect
        if (!CanvasRenderingContext2D.prototype.roundRect) {
            CanvasRenderingContext2D.prototype.roundRect = function(x, y, w, h, r) {
                if (w < 2 * r) r = w / 2;
                if (h < 2 * r) r = h / 2;
                this.moveTo(x+r, y);
                this.lineTo(x+w-r, y);
                this.quadraticCurveTo(x+w, y, x+w, y+r);
                this.lineTo(x+w, y+h-r);
                this.quadraticCurveTo(x+w, y+h, x+w-r, y+h);
                this.lineTo(x+r, y+h);
                this.quadraticCurveTo(x, y+h, x, y+h-r);
                this.lineTo(x, y+r);
                this.quadraticCurveTo(x, y, x+r, y);
                return this;
            };
        }
        
        // ---------- UPDATE & GAME MECHANICS ----------
        function updateGame() {
            if(!gameRunning) return;
            
            // Penurunan makanan dan kelaparan
            hungerTimer++;
            if(hungerTimer >= 40) { // ~0.66 detik per 40 frame (60fps)
                hungerTimer = 0;
                if(food > 0) {
                    food = Math.max(0, food - 2);
                }
                // jika makanan 0 => health turun cepat
                if(food <= 0) {
                    health = Math.max(0, health - 4);
                } else if(health < 100 && food > 20) {
                    health = Math.min(100, health + 1); // regen kecil
                }
            }
            
            // Dinamika kelaparan lebih ekstrim jika makanan habis
            if(food <= 0 && frame%30===0) health -= 3;
            
            // nyawa mati
            if(health <= 0) {
                gameRunning = false;
                gameOverFlag = true;
                return;
            }
            
            // ---- FISIKA DINO ----
            dino.vy += dino.gravity;
            let currentH = isDucking ? DUCK_H : DINO_H;
            let newY = dino.y + dino.vy;
            if(newY + currentH >= GROUND_Y) {
                newY = GROUND_Y - currentH;
                dino.vy = 0;
                dino.grounded = true;
            } else {
                dino.grounded = false;
            }
            dino.y = newY;
            
            // gerakan duck sementara (berlangsung 0.5 detik)
            if(isDucking) {
                duckTimer--;
                if(duckTimer <= 0) isDucking = false;
            }
            
            // ---- SPAWNING ----
            // spawn predator / kaktus (rintangan)
            obstacleSpawnCounter++;
            let spawnRate = Math.max(30, 55 - Math.floor(day/2));
            if(obstacleSpawnCounter > spawnRate && gameRunning) {
                obstacleSpawnCounter = 0;
                let type = Math.random() < 0.6 ? "cactus" : "predator";
                let obsW = type === "cactus" ? 38 : 64;
                let obsH = type === "cactus" ? 68 : 58;
                obstacles.push({
                    x: canvas.width,
                    y: GROUND_Y - obsH,
                    width: obsW,
                    height: obsH,
                    type: type
                });
            }
            
            // spawn makanan (daging)
            foodSpawnCounter++;
            if(foodSpawnCounter > 80 && gameRunning) {
                foodSpawnCounter = 0;
                foodItems.push({
                    x: canvas.width + 20,
                    y: GROUND_Y - 42,
                    width: 36,
                    height: 36,
                    type: "meat"
                });
            }
            
            // update posisi obstacle & collision
            for(let i=0; i<obstacles.length; i++) {
                obstacles[i].x -= 8 + Math.floor(day/8);
                if(obstacles[i].x + obstacles[i].width < 0) {
                    obstacles.splice(i,1);
                    i--;
                    continue;
                }
                // tabrakan dengan dinosaurus ( hitbox presisi )
                let dinoW = DINO_W;
                let dinoH = isDucking ? DUCK_H : DINO_H;
                let dinoY = dino.y;
                let dinoX = dino.x;
                let obs = obstacles[i];
                if(dinoX < obs.x+obs.width && dinoX+dinoW > obs.x &&
                   dinoY < obs.y+obs.height && dinoY+dinoH > obs.y) {
                    // damage berdasarkan jenis
                    if(obs.type === "predator") health -= 32;
                    else health -= 18;  // cactus
                    obstacles.splice(i,1);
                    i--;
                    // efek knockback kecil
                    dino.vy = -6;
                    if(health <= 0) gameRunning = false;
                }
            }
            
            // update makanan & koleksi
            for(let i=0; i<foodItems.length; i++) {
                foodItems[i].x -= 7;
                if(foodItems[i].x + foodItems[i].width < 0) {
                    foodItems.splice(i,1);
                    i--;
                    continue;
                }
                let dinoW = DINO_W;
                let dinoH = isDucking ? DUCK_H : DINO_H;
                let dinoY = dino.y;
                if(dino.x < foodItems[i].x+foodItems[i].width && dino.x+dinoW > foodItems[i].x &&
                   dinoY < foodItems[i].y+foodItems[i].height && dinoY+dinoH > foodItems[i].y) {
                    // makan
                    food = Math.min(100, food + 22);
                    score += 15;
                    foodItems.splice(i,1);
                    i--;
                }
            }
            
            // update score overtime (survival)
            if(frame % 30 === 0 && gameRunning) {
                score += 3 + Math.floor(day/5);
            }
            
            // update Hari berdasarkan skor (setiap 350 poin naik hari)
            let newDay = 1 + Math.floor(score / 380);
            if(newDay > day) {
                day = newDay;
                // hadiah kesehatan kecil setiap hari baru
                health = Math.min(100, health+10);
                food = Math.min(100, food+15);
            }
            
            // batasan nilai
            food = Math.min(100, Math.max(0, food));
            health = Math.min(100, Math.max(0, health));
            
            // Update UI
            healthSpan.innerText = Math.floor(health);
            foodSpan.innerText = Math.floor(food);
            daySpan.innerText = day;
            scoreSpan.innerText = Math.floor(score);
        }
        
        // ---------- DRAW semuanya dengan kualitas 4K ----------
        function draw() {
            if(!ctx) return;
            drawBackground();
            
            // gambar item makanan
            for(let f of foodItems) {
                drawMeat(f.x, f.y, f.width);
            }
            // gambar obstacle
            for(let obs of obstacles) {
                if(obs.type === "predator") drawPredator(obs.x, obs.y, obs.width, obs.height);
                else drawCactus(obs.x, obs.y, obs.width, obs.height);
            }
            // gambar dinosaurus dengan animasi kaki dinamis
            let stepAnim = frame % 40;
            drawDino(dino.x, dino.y, DINO_W, DINO_H, isDucking, stepAnim);
            
            // efek partikel kecil jika kelaparan
            if(food < 20 && gameRunning && (frame%12<6)) {
                ctx.fillStyle = "#ffaa5566";
                ctx.beginPath();
                ctx.arc(dino.x+20, dino.y-5, 8, 0, Math.PI*2);
                ctx.fill();
            }
            
            // UI tambahan di canvas (status)
            ctx.font = "bold 38monospace";
            ctx.fillStyle = "#fff9e8";
            ctx.shadowBlur = 0;
            ctx.fillText("🦖 DINO SURVIVAL", 40, 70);
            ctx.font = "24monospace";
            ctx.fillStyle = "#ddcca8";
            ctx.fillText("Hindari pemangsa, kumpulkan 🍖", 40, 125);
            
            if(!gameRunning && gameOverFlag) {
                ctx.font = "bold 84monospace";
                ctx.fillStyle = "#ff6347";
                ctx.shadowColor = "black";
                ctx.fillText("GAME OVER", canvas.width/2-200, canvas.height/2-80);
                ctx.font = "40monospace";
                ctx.fillStyle = "#ffcd94";
                ctx.fillText("Tekan [R] atau RESTART", canvas.width/2-210, canvas.height/2+40);
                ctx.font = "30monospace";
                ctx.fillStyle = "white";
                ctx.fillText("Skor Akhir: "+Math.floor(score), canvas.width/2-130, canvas.height/2+120);
            }
            ctx.shadowBlur = 0;
        }
        
        // ---------- INPUT HANDLING ----------
        const keys = {
            ArrowLeft: false, ArrowRight: false,
            ArrowUp: false, ArrowDown: false
        };
        
        function handleInput() {
            if(!gameRunning) return;
            let speed = 9;
            if(keys.ArrowLeft && dino.x > 50) dino.x -= speed;
            if(keys.ArrowRight && dino.x < canvas.width - DINO_W - 30) dino.x += speed;
            // Lompat (ArrowUp)
            if(keys.ArrowUp && dino.grounded && !isDucking) {
                dino.vy = dino.jumpPower;
                dino.grounded = false;
            }
            // Turun cepat (duck)
            if(keys.ArrowDown && dino.grounded && !isDucking) {
                isDucking = true;
                duckTimer = 20;  // ~0.33 detik bertahan
                // saat duck turunkan y biar sinkron
                dino.y = GROUND_Y - DUCK_H;
            }
        }
        
        // event keyboard
        window.addEventListener('keydown', (e) => {
            if(e.key === 'ArrowLeft' || e.key === 'ArrowRight' || e.key === 'ArrowUp' || e.key === 'ArrowDown') {
                e.preventDefault();
                keys[e.key] = true;
            }
            if(e.key === 'r' || e.key === 'R') {
                e.preventDefault();
                resetGame();
            }
        });
        window.addEventListener('keyup', (e) => {
            if(e.key === 'ArrowLeft' || e.key === 'ArrowRight' || e.key === 'ArrowUp' || e.key === 'ArrowDown') {
                keys[e.key] = false;
            }
        });
        
        function resetGame() {
            gameRunning = true;
            gameOverFlag = false;
            health = 100;
            food = 100;
            score = 0;
            day = 1;
            obstacles = [];
            foodItems = [];
            dino.x = 200;
            dino.y = GROUND_Y - DINO_H;
            dino.vy = 0;
            dino.grounded = true;
            isDucking = false;
            duckTimer = 0;
            obstacleSpawnCounter = 15;
            foodSpawnCounter = 20;
            hungerTimer = 0;
            frame = 0;
            // update UI
            healthSpan.innerText = "100";
            foodSpan.innerText = "100";
            daySpan.innerText = "1";
            scoreSpan.innerText = "0";
        }
        
        document.getElementById('resetBtn').addEventListener('click', () => resetGame());
        
        // animasi loop utama
        let lastFrameTime = 0;
        function gameLoop(time) {
            frame++;
            if(gameRunning) {
                handleInput();
                updateGame();
            }
            draw();
            requestAnimationFrame(gameLoop);
        }
        
        resetGame(); // init state
        requestAnimationFrame(gameLoop);
    })();
</script>
</body>
</html>
