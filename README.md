# Sabrina-
Sobre nós 
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Nós dois 💙</title>
    <style>
        :root {
            --bg-color: #0f172a;
            --card-bg: #1e293b;
            --accent-blue: #3b82f6;
            --text-main: #f8fafc;
            --text-secondary: #94a3b8;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: var(--bg-color);
            color: var(--text-main);
            margin: 0;
            padding: 20px;
            display: flex;
            flex-direction: column;
            align-items: center;
            min-height: 100vh;
            overflow-x: hidden;
        }

        .container {
            max-width: 600px;
            width: 100%;
            z-index: 1;
        }

        header {
            margin-bottom: 40px;
            animation: fadeIn 1.5s ease-in;
        }

        h1 {
            font-size: 2.8rem;
            margin-bottom: 10px;
            color: var(--accent-blue);
        }

        .data-inicio {
            font-style: italic;
            color: var(--text-secondary);
        }

        .card {
            background: var(--card-bg);
            padding: 25px;
            border-radius: 24px;
            margin-bottom: 20px;
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.3);
            border: 1px solid rgba(255, 255, 255, 0.05);
            transition: transform 0.3s ease;
        }

        .card:hover {
            transform: translateY(-5px);
        }

        h2 {
            font-size: 1.4rem;
            margin-top: 0;
            display: flex;
            align-items: center;
            gap: 10px;
            color: var(--accent-blue);
        }

        #contador {
            font-size: 1.2rem;
            font-weight: bold;
            letter-spacing: 0.5px;
        }

        p {
            line-height: 1.6;
            color: var(--text-main);
            margin-bottom: 0;
        }

        /* Animação de corações ao fundo */
        .hearts {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 0;
        }

        .heart {
            position: absolute;
            color: rgba(59, 130, 246, 0.2);
            animation: float 10s linear infinite;
            font-size: 20px;
        }

        @keyframes float {
            0% { transform: translateY(100vh) rotate(0deg); opacity: 1; }
            100% { transform: translateY(-10vh) rotate(360deg); opacity: 0; }
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        @media (max-width: 480px) {
            h1 { font-size: 2rem; }
            .card { padding: 20px; }
        }
    </style>
</head>
<body>

    <div class="hearts" id="heartContainer"></div>

    <div class="container">
        <header>
            <h1>💙 Nós dois 💙</h1>
            <p class="data-inicio">Desde 18 de Janeiro de 2025</p>
        </header>

        <section class="card">
            <h2>⏳ Nosso Tempo</h2>
            <p id="contador">Calculando momentos...</p>
        </section>

        <section class="card">
            <h2>✨ Nossa História</h2>
            <p>
                A gente começou de um jeito simples… mas nunca foi algo comum. 
                Mesmo com tudo que aconteceu, o sentimento nunca mudou. O tempo passou, mas o amor ficou. 
                Hoje, não é só sobre amar… é sobre fazer dar certo de um jeito diferente. 
                Com mais calma, mais respeito, mais verdade.
            </p>
        </section>

        <section class="card">
            <h2>💌 Pra Você</h2>
            <p>
                Se eu tivesse que escolher de novo… eu escolheria você. 
                Obrigada por voltar, por tentar de novo, e por fazer minha alma vibrar. 
                Eu te amo 💙
            </p>
        </section>
    </div>

    <script>
        // Configuração da data
        const dataInicio = new Date("2025-01-18T00:00:00");

        function atualizarContador() {
            const agora = new Date();
            const diff = agora - dataInicio;

            const dias = Math.floor(diff / (1000 * 60 * 60 * 24));
            const horas = Math.floor((diff / (1000 * 60 * 60)) % 24);
            const minutos = Math.floor((diff / (1000 * 60)) % 60);
            const segundos = Math.floor((diff / 1000) % 60);

            document.getElementById("contador").innerHTML = 
                `<strong>${dias}</strong> dias, <strong>${horas}</strong>h, <strong>${minutos}</strong>m e <strong>${segundos}</strong>s`;
        }

        // Criar corações flutuantes
        function createHeart() {
            const heart = document.createElement('div');
            heart.classList.add('heart');
            heart.innerHTML = '💙';
            heart.style.left = Math.random() * 100 + 'vw';
            heart.style.animationDuration = Math.random() * 5 + 5 + 's';
            heart.style.opacity = Math.random() * 0.5;
            document.getElementById('heartContainer').appendChild(heart);

            setTimeout(() => { heart.remove(); }, 10000);
        }

        setInterval(atualizarContador, 1000);
        setInterval(createHeart, 800);
        atualizarContador();
    </script>
</body>
</html>

