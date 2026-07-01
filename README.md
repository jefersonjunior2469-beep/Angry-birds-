
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Angry Birds Game</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Arial', sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            padding: 20px;
        }

        .container {
            display: flex;
            gap: 20px;
            flex-wrap: wrap;
            justify-content: center;
            align-items: flex-start;
            max-width: 1400px;
        }

        .game-section {
            background: white;
            border-radius: 15px;
            padding: 20px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
        }

        .game-container {
            position: relative;
            width: 800px;
            height: 600px;
            background: linear-gradient(to bottom, #87CEEB 0%, #E0F6FF 100%);
            border: 3px solid #333;
            border-radius: 10px;
            overflow: hidden;
            cursor: crosshair;
        }

        canvas {
            display: block;
            width: 100%;
            height: 100%;
        }

        .info-panel {
            background: white;
            border-radius: 15px;
            padding: 20px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
            min-width: 300px;
        }

        .score-display {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 20px;
            border-radius: 10px;
            margin-bottom: 20px;
            text-align: center;
        }

        .score-display h2 {
            font-size: 14px;
            margin-bottom: 10px;
            opacity: 0.9;
        }

        .score-display .score-value {
            font-size: 36px;
            font-weight: bold;
        }

        .level-info {
            background: #f0f0f0;
            padding: 15px;
            border-radius: 10px;
            margin-bottom: 20px;
            text-align: center;
        }

        .level-info p {
            margin: 8px 0;
            font-size: 14px;
        }

        .level-info strong {
            color: #667eea;
            font-size: 18px;
        }

        .buttons {
            display: flex;
            gap: 10px;
            margin-bottom: 20px;
            flex-wrap: wrap;
        }

        button {
            flex: 1;
            min-width: 120px;
            padding: 12px 20px;
            border: none;
            border-radius: 8px;
            font-size: 14px;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s ease;
            text-transform: uppercase;
        }

        .btn-primary {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
        }

        .btn-primary:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(102, 126, 234, 0.4);
        }

        .btn-secondary {
            background: #f0f0f0;
            color: #333;
            border: 2px solid #667eea;
        }

        .btn-secondary:hover {
            background: #667eea;
            color: white;
        }

        .instructions {
            background: #fff9e6;
            padding: 15px;
            border-radius: 10px;
            border-left: 4px solid #ffa500;
            margin-bottom: 20px;
            font-size: 13px;
            line-height: 1.6;
        }

        .instructions h3 {
            color: #ff6b6b;
            margin-bottom: 10px;
            font-size: 14px;
        }

        .instructions ul {
            list-style: none;
            padding: 0;
        }

        .instructions li {
            margin: 5px 0;
            padding-left: 15px;
            position: relative;
        }

        .instructions li:before {
            content: "→";
            position: absolute;
            left: 0;
            color: #ffa500;
        }

        .ranking-section {
            background: white;
            border-radius: 15px;
            padding: 20px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
            min-width: 300px;
        }

        .ranking-section h2 {
            color: #667eea;
            margin-bottom: 15px;
            text-align: center;
            font-size: 20px;
        }

        .ranking-list {
            display: flex;
            flex-direction: column;
            gap: 10px;
        }

        .ranking-item {
            background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
            padding: 12px;
            border-radius: 8px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-left: 4px solid #667eea;
            transition: all 0.3s ease;
        }

        .ranking-item:hover {
            transform: translateX(5px);
            box-shadow: 0 3px 10px rgba(0, 0, 0, 0.1);
        }

        .ranking-item.top-1 {
            background: linear-gradient(135deg, #FFD700 0%, #FFA500 100%);
            border-left-color: #FF6B00;
        }

        .ranking-item.top-2 {
            background: linear-gradient(135deg, #C0C0C0 0%, #808080 100%);
            border-left-color: #404040;
            color: white;
        }

        .ranking-item.top-3 {
            background: linear-gradient(135deg, #CD7F32 0%, #8B4513 100%);
            border-left-color: #5C2E0F;
            color: white;
        }

        .rank-position {
            font-weight: bold;
            font-size: 18px;
            margin-right: 10px;
            min-width: 30px;
        }

        .rank-info {
            flex: 1;
        }

        .rank-name {
            font-weight: bold;
            margin-bottom: 3px;
        }

        .rank-level {
            font-size: 12px;
            opacity: 0.8;
        }

        .rank-score {
            font-weight: bold;
            font-size: 16px;
        }

        .modal {
            display: none;
            position: fixed;
            z-index: 1000;
            left: 0;
            top: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0, 0, 0, 0.5);
            animation: fadeIn 0.3s ease;
        }

        .modal.show {
            display: flex;
            justify-content: center;
            align-items: center;
        }

        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }

        .modal-content {
            background: white;
            padding: 40px;
            border-radius: 15px;
            text-align: center;
            max-width: 400px;
            animation: slideIn 0.3s ease;
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
        }

        @keyframes slideIn {
            from { transform: translateY(-50px); opacity: 0; }
            to { transform: translateY(0); opacity: 1; }
        }

        .modal-content h1 {
            font-size: 32px;
            margin-bottom: 20px;
            color: #667eea;
        }

        .modal-content p {
            font-size: 18px;
            margin-bottom: 15px;
            color: #333;
        }

        .modal-content .final-score {
            font-size: 28px;
            font-weight: bold;
            color: #764ba2;
            margin-bottom: 20px;
        }

        .modal-buttons {
            display: flex;
            gap: 10px;
            justify-content: center;
            flex-wrap: wrap;
        }

        .modal-buttons button {
            flex: 1;
            min-width: 100px;
        }

        .stats-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 10px;
            margin-bottom: 20px;
        }

        .stat-item {
            background: #f0f0f0;
            padding: 12px;
            border-radius: 8px;
            text-align: center;
        }

        .stat-label {
            font-size: 12px;
            color: #666;
            margin-bottom: 5px;
        }

        .stat-value {
            font-size: 20px;
            font-weight: bold;
            color: #667eea;
        }

        .enemy-count {
            background: #ff6b6b;
            color: white;
            padding: 10px 15px;
            border-radius: 8px;
            text-align: center;
            margin-bottom: 20px;
        }

        @media (max-width: 1024px) {
            .container {
                flex-direction: column;
                align-items: center;
            }

            .game-container {
                width: 100%;
                height: 500px;
                max-width: 800px;
            }

            .info-panel,
            .ranking-section {
                width: 100%;
                max-width: 500px;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="game-section">
            <div class="game-container" id="gameContainer">
                <canvas id="gameCanvas"></canvas>
            </div>
        </div>

        <div class="info-panel">
            <div class="score-display">
                <h2>Pontuação</h2>
                <div class="score-value" id="scoreDisplay">0</div>
            </div>

            <div class="level-info">
                <p>Fase: <strong id="levelDisplay">1</strong></p>
                <p>Munição: <strong id="ammoDisplay">3</strong></p>
            </div>

            <div class="enemy-count">
                <p>Inimigos: <strong id="enemyCount">0</strong></p>
            </div>

            <div class="stats-grid">
                <div class="stat-item">
                    <div class="stat-label">Tiros</div>
                    <div class="stat-value" id="shotsDisplay">0</div>
                </div>
                <div class="stat-item">
                    <div class="stat-label">Acertos</div>
                    <div class="stat-value" id="hitsDisplay">0</div>
                </div>
            </div>

            <div class="buttons">
                <button class="btn-primary" onclick="restartGame()">🔄 Novo Jogo</button>
                <button class="btn-secondary" onclick="togglePause()">⏸ Pausa</button>
            </div>

            <div class="instructions">
                <h3>Como Jogar:</h3>
                <ul>
                    <li>Clique e arraste o pássaro para trás</li>
                    <li>Solte para lançar o projétil</li>
                    <li>Destrua todos os inimigos!</li>
                    <li>+50 pontos por inimigo destruído</li>
                    <li>Bônus por municao restante</li>
                </ul>
            </div>
        </div>

        <div class="ranking-section">
            <h2>🏆 Ranking</h2>
            <div class="ranking-list" id="rankingList">
                <!-- Ranking será preenchido aqui -->
            </div>
        </div>
    </div>

    <!-- Modal de Vitória -->
    <div class="modal" id="winModal">
        <div class="modal-content">
            <h1>🎉 Você Venceu!</h1>
            <p id="winMessage"></p>
            <div class="final-score" id="finalScore"></div>
            <div class="modal-buttons">
                <button class="btn-primary" onclick="nextLevel()">Próxima Fase →</button>
                <button class="btn-secondary" onclick="returnToGame()">Voltar</button>
            </div>
        </div>
    </div>

    <!-- Modal de Game Over -->
    <div class="modal" id="gameOverModal">
        <div class="modal-content">
            <h1>💀 Game Over!</h1>
            <p id="gameOverMessage"></p>
            <div class="final-score" id="gameOverScore"></div>
            <div class="modal-buttons">
                <button class="btn-primary" onclick="restartGame()">Jogar Novamente</button>
            </div>
        </div>
    </div>

    <!-- Modal Nome do Jogador -->
    <div class="modal show" id="playerNameModal">
        <div class="modal-content">
            <h1>🎮 Angry Birds</h1>
            <p>Digite seu nome para começar:</p>
            <input type="text" id="playerNameInput" placeholder="Seu nome aqui..." 
                   style="width: 100%; padding: 12px; border: 2px solid #667eea; border-radius: 8px; font-size: 16px; margin-bottom: 20px;">
            <button class="btn-primary" onclick="startGameWithName()" style="width: 100%;">Começar Jogo</button>
        </div>
    </div>

    <script src="game.js"></script>
</body>
</html>
