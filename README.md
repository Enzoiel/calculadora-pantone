# calculadora-pantone<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Calculadora de Corante - Pantone</title>
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, sans-serif;
            background: linear-gradient(135deg, #ffecd2, #fcb69f);
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            margin: 0;
        }
        .container {
            background: white;
            padding: 25px;
            border-radius: 12px;
            box-shadow: 0px 5px 15px rgba(0,0,0,0.1);
            width: 350px;
            text-align: center;
        }
        h1 {
            font-size: 1.5em;
            margin-bottom: 15px;
            color: #333;
        }
        input {
            width: 80%;
            padding: 10px;
            font-size: 16px;
            border-radius: 8px;
            border: 1px solid #ccc;
            margin-bottom: 10px;
            outline: none;
            text-transform: uppercase;
        }
        button {
            padding: 10px 15px;
            font-size: 16px;
            background-color: #ff7e5f;
            color: white;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            transition: 0.3s;
        }
        button:hover {
            background-color: #eb6750;
        }
        .resultado {
            margin-top: 20px;
            padding: 15px;
            background: #f7f7f7;
            border-radius: 8px;
            box-shadow: inset 0px 0px 5px rgba(0,0,0,0.05);
        }
        .erro {
            color: red;
            font-weight: bold;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>🎨 Calculadora de Corante</h1>
        <p>Digite o código Pantone:</p>
        <input type="text" id="pantoneInput" placeholder="Ex: 123C">
        <br>
        <button onclick="calcularCorante()">Calcular</button>
        <div id="resultado" class="resultado" style="display:none;"></div>
    </div>

    <script>
        // Base de dados fictícia
        const tabelaPantone = {
            "123C": { vermelho: 10, amarelo: 5, marinho: 2 },
            "321C": { vermelho: 0, amarelo: 3, marinho: 7 },
            "485C": { vermelho: 15, amarelo: 2, marinho: 1 },
            "7541C": { vermelho: 2, amarelo: 0, marinho: 10 }
        };

        function calcularCorante() {
            const codigo = document.getElementById("pantoneInput").value.trim().toUpperCase();
            const resultadoDiv = document.getElementById("resultado");

            if (tabelaPantone[codigo]) {
                const cor = tabelaPantone[codigo];
                resultadoDiv.innerHTML = `
                    <strong>Resultado para ${codigo}</strong><br><br>
                    🔴 Vermelho: ${cor.vermelho} ml<br>
                    🟡 Amarelo: ${cor.amarelo} ml<br>
                    🔵 Marinho: ${cor.marinho} ml
                `;
                resultadoDiv.classList.remove("erro");
            } else {
                resultadoDiv.innerHTML = `Código não encontrado na base.`;
                resultadoDiv.classList.add("erro");
            }
            resultadoDiv.style.display = "block";
        }
    </script>
</body>
</html>
