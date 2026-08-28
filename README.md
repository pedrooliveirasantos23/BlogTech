<!DOCTYPE html>

<html lang="pt-BR">

<head>

  <meta charset="UTF-8">

  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>TechPulse | Blog de Tecnologia</title>

  <style>

    * {

      margin: 0;

      padding: 0;

      box-sizing: border-box;

    }


    :root {

      --bg: #0f172a;

      --card: #1e293b;

      --text: #e2e8f0;

      --text-muted: #94a3b8;

      --accent: #38bdf8;

      --accent-hover: #0ea5e9;

      --border: #334155;

    }


    body {

      font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;

      background: var(--bg);

      color: var(--text);

      line-height: 1.6;

    }


    /* Header */

    header {

      background: rgba(15, 23, 42, 0.95);

      backdrop-filter: blur(10px);

      border-bottom: 1px solid var(--border);

      position: sticky;

      top: 0;

      z-index: 100;

    }


    .nav-container {

      max-width: 1200px;

      margin: 0 auto;

      padding: 1rem 1.5rem;

      display: flex;

      justify-content: space-between;

      align-items: center;

    }


    .logo {

      font-size: 1.5rem;

      font-weight: 700;

      color: var(--accent);

      text-decoration: none;

      display: flex;

      align-items: center;

      gap: 0.5rem;

    }


    .logo span {

      color: var(--text);

    }


    nav ul {

      list-style: none;

      display: flex;

      gap: 2rem;

    }


    nav a {

      color: var(--text-muted);

      text-decoration: none;

      font-weight: 500;

      transition: color 0.2s;

    }


    nav a:hover {

      color: var(--accent);

    }


    /* Hero */

    .hero {

      max-width: 1200px;

      margin: 0 auto;

      padding: 4rem 1.5rem 3rem;

      text-align: center;

    }


    .hero h1 {

      font-size: clamp(2rem, 5vw, 3.2rem);

      margin-bottom: 1rem;

      background: linear-gradient(90deg, #38bdf8, #818cf8);

      -webkit-background-clip: text;

      -webkit-text-fill-color: transparent;

      background-clip: text;

    }


    .hero p {

      color: var(--text-muted);

      font-size: 1.15rem;

      max-width: 600px;

      margin: 0 auto 2rem;

    }


    .search-box {

      max-width: 480px;

      margin: 0 auto;

      position: relative;

    }


    .search-box input {

      width: 100%;

      padding: 0.9rem 1.2rem 0.9rem 3rem;

      border-radius: 50px;

      border: 1px solid var(--border);

      background: var(--card);

      color: var(--text);

      font-size: 1rem;

      outline: none;

      transition: border-color 0.2s;

    }


    .search-box input:focus {

      border-color: var(--accent);

    }


    .search-box::before {

      content: "🔍";

      position: absolute;

      left: 1.1rem;

      top: 50%;

      transform: translateY(-50%);

      opacity: 0.6;

    }


    /* Posts Grid */

    .container {

      max-width: 1200px;

      margin: 0 auto;

      padding: 0 1.5rem 4rem;

    }


    .section-title {

      font-size: 1.5rem;

      margin-bottom: 1.5rem;

      display: flex;

      align-items: center;

      gap: 0.5rem;

    }


    .posts-grid {

      display: grid;

      grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));

      gap: 1.5rem;

    }


    .card {

      background: var(--card);

      border: 1px solid var(--border);

      border-radius: 12px;

      overflow: hidden;

      transition: transform 0.25s, border-color 0.25s;

      cursor: pointer;

    }


    .card:hover {

      transform: translateY(-4px);

      border-color: var(--accent);

    }


    .card-img {

      height: 180px;

      background: linear-gradient(135deg, #1e3a5f, #312e81);

      display: flex;

      align-items: center;

      justify-content: center;

      font-size: 3rem;

    }


    .card-body {

      padding: 1.25rem;

    }


    .card-tag {

      display: inline-block;

      font-size: 0.75rem;

      font-weight: 600;

      color: var(--accent);

      background: rgba(56, 189, 248, 0.1);

      padding: 0.25rem 0.7rem;

      border-radius: 20px;

      margin-bottom: 0.75rem;

    }


    .card h3 {

      font-size: 1.15rem;

      margin-bottom: 0.5rem;

      line-height: 1.4;

    }


    .card p {

      color: var(--text-muted);

      font-size: 0.9rem;

      margin-bottom: 1rem;

    }


    .card-meta {

      display: flex;

      justify-content: space-between;

      font-size: 0.8rem;

      color: var(--text-muted);

    }


    /* Footer */

    footer {

      border-top: 1px solid var(--border);

      padding: 2rem 1.5rem;

      text-align: center;

      color: var(--text-muted);

      font-size: 0.9rem;

    }


    footer a {

      color: var(--accent);

      text-decoration: none;

    }


    /* Responsive */

    @media (max-width: 640px) {

      nav ul {

        gap: 1rem;

        font-size: 0.9rem;

      }


      .hero {

        padding: 2.5rem 1rem;

      }

    }

  </style>

</head>

<body>


  <!-- Header -->

  <header>

    <div class="nav-container">

      <a href="#" class="logo">⚡ Tech<span>Pulse</span></a>

      <nav>

        <ul>

          <li><a href="#">Início</a></li>

          <li><a href="#">Artigos</a></li>

          <li><a href="#">Tutoriais</a></li>

          <li><a href="#">Sobre</a></li>

        </ul>

      </nav>

    </div>

  </header>


  <!-- Hero -->

  <section class="hero">

    <h1>Tecnologia que importa</h1>

    <p>Notícias, tutoriais e análises sobre programação, IA, hardware e o futuro digital.</p>

    <div class="search-box">

      <input type="text" id="searchInput" placeholder="Buscar artigos..." onkeyup="filterPosts()">

    </div>

  </section>


  <!-- Posts -->

  <main class="container">

    <h2 class="section-title">🔥 Últimos artigos</h2>

    

    <div class="posts-grid" id="postsGrid">

      <!-- Post 1 -->

      <article class="card" data-title="inteligencia artificial">

        <div class="card-img">🤖</div>

        <div class="card-body">

          <span class="card-tag">Inteligência Artificial</span>

          <h3>Como a IA está mudando o desenvolvimento de software</h3>

          <p>Ferramentas de IA generativa estão acelerando a produtividade dos programadores de formas nunca vistas.</p>

          <div class="card-meta">

            <span>12 min de leitura</span>

            <span>20 Ago 2026</span>

          </div>

        </div>

      </article>


      <!-- Post 2 -->

      <article class="card" data-title="programacao python">

        <div class="card-img">🐍</div>

        <div class="card-body">

          <span class="card-tag">Programação</span>

          <h3>5 bibliotecas Python que você precisa conhecer em 2026</h3>

          <p>De automação a análise de dados, essas libs vão economizar horas do seu tempo.</p>

          <div class="card-meta">

            <span>8 min de leitura</span>

            <span>18 Ago 2026</span>

          </div>

        </div>

      </article>


      <!-- Post 3 -->

      <article class="card" data-title="hardware gpu">

        <div class="card-img">🖥️</div>

        <div class="card-body">

          <span class="card-tag">Hardware</span>

          <h3>GPUs de 2026: o que esperar das novas placas</h3>

          <p>Comparativo entre as principais opções para gamers e profissionais de criação.</p>

          <div class="card-meta">

            <span>10 min de leitura</span>

            <span>15 Ago 2026</span>

          </div>

        </div>

      </article>


      <!-- Post 4 -->

      <article class="card" data-title="web desenvolvimento">

        <div class="card-img">🌐</div>

        <div class="card-body">

          <span class="card-tag">Web Dev</span>

          <h3>CSS moderno: recursos que todo front-end precisa dominar</h3>

          <p>Container queries, nesting e novas unidades estão mudando a forma de escrever estilos.</p>

          <div class="card-meta">

            <span>7 min de leitura</span>

            <span>12 Ago 2026</span>

          </div>

        </div>

      </article>


      <!-- Post 5 -->

      <article class="card" data-title="seguranca cibernetica">

        <div class="card-img">🔐</div>

        <div class="card-body">

          <span class="card-tag">Segurança</span>

          <h3>Boas práticas de segurança para projetos pessoais</h3>

          <p>Mesmo em projetos pequenos, proteger dados e senhas é fundamental.</p>

          <div class="card-meta">

            <span>9 min de leitura</span>

            <span>10 Ago 2026</span>

          </div>

        </div>

      </article>


      <!-- Post 6 -->

      <article class="card" data-title="carreira tecnologia">

        <div class="card-img">🚀</div>

        <div class="card-body">

          <span class="card-tag">Carreira</span>

          <h3>Como montar um portfólio que chama atenção de recrutadores</h3>

          <p>Dicas práticas para destacar seus projetos e habilidades técnicas.</p>

          <div class="card-meta">

            <span>11 min de leitura</span>

            <span>08 Ago 2026</span>

          </div>

        </div>

      </article>

    </div>

  </main>


  <!-- Footer -->

  <footer>

    <p>© 2026 TechPulse — Feito com 💙 para a comunidade tech</p>

    <p style="margin-top: 0.5rem;">

      <a href="#">GitHub</a> · <a href="#">Twitter</a> · <a href="#">Contato</a>

    </p>

  </footer>


  <script>

    function filterPosts() {

      const input = document.getElementById('searchInput').value.toLowerCase();

      const cards = document.querySelectorAll('.card');


      cards.forEach(card => {

        const title = card.getAttribute('data-title') + ' ' + card.querySelector('h3').textContent.toLowerCase();

        if (title.includes(input)) {

          card.style.display = 'block';

        } else {

          card.style.display = 'none';

        }

      });

    }

  </script>

</body>

</html>
