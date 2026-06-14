<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>A Special Journey ✨</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            background: linear-gradient(135deg, #0f172a 0%, #1e1b4b 100%);
            font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            overflow: hidden;
            color: #f8fafc;
        }

        /* App Container */
        .app-container {
            position: relative;
            width: 90%;
            max-width: 500px;
            height: 650px;
            background: rgba(255, 255, 255, 0.03);
            border-radius: 24px;
            box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.5);
            backdrop-filter: blur(12px);
            border: 1px solid rgba(255, 255, 255, 0.1);
            overflow: hidden;
        }

        /* Page Structure */
        .page {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            padding: 2.5rem;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            opacity: 0;
            transform: translateX(100%);
            transition: all 0.6s cubic-bezier(0.4, 0, 0.2, 1);
            pointer-events: none;
        }

        .page.active {
            opacity: 1;
            transform: translateX(0);
            pointer-events: auto;
        }

        .page.past {
            transform: translateX(-100%);
        }

        /* Typography & UI elements */
        h1 {
            font-size: 2.2rem;
            background: linear-gradient(to right, #f472b6, #38bdf8);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            margin-bottom: 1rem;
            font-weight: 800;
        }

        p {
            color: #cbd5e1;
            font-size: 1rem;
            line-height: 1.6;
            margin-bottom: 1.5rem;
        }

        .btn {
            background: linear-gradient(135deg, #ec4899 0%, #8b5cf6 100%);
            color: white;
            border: none;
            padding: 12px 28px;
            font-size: 1rem;
            font-weight: 600;
            border-radius: 9999px;
            cursor: pointer;
            box-shadow: 0 10px 15px -3px rgba(236, 72, 153, 0.3);
            transition: transform 0.2s, box-shadow 0.2s;
            margin-top: auto;
        }

        .btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 10px 20px -3px rgba(236, 72, 153, 0.5);
        }

        /* Page 1: Gift Box Animation */
        .gift-box {
            width: 140px;
            height: 140px;
            background: #f43f5e;
            border-radius: 12px;
            position: relative;
            margin: 2rem 0;
            cursor: pointer;
            animation: wobble 1.5s infinite ease-in-out;
        }
        .gift-box::before {
            content: ''; position: absolute; background: #fbbf24; width: 100%; height: 24px; top: 50%; transform: translateY(-50%); left:0;
        }
        .gift-box::after {
            content: ''; position: absolute; background: #fbbf24; height: 100%; width: 24px; left: 50%; transform: translateX(-50%); top:0;
        }
        @keyframes wobble {
            0%, 100% { transform: rotate(-5deg) scale(1); }
            50% { transform: rotate(5deg) scale(1.05); }
        }

        /* Page 2: Timeline */
        .timeline {
            text-align: left;
            margin: 1rem 0;
            border-left: 2px dashed #a78bfa;
            padding-left: 1.5rem;
        }
        .timeline-item { position: relative; margin-bottom: 1.5rem; }
        .timeline-item::before {
            content: '✨'; position: absolute; left: -33px; top: -2px; background: #1e1b4b; border-radius: 50%; padding: 2px;
        }

        /* Page 3: Photo Space placeholder */
        .polaroid {
            background: white;
            padding: 12px 12px 24px 12px;
            transform: rotate(-3deg);
            box-shadow: 0 20px 25px -5px rgba(0,0,0,0.3);
            margin-bottom: 2rem;
            width: 200px;
        }
        .polaroid-img {
            width: 100%;
            height: 180px;
            background: #cbd5e1;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #475569;
            font-size: 2rem;
        }

        /* Page 4: Interactive Cake */
        .cake {
            width: 160px;
            height: 90px;
            background: #f472b6;
            border-radius: 12px 12px 0 0;
            position: relative;
            margin-top: 4rem;
            box-shadow: inset 0 -12px 0 #db2777;
        }
        .candle {
            width: 12px;
            height: 40px;
            background: #38bdf8;
            position: absolute;
            top: -40px;
            left: 74px;
            border-radius: 4px 4px 0 0;
        }
        .flame {
            width: 16px;
            height: 24px;
            background: #fbbf24;
            border-radius: 50% 50% 20% 20%;
            position: absolute;
            top: -65px;
            left: 72px;
            box-shadow: 0 0 15px #fbbf24;
            cursor: pointer;
            animation: flicker 0.5s infinite alternate;
        }
        @keyframes flicker {
            0% { transform: scale(1); } 100% { transform: scale(1.15) rotate(3deg); }
        }

        /* Page 5: Letter */
        .letter-box {
            background: rgba(255,255,255,0.05);
            padding: 1.5rem;
            border-radius: 12px;
            text-align: left;
            max-height: 320px;
            overflow-y: auto;
            border: 1px solid rgba(255,255,255,0.1);
        }

        /* Page 6: Wheel Game */
        .wheel-container {
            position: relative;
            width: 200px;
            height: 200px;
            margin: 1rem 0;
        }
        .wheel {
            width: 100%;
            height: 100%;
            border-radius: 50%;
            border: 5px solid white;
            background: conic-gradient(#ec4899 0% 25%, #8b5cf6 25% 50%, #38bdf8 50% 75%, #eab308 75% 100%);
            transition: transform 3s cubic-bezier(0.1, 0.8, 0.3, 1);
        }
        .wheel-pointer {
            position: absolute;
            top: -15px;
            left: 50%;
            transform: translateX(-50%);
            width: 0; height: 0;
            border-left: 15px solid transparent;
            border-right: 15px solid transparent;
            border-top: 25px solid #ef4444;
            z-index: 10;
        }

        /* Background Canvas */
        #confetti {
            position: absolute;
            top: 0; left: 0; width: 100%; height: 100%;
            pointer-events: none; z-index: 0;
        }
    </style>
</head>
<body>

    <canvas id="confetti"></canvas>

    <div class="app-container">

        <div class="page active" id="page1">
            <h1>A Box for You 🎁</h1>
            <p>A beautiful milestone reached on June 13, 2026. Click the gift box below to look inside.</p>
            <div class="gift-box" onclick="nextPage()"></div>
        </div>

        <div class="page" id="page2">
            <h1>The Journey 🗺️</h1>
            <div class="timeline">
                <div class="timeline-item">
                    <strong>The Morning:</strong> Another beautiful year older, wiser, and brighter.
                </div>
                <div class="timeline-item">
                    <strong>The Milestone:</strong> Celebrating memories forged up to June 13, 2026.
                </div>
                <div class="timeline-item">
                    <strong>The Horizon:</strong> Ready to jump into the adventures waiting ahead.
                </div>
            </div>
            <button class="btn" onclick="nextPage()">Keep Walking →</button>
        </div>

        <div class="page" id="page3">
            <h1>Captured Moments 📸</h1>
            <div class="polaroid">
                <div class="polaroid-img">🎂</div>
            </div>
            <p style="font-style: italic;">"A picture is worth a thousand memories, but you are worth infinite."</p>
            <button class="btn" onclick="nextPage()">See Next Page →</button>
        </div>

        <div class="page" id="page4">
            <h1>Make a Wish 🕯️</h1>
            <p id="cake-instruction">Click the flame to blow out the candle!</p>
            <div class="cake">
                <div class="candle"></div>
                <div class="flame" id="cake-flame" onclick="blowCandle()"></div>
            </div>
            <button class="btn" id="cake-btn" style="display:none;" onclick="nextPage()">Turn Page →</button>
        </div>

        <div class="page" id="page5">
            <h1>My Wishes For You ✉️</h1>
            <div class="letter-box">
                <p>Happy Birthday!</p>
                <p>June 13, 2026 marks another turning point in your amazing story. I hope this year brings you closer to your grandest ambitions, blankets you in pristine health, and treats you to unprompted moments of laughter everyday.</p>
                <p>Never lose your matchless spark. Keep thriving, keep shining, and keep demanding the very best from life.</p>
            </div>
            <button class="btn" onclick="nextPage()">One Last Thing... →</button>
        </div>

        <div class="page" id="page6">
            <h1>Your Next Chapter 🎡</h1>
            <p>Spin the fortune wheel to see what your year has in store!</p>
            <div class="wheel-container">
                <div class="wheel-pointer"></div>
                <div class="wheel" id="fortune-wheel"></div>
            </div>
            <button class="btn" onclick="spinWheel()" id="spin-btn">Tap to Spin ⚡</button>
            <h3 id="fortune-result" style="margin-top: 15px; color: #fbbf24;"></h3>
        </div>

    </div>

    <script>
        let currentPageIndex = 1;
        const totalPages = 6;

        function nextPage() {
            if (currentPageIndex < totalPages) {
                const current = document.getElementById(`page${currentPageIndex}`);
                current.classList.remove('active');
                current.classList.add('past');
                
                currentPageIndex++;
                
                const next = document.getElementById(`page${currentPageIndex}`);
                next.classList.add('active');
            }
        }

        function blowCandle() {
            document.getElementById('cake-flame').style.display = 'none';
            document.getElementById('cake-instruction').innerText = "✨ Your wish has been sent to the universe! ✨";
            document.getElementById('cake-btn').style.display = 'inline-block';
            startConfetti();
        }

        function spinWheel() {
            const wheel = document.getElementById('fortune-wheel');
            const btn = document.getElementById('spin-btn');
            
            // Random spin between 720 and 1440 degrees
            const randomDegrees = Math.floor(Math.random() * 720) + 720;
            wheel.style.transform = `rotate(${randomDegrees}deg)`;
            btn.disabled = true;

            setTimeout(() => {
                const fortunes = [
                    "🚀 Great Professional Breakthroughs!",
                    "✈️ An Unexpected, Beautiful Journey!",
                    "💰 Unprecedented Financial Abundance!",
                    "❤️ Deepening Connections & True Joy!"
                ];
                const selected = fortunes[Math.floor(Math.random() * fortunes.length)];
                document.getElementById('fortune-result').innerText = selected;
                startConfetti();
            }, 3000);
        }

        // --- Simple Confetti FX Generator ---
        const canvas = document.getElementById('confetti');
        const ctx = canvas.getContext('2d');
        let particles = [];
        
        function resize() { canvas.width = window.innerWidth; canvas.height = window.innerHeight; }
        window.addEventListener('resize', resize); resize();

        function startConfetti() {
            particles = [];
            for(let i=0; i<70; i++) {
                particles.push({
                    x: Math.random() * canvas.width,
                    y: Math.random() * canvas.height - canvas.height,
                    size: Math.random() * 6 + 4,
                    color: `hsl(${Math.random() * 360}, 90%, 60%)`,
                    vY: Math.random() * 3 + 2,
                    vX: Math.random() * 2 - 1
                });
            }
        }

        function draw() {
            ctx.clearRect(0,0,canvas.width, canvas.height);
            particles.forEach(p => {
                p.y += p.vY; p.x += p.vX;
                ctx.fillStyle = p.color;
                ctx.fillRect(p.x, p.y, p.size, p.size);
            });
            requestAnimationFrame(draw);
        }
        draw();
    </script>
</body>
</html>
