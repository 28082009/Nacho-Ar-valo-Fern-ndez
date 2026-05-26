<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Diseñador de Salas con IA</title>
    <style>
        :root {
            --primary: #4f46e5;
            --primary-hover: #4338ca;
            --bg: #f8fafc;
            --card-bg: #ffffff;
            --text: #1e293b;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: var(--bg);
            color: var(--text);
            margin: 0;
            padding: 20px;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
        }

        .container {
            background-color: var(--card-bg);
            padding: 30px;
            border-radius: 16px;
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.05);
            width: 100%;
            max-width: 600px;
            text-align: center;
        }

        h1 {
            margin-bottom: 10px;
            font-size: 24px;
            color: #0f172a;
        }

        p {
            color: #64748b;
            margin-bottom: 25px;
            font-size: 14px;
        }

        textarea {
            width: 100%;
            height: 120px;
            padding: 12px;
            border: 1px solid #cbd5e1;
            border-radius: 8px;
            resize: none;
            font-size: 16px;
            box-sizing: border-box;
            margin-bottom: 20px;
            outline: none;
            transition: border-color 0.2s;
        }

        textarea:focus {
            border-color: var(--primary);
        }

        button {
            width: 100%;
            background-color: var(--primary);
            color: white;
            border: none;
            padding: 14px;
            border-radius: 8px;
            font-size: 16px;
            font-weight: bold;
            cursor: pointer;
            transition: background-color 0.2s;
        }

        button:hover {
            background-color: var(--primary-hover);
        }

        button:disabled {
            background-color: #94a3b8;
            cursor: not-allowed;
        }

        .result-container {
            margin-top: 30px;
            display: none;
        }

        .result-container img {
            width: 100%;
            border-radius: 12px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.1);
        }

        .loader {
            display: none;
            margin: 20px auto;
            border: 4px solid #f3f3f3;
            border-top: 4px solid var(--primary);
            border-radius: 50%;
            width: 30px;
            height: 30px;
            animation: spin 1s linear infinite;
        }

        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }
    </style>
</head>
<body>

    <div class="container">
        <h1>Diseña la Sala de tus Sueños</h1>
        <p>Describe cómo quieres que sea tu sala (colores, muebles, estilo, iluminación) y la IA la creará por ti.</p>
        
        <textarea id="description" placeholder="Ejemplo: Una sala moderna de estilo nórdico, con un sofá gris claro, plantas de interior, una ventana grande con luz natural y suelo de madera clara..."></textarea>
        
        <button id="generate-btn" onclick="generateRoom()">Generar Diseño</button>

        <div class="loader" id="loader"></div>

        <div class="result-container" id="result-container">
            <h3>Tu sala diseñada por IA:</h3>
            <img id="output-image" src="" alt="Diseño de sala generado por IA">
        </div>
    </div>

    <script>
        // REEMPLAZA ESTO CON TU API KEY (Nota: Para producción, se recomienda usar un backend para no exponer la clave)
        const API_KEY = "TU_OPENAI_API_KEY_AQUI"; 

        async function generateRoom() {
            const description = document.getElementById('description').value.trim();
            const btn = document.getElementById('generate-btn');
            const loader = document.getElementById('loader');
            const resultContainer = document.getElementById('result-container');
            const outputImage = document.getElementById('output-image');

            if (!description) {
                alert("Por favor, describe cómo quieres tu sala antes de continuar.");
                return;
            }

            // Cambiar estados visuales (Cargando)
            btn.disabled = true;
            btn.innerText = "Diseñando...";
            loader.style.display = "block";
            resultContainer.style.display = "none";

            // Enriquecer el prompt para asegurar que se enfoque en diseño de interiores arquitectónico
            const fullPrompt = `A professional architectural interior design photograph of a living room. Description: ${description}. High-end furniture, photorealistic, 8k resolution, modern interior styling.`;

            try {
                const response = await fetch("https://api.openai.com/v1/images/generations", {
                    method: "POST",
                    headers: {
                        "Content-Type": "application/json",
                        "Authorization": `Bearer ${API_KEY}`
                    },
                    body: JSON.stringify({
                        prompt: fullPrompt,
                        n: 1,
                        size: "1024x1024"
                    })
                });

                const data = await response.json();

                if (response.ok && data.data && data.data[0].url) {
                    outputImage.src = data.data[0].url;
                    resultContainer.style.display = "block";
                } else {
                    alert("Error de la IA: " + (data.error ? data.error.message : "No se pudo generar la imagen. Verifica tu API Key."));
                }

            } catch (error) {
                console.error("Error:", error);
                alert("Hubo un problema al conectar con el servicio de IA.");
            } finally {
                // Restaurar estados visuales
                btn.disabled = false;
                btn.innerText = "Generar Diseño";
                loader.style.display = "none";
            }
        }
    </script>
</body>
</html>
