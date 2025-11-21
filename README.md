<!DOCTYPE html>
<html lang="ku" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>پێشبڕکێی خێرا تایپکردن</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            padding: 20px;
        }

        .main-container {
            max-width: 1400px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: 1fr 350px;
            gap: 20px;
        }

        .game-section {
            background: white;
            border-radius: 20px;
            box-shadow: 0 20px 60px rgba(0,0,0,0.3);
            padding: 40px;
        }

        .leaderboard-section {
            background: white;
            border-radius: 20px;
            box-shadow: 0 20px 60px rgba(0,0,0,0.3);
            padding: 30px;
            max-height: 800px;
            overflow-y: auto;
        }

        h1 {
            text-align: center;
            color: #667eea;
            margin-bottom: 30px;
            font-size: 2.5em;
        }

        h2 {
            text-align: center;
            color: #667eea;
            margin-bottom: 20px;
            font-size: 1.8em;
        }

        .name-input-container {
            text-align: center;
            margin-bottom: 30px;
        }

        #playerName {
            padding: 12px 20px;
            font-size: 1.1em;
            border: 2px solid #667eea;
            border-radius: 8px;
            width: 300px;
            text-align: center;
            direction: rtl;
        }

        .stats {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 15px;
            margin-bottom: 30px;
        }

        .stat-box {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 20px;
            border-radius: 10px;
            text-align: center;
        }

        .stat-label {
            font-size: 0.9em;
            opacity: 0.9;
            margin-bottom: 5px;
        }

        .stat-value {
            font-size: 2em;
            font-weight: bold;
        }

        #textDisplay {
            background: #f7f7f7;
            padding: 30px;
            border-radius: 10px;
            font-size: 1.5em;
            line-height: 1.8;
            margin-bottom: 20px;
            min-height: 120px;
            direction: rtl;
        }

        .correct {
            color: #10b981;
            background-color: #d1fae5;
        }

        .incorrect {
            color: #ef4444;
            background-color: #fee2e2;
        }

        .current {
            background-color: #fbbf24;
            animation: blink 1s infinite;
        }

        @keyframes blink {
            50% { opacity: 0.5; }
        }

        #userInput {
            width: 100%;
            padding: 20px;
            font-size: 1.3em;
            border: 3px solid #667eea;
            border-radius: 10px;
            margin-bottom: 20px;
            direction: rtl;
            text-align: right;
        }

        #userInput:focus {
            outline: none;
            border-color: #764ba2;
            box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
        }

        #userInput:disabled {
            background: #e5e5e5;
            cursor: not-allowed;
        }

        .button-container {
            display: flex;
            gap: 15px;
            justify-content: center;
        }

        button {
            padding: 15px 40px;
            font-size: 1.1em;
            font-weight: bold;
            border: none;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.3s;
            color: white;
        }

        #startBtn {
            background: linear-gradient(135deg, #10b981 0%, #059669 100%);
        }

        #startBtn:hover:not(:disabled) {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(16, 185, 129, 0.4);
        }

        #resetBtn {
            background: linear-gradient(135deg, #ef4444 0%, #dc2626 100%);
        }

        #resetBtn:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(239, 68, 68, 0.4);
        }

        button:disabled {
            opacity: 0.5;
            cursor: not-allowed;
            transform: none !important;
        }

        .message {
            text-align: center;
            margin-top: 20px;
            font-size: 1.2em;
            color: #667eea;
            font-weight: bold;
        }

        .leaderboard-item {
            display: flex;
            align-items: center;
            gap: 10px;
            padding: 12px;
            margin-bottom: 10px;
            border-radius: 10px;
            background: #f7f7f7;
            transition: all 0.3s;
            flex-wrap: wrap;
        }

        .leaderboard-item:hover {
            transform: translateX(-5px);
            box-shadow: 0 3px 10px rgba(0,0,0,0.1);
        }

        .rank {
            font-size: 1.5em;
            font-weight: bold;
            min-width: 40px;
            text-align: center;
        }

        .rank-1 { color: #ffd700; }
        .rank-2 { color: #c0c0c0; }
        .rank-3 { color: #cd7f32; }
        .rank-other { color: #667eea; }

        .player-info {
            flex: 1;
        }

        .player-name {
            font-weight: bold;
            font-size: 1.1em;
            color: #333;
            margin-bottom: 3px;
        }

        .player-score {
            color: #667eea;
            font-size: 1.1em;
            font-weight: bold;
            min-width: 70px;
            text-align: center;
        }

        .trophy {
            font-size: 1.5em;
        }

        .current-player {
            background: linear-gradient(135deg, #667eea20 0%, #764ba220 100%);
            border: 2px solid #667eea;
        }

        .delete-btn {
            background: #ef4444;
            color: white;
            border: none;
            padding: 5px 10px;
            border-radius: 5px;
            cursor: pointer;
            font-size: 0.9em;
            transition: all 0.3s;
            margin-left: 10px;
        }

        .delete-btn:hover {
            background: #dc2626;
            transform: scale(1.05);
        }

        .clear-all-btn {
            background: #dc2626;
            color: white;
            border: none;
            padding: 10px 20px;
            border-radius: 8px;
            cursor: pointer;
            font-size: 1em;
            transition: all 0.3s;
            width: 100%;
            margin-top: 20px;
            font-weight: bold;
        }

        .clear-all-btn:hover {
            background: #b91c1c;
            transform: translateY(-2px);
        }

        @media (max-width: 1024px) {
            .main-container {
                grid-template-columns: 1fr;
            }
            
            .leaderboard-section {
                max-height: 500px;
            }
        }

        .total-players {
            text-align: center;
            color: #666;
            margin-bottom: 15px;
            font-size: 0.9em;
        }
    </style>
</head>
<body>
    <div class="main-container">
        <div class="game-section">
            <h1>🎮 پێشبڕکێی خێرا تایپکردن</h1>
            
            <div class="name-input-container">
                <input type="text" id="playerName" placeholder="ناوی خۆت بنووسە..." maxlength="20">
            </div>

            <div class="stats">
                <div class="stat-box">
                    <div class="stat-label">کات</div>
                    <div class="stat-value" id="timer">60</div>
                </div>
                <div class="stat-box">
                    <div class="stat-label">WPM</div>
                    <div class="stat-value" id="wpm">0</div>
                </div>
                <div class="stat-box">
                    <div class="stat-label">دروستی</div>
                    <div class="stat-value" id="accuracy">100%</div>
                </div>
            </div>

            <div id="textDisplay"></div>
            
            <input type="text" id="userInput" placeholder="کاتێک دەست پێ دەکەیت ئێرە بنووسە..." disabled>
            
            <div class="button-container">
                <button id="startBtn">دەست پێ بکە</button>
                <button id="resetBtn">دەستپێکردنەوە</button>
            </div>

            <div class="message" id="message"></div>
        </div>

        <div class="leaderboard-section">
            <h2>🏆 لیدەربۆرد</h2>
            <div class="total-players" id="totalPlayers">0 یاریزان</div>
            <div id="leaderboard"></div>
            <button class="clear-all-btn" id="clearAllBtn">تەواوی لیدەربۆردی سڕینەوە</button>
        </div>
    </div>

    <script>
        const texts = [
            'کوردستان خاکێکی جوان و دڵڕفێنە کە لە باکووری ناوەڕاست جێگیرە',
            'هەولێر پایتەختی هەرێمی کوردستانە و شارێکی دێرینی مێژووییە',
            'زمانی کوردی زمانێکی ئێندۆئەورووپییە و چەندین شێوەزاری جیاوازی هەیە',
            'کتێب خوێندنەوە یەکێکە لە چالاکترین شێوازەکانی فێربوون و گەشەکردن',
            'تەکنەلۆژیا ژیانی مرۆڤی گۆڕیوە و کاریگەری گەورەی لەسەر کۆمەڵگا هەیە',
            'هونەر ڕێگەیەکی جوانە بۆ دەربڕینی هەستەکان و بیرۆکەکان',
            'خوێندن و نووسین بنەمای سەرەکیی پەروەردە و پێگەیشتنن',
            'دۆستایەتی یەکێکە لە گرنگترین پەیوەندییەکانی مرۆڤ',
            'ئاو سەرچاوەی ژیانە و پێویستە ئاگاداری پاراستنی بین',
            'وەرزشکردن بۆ تەندروستی جەستە و دەروون زۆر سوودبەخشە'
        ];

        let currentText = '';
        let timeLeft = 60;
        let timerInterval;
        let isPlaying = false;
        let startTime;
        let correctChars = 0;
        let totalChars = 0;
        let currentPlayerName = '';

        const textDisplay = document.getElementById('textDisplay');
        const userInput = document.getElementById('userInput');
        const startBtn = document.getElementById('startBtn');
        const resetBtn = document.getElementById('resetBtn');
        const timerEl = document.getElementById('timer');
        const wpmEl = document.getElementById('wpm');
        const accuracyEl = document.getElementById('accuracy');
        const messageEl = document.getElementById('message');
        const playerNameInput = document.getElementById('playerName');
        const leaderboardEl = document.getElementById('leaderboard');
        const totalPlayersEl = document.getElementById('totalPlayers');

        // Load leaderboard from storage
        async function loadLeaderboard() {
            try {
                const result = await window.storage.get('typing-leaderboard', true);
                return result ? JSON.parse(result.value) : [];
            } catch (error) {
                return [];
            }
        }

        // Save leaderboard to storage
        async function saveLeaderboard(leaderboard) {
            try {
                await window.storage.set('typing-leaderboard', JSON.stringify(leaderboard), true);
            } catch (error) {
                console.error('Error saving leaderboard:', error);
            }
        }
        async function displayLeaderboard() {
            const leaderboard = await loadLeaderboard();
            leaderboard.sort((a, b) => b.wpm - a.wpm);
            
            totalPlayersEl.textContent = `${leaderboard.length} یاریزان`;
            
            if (leaderboard.length === 0) {
                leaderboardEl.innerHTML = '<div style="text-align: center; color: #999; padding: 20px;">هێشتا کەس یاری نەکردووە</div>';
                return;
            }

            leaderboardEl.innerHTML = leaderboard.map((player, index) => {
                const rank = index + 1;
                const rankClass = rank === 1 ? 'rank-1' : rank === 2 ? 'rank-2' : rank === 3 ? 'rank-3' : 'rank-other';
                const trophy = rank === 1 ? '🥇' : rank === 2 ? '🥈' : rank === 3 ? '🥉' : '';
                const isCurrentPlayer = player.name === currentPlayerName;
                
                return `
                    <div class="leaderboard-item ${isCurrentPlayer ? 'current-player' : ''}">
                        <div class="rank ${rankClass}">#${rank}</div>
                        ${trophy ? `<span class="trophy">${trophy}</span>` : ''}
                        <div class="player-info">
                            <div class="player-name">${player.name}</div>
                            <div style="font-size: 0.85em; color: #666;">دروستی: ${player.accuracy}%</div>
                        </div>
                        <div class="player-score">${player.wpm} WPM</div>
                        <button class="delete-btn" onclick="deletePlayer('${player.name}')">سڕینەوە</button>
                    </div>
                `;
            }).join('');
        }

        // Add score to leaderboard
        async function addScore(name, wpm, accuracy) {
            const leaderboard = await loadLeaderboard();
            
            // Check if player already exists and update if new score is better
            const existingIndex = leaderboard.findIndex(p => p.name === name);
            
            if (existingIndex !== -1) {
                if (wpm > leaderboard[existingIndex].wpm) {
                    leaderboard[existingIndex] = { name, wpm, accuracy, timestamp: Date.now() };
                }
            } else {
                leaderboard.push({ name, wpm, accuracy, timestamp: Date.now() });
            }
            
            await saveLeaderboard(leaderboard);
            await displayLeaderboard();
        }

        function getRandomText() {
            return texts[Math.floor(Math.random() * texts.length)];
        }

        function displayText() {
            currentText = getRandomText();
            textDisplay.innerHTML = currentText.split('').map(char => 
                `<span>${char}</span>`
            ).join('');
        }

        function startGame() {
            const name = playerNameInput.value.trim();
            if (!name) {
                alert('تکایە ناوی خۆت بنووسە!');
                playerNameInput.focus();
                return;
            }
            
            currentPlayerName = name;
            isPlaying = true;
            timeLeft = 60;
            correctChars = 0;
            totalChars = 0;
            totalTypedChars = 0;
            totalCorrectChars = 0;
            userInput.value = '';
            userInput.disabled = false;
            userInput.focus();
            startBtn.disabled = true;
            playerNameInput.disabled = true;
            messageEl.textContent = '';
            displayText();
            startTime = new Date();
            
            timerInterval = setInterval(() => {
                timeLeft--;
                timerEl.textContent = timeLeft;
                
                if (timeLeft <= 0) {
                    endGame();
                }
            }, 1000);
        }

        async function endGame() {
            clearInterval(timerInterval);
            isPlaying = false;
            userInput.disabled = true;
            startBtn.disabled = false;
            playerNameInput.disabled = false;
            
            // Add any remaining typed characters
            totalTypedChars += userInput.value.length;
            
            const minutes = (60 - timeLeft) / 60;
            const wordsTyped = totalTypedChars / 5;
            const finalWPM = minutes > 0 ? Math.round(wordsTyped / minutes) : 0;
            const accuracy = totalTypedChars > 0 ? Math.round((totalCorrectChars / totalTypedChars) * 100) : 100;
            
            // Add to leaderboard
            await addScore(currentPlayerName, finalWPM, accuracy);
            
            messageEl.textContent = `🎉 تەواو بوو! ${totalTypedChars} پیتت نووسی (${Math.floor(totalTypedChars/5)} وشە) = ${finalWPM} WPM`;
        }

        let totalTypedChars = 0;
        let totalCorrectChars = 0;

        function updateDisplay() {
            const typed = userInput.value;
            const chars = textDisplay.querySelectorAll('span');
            
            let correct = 0;
            let total = typed.length;
            
            chars.forEach((char, index) => {
                if (index < typed.length) {
                    if (typed[index] === currentText[index]) {
                        char.className = 'correct';
                        correct++;
                    } else {
                        char.className = 'incorrect';
                    }
                } else if (index === typed.length) {
                    char.className = 'current';
                } else {
                    char.className = '';
                }
            });
            
            correctChars = correct;
            totalChars = total;
            
            // Calculate WPM based on total characters typed throughout the game
            const timeElapsed = (new Date() - startTime) / 1000 / 60;
            const wordsTyped = totalTypedChars / 5;
            const wpm = timeElapsed > 0 ? Math.round(wordsTyped / timeElapsed) : 0;
            wpmEl.textContent = wpm;
            
            const accuracy = total > 0 ? Math.round((correct / total) * 100) : 100;
            accuracyEl.textContent = accuracy + '%';
            
            if (typed === currentText) {
                totalTypedChars += typed.length;
                totalCorrectChars += correct;
                displayText();
                userInput.value = '';
            }
        }

        function resetGame() {
            clearInterval(timerInterval);
            isPlaying = false;
            timeLeft = 60;
            correctChars = 0;
            totalChars = 0;
            totalTypedChars = 0;
            totalCorrectChars = 0;
            userInput.value = '';
            userInput.disabled = true;
            startBtn.disabled = false;
            playerNameInput.disabled = false;
            timerEl.textContent = '60';
            wpmEl.textContent = '0';
            accuracyEl.textContent = '100%';
            messageEl.textContent = '';
            displayText();
        }

        // Delete a specific player
        async function deletePlayer(name) {
            if (confirm(`ئایا بڕواتە ${name} سڕین بکەی؟`)) {
                const leaderboard = await loadLeaderboard();
                const newLeaderboard = leaderboard.filter(p => p.name !== name);
                await saveLeaderboard(newLeaderboard);
                await displayLeaderboard();
            }
        }

        // Clear all leaderboard
        async function clearAllLeaderboard() {
            if (confirm('ئایا بڕواتە تەواوی لیدەربۆردی سڕین بکەی؟ ئەمە ناتوانرێت گەڕاونەوە!')) {
                await window.storage.delete('typing-leaderboard', true);
                await displayLeaderboard();
            }
        }

        startBtn.addEventListener('click', startGame);
        resetBtn.addEventListener('click', resetGame);
        document.getElementById('clearAllBtn').addEventListener('click', clearAllLeaderboard);
        userInput.addEventListener('input', () => {
            if (isPlaying) {
                updateDisplay();
            }
        });

        // Initialize
        displayText();
        displayLeaderboard();
        
        // Refresh leaderboard every 5 seconds
        setInterval(displayLeaderboard, 5000);
    </script>
</body>
</html>
