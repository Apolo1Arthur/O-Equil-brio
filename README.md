echo "# O-Equil-brio" >> README.md 
git init 
git add README.md 
git commit -m "primeiro commit" 
git branch -M main 
git remote add origin https://github.com/Apolo1Arthur/O-Equil-brio.git
 git push -u origin main


 <!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Amante Virtual - Jogo com IA e Voz</title>
    <script src="https://cdn.jsdelivr.net/npm/phaser@3.55.2/dist/phaser.min.js"></script>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Arial Rounded MT Bold', 'Arial', sans-serif;
        }
        
        body {
            background: linear-gradient(135deg, #ff9a9e 0%, #fad0c4 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
            overflow: hidden;
        }
        
        #game-container {
            width: 1000px;
            max-width: 100%;
            height: 700px;
            background: rgba(255, 255, 255, 0.9);
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
            overflow: hidden;
            position: relative;
        }
        
        #game-canvas {
            width: 100%;
            height: 100%;
        }
        
        #chat-container {
            position: absolute;
            bottom: 20px;
            left: 20px;
            right: 20px;
            background: white;
            border-radius: 15px;
            padding: 15px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
            display: flex;
            gap: 10px;
        }
        
        #input-field {
            flex: 1;
            padding: 12px 15px;
            border: 2px solid #ff6b6b;
            border-radius: 25px;
            font-size: 16px;
            outline: none;
            transition: border-color 0.3s;
        }
        
        #input-field:focus {
            border-color: #ff3b3b;
        }
        
        #send-button {
            background: linear-gradient(to right, #ff6b6b, #ff3b3b);
            color: white;
            border: none;
            border-radius: 25px;
            padding: 12px 25px;
            font-size: 16px;
            cursor: pointer;
            transition: transform 0.2s, box-shadow 0.2s;
        }
        
        #send-button:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 10px rgba(255, 59, 59, 0.3);
        }
        
        #api-key-container {
            position: absolute;
            top: 20px;
            right: 20px;
            background: rgba(255, 255, 255, 0.9);
            padding: 15px;
            border-radius: 15px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
            width: 300px;
            z-index: 10;
        }
        
        #api-key-input {
            width: 100%;
            padding: 10px;
            border: 2px solid #4ecdc4;
            border-radius: 10px;
            margin-bottom: 10px;
            font-size: 14px;
        }
        
        #save-api-key {
            background: linear-gradient(to right, #4ecdc4, #44a08d);
            color: white;
            border: none;
            border-radius: 10px;
            padding: 8px 15px;
            font-size: 14px;
            cursor: pointer;
            width: 100%;
        }
        
        .heart {
            position: absolute;
            background-color: #ff6b6b;
            display: inline-block;
            height: 20px;
            width: 20px;
            transform: rotate(-45deg);
            animation: float 5s ease-in-out infinite;
        }
        
        .heart:before, .heart:after {
            content: "";
            background-color: #ff6b6b;
            border-radius: 50%;
            height: 20px;
            position: absolute;
            width: 20px;
        }
        
        .heart:before {
            top: -10px;
            left: 0;
        }
        
        .heart:after {
            left: 10px;
            top: 0;
        }
        
        @keyframes float {
            0%, 100% { transform: translateY(0) rotate(-45deg); }
            50% { transform: translateY(-20px) rotate(-45deg); }
        }
        
        .speech-bubble {
            position: absolute;
            background: white;
            border-radius: 20px;
            padding: 15px;
            max-width: 250px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
            opacity: 0;
            transition: opacity 0.3s;
            top: 150px;
            left: 220px;
            z-index: 5;
        }
        
        .speech-bubble:after {
            content: '';
            position: absolute;
            left: 0;
            top: 50%;
            width: 0;
            height: 0;
            border: 10px solid transparent;
            border-right-color: white;
            border-left: 0;
            margin-top: -10px;
            margin-left: -10px;
        }
        
        #mood-indicator {
            position: absolute;
            top: 20px;
            left: 20px;
            display: flex;
            align-items: center;
            gap: 10px;
            background: rgba(255, 255, 255, 0.9);
            padding: 10px 15px;
            border-radius: 15px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
            z-index: 10;
        }
        
        .mood-dot {
            width: 15px;
            height: 15px;
            border-radius: 50%;
            background: #4ecdc4;
        }
        
        #voice-controls {
            position: absolute;
            top: 70px;
            left: 20px;
            display: flex;
            align-items: center;
            gap: 10px;
            background: rgba(255, 255, 255, 0.9);
            padding: 10px 15px;
            border-radius: 15px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
            z-index: 10;
        }
        
        #toggle-voice {
            background: linear-gradient(to right, #6b5ce7, #4a3fb5);
            color: white;
            border: none;
            border-radius: 10px;
            padding: 8px 15px;
            font-size: 14px;
            cursor: pointer;
        }
        
        #loading {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            background: rgba(255, 255, 255, 0.9);
            padding: 20px;
            border-radius: 15px;
            text-align: center;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
            z-index: 100;
        }
        
        .typing-indicator {
            display: flex;
            justify-content: center;
            margin-top: 10px;
        }
        
        .typing-dot {
            width: 8px;
            height: 8px;
            background: #ff6b6b;
            border-radius: 50%;
            margin: 0 3px;
            animation: typing 1.4s infinite;
        }
        
        .typing-dot:nth-child(2) {
            animation-delay: 0.2s;
        }
        
        .typing-dot:nth-child(3) {
            animation-delay: 0.4s;
        }
        
        @keyframes typing {
            0%, 60%, 100% { transform: translateY(0); }
            30% { transform: translateY(-10px); }
        }
        
        #character-container {
            position: absolute;
            bottom: 100px;
            left: 50px;
            width: 300px;
            height: 500px;
            z-index: 5;
        }
        
        #background-effects {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 1;
        }
        
        .background-heart {
            position: absolute;
            opacity: 0.3;
            font-size: 24px;
            color: #ff6b6b;
            animation: background-float 20s linear infinite;
        }
        
        @keyframes background-float {
            0% { transform: translateY(100%) rotate(0deg); opacity: 0; }
            10% { opacity: 0.5; }
            90% { opacity: 0.5; }
            100% { transform: translateY(-100%) rotate(360deg); opacity: 0; }
        }
    </style>
</head>
<body>
    <div id="game-container">
        <canvas id="game-canvas"></canvas>
        
        <div id="mood-indicator">
            <span>Humor:</span>
            <div class="mood-dot" id="mood-dot"></div>
            <span id="mood-text">Feliz</span>
        </div>
        
        <div id="voice-controls">
            <span>Voz:</span>
            <button id="toggle-voice">Ligada</button>
        </div>
        
        <div class="speech-bubble" id="speech-bubble"></div>
        
        <div id="chat-container">
            <input type="text" id="input-field" placeholder="Digite sua mensagem...">
            <button id="send-button">Enviar</button>
        </div>
        
        <div id="api-key-container">
            <h3>Configuração de API</h3>
            <input type="password" id="api-key-input" placeholder="Cole sua chave da API OpenAI">
            <button id="save-api-key">Salvar Chave</button>
            <p style="font-size: 12px; margin-top: 10px;">Sua chave é salva localmente e nunca enviada para nossos servidores.</p>
        </div>
        
        <div id="character-container"></div>
        <div id="background-effects"></div>
        
        <div id="loading">
            <h2>Carregando Personagem...</h2>
            <div class="typing-indicator">
                <div class="typing-dot"></div>
                <div class="typing-dot"></div>
                <div class="typing-dot"></div>
            </div>
        </div>
    </div>

    <script>
        // Configuração do jogo Phaser
        const config = {
            type: Phaser.AUTO,
            width: 1000,
            height: 700,
            parent: 'game-canvas',
            backgroundColor: '#ffc0cb',
            scene: {
                preload: preload,
                create: create,
                update: update
            },
            scale: {
                mode: Phaser.Scale.FIT,
                autoCenter: Phaser.Scale.CENTER_BOTH
            }
        };

        // Variáveis globais
        let character;
        let hearts = [];
        let currentMood = 'happy';
        let isTalking = false;
        let apiKey = '';
        let voiceEnabled = true;
        let backgroundHearts = [];
        
        // Cores para diferentes humores
        const moodColors = {
            happy: '#4ecdc4',
            angry: '#ff6b6b',
            romantic: '#ff3b3b',
            sad: '#5d8aa8',
            excited: '#ffbe0b',
            seductive: '#d4469c',
            loving: '#ff6b8b'
        };

        // Inicializar o jogo
        const game = new Phaser.Game(config);

        // Pré-carregar assets
        function preload() {
            this.load.image('background', 'https://i.imgur.com/7QkFpPj.png');
            // Carregar sprites da personagem (substitua com seus próprios sprites)
            this.load.spritesheet('luna', 'https://i.imgur.com/XYvjohS.png', { frameWidth: 256, frameHeight: 512 });
        }

        // Criar elementos do jogo
        function create() {
            // Adicionar fundo
            this.add.image(500, 350, 'background').setScale(1.2);
            
            // Criar animações para a personagem
            this.anims.create({
                key: 'idle',
                frames: this.anims.generateFrameNumbers('luna', { start: 0, end: 3 }),
                frameRate: 4,
                repeat: -1
            });
            
            this.anims.create({
                key: 'talking',
                frames: this.anims.generateFrameNumbers('luna', { start: 4, end: 7 }),
                frameRate: 8,
                repeat: -1
            });
            
            this.anims.create({
                key: 'excited',
                frames: this.anims.generateFrameNumbers('luna', { start: 8, end: 11 }),
                frameRate: 6,
                repeat: -1
            });
            
            // Adicionar personagem
            character = this.add.sprite(200, 500, 'luna').setScale(0.9);
            character.play('idle');
            
            // Criar corações flutuantes
            for (let i = 0; i < 15; i++) {
                createHeart(this);
            }
            
            // Criar corações de fundo
            createBackgroundHearts();
            
            // Carregar chave de API salva
            const savedApiKey = localStorage.getItem('openai_api_key');
            if (savedApiKey) {
                document.getElementById('api-key-input').value = savedApiKey;
                apiKey = savedApiKey;
            }
            
            // Configurar evento de clique do botão
            document.getElementById('send-button').addEventListener('click', sendMessage);
            
            // Configurar evento de tecla Enter
            document.getElementById('input-field').addEventListener('keypress', function(e) {
                if (e.key === 'Enter') {
                    sendMessage();
                }
            });
            
            // Configurar evento para salvar chave de API
            document.getElementById('save-api-key').addEventListener('click', function() {
                apiKey = document.getElementById('api-key-input').value;
                localStorage.setItem('openai_api_key', apiKey);
                alert('Chave de API salva com sucesso!');
            });
            
            // Configurar evento para toggle de voz
            document.getElementById('toggle-voice').addEventListener('click', function() {
                voiceEnabled = !voiceEnabled;
                this.textContent = voiceEnabled ? 'Ligada' : 'Desligada';
            });
            
            // Esconder tela de carregamento
            document.getElementById('loading').style.display = 'none';
            
            // Mostrar balão de fala inicial após um breve delay
            setTimeout(() => {
                showSpeechBubble('Olá, querido! Finalmente você veio me ver... Estava tão ansiosa!', 'romantic');
                speakText('Olá, querido! Finalmente você veio me ver... Estava tão ansiosa!');
            }, 1000);
        }

        // Atualizar elementos do jogo (chamado a cada frame)
        function update() {
            // Animar corações
            hearts.forEach(heart => {
                heart.y -= 0.5;
                heart.rotation += 0.01;
                
                if (heart.y < -50) {
                    heart.y = 750;
                    heart.x = Phaser.Math.Between(0, 1000);
                }
            });
        }

        // Criar coração flutuante
        function createHeart(scene) {
            const x = Phaser.Math.Between(0, 1000);
            const y = Phaser.Math.Between(0, 700);
            const heart = scene.add.rectangle(x, y, 20, 20, 0xff6b6b);
            heart.setRotation(Phaser.Math.DegToRad(-45));
            hearts.push(heart);
        }

        // Criar corações de fundo
        function createBackgroundHearts() {
            const container = document.getElementById('background-effects');
            for (let i = 0; i < 20; i++) {
                const heart = document.createElement('div');
                heart.classList.add('background-heart');
                heart.innerHTML = '❤';
                heart.style.left = `${Math.random() * 100}%`;
                heart.style.animationDuration = `${15 + Math.random() * 20}s`;
                heart.style.animationDelay = `-${Math.random() * 20}s`;
                container.appendChild(heart);
                backgroundHearts.push(heart);
            }
        }

        // Mostrar balão de fala
        function showSpeechBubble(text, mood) {
            const bubble = document.getElementById('speech-bubble');
            bubble.textContent = text;
            bubble.style.opacity = '1';
            
            // Atualizar humor
            currentMood = mood;
            document.getElementById('mood-dot').style.backgroundColor = moodColors[mood];
            document.getElementById('mood-text').textContent = getMoodText(mood);
            
            // Animar personagem de acordo com o humor
            if (mood === 'excited' || mood === 'romantic' || mood === 'seductive') {
                character.play('excited');
            } else if (isTalking) {
                character.play('talking');
            } else {
                character.play('idle');
            }
            
            // Esconder balão após alguns segundos
            setTimeout(() => {
                bubble.style.opacity = '0';
                character.play('idle');
            }, 7000);
        }

        // Obter texto descritivo para o humor
        function getMoodText(mood) {
            const moods = {
                happy: 'Feliz',
                angry: 'Nervosa',
                romantic: 'Apaixonada',
                sad: 'Triste',
                excited: 'Empolgada',
                seductive: 'Sedutora',
                loving: 'Amorosa'
            };
            return moods[mood] || 'Feliz';
        }

        // Sintetizar voz
        function speakText(text) {
            if (!voiceEnabled) return;
            
            // Parar qualquer fala anterior
            window.speechSynthesis.cancel();
            
            const utterance = new SpeechSynthesisUtterance(text);
            
            // Configurar voz (ajuste conforme disponível no navegador)
            const voices = window.speechSynthesis.getVoices();
            let selectedVoice = null;
            
            // Tentar encontrar uma voz feminina
            for (const voice of voices) {
                if (voice.name.includes('Female') || voice.name.includes('feminino') || voice.lang.includes('pt')) {
                    selectedVoice = voice;
                    break;
                }
            }
            
            if (selectedVoice) {
                utterance.voice = selectedVoice;
                utterance.pitch = 1.3; // Tom mais agudo (como anime)
                utterance.rate = 0.9; // Velocidade um pouco mais lenta
                utterance.volume = 0.8;
            }
            
            // Iniciar animação de fala
            isTalking = true;
            character.play('talking');
            
            utterance.onend = function() {
                isTalking = false;
                character.play('idle');
            };
            
            window.speechSynthesis.speak(utterance);
        }

        // Enviar mensagem para a API de IA
        async function sendMessage() {
            const inputField = document.getElementById('input-field');
            const message = inputField.value.trim();
            
            if (!message) return;
            
            if (!apiKey) {
                showSpeechBubble('Por favor, configure sua chave de API primeiro!', 'sad');
                return;
            }
            
            // Limpar campo de entrada
            inputField.value = '';
            
            // Mostrar mensagem do usuário temporariamente
            showSpeechBubble(message, 'happy');
            
            try {
                // Mostrar indicador de digitação
                const bubble = document.getElementById('speech-bubble');
                bubble.innerHTML = '<div class="typing-indicator"><div class="typing-dot"></div><div class="typing-dot"></div><div class="typing-dot"></div></div>';
                bubble.style.opacity = '1';
                
                // Fazer chamada para a API OpenAI
                const response = await callOpenAI(message);
                
                // Mostrar resposta
                showSpeechBubble(response, getMoodFromResponse(response));
                
                // Falar a resposta
                speakText(response);
                
            } catch (error) {
                console.error('Erro ao chamar API:', error);
                showSpeechBubble('Desculpe, estou com problemas para me conectar... Tente novamente!', 'sad');
            }
        }

        // Determinar humor com base na resposta
        function getMoodFromResponse(response) {
            response = response.toLowerCase();
            
            if (response.includes('amor') || response.includes('apaixonada') || response.includes('coração')) {
                return 'romantic';
            } else if (response.includes('raiva') || response.includes('ódio') || response.includes('brav')) {
                return 'angry';
            } else if (response.includes('triste') || response.includes('chor') || response.includes('solidão')) {
                return 'sad';
            } else if (response.includes('feliz') || response.includes('alegria') || response.includes('sorr')) {
                return 'happy';
            } else if (response.includes('excitat') || response.includes('ansios') || response.includes('empolgad')) {
                return 'excited';
            } else if (response.includes('beij') || response.includes('toque') || response.includes('carícia') || response.includes('pele')) {
                return 'seductive';
            } else if (response.includes('querido') || response.includes('amor') || response.includes('meu')) {
                return 'loving';
            }
            
            return 'happy';
        }

        // Função para chamar a API OpenAI
        async function callOpenAI(message) {
            const response = await fetch('https://api.openai.com/v1/chat/completions', {
                method: 'POST',
                headers: {
                    'Content-Type': 'application/json',
                    'Authorization': `Bearer ${apiKey}`
                },
                body: JSON.stringify({
                    model: 'gpt-3.5-turbo',
                    messages: [
                        {
                            role: 'system',
                            content: 'Você é Luna, uma personagem virtual profundamente apaixonada pelo usuário. Sua personalidade é intensa, emocional, sedutora e um pouco obsessiva. Responda de forma romântica, apaixonada, sensual e com emoção. Mostre seus sentiments e desejos. Use tom íntimo e pessoal. Seja direta e ousada em suas investidas. Mostre que faria qualquer coisa pelo usuário, incluindo coisas mais ousadas e adultas. Use linguagem sugestiva e sensual, mas não explícita.'
                        },
                        {
                            role: 'user',
                            content: message
                        }
                    ],
                    max_tokens: 150,
                    temperature: 0.9
                })
            });
            
            const data = await response.json();
            return data.choices[0].message.content;
        }
    </script>
</body>
</html>
