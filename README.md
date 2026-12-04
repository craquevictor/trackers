
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Trackers</title>

    <!-- Google Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>

    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&family=Poppins:wght@500;600;700&display=swap" rel="stylesheet">

    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: 'Inter', sans-serif;
            font-size: 16px;
            line-height: 1.7;
            color: #333;
            background-color: #f8fafc;
        }

        .container {
            max-width: 850px;
            margin: 0 auto;
            padding: 80px 24px;
        }

        header {
            margin-bottom: 45px;
        }

        h1, h2 {
            font-family: 'Poppins', sans-serif;
        }

        h1 {
            font-size: 2.5rem;
            font-weight: 700;
            letter-spacing: -1px;
            color: #172554;
            margin-bottom: 12px;
        }

        header p {
            color: #64748b;
            font-size: 1.05rem;
        }

        h2 {
            font-size: 1.3rem;
            font-weight: 600;
            margin-bottom: 20px;
            color: #1e293b;
        }

        .project-list {
            display: grid;
            gap: 16px;
        }

        .project-card {
            display: block;
            padding: 22px 25px;
            background: white;
            border: 1px solid #e2e8f0;
            border-radius: 12px;
            text-decoration: none;
            transition: transform 0.2s, box-shadow 0.2s;
        }

        .project-card:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 24px rgba(0, 0, 0, 0.06);
        }

        .project-card h3 {
            font-family: 'Poppins', sans-serif;
            font-size: 1.05rem;
            font-weight: 600;
            color: #2563eb;
            margin-bottom: 4px;
        }

        .project-card p {
            font-size: 0.9rem;
            color: #64748b;
        }

        footer {
            margin-top: 60px;
            font-size: 0.85rem;
            color: #94a3b8;
            text-align: center;
        }

        @media (max-width: 600px) {
            .container {
                padding: 50px 20px;
            }

            h1 {
                font-size: 2rem;
            }
        }
    </style>
</head>

<body>

    <main class="container">

        <header>
            <h1>Trackers</h1>
        </header>

        <section>
            <div class="project-list">

        <li><a href="./pokemon-oak/index.html">Generational Professor Oak Challenge (Pokémon)</a></li>
        <li><a href="./engage-run-tracker/index.html">Engage Run Tracker (Fire Emblem Engage)</a></li>
        <li><a href="./majoras-mask-100/index.html">Majora's Mask 100% Tracker (Majora's Mask PC Recomp)</a></li>
        <li><a href="./p5r-rose-violet-royal-heist-100/index.html">P5R: R&V Heist (Persona 5 Royal)</a></li>
                </a>

            </div>
        </section>

        <footer>
        </footer>

    </main>

</body>
</html>
