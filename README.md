<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>다현의 테트리스</title>
    <style>
        :root {
            --primary: #6366f1;
            --secondary: #8b5cf6;
            --accent: #f472b6;
            --bg: #ffffff;
            --surface: rgba(241, 245, 249, 0.8);
            --text: #1e293b;
            --border: rgba(0, 0, 0, 0.05);
        }

        * {
            box-sizing: border-box;
            user-select: none;
            -webkit-tap-highlight-color: transparent;
        }

        body {
            background: linear-gradient(135deg, #f8fafc, #e2e8f0);
            color: var(--text);
            font-family: 'Pretendard', -apple-system, BlinkMacSystemFont, system-ui, Roboto, sans-serif;
            margin: 0;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            height: 100vh;
            overflow: hidden;
            touch-action: none;
        }

        .game-wrapper {
            position: relative;
            display: flex;
            flex-direction: column;
            align-items: center;
            width: 100%;
            max-width: 450px;
            padding: 10px;
        }

        header {
            width: 100%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 15px;
            padding: 0 10px;
        }

        h1 {
            font-size: 1.5rem;
            margin: 0;
            background: linear-gradient(to right, var(--primary), var(--secondary));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            font-weight: 800;
        }

        .stats-box {
            display: flex;
            gap: 10px;
            align-items: center;
        }

        .stat-item {
            background: white;
            padding: 5px 12px;
            border-radius: 12px;
            border: 1px solid var(--border);
            text-align: center;
            min-width: 60px;
            box-shadow: 0 2px 4px rgba(0,0,0,0.05);
        }

        .stat-label {
            font-size: 0.65rem;
            color: #64748b;
            display: block;
            margin-bottom: 2px;
            font-weight: 600;
        }

        .stat-value {
            font-size: 1rem;
            font-weight: bold;
            color: var(--secondary);
        }

        #btn-pause-toggle {
            background: white;
            border: 1px solid var(--border);
            color: var(--secondary);
            padding: 8px 12px;
            border-radius: 12px;
            cursor: pointer;
            font-size: 1rem;
            box-shadow: 0 2px 4px rgba(0,0,0,0.05);
            font-weight: bold;
        }

        canvas {
            background: white;
            border-radius: 15px;
            border: 4px solid #f1f5f9;
            box-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.1);
            display: block;
        }

        .controls {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 12px;
            margin-top: 20px;
            width: 100%;
            padding: 10px;
        }

        .btn {
            background: white;
            border: 1px solid var(--border);
            color: #475569;
            height: 60px;
            border-radius: 18px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.5rem;
            transition: all 0.1s;
            box-shadow: 0 2px 4px rgba(0,0,0,0.05);
            cursor: pointer;
            outline: none;
        }

        .btn:active {
            transform: scale(0.92);
            background: #f1f5f9;
        }

        .btn-rotate { 
            grid-column: span 2; 
            background: #e0e7ff; 
            color: var(--primary);
            border-color: #c7d2fe;
        }
        .btn-hard { 
            grid-column: span 2; 
            background: #fce7f3; 
            color: var(--accent);
            border-color: #fbcfe8;
        }

        #overlay {
            position: absolute;
            inset: 0;
            background: rgba(255, 255, 255, 0.9);
            backdrop-filter: blur(8px);
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            z-index: 100;
            border-radius: 15px;
            margin: 10px;
            text-align: center;
        }

        #overlay h2 {
            font-size: 2.2rem;
            margin-bottom: 10px;
            color: var(--text);
        }

        .final-score {
            font-size: 1.2rem;
            margin-bottom: 30px;
            color: var(--secondary);
            font-weight: bold;
        }

        #start-btn {
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            color: white;
            border: none;
            padding: 18px 50px;
            font-size: 1.2rem;
            font-weight: bold;
            border-radius: 30px;
            cursor: pointer;
            box-shadow: 0 10px 20px rgba(99, 102, 241, 0.2);
        }

        .hidden { display: none !important; }
    </style>
</head>
<body>

    <div class="game-wrapper">
        <header>
            <h1>다현의 테트리스</h1>
            <div class="stats-box">
                <div class="stat-item">
                    <span class="stat-label">SCORE</span>
                    <span id="score" class="stat-value">0</span>
                </div>
                <div class="stat-item">
                    <span class="stat-label">LEVEL</span>
                    <span id="level" class="stat-value">1</span>
                </div>
                <button id="btn-pause-toggle" title="일시정지">P</button>
            </div>
        </header>
        
        <canvas id="tetris"></canvas>

        <div class="controls">
            <button class="btn btn-rotate" id="btn-rotate" aria-label="Rotate">회전 ↻</button>
            <button class="btn btn-hard" id="btn-hard" aria-label="Hard Drop">빠르게 ⤓</button>
            
            <button class="btn" id="btn-left">←</button>
            <button class="btn" id="btn-down">↓</button>
            <button class="btn" id="btn-right">→</button>
            <button class="btn" id="btn-up">↑</button>
        </div>

        <div id="overlay">
            <h2 id="msg">다현의 테트리스</h2>
            <div id="final-stats" class="final-score hidden">최종 점수: <span id="final-score-val">0</span></div>
            <p id="pause-msg" class="hidden" style="margin-bottom: 20px; font-size: 1.2rem;">잠시 쉬어가는 시간!</p>
            <button id="start-btn">게임 시작</button>
        </div>
    </div>

    <script>
        const canvas = document.getElementById('tetris');
        const context = canvas.getContext('2d');
        const scoreElement = document.getElementById('score');
        const levelElement = document.getElementById('level');
        const startBtn = document.getElementById('start-btn');
        const pauseBtn = document.getElementById('btn-pause-toggle');
        const overlay = document.getElementById('overlay');
        const msg = document.getElementById('msg');
        const pauseMsg = document.getElementById('pause-msg');
        const finalStats = document.getElementById('final-stats');
        const finalScoreVal = document.getElementById('final-score-val');

        const ROW = 20;
        const COL = 10;
        const VACANT = "TRANSPARENT"; // 내부 관리용 값

        let currentSQ;
        function resizeCanvas() {
            const containerWidth = document.querySelector('.game-wrapper').clientWidth;
            const availableHeight = window.innerHeight * 0.55;
            currentSQ = Math.min((containerWidth - 40) / COL, availableHeight / ROW);
            
            canvas.width = currentSQ * COL;
            canvas.height = currentSQ * ROW;
        }

        // 모눈종이 배경 그리기 함수
        function drawGrid() {
            context.strokeStyle = "#f1f5f9"; // 격자 선 색상
            context.lineWidth = 1;
            for (let r = 0; r <= ROW; r++) {
                context.beginPath();
                context.moveTo(0, r * currentSQ);
                context.lineTo(canvas.width, r * currentSQ);
                context.stroke();
            }
            for (let c = 0; c <= COL; c++) {
                context.beginPath();
                context.moveTo(c * currentSQ, 0);
                context.lineTo(c * currentSQ, canvas.height);
                context.stroke();
            }
        }

        function drawSquare(x, y, color) {
            if (y < 0) return; 
            const px = x * currentSQ;
            const py = y * currentSQ;
            const s = currentSQ;
            const r = 6; 

            if (color === VACANT) {
                // 빈 칸일 때의 디자인 (연한 모눈종이 느낌 유지)
                return;
            }

            context.fillStyle = color;
            context.beginPath();
            context.roundRect(px + 1, py + 1, s - 2, s - 2, r);
            context.fill();

            // 블록 디테일 (부드러운 외곽선 및 광택)
            context.strokeStyle = "rgba(0,0,0,0.05)";
            context.stroke();
            context.fillStyle = "rgba(255,255,255,0.3)";
            context.fillRect(px + 5, py + 5, s / 3, s / 3);
        }

        let board = [];
        function createBoard() {
            board = [];
            for (let r = 0; r < ROW; r++) {
                board[r] = [];
                for (let c = 0; c < COL; c++) {
                    board[r][c] = VACANT;
                }
            }
        }

        function drawBoard() {
            context.clearRect(0, 0, canvas.width, canvas.height);
            drawGrid(); // 배경에 모눈종이 그리기
            for (let r = 0; r < ROW; r++) {
                for (let c = 0; c < COL; c++) {
                    if (board[r][c] !== VACANT) {
                        drawSquare(c, r, board[r][c]);
                    }
                }
            }
        }

        const PIECES = [
            [[[1,1,1,1],[0,0,0,0],[0,0,0,0],[0,0,0,0]],[[0,1,0,0],[0,1,0,0],[0,1,0,0],[0,1,0,0]],[[1,1,1,1],[0,0,0,0],[0,0,0,0],[0,0,0,0]],[[0,1,0,0],[0,1,0,0],[0,1,0,0],[0,1,0,0]], "#c4b5fd"],
            [[[1,1,1],[0,1,0],[0,0,0]],[[0,1,0],[1,1,0],[0,1,0]],[[0,1,0],[1,1,1],[0,0,0]],[[1,0,0],[1,1,0],[1,0,0]], "#a78bfa"],
            [[[1,1,0],[1,1,0],[0,0,0]],[[1,1,0],[1,1,0],[0,0,0]],[[1,1,0],[1,1,0],[0,0,0]],[[1,1,0],[1,1,0],[0,0,0]], "#8b5cf6"],
            [[[0,1,1],[1,1,0],[0,0,0]],[[1,0,0],[1,1,0],[0,1,0]],[[0,1,1],[1,1,0],[0,0,0]],[[1,0,0],[1,1,0],[0,1,0]], "#ddd6fe"],
            [[[1,1,0],[0,1,1],[0,0,0]],[[0,1,0],[1,1,0],[1,0,0]],[[1,1,0],[0,1,1],[0,0,0]],[[0,1,0],[1,1,0],[1,0,0]], "#c084fc"],
            [[[1,1,1],[1,0,0],[0,0,0]],[[1,1,0],[0,1,0],[0,1,0]],[[0,0,1],[1,1,1],[0,0,0]],[[0,1,0],[0,1,0],[1,1,0]], "#a855f7"],
            [[[1,1,1],[0,0,1],[0,0,0]],[[0,1,0],[0,1,0],[1,1,0]],[[1,0,0],[1,1,1],[0,0,0]],[[1,1,0],[1,0,0],[1,0,0]], "#e9d5ff"]
        ];

        function Piece(tetromino, color) {
            this.tetromino = tetromino;
            this.color = color;
            this.tetrominoN = 0;
            this.activeTetromino = this.tetromino[this.tetrominoN];
            this.x = 3;
            this.y = -2; 
        }

        Piece.prototype.fill = function(color) {
            for (let r = 0; r < this.activeTetromino.length; r++) {
                for (let c = 0; c < this.activeTetromino.length; c++) {
                    if (this.activeTetromino[r][c]) {
                        drawSquare(this.x + c, this.y + r, color);
                    }
                }
            }
        }

        Piece.prototype.draw = function() { this.fill(this.color); }
        Piece.prototype.unDraw = function() { this.fill(VACANT); }

        Piece.prototype.moveDown = function() {
            if (isPaused) return;
            if (!this.collision(0, 1, this.activeTetromino)) {
                this.unDraw();
                this.y++;
                drawBoard();
                this.draw();
            } else {
                this.lock();
                if (!gameOver) {
                    p = randomPiece();
                    if (p.collision(0, 0, p.activeTetromino)) {
                        endGame();
                    }
                }
            }
        }

        Piece.prototype.moveRight = function() {
            if (isPaused) return;
            if (!this.collision(1, 0, this.activeTetromino)) {
                this.unDraw();
                this.x++;
                drawBoard();
                this.draw();
            }
        }

        Piece.prototype.moveLeft = function() {
            if (isPaused) return;
            if (!this.collision(-1, 0, this.activeTetromino)) {
                this.unDraw();
                this.x--;
                drawBoard();
                this.draw();
            }
        }

        Piece.prototype.rotate = function() {
            if (isPaused) return;
            let nextPattern = this.tetromino[(this.tetrominoN + 1) % this.tetromino.length];
            let kick = 0;
            if (this.collision(0, 0, nextPattern)) {
                kick = this.x > COL / 2 ? -1 : 1;
                if (this.collision(kick, 0, nextPattern)) kick = 0;
            }
            if (!this.collision(kick, 0, nextPattern)) {
                this.unDraw();
                this.x += kick;
                this.tetrominoN = (this.tetrominoN + 1) % this.tetromino.length;
                this.activeTetromino = this.tetromino[this.tetrominoN];
                drawBoard();
                this.draw();
            }
        }

        Piece.prototype.collision = function(x, y, piece) {
            for (let r = 0; r < piece.length; r++) {
                for (let c = 0; c < piece.length; c++) {
                    if (!piece[r][c]) continue;
                    let newX = this.x + c + x;
                    let newY = this.y + r + y;
                    if (newX < 0 || newX >= COL || newY >= ROW) return true;
                    if (newY < 0) continue;
                    if (board[newY][newX] !== VACANT) return true;
                }
            }
            return false;
        }

        let score = 0;
        let totalLines = 0;
        let level = 1;

        Piece.prototype.lock = function() {
            for (let r = 0; r < this.activeTetromino.length; r++) {
                for (let c = 0; c < this.activeTetromino.length; c++) {
                    if (!this.activeTetromino[r][c]) continue;
                    if (this.y + r < 0) {
                        endGame();
                        return;
                    }
                    board[this.y + r][this.x + c] = this.color;
                }
            }
            
            let linesThisTurn = 0;
            for (let r = 0; r < ROW; r++) {
                if (board[r].every(cell => cell !== VACANT)) {
                    board.splice(r, 1);
                    board.unshift(new Array(COL).fill(VACANT));
                    linesThisTurn++;
                }
            }

            if (linesThisTurn > 0) {
                totalLines += linesThisTurn;
                score += [0, 100, 300, 500, 800][linesThisTurn] || 1000;
                level = Math.floor(totalLines / 3) + 1;
                updateUI();
            }
            drawBoard();
        }

        function updateUI() {
            scoreElement.innerHTML = score;
            levelElement.innerHTML = level;
        }

        function endGame() {
            gameOver = true;
            isPaused = false;
            msg.innerText = "게임 끝!";
            finalScoreVal.innerText = score;
            finalStats.classList.remove('hidden');
            pauseMsg.classList.add('hidden');
            startBtn.innerText = "다시 도전";
            overlay.classList.remove('hidden');
        }

        function togglePause() {
            if (gameOver) return;
            isPaused = !isPaused;
            if (isPaused) {
                pauseMsg.classList.remove('hidden');
                msg.innerText = "잠시 멈춤";
                finalStats.classList.add('hidden');
                startBtn.innerText = "이어서 하기";
                overlay.classList.remove('hidden');
                pauseBtn.innerText = "▶";
            } else {
                overlay.classList.add('hidden');
                pauseBtn.innerText = "P";
                dropStart = Date.now();
                drop();
            }
        }

        function randomPiece() {
            let r = Math.floor(Math.random() * PIECES.length);
            return new Piece(PIECES[r].slice(0, 4), PIECES[r][4]);
        }

        let p;
        let dropStart;
        let gameOver = true;
        let isPaused = false;

        function drop() {
            if (gameOver || isPaused) return;
            let now = Date.now();
            let delta = now - dropStart;
            let speed = Math.max(100, 800 - (level - 1) * 70);
            
            if (delta > speed) {
                p.moveDown();
                dropStart = Date.now();
            }
            requestAnimationFrame(drop);
        }

        const bindBtn = (id, fn) => {
            const el = document.getElementById(id);
            const handler = (e) => {
                e.preventDefault();
                if (!gameOver && !isPaused) fn();
            };
            el.addEventListener('touchstart', handler, {passive: false});
            el.addEventListener('mousedown', handler);
        };

        bindBtn('btn-left', () => p.moveLeft());
        bindBtn('btn-right', () => p.moveRight());
        bindBtn('btn-down', () => p.moveDown());
        bindBtn('btn-up', () => p.rotate());
        bindBtn('btn-rotate', () => p.rotate());
        bindBtn('btn-hard', () => {
            if (isPaused) return;
            while(!p.collision(0, 1, p.activeTetromino)) {
                p.unDraw();
                p.y++;
            }
            p.lock();
            if (!gameOver) p = randomPiece();
        });

        pauseBtn.addEventListener('click', togglePause);

        document.addEventListener("keydown", e => {
            if (e.key.toLowerCase() === 'p' || e.key === 'Escape') {
                togglePause();
                return;
            }
            if (gameOver || isPaused) return;
            if (e.key === "ArrowLeft") p.moveLeft();
            else if (e.key === "ArrowUp") p.rotate();
            else if (e.key === "ArrowRight") p.moveRight();
            else if (e.key === "ArrowDown") p.moveDown();
            else if (e.key === " ") {
                while(!p.collision(0, 1, p.activeTetromino)) {
                    p.unDraw();
                    p.y++;
                }
                p.lock();
                if (!gameOver) p = randomPiece();
            }
        });

        startBtn.addEventListener('click', () => {
            if (isPaused) {
                togglePause();
                return;
            }
            resizeCanvas();
            createBoard();
            score = 0;
            totalLines = 0;
            level = 1;
            updateUI();
            gameOver = false;
            isPaused = false;
            p = randomPiece();
            overlay.classList.add('hidden');
            finalStats.classList.add('hidden');
            pauseMsg.classList.add('hidden');
            pauseBtn.innerText = "P";
            drawBoard();
            p.draw();
            dropStart = Date.now();
            drop();
        });

        window.addEventListener('resize', () => {
            resizeCanvas();
            drawBoard();
            if (!gameOver && p) p.draw();
        });

        resizeCanvas();
        createBoard();
        drawBoard();

    </script>
</body>
</html>
