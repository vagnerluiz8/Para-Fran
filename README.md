# Para-Fran
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Para Fran 💕</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Dancing+Script:wght@700&family=Poppins:wght@300;400;600&display=swap');
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Poppins', sans-serif;
            background: linear-gradient(135deg, #ff9a9e 0%, #fecfef 50%, #fecfef 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            overflow-x: hidden;
            position: relative;
        }

        .floating-bg {
            position: fixed;
            width: 100%;
            height: 100%;
            top: 0;
            left: 0;
            pointer-events: none;
            z-index: 0;
        }

        .floating-item {
            position: absolute;
            font-size: 24px;
            animation: float 8s ease-in-out infinite;
            opacity: 0.6;
        }

        @keyframes float {
            0%, 100% { transform: translateY(0) rotate(0deg); }
            50% { transform: translateY(-20px) rotate(10deg); }
        }

        .container {
            background: rgba(255, 255, 255, 0.92);
            padding: 40px 30px;
            border-radius: 25px;
            box-shadow: 0 25px 80px rgba(255, 105, 180, 0.3);
            max-width: 480px;
            width: 90%;
            text-align: center;
            position: relative;
            z-index: 10;
            animation: fadeIn 1.5s ease;
            backdrop-filter: blur(10px);
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(40px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .header-emoji {
            font-size: 4em;
            margin-bottom: 10px;
            animation: bounce 2s infinite;
        }

        @keyframes bounce {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.2); }
        }

        h1 {
            font-family: 'Dancing Script', cursive;
            color: #e91e63;
            font-size: 3em;
            margin-bottom: 5px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.1);
        }

        .subtitle {
            color: #888;
            font-size: 0.9em;
            margin-bottom: 25px;
            font-style: italic;
        }

        .countdown-box {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 25px;
            border-radius: 20px;
            margin: 25px 0;
            box-shadow: 0 15px 35px rgba(102, 126, 234, 0.4);
            position: relative;
            overflow: hidden;
        }

        .countdown-box::before {
            content: '✨';
            position: absolute;
            font-size: 60px;
            opacity: 0.1;
            top: -10px;
            right: 20px;
        }

        .countdown-number {
            font-size: 3em;
            font-weight: 600;
            display: block;
            margin: 10px 0;
        }

        .message-box {
            background: #fff5f8;
            border-left: 5px solid #ff69b4;
            padding: 25px;
            border-radius: 15px;
            margin: 25px 0;
            text-align: left;
            position: relative;
        }

        .message-box::before {
            content: '"';
            font-family: 'Georgia', serif;
            font-size: 4em;
            color: #ff69b4;
            opacity: 0.3;
            position: absolute;
            top: -10px;
            left: 10px;
        }

        .message-text {
            color: #555;
            font-size: 1.05em;
            line-height: 1.9;
            position: relative;
            z-index: 1;
        }

        .highlight {
            color: #e91e63;
            font-weight: 600;
        }

        .music-note {
            background: linear-gradient(45deg, #ff6b6b, #feca57);
            color: white;
            padding: 12px 25px;
            border-radius: 50px;
            font-size: 0.9em;
            margin: 20px 0;
            display: inline-block;
            animation: pulse 2s infinite;
        }

        @keyframes pulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.05); }
        }

        .signature {
            margin-top: 30px;
            color: #764ba2;
            font-family: 'Dancing Script', cursive;
            font-size: 1.8em;
        }

        .timeline-note {
            background: #e3f2fd;
            padding: 15px;
            border-radius: 10px;
            margin: 20px 0;
            color: #1976d2;
            font-size: 0.95em;
        }

        .heart-beat {
            display: inline-block;
            animation: heartbeat 1.5s infinite;
        }

        @keyframes heartbeat {
            0%, 100% { transform: scale(1); }
            25% { transform: scale(1.1); }
            50% { transform: scale(1); }
            75% { transform: scale(1.1); }
        }
    </style>
</head>
<body>
    <div class="floating-bg" id="floatingBg"></div>
    
    <div class="container">
        <div class="header-emoji">🌸</div>
        <h1>Para Fran</h1>
        <div class="subtitle">minha pessoa favorita</div>
        
        <div class="countdown-box">
            <div>Faltam apenas</div>
            <span class="countdown-number">4</span>
            <div>dias para o seu dia especial! 🎂</div>
        </div>
        
        <div class="timeline-note">
            💡 <em>E ainda nem faz um ano que a vida ficou mais bonita...</em>
        </div>
        
        <div class="music-note">
            🎵 Tocando: Perfect - Ed Sheeran
        </div>
        
        <div class="message-box">
            <div class="message-text">
                Fran,<br><br>
                
                Se alguém me perguntasse há um ano se eu encontraria alguém que mudaria <span class="highlight">tudo</span>, eu teria duvidado.<br><br>
                
                Mas aí você apareceu. E em poucos meses, você já é a pessoa com quem eu quero compartilhar <span class="highlight">todas as histórias</span>, as boas e as ruins.<br><br>
                
                Mal posso esperar para descobrir o que vem depois. Porque com você, cada dia é um <span class="highlight">"e se"</span> que deu certo.<br><br>
                
                Obrigado por existir. Obrigado por ser minha. <span class="heart-beat">💖</span>
            </div>
        </div>
        
        <div class="signature">
            Seu,<br>
            [Seu Nome]
        </div>
    </div>

    <!-- Música automática (invisível) -->
    <iframe 
        width="0" 
        height="0" 
        src="https://www.youtube.com/embed/2Vv-BfVoq4g?autoplay=1&loop=1&playlist=2Vv-BfVoq4g" 
        frameborder="0" 
        allow="autoplay; encrypted-media">
    </iframe>
    
    <script>
        // Criar elementos flutuantes
        function createFloatingElements() {
            const container = document.getElementById('floatingBg');
            const emojis = ['🌸', '💖', '✨', '🦋', '🌺', '💕'];
            
            for (let i = 0; i < 15; i++) {
                const el = document.createElement('div');
                el.className = 'floating-item';
                el.textContent = emojis[Math.floor(Math.random() * emojis.length)];
                el.style.left = Math.random() * 100 + '%';
                el.style.top = Math.random() * 100 + '%';
                el.style.animationDelay = Math.random() * 5 + 's';
                el.style.animationDuration = (Math.random() * 3 + 6) + 's';
                container.appendChild(el);
            }
        }
        
        createFloatingElements();
    </script>
</body>
</html>
