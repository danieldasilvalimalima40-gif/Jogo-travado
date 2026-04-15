<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Bloons TD - Multiplicador</title>
    <style>
        :root { --state: running; --path-color: #f1c40f; }
        body { margin: 0; overflow: hidden; font-family: 'Comic Sans MS', sans-serif; background: #27ae60; user-select: none; }

        /* Barra Lateral */
        #hud {
            position: fixed; top: 0; right: 0; width: 140px; height: 100vh;
            background: #2c3e50; color: white; border-left: 4px solid #34495e;
            display: flex; flex-direction: column; align-items: center; padding: 20px 5px; z-index: 100;
        }
        .stat { margin-bottom: 15px; text-align: center; background: rgba(0,0,0,0.3); width: 90%; padding: 5px; border-radius: 8px; }
        #money { color: #f1c40f; font-weight: bold; }
        #lives { color: #e74c3c; font-weight: bold; }

        /* Loja */
        .item {
            width: 80px; height: 80px; background: #ecf0f1; border-radius: 8px;
            cursor: pointer; display: flex; flex-direction: column; align-items: center; justify-content: center;
            border: 3px solid #bdc3c7; margin-top: 10px; color: black;
        }
        .item.selected { border-color: #f1c40f; background: #fff; box-shadow: 0 0 15px #f1c40f; }

        /* Jogo */
        #game-area { width: calc(100vw - 140px); height: 100vh; position: relative; }
        #path-svg { position: absolute; inset: 0; pointer-events: none; }
        #path-svg path { stroke: var(--path-color); stroke-width: 50; fill: none; stroke-linecap: round; opacity: 0.4; }

        /* Balões */
        .balloon {
            position: absolute; width: 35px; height: 45px; border-radius: 50%;
            offset-path: path("M 10 700 C 10 700, 200 400, 400 300 S 600 500, 800 200 S 1000 500, 1200 100 S 1400 600, 1500 700");
            animation: move var(--speed) linear var(--state) forwards;
            box-shadow: inset -4px -4px 6px rgba(0,0,0,0.3);
        }
        @keyframes move { from { offset-distance: 0%; } to { offset-distance: 100%; } }
        .b-red { background: #e74c3c; }

        /* Macaco */
        .monkey {
            position: absolute; width: 45px; height: 45px; background: #8e6e46; border-radius: 50%;
            display: flex; justify-content: center; align-items: center; font-size: 25px;
            border: 3px solid #3e2723; z-index: 10;
        }

        .overlay {
            display: none; position: fixed; inset: 0; background: rgba(0,0,0,0.9);
            z-index: 500; color: white; flex-direction: column; justify-content: center; align-items: center;
        }
    </style>
</head>
<body>

    <div id="hud">
        <div class="stat">💰 <span id="money">100</span></div>
        <div class="stat">❤️ <span id="lives">50</span></div>
        <div style="font-size: 12px; text-align: center;">MECÂNICA:<br><b>1 MORTO = 3 NOVOS</b></div>
        <div class="item" onclick="selectMonkey(50, this)">
            <span>🐒</span><br><small>R$50</small>
        </div>
    </div>

    <div id="game-area" onclick="placeMonkey(event)">
        <svg id="path-svg" viewBox="0 0 1500 800">
            <path d="M 10 700 C 10 700, 200 400, 400 300 S 600 500, 800 200 S 1000 500, 1200 100 S 1400 600, 1500 700" />
        </svg>
    </div>

    <div id="gameover" class="overlay">
        <h1>INFESTAÇÃO TOTAL!</h1>
        <p>Os balões dominaram tudo.</p>
        <button onclick="location.reload()" style="padding:10px 20px; cursor:pointer;">RECOMEÇAR</button>
    </div>

    <script>
        let money = 100;
        let lives = 50;
        let placingMonkey = false;
        let monkeys = [];
        const moneyDisplay = document.getElementById('money');
        const livesDisplay = document.getElementById('lives');

        function selectMonkey(cost, el) {
            if (money >= cost) {
                placingMonkey = true;
                document.querySelectorAll('.item').forEach(i => i.classList.remove('selected'));
                el.classList.add('selected');
            }
        }

        function placeMonkey(e) {
            if (placingMonkey && money >= 50) {
                const m = document.createElement('div');
                m.className = 'monkey';
                m.style.left = (e.clientX - 22) + 'px';
                m.style.top = (e.clientY - 22) + 'px';
                m.innerText = "🐒";
                document.getElementById('game-area').appendChild(m);

                monkeys.push({ x: e.clientX, y: e.clientY, range: 120 });
                money -= 50;
                placingMonkey = false;
                document.querySelectorAll('.item').forEach(i => i.classList.remove('selected'));
                updateHUD();
            }
        }

        // Função principal de criação
        function createBalloon(isBonus = false) {
            if (lives <= 0) return;
            const b = document.createElement('div');
            b.className = 'balloon b-red';
            
            // Se for bônus, eles vêm um pouco mais rápidos
            const speed = isBonus ? (8 + Math.random() * 4) : 12;
            b.style.setProperty('--speed', speed + 's');

            b.addEventListener('animationend', () => {
                if (b.parentNode) {
                    lives--;
                    updateHUD();
                    b.remove();
                    if (lives <= 0) document.getElementById('gameover').style.display = 'flex';
                }
            });

            document.getElementById('game-area').appendChild(b);
        }

        // Sistema de Dano e Multiplicação
        function popBalloon(b) {
            b.remove();
            money += 1;
            updateHUD();

            // MECÂNICA PEDIDA: 1 morto gera 3 novos
            for(let i = 0; i < 3; i++) {
                // Pequeno atraso para não nascerem todos exatamente no mesmo pixel
                setTimeout(() => createBalloon(true), i * 200);
            }
        }

        // Ataque dos macacos
        setInterval(() => {
            const allBalloons = document.querySelectorAll('.balloon');
            monkeys.forEach(m => {
                for (let b of allBalloons) {
                    const rect = b.getBoundingClientRect();
                    const dist = Math.hypot(m.x - (rect.left + 17), m.y - (rect.top + 22));

                    if (dist < m.range) {
                        popBalloon(b);
                        break; // Macaco dardo atira em um por vez
                    }
                }
            });
        }, 600);

        function updateHUD() {
            moneyDisplay.innerText = money;
            livesDisplay.innerText = lives;
        }

        // Spawn inicial contínuo
        setInterval(() => createBalloon(), 3000);
        updateHUD();
    </script>
</body>
</html>
