<!DOCTYPE html>
<html lang="pt-BR" data-theme="light">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Protótipo — Receitas da Vovó Lili</title>
  
  <!-- Basecoat CSS -->
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/basecoat-css@1.0.2/dist/basecoat.cdn.min.css">
  <!-- System Shell -->
  <style>
/* Skip artifact shell — fixed styles served beside every artifact.
   Complements basecoat; artifacts override --accent for their own identity. */
:root {
  color-scheme: light dark;
  --accent: #2563eb;
  --accent-contrast: #ffffff;
  --accent-text: color-mix(in srgb, var(--accent) 72%, #000);
  --bg: #f8f9fb;
  --surface: #ffffff;
  --text: #14171f;
  --text-muted: #5b6472;
  --border: rgba(20, 23, 31, 0.10);
  --radius: 10px;
  --shadow: 0 1px 3px rgba(20, 23, 31, 0.08);
  --space: 16px;
}
/* Theme resolution. Without data-theme the viewer's system preference decides,
   as it always did. With it, the artifact's own choice wins in BOTH directions:
   a page that hardcodes one palette must not be handed the opposite set of
   tokens by the machine it happens to be opened on. The dark values appear
   twice because a media query cannot be folded into a selector list.
   The attribute sits inside :where() so these blocks keep the specificity of a
   bare :root — the page's own <style> is linked after this file and must go on
   overriding any token it wants, exactly as it could before. */
@media (prefers-color-scheme: dark) {
  :root:where(:not([data-theme="light"])) {
    --accent-text: color-mix(in srgb, var(--accent) 78%, #fff);
    --bg: #101318;
    --surface: #181c23;
    --text: #eef1f6;
    --text-muted: #9aa4b2;
    --border: rgba(238, 241, 246, 0.12);
    --shadow: 0 1px 3px rgba(0, 0, 0, 0.4);
  }
}
:root:where([data-theme="dark"]) {
  color-scheme: dark;
  --accent-text: color-mix(in srgb, var(--accent) 78%, #fff);
  --bg: #101318;
  --surface: #181c23;
  --text: #eef1f6;
  --text-muted: #9aa4b2;
  --border: rgba(238, 241, 246, 0.12);
  --shadow: 0 1px 3px rgba(0, 0, 0, 0.4);
}
:root:where([data-theme="light"]) { color-scheme: light; }
* { box-sizing: border-box; }
html, body { margin: 0; padding: 0; }
body {
  background: var(--bg);
  color: var(--text);
  font-family: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
  line-height: 1.55;
  -webkit-font-smoothing: antialiased;
}
img { max-width: 100%; display: block; }

.shell-container { max-width: 1100px; margin: 0 auto; padding: 0 20px; }
.shell-section { padding: calc(var(--space) * 2) 0; }
.shell-grid { display: grid; gap: var(--space); grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); }
.shell-toolbar { display: flex; flex-wrap: wrap; gap: 10px; align-items: center; margin-bottom: var(--space); }
.shell-footer { padding: 24px 0 40px; color: var(--text-muted); font-size: 13px; }

.shell-hero { padding: calc(var(--space) * 3) 0 calc(var(--space) * 2); }
.shell-hero h1 { font-size: clamp(26px, 4vw, 40px); line-height: 1.15; margin: 0 0 10px; text-wrap: balance; }
.shell-hero p { color: var(--text-muted); max-width: 60ch; margin: 0; }

.panel {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  box-shadow: var(--shadow);
  padding: var(--space);
}

.kpi { display: flex; flex-direction: column; gap: 4px; }
.kpi .kpi-value { font-size: 28px; font-weight: 650; line-height: 1.1; }
.kpi .kpi-label { font-size: 13px; color: var(--text-muted); }
.kpi .kpi-delta { font-size: 12.5px; font-weight: 600; }
.kpi .kpi-delta.up { color: #0a8f3c; }
.kpi .kpi-delta.down { color: #cf3131; }

table.shell-table { border-collapse: collapse; width: 100%; font-size: 14px; }
table.shell-table th {
  text-align: left; font-size: 11.5px; letter-spacing: 0.05em; text-transform: uppercase;
  color: var(--text-muted); font-weight: 600;
}
table.shell-table th, table.shell-table td { padding: 9px 12px 9px 0; border-bottom: 1px solid var(--border); }
table.shell-table td.num, table.shell-table th.num { text-align: right; font-variant-numeric: tabular-nums; }
table.shell-table tbody tr:hover { background: color-mix(in srgb, var(--accent) 6%, transparent); }

.chart-box { width: 100%; min-height: 220px; }
.chart-box svg { width: 100%; height: auto; display: block; }

.muted { color: var(--text-muted); }
.accent { color: var(--accent-text); }
.shell-badge {
  display: inline-flex; align-items: center; gap: 6px;
  font-size: 12px; font-weight: 600; padding: 3px 10px; border-radius: 999px;
  background: color-mix(in srgb, var(--accent) 12%, transparent); color: var(--accent-text);
}

@media (prefers-reduced-motion: no-preference) {
  .shell-fade { animation: shell-fade 400ms ease both; }
  @keyframes shell-fade { from { opacity: 0; transform: translateY(6px); } to { opacity: 1; transform: none; } }
}

</style>
  

  <style>
    :root {
      --accent: #C0392B;
      --accent-contrast: #FFFFFF;
      --accent-text: #96281B;
      --color-pumpkin: #E67E22;
      --color-pumpkin-dark: #B95D11;
      --color-cream: #FFF9EE;
      --color-beige: #F5E8D8;
      --color-beige-card: #FAF2E6;
      --color-coffee: #4A332D;
      --color-coffee-muted: #6E534A;
      --color-green-leaf: #2E7D32;
      --color-green-bg: #E8F5E9;
      --color-red-badge-bg: #FBEAE8;
      --color-border: #E8D7C3;
      --bg: #FFF9EE;
      --surface: #FAF2E6;
      --text: #4A332D;
      --text-muted: #6E534A;
      --radius: 14px;
    }

    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      background-color: var(--color-cream);
      color: var(--color-coffee);
      font-family: 'Segoe UI', system-ui, -apple-system, BlinkMacSystemFont, sans-serif;
      line-height: 1.5;
      -webkit-font-smoothing: antialiased;
    }

    /* Gingham / Toalha xadrez decorativa */
    .gingham-bar {
      height: 10px;
      width: 100%;
      background-color: #FFF8E7;
      background-image:
        linear-gradient(90deg, rgba(192, 57, 43, 0.18) 50%, transparent 50%),
        linear-gradient(rgba(192, 57, 43, 0.18) 50%, transparent 50%);
      background-size: 16px 16px;
      border-bottom: 1px solid rgba(192, 57, 43, 0.15);
    }

    .gingham-hero {
      background-color: #FFF2DF;
      background-image:
        linear-gradient(90deg, rgba(230, 126, 34, 0.12) 50%, transparent 50%),
        linear-gradient(rgba(192, 57, 43, 0.08) 50%, transparent 50%);
      background-size: 24px 24px;
    }

    /* Cabeçalho fixo */
    header.main-header {
      position: sticky;
      top: 0;
      z-index: 100;
      background: rgba(255, 249, 238, 0.96);
      backdrop-filter: blur(8px);
      box-shadow: 0 2px 10px rgba(93, 64, 55, 0.08);
      border-bottom: 1px solid var(--color-border);
    }

    .nav-container {
      max-width: 1120px;
      margin: 0 auto;
      padding: 0.6rem 1rem;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 1rem;
      flex-wrap: wrap;
    }

    .logo-wrapper {
      display: flex;
      align-items: center;
      gap: 0.6rem;
      text-decoration: none;
      color: inherit;
      cursor: pointer;
    }

    .logo-icon-bubble {
      width: 44px;
      height: 44px;
      background: #FFFFFF;
      border: 2px solid #E67E22;
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 1.6rem;
      box-shadow: 0 2px 5px rgba(0,0,0,0.06);
    }

    .logo-title {
      font-size: 1.25rem;
      font-weight: 800;
      color: var(--accent);
      line-height: 1.2;
    }

    .logo-sub {
      font-size: 0.72rem;
      font-weight: 600;
      color: var(--color-coffee-muted);
      display: block;
    }

    /* Links de Navegação */
    .main-nav {
      display: flex;
      gap: 0.4rem;
      align-items: center;
      flex-wrap: wrap;
    }

    .nav-btn {
      background: transparent;
      border: 1px solid transparent;
      color: var(--color-coffee);
      font-size: 0.92rem;
      font-weight: 600;
      padding: 0.45rem 0.85rem;
      border-radius: 999px;
      cursor: pointer;
      transition: all 0.2s ease;
      display: inline-flex;
      align-items: center;
      gap: 0.35rem;
      text-decoration: none;
    }

    .nav-btn:hover {
      background-color: rgba(230, 126, 34, 0.12);
      color: var(--accent);
    }

    .nav-btn.active {
      background-color: var(--accent);
      color: #FFFFFF;
      box-shadow: 0 2px 6px rgba(192, 57, 43, 0.25);
    }

    .nav-btn.btn-cta-nav {
      border: 1px solid var(--accent);
      color: var(--accent);
    }
    .nav-btn.btn-cta-nav:hover {
      background: var(--accent);
      color: #fff;
    }

    /* Telas / Seções */
    .screen-view {
      display: none;
      animation: fadeIn 0.25s ease forwards;
    }
    .screen-view.is-visible {
      display: block;
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(6px); }
      to { opacity: 1; transform: translateY(0); }
    }

    /* Botões Primários e Secundários */
    .btn-vovo-primary {
      background-color: var(--accent);
      color: #FFFFFF;
      font-weight: 700;
      border: none;
      padding: 0.7rem 1.4rem;
      border-radius: 999px;
      font-size: 0.98rem;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 0.4rem;
      transition: all 0.2s;
      text-decoration: none;
      box-shadow: 0 3px 8px rgba(192, 57, 43, 0.22);
    }
    .btn-vovo-primary:hover {
      background-color: #A93226;
      transform: translateY(-1px);
      box-shadow: 0 4px 12px rgba(192, 57, 43, 0.3);
    }

    .btn-vovo-secondary {
      background-color: #FFFFFF;
      color: var(--color-coffee);
      font-weight: 700;
      border: 2px solid var(--color-pumpkin);
      padding: 0.65rem 1.3rem;
      border-radius: 999px;
      font-size: 0.98rem;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 0.4rem;
      transition: all 0.2s;
      text-decoration: none;
    }
    .btn-vovo-secondary:hover {
      background-color: #FFF0E0;
      color: var(--color-pumpkin-dark);
      border-color: var(--color-pumpkin-dark);
    }

    /* Cards e Elementos */
    .vovo-card {
      background: #FFFFFF;
      border: 1px solid var(--color-border);
      border-radius: var(--radius);
      box-shadow: 0 3px 12px rgba(93, 64, 55, 0.06);
      transition: transform 0.2s, box-shadow 0.2s;
      overflow: hidden;
      display: flex;
      flex-direction: column;
    }
    .vovo-card:hover {
      transform: translateY(-3px);
      box-shadow: 0 6px 18px rgba(93, 64, 55, 0.12);
    }

    .recipe-art {
      height: 180px;
      background: var(--color-beige);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 4rem;
      position: relative;
      user-select: none;
    }

    .recipe-art.blurred {
      filter: blur(2.5px);
    }

    .exclusive-overlay {
      position: absolute;
      inset: 0;
      background: rgba(74, 51, 45, 0.72);
      backdrop-filter: blur(2px);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      color: #FFFFFF;
      padding: 1rem;
      text-align: center;
      z-index: 2;
    }

    .badge-pill {
      font-size: 0.75rem;
      font-weight: 700;
      padding: 0.25rem 0.65rem;
      border-radius: 999px;
      display: inline-flex;
      align-items: center;
      gap: 0.3rem;
    }
    .badge-free {
      background: var(--color-green-bg);
      color: var(--color-green-leaf);
      border: 1px solid #A5D6A7;
    }
    .badge-lock {
      background: var(--color-red-badge-bg);
      color: var(--accent-text);
      border: 1px solid #F5B7B1;
    }

    .cat-pill {
      background: #FFFFFF;
      border: 1px solid var(--color-border);
      color: var(--color-coffee);
      padding: 0.4rem 0.9rem;
      border-radius: 999px;
      font-size: 0.85rem;
      font-weight: 600;
      cursor: pointer;
      transition: all 0.15s;
    }
    .cat-pill:hover,
    .cat-pill.active {
      background: var(--color-pumpkin);
      color: #FFFFFF;
      border-color: var(--color-pumpkin);
    }

    /* Dica da Vovó */
    .vovo-tip {
      background: #FFF4E5;
      border: 2px dashed #E67E22;
      border-radius: 12px;
      padding: 1.25rem;
      position: relative;
    }

    /* Modais */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(74, 51, 45, 0.65);
      backdrop-filter: blur(3px);
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 1rem;
      z-index: 200;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.2s ease;
    }
    .modal-backdrop.show {
      opacity: 1;
      pointer-events: auto;
    }
    .modal-box {
      background: #FFFFFF;
      border-radius: 16px;
      max-width: 480px;
      width: 100%;
      padding: 1.8rem;
      border: 2px solid var(--color-pumpkin);
      box-shadow: 0 10px 30px rgba(0,0,0,0.25);
      transform: scale(0.96);
      transition: transform 0.2s;
    }
    .modal-backdrop.show .modal-box {
      transform: scale(1);
    }

    /* Toast */
    .toast-msg {
      position: fixed;
      bottom: 24px;
      right: 24px;
      background: #2E7D32;
      color: #FFFFFF;
      padding: 0.9rem 1.4rem;
      border-radius: 12px;
      box-shadow: 0 6px 16px rgba(0,0,0,0.25);
      z-index: 300;
      display: flex;
      align-items: center;
      gap: 0.6rem;
      font-weight: 600;
      transform: translateY(120%);
      transition: transform 0.3s ease;
    }
    .toast-msg.show {
      transform: translateY(0);
    }

    /* Tabela de Ingredientes */
    .table-ingredients {
      width: 100%;
      border-collapse: collapse;
      margin: 1rem 0;
    }
    .table-ingredients th,
    .table-ingredients td {
      padding: 0.75rem 1rem;
      text-align: left;
      border-bottom: 1px solid var(--color-border);
    }
    .table-ingredients th {
      background-color: #F8EDE0;
      color: var(--color-coffee);
      font-weight: 700;
    }
    .table-ingredients tr:nth-child(even) {
      background-color: #FAF4EB;
    }

    /* Rodapé */
    footer.vovo-footer {
      background: #4A332D;
      color: #F5E8D8;
      padding: 2.5rem 1rem 1.5rem;
      margin-top: 3rem;
      border-top: 5px solid var(--accent);
    }

    footer.vovo-footer a {
      color: #F5E8D8;
      text-decoration: underline;
      cursor: pointer;
    }
    footer.vovo-footer a:hover {
      color: #FFF0E0;
    }

    /* Responsivo */
    @media (max-width: 680px) {
      .nav-container {
        flex-direction: column;
        align-items: stretch;
      }
      .main-nav {
        justify-content: center;
      }
      .recipe-grid {
        grid-template-columns: 1fr !important;
      }
    }

    /* Para impressão limpa */
    @media print {
      header.main-header,
      footer.vovo-footer,
      .no-print,
      .btn-vovo-primary,
      .btn-vovo-secondary,
      .gingham-bar {
        display: none !important;
      }
      body {
        background: #fff;
        color: #000;
      }
      .screen-view {
        display: block !important;
      }
      #view-inicio, #view-catalogo, #view-planos, #view-login, #view-cadastrar {
        display: none !important;
      }
      #view-receita {
        display: block !important;
      }
    }
  </style>
</head>
<body>

  <!-- Barrinha de toalha xadrez decorativa -->
  <div class="gingham-bar"></div>

  <!-- Barra de Navegação Fixa -->
  <header class="main-header">
    <div class="nav-container">
      <a class="logo-wrapper" onclick="navTo('inicio')">
        <div class="logo-icon-bubble">👵</div>
        <div>
          <span class="logo-title">Receitas da Vovó Lili</span>
          <span class="logo-sub">Amor, afeto &amp; tempero de vó</span>
        </div>
      </a>

      <nav class="main-nav">
        <button class="nav-btn active" id="nav-btn-inicio" onclick="navTo('inicio')">🏠 Início</button>
        <button class="nav-btn" id="nav-btn-catalogo" onclick="navTo('catalogo')">📖 Receitas</button>
        <button class="nav-btn" id="nav-btn-planos" onclick="navTo('planos')">⭐ Planos</button>
        <button class="nav-btn btn-cta-nav" id="nav-btn-cadastrar" onclick="navTo('cadastrar')">➕ Cadastrar Receita</button>
        <button class="nav-btn" id="nav-btn-login" onclick="navTo('login')">👤 Entrar</button>
      </nav>
    </div>
  </header>

  <!-- ========================================== -->
  <!-- 1. TELA INÍCIO                             -->
  <!-- ========================================== -->
  <main id="view-inicio" class="screen-view is-visible">
    <!-- Hero Section -->
    <section class="gingham-hero" style="padding: 3.5rem 1rem; border-bottom: 1px solid var(--color-border); text-align: center;">
      <div style="max-width: 820px; margin: 0 auto;">
        <span style="display: inline-block; background: #FFFFFF; border: 1px solid var(--color-border); padding: 0.3rem 0.9rem; border-radius: 999px; font-size: 0.85rem; font-weight: 700; color: var(--accent-text); margin-bottom: 1rem;">
          ❤️ Receitas testadas e aprovadas com carinho
        </span>
        <h1 style="color: var(--accent); font-size: 2.6rem; font-weight: 800; line-height: 1.15; margin: 0 0 1rem 0;">
          Bem-vindo à cozinha da Vovó Lili!
        </h1>
        <p style="font-size: 1.15rem; color: var(--color-coffee); max-width: 650px; margin: 0 auto 1.8rem auto;">
          Puxe uma cadeira, tome um café fresquinho e descubra os segredos daqueles bolos fofinhos, pães quentinhos e doces que abraçam o coração.
        </p>
        <div style="display: flex; gap: 0.8rem; justify-content: center; flex-wrap: wrap;">
          <button class="btn-vovo-primary" onclick="navTo('catalogo')">
            🍰 Ver todas as receitas
          </button>
          <button class="btn-vovo-secondary" onclick="navTo('planos')">
            ⭐ Assinar Clube da Vovó
          </button>
        </div>
      </div>
    </section>

    <div class="shell-container" style="padding-top: 2.5rem; padding-bottom: 2rem;">
      <!-- Categorias Rápidas -->
      <section style="margin-bottom: 3rem;">
        <div style="text-align: center; margin-bottom: 1.5rem;">
          <h2 style="font-size: 1.5rem; color: var(--accent); margin: 0 0 0.3rem 0;">O que você quer cozinhar hoje?</h2>
          <p style="color: var(--color-coffee-muted); margin: 0; font-size: 0.95rem;">Escolha uma categoria favorita para abrir o caderno de receitas:</p>
        </div>

        <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(170px, 1fr)); gap: 1rem;">
          <div class="vovo-card" style="padding: 1.2rem; text-align: center; cursor: pointer;" onclick="filterAndOpen('Bolos e Doces')">
            <span style="font-size: 2.3rem;">🎂</span>
            <strong style="margin-top: 0.5rem; color: var(--color-coffee); display: block;">Bolos e Doces</strong>
            <span style="font-size: 0.8rem; color: var(--color-coffee-muted);">Quitutes fofinhos</span>
          </div>

          <div class="vovo-card" style="padding: 1.2rem; text-align: center; cursor: pointer;" onclick="filterAndOpen('Pães')">
            <span style="font-size: 2.3rem;">🍞</span>
            <strong style="margin-top: 0.5rem; color: var(--color-coffee); display: block;">Pães</strong>
            <span style="font-size: 0.8rem; color: var(--color-coffee-muted);">Massa sovada com amor</span>
          </div>

          <div class="vovo-card" style="padding: 1.2rem; text-align: center; cursor: pointer;" onclick="filterAndOpen('Salgados')">
            <span style="font-size: 2.3rem;">🥟</span>
            <strong style="margin-top: 0.5rem; color: var(--color-coffee); display: block;">Salgados</strong>
            <span style="font-size: 0.8rem; color: var(--color-coffee-muted);">Tortas e petiscos</span>
          </div>

          <div class="vovo-card" style="padding: 1.2rem; text-align: center; cursor: pointer;" onclick="filterAndOpen('Comidas de Festa')">
            <span style="font-size: 2.3rem;">🎉</span>
            <strong style="margin-top: 0.5rem; color: var(--color-coffee); display: block;">Comidas de Festa</strong>
            <span style="font-size: 0.8rem; color: var(--color-coffee-muted);">Para reunir a família</span>
          </div>

          <div class="vovo-card" style="padding: 1.2rem; text-align: center; cursor: pointer;" onclick="filterAndOpen('Receitas da Vovó')">
            <span style="font-size: 2.3rem;">❤️</span>
            <strong style="margin-top: 0.5rem; color: var(--color-coffee); display: block;">Segredos da Vovó</strong>
            <span style="font-size: 0.8rem; color: var(--color-coffee-muted);">Relíquias de família</span>
          </div>
        </div>
      </section>

      <!-- Receitas em Destaque -->
      <section style="margin-bottom: 3.5rem;">
        <div style="display: flex; justify-content: space-between; align-items: flex-end; margin-bottom: 1.2rem; flex-wrap: wrap; gap: 0.5rem;">
          <div>
            <span style="font-size: 0.85rem; font-weight: 700; color: var(--color-pumpkin-dark); text-transform: uppercase; letter-spacing: 0.5px;">Forno ligado</span>
            <h2 style="font-size: 1.8rem; color: var(--accent); margin: 0.2rem 0 0 0;">Receitas em Destaque</h2>
          </div>
          <button class="nav-btn" style="color: var(--accent); font-weight: 700;" onclick="navTo('catalogo')">Ver cardápio completo →</button>
        </div>

        <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 1.5rem;">
          <!-- Card 1: Bolo de Cenoura (Gratuita) -->
          <div class="vovo-card">
            <div class="recipe-art" style="background: #FCE8D5;">
              🍰
              <span class="badge-pill badge-free" style="position: absolute; top: 12px; right: 12px;">🌱 Gratuita</span>
            </div>
            <div style="padding: 1.2rem; display: flex; flex-direction: column; flex-grow: 1;">
              <span style="font-size: 0.8rem; color: var(--color-coffee-muted); font-weight: 600;">Bolos e Doces</span>
              <h3 style="font-size: 1.2rem; margin: 0.3rem 0 0.5rem; color: var(--accent);">Bolo de Cenoura da Vovó</h3>
              <p style="font-size: 0.88rem; color: var(--color-coffee-muted); margin: 0 0 1rem; flex-grow: 1;">
                Massa fofinha e dourada com aquela cobertura crocante de chocolate que quebra na primeira garfada.
              </p>
              <div style="display: flex; justify-content: space-between; align-items: center; font-size: 0.82rem; color: var(--color-coffee); margin-bottom: 1rem; padding-top: 0.5rem; border-top: 1px dashed var(--color-border);">
                <span>⏱️ 45 min</span>
                <span>🍽️ 8 porções</span>
                <span>⭐ Fácil</span>
              </div>
              <button class="btn-vovo-primary" style="width: 100%; justify-content: center;" onclick="openRecipeDetail('bolo-cenoura')">
                Ver receita completa
              </button>
            </div>
          </div>

          <!-- Card 2: Pão Caseiro (Gratuita) -->
          <div class="vovo-card">
            <div class="recipe-art" style="background: #EFE3D3;">
              🍞
              <span class="badge-pill badge-free" style="position: absolute; top: 12px; right: 12px;">🌱 Gratuita</span>
            </div>
            <div style="padding: 1.2rem; display: flex; flex-direction: column; flex-grow: 1;">
              <span style="font-size: 0.8rem; color: var(--color-coffee-muted); font-weight: 600;">Pães</span>
              <h3 style="font-size: 1.2rem; margin: 0.3rem 0 0.5rem; color: var(--accent);">Pão Caseiro Fofinho</h3>
              <p style="font-size: 0.88rem; color: var(--color-coffee-muted); margin: 0 0 1rem; flex-grow: 1;">
                Aquece a casa inteira com o cheirinho de padaria da vovó. Perfeito para passar manteiga ainda quente.
              </p>
              <div style="display: flex; justify-content: space-between; align-items: center; font-size: 0.82rem; color: var(--color-coffee); margin-bottom: 1rem; padding-top: 0.5rem; border-top: 1px dashed var(--color-border);">
                <span>⏱️ 1h 20 min</span>
                <span>🍽️ 12 fatias</span>
                <span>⭐ Médio</span>
              </div>
              <button class="btn-vovo-primary" style="width: 100%; justify-content: center;" onclick="openRecipeDetail('pao-caseiro')">
                Ver receita completa
              </button>
            </div>
          </div>

          <!-- Card 3: Torta de Limão (Exclusiva) -->
          <div class="vovo-card">
            <div class="recipe-art" style="background: #EAF4DC;">
              <div class="recipe-art blurred" style="width: 100%; height: 100%; display: flex; align-items: center; justify-content: center;">🥧</div>
              <div class="exclusive-overlay">
                <span style="font-size: 1.8rem; margin-bottom: 0.2rem;">🔒</span>
                <strong style="font-size: 0.95rem;">Exclusiva para Assinantes</strong>
                <span style="font-size: 0.78rem; opacity: 0.9; margin-top: 0.2rem;">Caderno Secreto da Vovó</span>
              </div>
              <span class="badge-pill badge-lock" style="position: absolute; top: 12px; right: 12px; z-index: 3;">🔒 Exclusiva</span>
            </div>
            <div style="padding: 1.2rem; display: flex; flex-direction: column; flex-grow: 1;">
              <span style="font-size: 0.8rem; color: var(--color-coffee-muted); font-weight: 600;">Comidas de Festa</span>
              <h3 style="font-size: 1.2rem; margin: 0.3rem 0 0.5rem; color: var(--accent);">Torta de Limão Especial</h3>
              <p style="font-size: 0.88rem; color: var(--color-coffee-muted); margin: 0 0 1rem; flex-grow: 1;">
                Base crocante com massa amanteigada, creme aveludado e merengue dourado tostado no ponto.
              </p>
              <div style="display: flex; justify-content: space-between; align-items: center; font-size: 0.82rem; color: var(--color-coffee); margin-bottom: 1rem; padding-top: 0.5rem; border-top: 1px dashed var(--color-border);">
                <span>⏱️ 50 min</span>
                <span>🍽️ 10 porções</span>
                <span>⭐ Médio</span>
              </div>
              <button class="btn-vovo-secondary" style="width: 100%; justify-content: center;" onclick="showExclusiveModal('Torta de Limão Especial')">
                🔒 Destravar receita
              </button>
            </div>
          </div>
        </div>
      </section>

      <!-- Banner de Assinatura -->
      <section style="background: linear-gradient(135deg, #FFF3E0 0%, #FFE0B2 100%); border: 2px solid #E67E22; border-radius: 18px; padding: 2rem; display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between; gap: 1.5rem; box-shadow: 0 4px 15px rgba(230, 126, 34, 0.15);">
        <div style="max-width: 580px;">
          <span class="badge-pill" style="background: #E67E22; color: #fff; margin-bottom: 0.5rem;">⭐ Clube da Vovó Lili</span>
          <h2 style="font-size: 1.8rem; color: var(--accent); margin: 0.3rem 0 0.5rem 0;">Acesse mais de 200 receitas exclusivas de família!</h2>
          <p style="color: var(--color-coffee); margin: 0; font-size: 0.98rem;">
            Assine nosso clube por apenas <strong>R$ 19,90/mês</strong>. Tenha acesso a vídeos explicativos, segredos de tempero que não estão na internet e navegue sem anúncios!
          </p>
        </div>
        <div>
          <button class="btn-vovo-primary" style="font-size: 1.05rem; padding: 0.85rem 1.8rem;" onclick="navTo('planos')">
            Conhecer os Planos 🌟
          </button>
        </div>
      </section>
    </div>
  </main>


  <!-- ========================================== -->
  <!-- 2. TELA RECEITAS (CATÁLOGO)                -->
  <!-- ========================================== -->
  <main id="view-catalogo" class="screen-view">
    <div class="shell-container" style="padding-top: 2rem; padding-bottom: 3rem;">
      <div style="text-align: center; max-width: 700px; margin: 0 auto 2rem auto;">
        <h1 style="color: var(--accent); font-size: 2.2rem; font-weight: 800; margin-bottom: 0.4rem;">
          Caderno de Receitas da Vovó Lili 📖
        </h1>
        <p style="color: var(--color-coffee-muted); font-size: 1.05rem; margin: 0;">
          Dicas generosas, medidas em xícaras e colheres de mãe, e aquele abraço gostoso em forma de comida.
        </p>
      </div>

      <!-- Barra de Busca & Filtros -->
      <div class="vovo-card" style="padding: 1.2rem; margin-bottom: 2rem; background: #FFFDF9;">
        <div style="display: flex; gap: 0.8rem; flex-wrap: wrap; margin-bottom: 1rem;">
          <div style="flex-grow: 1; position: relative;">
            <input type="text" id="recipe-search-input" placeholder="🔍 Buscar receita por nome ou ingrediente..." 
                   class="input" style="width: 100%; border: 1px solid var(--color-border); border-radius: 999px; padding: 0.65rem 1.2rem; font-size: 0.95rem; background: #fff;"
                   oninput="applyFilter()">
          </div>
          <button class="btn-vovo-secondary" onclick="resetFilter()" style="font-size: 0.88rem; padding: 0.5rem 1rem;">
            Limpar Filtros
          </button>
        </div>

        <!-- Chips de Categoria -->
        <div style="display: flex; gap: 0.5rem; flex-wrap: wrap; align-items: center;">
          <span style="font-size: 0.85rem; font-weight: 700; color: var(--color-coffee-muted);">Categorias:</span>
          <button class="cat-pill active" onclick="setCategoryFilter('all', this)">Todas</button>
          <button class="cat-pill" onclick="setCategoryFilter('Bolos e Doces', this)">🎂 Bolos e Doces</button>
          <button class="cat-pill" onclick="setCategoryFilter('Pães', this)">🍞 Pães</button>
          <button class="cat-pill" onclick="setCategoryFilter('Salgados', this)">🥟 Salgados</button>
          <button class="cat-pill" onclick="setCategoryFilter('Comidas de Festa', this)">🎉 Comidas de Festa</button>
          <button class="cat-pill" onclick="setCategoryFilter('Receitas da Vovó', this)">❤️ Segredos da Vovó</button>
        </div>
      </div>

      <!-- Contador de resultados -->
      <div style="margin-bottom: 1rem; font-size: 0.9rem; color: var(--color-coffee-muted);" id="catalog-count">
        Mostrando todas as 8 receitas
      </div>

      <!-- Grid de 8 Cards de Receitas -->
      <div class="recipe-grid" id="recipes-catalog-grid" style="display: grid; grid-template-columns: repeat(auto-fill, minmax(260px, 1fr)); gap: 1.5rem;">
        <!-- Inserido dinamicamente via JavaScript -->
      </div>
    </div>
  </main>


  <!-- ========================================== -->
  <!-- 3. TELA DETALHE DA RECEITA                 -->
  <!-- ========================================== -->
  <main id="view-receita" class="screen-view">
    <div class="shell-container" style="padding-top: 2rem; padding-bottom: 3rem; max-width: 900px;">
      <!-- Botão Voltar -->
      <div class="no-print" style="margin-bottom: 1.5rem;">
        <button class="btn-vovo-secondary" onclick="navTo('catalogo')" style="padding: 0.4rem 1rem; font-size: 0.9rem;">
          ← Voltar para a lista de receitas
        </button>
      </div>

      <!-- Card da Receita Principal -->
      <article class="vovo-card" style="padding: 2.2rem; background: #FFFFFF;" id="recipe-detail-container">
        <!-- Cabeçalho da Receita -->
        <div style="display: flex; justify-content: space-between; align-items: flex-start; flex-wrap: wrap; gap: 1rem; border-bottom: 2px solid var(--color-beige); padding-bottom: 1.2rem; margin-bottom: 1.5rem;">
          <div>
            <div style="display: flex; gap: 0.5rem; align-items: center; margin-bottom: 0.5rem;">
              <span class="badge-pill" id="detail-category" style="background: var(--color-beige); color: var(--color-coffee); font-weight: 700;">Bolos e Doces</span>
              <span class="badge-pill badge-free" id="detail-badge">🌱 Gratuita</span>
            </div>
            <h1 id="detail-title" style="color: var(--accent); font-size: 2.3rem; margin: 0 0 0.4rem; font-weight: 800;">
              Bolo de Cenoura da Vovó
            </h1>
            <p id="detail-desc" style="color: var(--color-coffee-muted); font-size: 1.05rem; margin: 0;">
              A receita clássica da família: massa amarelinha, muito macia e fofa, com calda de chocolate bem cascudinha!
            </p>
          </div>
          <div class="no-print" style="display: flex; gap: 0.4rem; flex-wrap: wrap;">
            <button class="btn-vovo-secondary" onclick="toggleFavorite(this)" title="Salvar nos favoritos" style="padding: 0.5rem 0.9rem;">
              ❤️ <span class="fav-text">Favoritar</span>
            </button>
            <button class="btn-vovo-secondary" onclick="shareRecipe()" title="Compartilhar" style="padding: 0.5rem 0.9rem;">
              🔗 Compartilhar
            </button>
            <button class="btn-vovo-secondary" onclick="window.print()" title="Imprimir receita" style="padding: 0.5rem 0.9rem;">
              🖨️ Imprimir
            </button>
          </div>
        </div>

        <!-- Meta Info / Dados Rápidos -->
        <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(130px, 1fr)); gap: 0.8rem; background: #FFF8E7; padding: 1rem; border-radius: 12px; margin-bottom: 2rem; border: 1px solid var(--color-border); text-align: center;">
          <div>
            <span style="font-size: 0.8rem; color: var(--color-coffee-muted); display: block;">Tempo de preparo</span>
            <strong id="detail-time" style="font-size: 1.1rem; color: var(--color-coffee);">⏱️ 45 min</strong>
          </div>
          <div>
            <span style="font-size: 0.8rem; color: var(--color-coffee-muted); display: block;">Rendimento</span>
            <strong id="detail-portions" style="font-size: 1.1rem; color: var(--color-coffee);">🍽️ 8 porções</strong>
          </div>
          <div>
            <span style="font-size: 0.8rem; color: var(--color-coffee-muted); display: block;">Dificuldade</span>
            <strong id="detail-difficulty" style="font-size: 1.1rem; color: var(--color-coffee);">⭐ Fácil</strong>
          </div>
          <div>
            <span style="font-size: 0.8rem; color: var(--color-coffee-muted); display: block;">Custo estimado</span>
            <strong style="font-size: 1.1rem; color: var(--color-coffee);">💰 Econômico</strong>
          </div>
        </div>

        <!-- Foto Grande Placeholder -->
        <div id="detail-hero-art" style="height: 240px; background: var(--color-beige); border-radius: 14px; display: flex; align-items: center; justify-content: center; font-size: 6rem; margin-bottom: 2rem; border: 1px solid var(--color-border);">
          🍰
        </div>

        <!-- Seção: Ingredientes -->
        <section style="margin-bottom: 2.2rem;">
          <h2 style="color: var(--accent); font-size: 1.4rem; display: flex; align-items: center; gap: 0.5rem; margin-bottom: 0.5rem;">
            🛒 Ingredientes
          </h2>
          <p style="font-size: 0.9rem; color: var(--color-coffee-muted); margin-bottom: 0.8rem;">
            Separe todos os ingredientes em temperatura ambiente antes de começar o preparo:
          </p>
          
          <table class="table-ingredients" id="detail-ingredients-table">
            <thead>
              <tr>
                <th>Ingrediente</th>
                <th style="width: 35%;">Quantidade / Medida</th>
              </tr>
            </thead>
            <tbody id="detail-ingredients-tbody">
              <!-- Preenchido dinamicamente -->
            </tbody>
          </table>
        </section>

        <!-- Seção: Modo de Preparo -->
        <section style="margin-bottom: 2.2rem;">
          <h2 style="color: var(--accent); font-size: 1.4rem; display: flex; align-items: center; gap: 0.5rem; margin-bottom: 1rem;">
            👩‍🍳 Modo de Preparo
          </h2>
          <ol id="detail-steps-list" style="padding-left: 1.3rem; margin: 0; display: flex; flex-direction: column; gap: 0.9rem; font-size: 1rem; color: var(--color-coffee);">
            <!-- Preenchido dinamicamente -->
          </ol>
        </section>

        <!-- Caixa de Dica da Vovó Lili -->
        <div class="vovo-tip" style="margin-bottom: 2rem;">
          <div style="display: flex; gap: 0.8rem; align-items: flex-start;">
            <span style="font-size: 2rem; line-height: 1;">👵💡</span>
            <div>
              <strong style="color: var(--accent); font-size: 1.1rem; display: block; margin-bottom: 0.3rem;">
                Dica de Ouro da Vovó Lili:
              </strong>
              <p id="detail-tip" style="margin: 0; color: var(--color-coffee); font-size: 0.96rem; line-height: 1.5;">
                "Meu bem, para o bolo de cenoura não embatumar e ficar bem levinho, nunca bata a farinha no liquidificador! Misture a farinha à mão com um batedor de arame (fouet), com calma e carinho. O amor na cozinha é o fermento da alma!"
              </p>
            </div>
          </div>
        </div>

        <!-- Botão Voltar inferior -->
        <div class="no-print" style="text-align: center; padding-top: 1rem; border-top: 1px solid var(--color-border);">
          <button class="btn-vovo-primary" onclick="navTo('catalogo')">
            ← Ver outras receitas da Vovó
          </button>
        </div>
      </article>
    </div>
  </main>


  <!-- ========================================== -->
  <!-- 4. TELA PLANOS                             -->
  <!-- ========================================== -->
  <main id="view-planos" class="screen-view">
    <div class="shell-container" style="padding-top: 2rem; padding-bottom: 3.5rem;">
      <div style="text-align: center; max-width: 650px; margin: 0 auto 2.5rem auto;">
        <span class="badge-pill" style="background: var(--color-beige); color: var(--accent-text); font-weight: 700; margin-bottom: 0.6rem;">
          ⭐ Assinatura do Clube
        </span>
        <h1 style="color: var(--accent); font-size: 2.4rem; font-weight: 800; margin: 0 0 0.5rem 0;">
          Escolha seu plano
        </h1>
        <p style="color: var(--color-coffee-muted); font-size: 1.1rem; margin: 0;">
          Venha fazer parte da nossa grande família e tenha acesso ao baú completo de receitas secretas da Vovó Lili.
        </p>
      </div>

      <!-- Grid de 2 Cards de Planos -->
      <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(310px, 1fr)); gap: 2rem; max-width: 820px; margin: 0 auto;">
        <!-- Plano Gratuito -->
        <div class="vovo-card" style="padding: 2rem; border: 2px solid var(--color-border); background: #FFFFFF; display: flex; flex-direction: column;">
          <div style="margin-bottom: 1.5rem;">
            <span class="badge-pill badge-free" style="margin-bottom: 0.5rem;">Gratuito</span>
            <h3 style="font-size: 1.6rem; color: var(--color-coffee); margin: 0.2rem 0;">Visitante da Cozinha</h3>
            <p style="color: var(--color-coffee-muted); font-size: 0.9rem; margin: 0;">Para quem gosta de espiar a janela e fazer receitas básicas.</p>
          </div>

          <div style="margin-bottom: 1.5rem;">
            <span style="font-size: 2.4rem; font-weight: 800; color: var(--color-coffee);">R$ 0</span>
            <span style="color: var(--color-coffee-muted); font-size: 0.9rem;">/ mês (para sempre)</span>
          </div>

          <ul style="list-style: none; padding: 0; margin: 0 0 2rem 0; display: flex; flex-direction: column; gap: 0.75rem; flex-grow: 1; font-size: 0.95rem;">
            <li style="display: flex; gap: 0.5rem; align-items: center;">
              <span>✅</span> <span>Acesso a todas as receitas gratuitas</span>
            </li>
            <li style="display: flex; gap: 0.5rem; align-items: center;">
              <span>✅</span> <span>Modo de preparo passo a passo</span>
            </li>
            <li style="display: flex; gap: 0.5rem; align-items: center; color: var(--color-coffee-muted);">
              <span>⚠️</span> <span>Exibe anúncios na página</span>
            </li>
            <li style="display: flex; gap: 0.5rem; align-items: center; color: var(--color-coffee-muted); text-decoration: line-through;">
              <span>❌</span> <span>Caderno de receitas secretas da Vovó</span>
            </li>
            <li style="display: flex; gap: 0.5rem; align-items: center; color: var(--color-coffee-muted); text-decoration: line-through;">
              <span>❌</span> <span>Tira-dúvidas direto com a Vovó Lili</span>
            </li>
          </ul>

          <button class="btn-vovo-secondary" style="width: 100%; justify-content: center;" onclick="navTo('catalogo')">
            Continuar com Gratuito
          </button>
        </div>

        <!-- Plano Assinante (Destaque) -->
        <div class="vovo-card" style="padding: 2rem; border: 3px solid var(--accent); background: #FFFDF9; box-shadow: 0 8px 24px rgba(192, 57, 43, 0.15); position: relative; display: flex; flex-direction: column;">
          <div style="position: absolute; top: -14px; right: 24px;">
            <span style="background: var(--accent); color: #fff; font-size: 0.8rem; font-weight: 800; padding: 0.35rem 0.9rem; border-radius: 999px; text-transform: uppercase; letter-spacing: 0.5px;">
              ⭐ Mais Popular
            </span>
          </div>

          <div style="margin-bottom: 1.5rem;">
            <span class="badge-pill" style="background: #FFE8D6; color: var(--color-pumpkin-dark); margin-bottom: 0.5rem;">Clube Completo</span>
            <h3 style="font-size: 1.6rem; color: var(--accent); margin: 0.2rem 0;">Netinho Querido</h3>
            <p style="color: var(--color-coffee-muted); font-size: 0.9rem; margin: 0;">Sente-se à mesa com tudo liberado e sem nenhuma trava!</p>
          </div>

          <div style="margin-bottom: 1.5rem;">
            <span style="font-size: 2.6rem; font-weight: 800; color: var(--accent);">R$ 19,90</span>
            <span style="color: var(--color-coffee-muted); font-size: 0.95rem;">/ mês</span>
          </div>

          <ul style="list-style: none; padding: 0; margin: 0 0 2rem 0; display: flex; flex-direction: column; gap: 0.75rem; flex-grow: 1; font-size: 0.95rem;">
            <li style="display: flex; gap: 0.5rem; align-items: center;">
              <span>🌟</span> <strong>Acesso total a todas as receitas exclusivas</strong>
            </li>
            <li style="display: flex; gap: 0.5rem; align-items: center;">
              <span>🚫</span> <strong>Zero anúncios</strong> (navegação rápida e limpa)
            </li>
            <li style="display: flex; gap: 0.5rem; align-items: center;">
              <span>🎁</span> <span>Acesso antecipado aos lançamentos de domingo</span>
            </li>
            <li style="display: flex; gap: 0.5rem; align-items: center;">
              <span>📄</span> <span>Download de livretos em PDF para impressão</span>
            </li>
            <li style="display: flex; gap: 0.5rem; align-items: center;">
              <span>💌</span> <span>Comunidade exclusiva e dicas secretas de tempero</span>
            </li>
          </ul>

          <button class="btn-vovo-primary" style="width: 100%; justify-content: center; font-size: 1.05rem;" onclick="subscribeNowFlow()">
            Assinar agora por R$ 19,90 🥧
          </button>
        </div>
      </div>

      <div style="text-align: center; margin-top: 2rem;">
        <p style="font-size: 0.9rem; color: var(--color-coffee-muted); margin: 0;">
          🔒 Pagamento 100% seguro via Cartão de Crédito ou Pix. <strong>Cancele quando quiser</strong>, sem letras miúdas.
        </p>
      </div>
    </div>
  </main>


  <!-- ========================================== -->
  <!-- 5. TELA ENTRAR / MINHA CONTA               -->
  <!-- ========================================== -->
  <main id="view-login" class="screen-view">
    <div class="shell-container" style="padding-top: 2.5rem; padding-bottom: 3.5rem; max-width: 540px;">
      
      <!-- Estado 1: Se NÃO estiver logado (Formulários de login/cadastro) -->
      <div id="auth-forms-container" class="vovo-card" style="padding: 2.2rem; background: #FFFFFF;">
        <!-- Abas internas -->
        <div style="display: flex; border-bottom: 2px solid var(--color-beige); margin-bottom: 1.8rem;">
          <button id="tab-btn-signin" onclick="switchAuthTab('signin')" 
                  style="flex: 1; padding: 0.75rem; background: none; border: none; border-bottom: 3px solid var(--accent); font-weight: 700; font-size: 1.05rem; color: var(--accent); cursor: pointer;">
            Entrar
          </button>
          <button id="tab-btn-signup" onclick="switchAuthTab('signup')" 
                  style="flex: 1; padding: 0.75rem; background: none; border: none; border-bottom: 3px solid transparent; font-weight: 600; font-size: 1.05rem; color: var(--color-coffee-muted); cursor: pointer;">
            Criar conta
          </button>
        </div>

        <!-- Formulário: Entrar -->
        <form id="form-signin" onsubmit="handleSignIn(event)">
          <div style="margin-bottom: 1.2rem;">
            <label for="signin-email" style="display: block; font-weight: 600; font-size: 0.9rem; margin-bottom: 0.35rem; color: var(--color-coffee);">
              E-mail cadastrado:
            </label>
            <input type="email" id="signin-email" required class="input" style="width: 100%; border: 1px solid var(--color-border); border-radius: 8px; padding: 0.65rem;" placeholder="ex: netinho@email.com" value="maria.silva@exemplo.com">
          </div>

          <div style="margin-bottom: 1.5rem;">
            <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 0.35rem;">
              <label for="signin-pass" style="font-weight: 600; font-size: 0.9rem; color: var(--color-coffee);">
                Senha:
              </label>
              <a href="javascript:void(0)" onclick="alert('Enviamos um link de recuperação carinhoso para o seu e-mail! (Simulação)')" style="font-size: 0.82rem; color: var(--color-pumpkin-dark); text-decoration: underline;">
                Esqueci minha senha
              </a>
            </div>
            <input type="password" id="signin-pass" required class="input" style="width: 100%; border: 1px solid var(--color-border); border-radius: 8px; padding: 0.65rem;" placeholder="••••••••" value="123456">
          </div>

          <button type="submit" class="btn-vovo-primary" style="width: 100%; justify-content: center; font-size: 1.05rem;">
            Entrar na Cozinha 🚪
          </button>
        </form>

        <!-- Formulário: Criar Conta -->
        <form id="form-signup" style="display: none;" onsubmit="handleSignUp(event)">
          <div style="margin-bottom: 1rem;">
            <label for="signup-name" style="display: block; font-weight: 600; font-size: 0.9rem; margin-bottom: 0.35rem; color: var(--color-coffee);">
              Seu nome completo:
            </label>
            <input type="text" id="signup-name" required class="input" style="width: 100%; border: 1px solid var(--color-border); border-radius: 8px; padding: 0.65rem;" placeholder="Como a vovó deve te chamar?">
          </div>

          <div style="margin-bottom: 1rem;">
            <label for="signup-email" style="display: block; font-weight: 600; font-size: 0.9rem; margin-bottom: 0.35rem; color: var(--color-coffee);">
              Seu melhor e-mail:
            </label>
            <input type="email" id="signup-email" required class="input" style="width: 100%; border: 1px solid var(--color-border); border-radius: 8px; padding: 0.65rem;" placeholder="nome@exemplo.com">
          </div>

          <div style="margin-bottom: 1rem;">
            <label for="signup-pass" style="display: block; font-weight: 600; font-size: 0.9rem; margin-bottom: 0.35rem; color: var(--color-coffee);">
              Crie uma senha:
            </label>
            <input type="password" id="signup-pass" required class="input" style="width: 100%; border: 1px solid var(--color-border); border-radius: 8px; padding: 0.65rem;" placeholder="Mínimo 6 caracteres">
          </div>

          <div style="margin-bottom: 1.5rem;">
            <label for="signup-pass-confirm" style="display: block; font-weight: 600; font-size: 0.9rem; margin-bottom: 0.35rem; color: var(--color-coffee);">
              Confirme a senha:
            </label>
            <input type="password" id="signup-pass-confirm" required class="input" style="width: 100%; border: 1px solid var(--color-border); border-radius: 8px; padding: 0.65rem;" placeholder="Digite novamente">
          </div>

          <button type="submit" class="btn-vovo-primary" style="width: 100%; justify-content: center; font-size: 1.05rem;">
            Criar minha conta ❤️
          </button>
        </form>
      </div>

      <!-- Estado 2: Se ESTIVER logado (Painel Minha Conta) -->
      <div id="account-logged-container" class="vovo-card" style="display: none; padding: 2rem; background: #FFFFFF;">
        <div style="text-align: center; border-bottom: 2px dashed var(--color-beige); padding-bottom: 1.5rem; margin-bottom: 1.5rem;">
          <div style="width: 68px; height: 68px; background: #FFF4E5; border: 2px solid var(--color-pumpkin); border-radius: 50%; display: flex; align-items: center; justify-content: center; font-size: 2.2rem; margin: 0 auto 0.8rem auto;">
            👵
          </div>
          <h2 style="color: var(--accent); margin: 0 0 0.3rem 0;" id="user-display-name">Olá, Maria Silva!</h2>
          <span style="font-size: 0.9rem; color: var(--color-coffee-muted);">Bem-vinda à sua área de assinante!</span>
        </div>

        <!-- Status do Plano -->
        <div style="background: #F0F9EE; border: 1px solid #C8E6C9; border-radius: 12px; padding: 1.2rem; margin-bottom: 1.5rem; display: flex; align-items: center; justify-content: space-between;">
          <div>
            <span style="font-size: 0.78rem; text-transform: uppercase; font-weight: 700; color: #2E7D32;">Status da Assinatura</span>
            <div style="font-size: 1.2rem; font-weight: 800; color: #1B5E20; display: flex; align-items: center; gap: 0.4rem;">
              <span>✅ PLANO ATIVO</span>
            </div>
            <span style="font-size: 0.82rem; color: #388E3C;">Clube Netinho Querido (R$ 19,90/mês)</span>
          </div>
          <button class="btn-vovo-secondary" onclick="alert('Simulação: Portal de gerenciamento de cartão/Pix e notas fiscais.')" style="font-size: 0.8rem; padding: 0.4rem 0.8rem;">
            Gerenciar
          </button>
        </div>

        <!-- Receitas Favoritas -->
        <div style="margin-bottom: 1.8rem;">
          <h3 style="font-size: 1.1rem; color: var(--color-coffee); margin: 0 0 0.6rem 0;">❤️ Minhas Receitas Salvas</h3>
          <div id="favorites-box" style="background: var(--color-cream); border: 1px dashed var(--color-border); border-radius: 10px; padding: 1.2rem; text-align: center; color: var(--color-coffee-muted); font-size: 0.92rem;">
            Você favoritou <strong>Bolo de Cenoura da Vovó</strong>! 🍰
          </div>
        </div>

        <div style="display: flex; gap: 0.8rem;">
          <button class="btn-vovo-primary" style="flex: 1; justify-content: center;" onclick="navTo('catalogo')">
            Explorar Receitas
          </button>
          <button class="btn-vovo-secondary" style="color: #C0392B; border-color: #F5B7B1;" onclick="handleSignOut()">
            Sair da conta
          </button>
        </div>
      </div>

    </div>
  </main>


  <!-- ========================================== -->
  <!-- 6. TELA CADASTRAR RECEITA                  -->
  <!-- ========================================== -->
  <main id="view-cadastrar" class="screen-view">
    <div class="shell-container" style="padding-top: 2rem; padding-bottom: 3.5rem; max-width: 820px;">
      
      <div style="text-align: center; margin-bottom: 2rem;">
        <span class="badge-pill" style="background: var(--color-beige); color: var(--accent-text); font-weight: 700; margin-bottom: 0.5rem;">
          ✍️ Contribua com a Comunidade
        </span>
        <h1 style="color: var(--accent); font-size: 2.3rem; font-weight: 800; margin: 0 0 0.4rem 0;">
          Cadastre sua Receita de Família
        </h1>
        <p style="color: var(--color-coffee-muted); font-size: 1.05rem; margin: 0;">
          Compartilhe com a nossa mesa aquele prato que faz todo mundo pedir repetição!
        </p>
      </div>

      <div class="vovo-card" style="padding: 2.2rem; background: #FFFFFF;">
        <form id="form-cadastrar-receita" onsubmit="handleCadastrarReceita(event)">
          
          <!-- Informações Básicas -->
          <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 1.2rem; margin-bottom: 1.2rem;">
            <div>
              <label for="rec-title" style="display: block; font-weight: 700; font-size: 0.9rem; margin-bottom: 0.3rem;">
                Título da Receita: *
              </label>
              <input type="text" id="rec-title" required class="input" style="width: 100%; border: 1px solid var(--color-border); border-radius: 8px; padding: 0.65rem;" placeholder="Ex: Torta Rústica de Maçã">
            </div>

            <div>
              <label for="rec-category" style="display: block; font-weight: 700; font-size: 0.9rem; margin-bottom: 0.3rem;">
                Categoria: *
              </label>
              <select id="rec-category" required class="input" style="width: 100%; border: 1px solid var(--color-border); border-radius: 8px; padding: 0.65rem; background: #fff;">
                <option value="Bolos e Doces">🎂 Bolos e Doces</option>
                <option value="Pães">🍞 Pães</option>
                <option value="Salgados">🥟 Salgados</option>
                <option value="Comidas de Festa">🎉 Comidas de Festa</option>
                <option value="Receitas da Vovó">❤️ Segredos da Vovó</option>
              </select>
            </div>
          </div>

          <div style="margin-bottom: 1.2rem;">
            <label for="rec-desc" style="display: block; font-weight: 700; font-size: 0.9rem; margin-bottom: 0.3rem;">
              Descrição carinhosa da receita: *
            </label>
            <textarea id="rec-desc" required rows="2" class="input" style="width: 100%; border: 1px solid var(--color-border); border-radius: 8px; padding: 0.65rem;" placeholder="Conte a história desse prato ou dê uma breve apresentação do sabor..."></textarea>
          </div>

          <!-- Métricas Rápidas -->
          <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(160px, 1fr)); gap: 1rem; margin-bottom: 1.6rem; background: #FFF9F0; padding: 1.2rem; border-radius: 10px; border: 1px solid var(--color-border);">
            <div>
              <label for="rec-time" style="display: block; font-weight: 700; font-size: 0.85rem; margin-bottom: 0.3rem;">
                Tempo de preparo:
              </label>
              <input type="text" id="rec-time" required class="input" style="width: 100%; border: 1px solid var(--color-border); border-radius: 8px; padding: 0.55rem; background: #fff;" placeholder="ex: 50 minutos">
            </div>

            <div>
              <label for="rec-portions" style="display: block; font-weight: 700; font-size: 0.85rem; margin-bottom: 0.3rem;">
                Porções / Rendimento:
              </label>
              <input type="text" id="rec-portions" required class="input" style="width: 100%; border: 1px solid var(--color-border); border-radius: 8px; padding: 0.55rem; background: #fff;" placeholder="ex: 8 porções">
            </div>

            <div>
              <label for="rec-diff" style="display: block; font-weight: 700; font-size: 0.85rem; margin-bottom: 0.3rem;">
                Dificuldade:
              </label>
              <select id="rec-diff" class="input" style="width: 100%; border: 1px solid var(--color-border); border-radius: 8px; padding: 0.55rem; background: #fff;">
                <option value="Fácil">⭐ Fácil</option>
                <option value="Médio">⭐⭐ Médio</option>
                <option value="Avançado">⭐⭐⭐ Avançado</option>
              </select>
            </div>
          </div>

          <!-- Ingredientes Dinâmicos -->
          <div style="margin-bottom: 1.8rem;">
            <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 0.6rem;">
              <label style="font-weight: 700; font-size: 1rem; color: var(--accent);">
                🛒 Lista de Ingredientes:
              </label>
              <button type="button" class="btn-vovo-secondary" onclick="addIngredientRow()" style="font-size: 0.85rem; padding: 0.4rem 0.8rem;">
                ➕ Adicionar ingrediente
              </button>
            </div>
            
            <div id="ingredients-dynamic-list" style="display: flex; flex-direction: column; gap: 0.6rem;">
              <!-- Linha 1 padrão -->
              <div class="ingredient-row" style="display: flex; gap: 0.6rem; align-items: center;">
                <input type="text" placeholder="Nome do ingrediente (ex: Farinha de trigo)" class="input ing-name" required style="flex: 2; border: 1px solid var(--color-border); border-radius: 8px; padding: 0.55rem;">
                <input type="text" placeholder="Qtd (ex: 2)" class="input ing-qty" required style="flex: 1; border: 1px solid var(--color-border); border-radius: 8px; padding: 0.55rem;">
                <input type="text" placeholder="Unidade (ex: xícaras)" class="input ing-unit" required style="flex: 1; border: 1px solid var(--color-border); border-radius: 8px; padding: 0.55rem;">
                <button type="button" onclick="removeIngredientRow(this)" style="background: none; border: none; font-size: 1.2rem; cursor: pointer; color: #C0392B;" title="Remover">❌</button>
              </div>

              <!-- Linha 2 padrão -->
              <div class="ingredient-row" style="display: flex; gap: 0.6rem; align-items: center;">
                <input type="text" placeholder="Nome do ingrediente (ex: Açúcar cristal)" class="input ing-name" required style="flex: 2; border: 1px solid var(--color-border); border-radius: 8px; padding: 0.55rem;">
                <input type="text" placeholder="Qtd (ex: 1)" class="input ing-qty" required style="flex: 1; border: 1px solid var(--color-border); border-radius: 8px; padding: 0.55rem;">
                <input type="text" placeholder="Unidade (ex: xícara)" class="input ing-unit" required style="flex: 1; border: 1px solid var(--color-border); border-radius: 8px; padding: 0.55rem;">
                <button type="button" onclick="removeIngredientRow(this)" style="background: none; border: none; font-size: 1.2rem; cursor: pointer; color: #C0392B;" title="Remover">❌</button>
              </div>
            </div>
          </div>

          <!-- Modo de Preparo -->
          <div style="margin-bottom: 1.8rem;">
            <label for="rec-prep" style="display: block; font-weight: 700; font-size: 1rem; color: var(--accent); margin-bottom: 0.4rem;">
              👩‍🍳 Modo de Preparo: *
            </label>
            <p style="font-size: 0.85rem; color: var(--color-coffee-muted); margin: 0 0 0.4rem 0;">
              Escreva os passos de maneira clara. Dica: separe os passos usando números (ex: 1. No liquidificador... 2. Em uma tigela...).
            </p>
            <textarea id="rec-prep" required rows="5" class="input" style="width: 100%; border: 1px solid var(--color-border); border-radius: 8px; padding: 0.75rem;" placeholder="1. Pré-aqueça o forno a 180°C...
2. Misture os ingredientes secos em uma tigela grande...
3. Asse por 35 minutos até dourar..."></textarea>
          </div>

          <!-- Uploads de Foto -->
          <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 1.2rem; margin-bottom: 1.8rem;">
            <div style="border: 2px dashed var(--color-border); border-radius: 12px; padding: 1.2rem; text-align: center; background: #FFFDF9;">
              <span style="font-size: 1.8rem; display: block; margin-bottom: 0.3rem;">🥚🧈</span>
              <label style="display: block; font-weight: 700; font-size: 0.88rem; margin-bottom: 0.3rem; color: var(--color-coffee);">
                Foto dos Ingredientes:
              </label>
              <input type="file" accept="image/*" class="input" style="width: 100%; font-size: 0.8rem; padding: 0.4rem;">
            </div>

            <div style="border: 2px dashed var(--color-border); border-radius: 12px; padding: 1.2rem; text-align: center; background: #FFFDF9;">
              <span style="font-size: 1.8rem; display: block; margin-bottom: 0.3rem;">🥧📸</span>
              <label style="display: block; font-weight: 700; font-size: 0.88rem; margin-bottom: 0.3rem; color: var(--color-coffee);">
                Foto do Prato Pronto:
              </label>
              <input type="file" accept="image/*" class="input" style="width: 100%; font-size: 0.8rem; padding: 0.4rem;">
            </div>
          </div>

          <!-- Checkbox Exclusiva -->
          <div style="background: #FFF4E5; border: 1px solid var(--color-border); border-radius: 10px; padding: 1rem; margin-bottom: 2rem; display: flex; align-items: center; gap: 0.8rem;">
            <input type="checkbox" id="rec-exclusive" style="width: 1.2rem; height: 1.2rem; accent-color: var(--accent); cursor: pointer;">
            <label for="rec-exclusive" style="font-size: 0.92rem; color: var(--color-coffee); cursor: pointer;">
              🔒 <strong>Receita exclusiva para assinantes</strong> (caso selecionado, fará parte do clube fechado da Vovó Lili).
            </label>
          </div>

          <!-- Botão Enviar -->
          <div style="text-align: center;">
            <button type="submit" class="btn-vovo-primary" style="font-size: 1.1rem; padding: 0.85rem 2.2rem;">
              Enviar Receita para Revisão 💌
            </button>
            <p style="margin: 0.8rem 0 0 0; font-size: 0.88rem; color: var(--color-coffee-muted);">
              Toda receita passa por moderação com amor antes de ser publicada. A Vovó Lili agradece! ❤️
            </p>
          </div>
        </form>
      </div>

    </div>
  </main>


  <!-- ========================================== -->
  <!-- MODAL: RECEITA EXCLUSIVA                   -->
  <!-- ========================================== -->
  <div id="modal-exclusive" class="modal-backdrop">
    <div class="modal-box">
      <div style="text-align: center; margin-bottom: 1.2rem;">
        <span style="font-size: 3rem; display: block; margin-bottom: 0.5rem;">🔒👵</span>
        <h3 style="color: var(--accent); font-size: 1.4rem; margin: 0 0 0.4rem 0;">Receita Exclusiva de Assinante</h3>
        <p style="color: var(--color-coffee-muted); font-size: 0.95rem; margin: 0;" id="modal-exclusive-desc">
          Esta receita faz parte do Caderno Secreto da Vovó Lili.
        </p>
      </div>

      <div style="background: #FFF8E7; border: 1px solid var(--color-border); border-radius: 10px; padding: 1rem; margin-bottom: 1.5rem; font-size: 0.9rem; color: var(--color-coffee);">
        Assine por apenas <strong>R$ 19,90/mês</strong> e libere todas as 200+ receitas secretas, dicas exclusivas e navegação sem comerciais!
      </div>

      <div style="display: flex; gap: 0.8rem; flex-wrap: wrap;">
        <button class="btn-vovo-primary" style="flex: 1; justify-content: center;" onclick="closeExclusiveModal(); navTo('planos');">
          Ver Planos e Assinar ⭐
        </button>
        <button class="btn-vovo-secondary" onclick="closeExclusiveModal()">
          Voltar
        </button>
      </div>
    </div>
  </div>


  <!-- ========================================== -->
  <!-- MODAL: INSTITUCIONAL                       -->
  <!-- ========================================== -->
  <div id="modal-info" class="modal-backdrop">
    <div class="modal-box" style="max-width: 520px;">
      <h3 id="modal-info-title" style="color: var(--accent); margin: 0 0 0.8rem 0;">Sobre a Vovó Lili</h3>
      <div id="modal-info-body" style="font-size: 0.95rem; color: var(--color-coffee); line-height: 1.6; max-height: 320px; overflow-y: auto; padding-right: 0.5rem; margin-bottom: 1.5rem;">
        Conteúdo institucional demonstrativo.
      </div>
      <div style="text-align: right;">
        <button class="btn-vovo-primary" onclick="closeInfoModal()">Fechar</button>
      </div>
    </div>
  </div>


  <!-- Toast de Notificação -->
  <div id="app-toast" class="toast-msg">
    <span>🍰</span>
    <span id="toast-text">Ação concluída com carinho!</span>
  </div>


  <!-- ========================================== -->
  <!-- RODAPÉ INSTITUCIONAL                       -->
  <!-- ========================================== -->
  <footer class="vovo-footer no-print">
    <div style="max-width: 1120px; margin: 0 auto;">
      <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 2rem; margin-bottom: 2rem;">
        <!-- Coluna 1 -->
        <div>
          <div style="display: flex; align-items: center; gap: 0.5rem; margin-bottom: 0.8rem;">
            <span style="font-size: 1.6rem;">👵</span>
            <strong style="font-size: 1.15rem; color: #FFF8E7;">Receitas da Vovó Lili</strong>
          </div>
          <p style="font-size: 0.88rem; color: #E8D7C3; margin: 0; line-height: 1.5;">
            Cozinhar é a forma mais pura de dizer "eu amo você". Compartilhando receitas de mãe para filho desde sempre.
          </p>
        </div>

        <!-- Coluna 2 -->
        <div>
          <strong style="color: #FFF8E7; font-size: 1rem; display: block; margin-bottom: 0.8rem;">Navegação</strong>
          <ul style="list-style: none; padding: 0; margin: 0; font-size: 0.88rem; display: flex; flex-direction: column; gap: 0.4rem;">
            <li><a onclick="navTo('inicio')">Início</a></li>
            <li><a onclick="navTo('catalogo')">Caderno de Receitas</a></li>
            <li><a onclick="navTo('planos')">Clube de Assinantes</a></li>
            <li><a onclick="navTo('cadastrar')">Enviar Receita</a></li>
          </ul>
        </div>

        <!-- Coluna 3 -->
        <div>
          <strong style="color: #FFF8E7; font-size: 1rem; display: block; margin-bottom: 0.8rem;">Institucional</strong>
          <ul style="list-style: none; padding: 0; margin: 0; font-size: 0.88rem; display: flex; flex-direction: column; gap: 0.4rem;">
            <li><a onclick="openInfoModal('sobre')">Sobre a Vovó Lili</a></li>
            <li><a onclick="openInfoModal('contato')">Contato &amp; Recados</a></li>
            <li><a onclick="openInfoModal('termos')">Termos de Uso</a></li>
            <li><a onclick="openInfoModal('privacidade')">Política de Privacidade</a></li>
          </ul>
        </div>

        <!-- Coluna 4 -->
        <div>
          <strong style="color: #FFF8E7; font-size: 1rem; display: block; margin-bottom: 0.8rem;">Aviso de Demonstração</strong>
          <p style="font-size: 0.82rem; color: #F5E8D8; margin: 0; line-height: 1.5;">
            ✨ Protótipo — versão de demonstração totalmente navegável. Todos os dados são simulados em tempo real no seu navegador.
          </p>
        </div>
      </div>

      <div style="border-top: 1px solid rgba(255, 255, 255, 0.15); padding-top: 1.2rem; text-align: center; font-size: 0.8rem; color: #E8D7C3;">
        © <span id="current-year"></span> Receitas da Vovó Lili • Feito com farinha, afeto e muito carinho.
      </div>
    </div>
  </footer>


  <!-- ========================================== -->
  <!-- JAVASCRIPT: LÓGICA E ESTADO DA APLICAÇÃO   -->
  <!-- ========================================== -->
  <script>
    document.getElementById('current-year').textContent = new Date().getFullYear();

    // Base de Dados de Receitas do Protótipo
    const RECIPES_DATA = [
      {
        id: 'bolo-cenoura',
        title: 'Bolo de Cenoura da Vovó',
        category: 'Bolos e Doces',
        emoji: '🍰',
        bg: '#FCE8D5',
        time: '45 min',
        portions: '8 porções',
        difficulty: 'Fácil',
        isExclusive: false,
        desc: 'A clássica massa amarela, fofa e quentinha com a irresistível calda de chocolate crocante.',
        ingredients: [
          { name: 'Cenouras médias descascadas e picadas', qty: '3 unidades' },
          { name: 'Açúcar cristal ou refinado', qty: '2 xícaras' },
          { name: 'Óleo vegetal de milho ou girassol', qty: '1 xícara' },
          { name: 'Ovos caipiras inteiros', qty: '3 unidades' },
          { name: 'Farinha de trigo peneirada', qty: '2 e 1/2 xícaras' },
          { name: 'Fermento em pó químico', qty: '1 colher (sopa)' },
          { name: 'Chocolate em pó 50% (para a calda)', qty: '4 colheres (sopa)' },
          { name: 'Manteiga sem sal (para a calda)', qty: '2 colheres (sopa)' }
        ],
        steps: [
          'Preaqueça o forno a 180°C e unte uma forma redonda com furo central com manteiga e farinha de trigo.',
          'No liquidificador, bata as cenouras, os ovos e o óleo por cerca de 3 a 4 minutos até virar um creme bem homogêneo e alaranjado.',
          'Despeje o creme batido numa tigela grande. Adicione o açúcar e mexa bem com uma colher de pau ou fouet.',
          'Acrescente a farinha de trigo aos poucos, incorporando delicadamente. Por último, misture o fermento em pó sem bater demais.',
          'Despeje a massa na forma e asse por aproximadamente 40 a 45 minutos. Para a calda de chocolate, ferva os ingredientes em fogo baixo e jogue quente sobre o bolo desenformado!'
        ],
        tip: '"Meu bem, para o bolo de cenoura não solar, nunca bata a farinha no liquidificador! Misture à mão delicadamente e garanta que o forno esteja bem quentinho antes de colocar a forma."'
      },
      {
        id: 'pao-caseiro',
        title: 'Pão Caseiro Fofinho',
        category: 'Pães',
        emoji: '🍞',
        bg: '#EFE3D3',
        time: '1h 20 min',
        portions: '12 fatias',
        difficulty: 'Médio',
        isExclusive: false,
        desc: 'Aquece a casa inteira com aroma de padaria antiga. Massa leve que desmancha na boca com manteiga.',
        ingredients: [
          { name: 'Farinha de trigo especial', qty: '1 kg' },
          { name: 'Fermento biológico seco', qty: '10g (1 sachê)' },
          { name: 'Leite morno', qty: '500 ml' },
          { name: 'Açúcar', qty: '3 colheres (sopa)' },
          { name: 'Sal refinado', qty: '1 colher (chá)' },
          { name: 'Ovos', qty: '2 unidades' },
          { name: 'Manteiga em ponto de pomada', qty: '3 colheres (sopa)' }
        ],
        steps: [
          'Em uma vasilha, dissolva o fermento no leite morno com o açúcar e deixe descansar por 10 minutos até espumar.',
          'Adicione os ovos, a manteiga e o sal. Misture bem com uma colher.',
          'Vá acrescentando a farinha de trigo aos poucos e sove a massa com energia por 10 minutos até ficar lisinha.',
          'Cubra com um pano de prato limpo e deixe a massa descansar por 45 minutos até dobrar de tamanho.',
          'Modele os pães, coloque em formas untadas e asse a 180°C por cerca de 35 minutos até ficarem bem douradinhos.'
        ],
        tip: '"Aqueça levemente o leite, mas nunca ferva! Se o leite estiver muito quente, ele desativa o fermento. O ponto ideal é morno como banho de bebê."'
      },
      {
        id: 'torta-limao',
        title: 'Torta de Limão Especial',
        category: 'Comidas de Festa',
        emoji: '🥧',
        bg: '#EAF4DC',
        time: '50 min',
        portions: '10 porções',
        difficulty: 'Médio',
        isExclusive: true,
        desc: 'Base crocante com massa amanteigada, recheio cremoso azedinho e merengue dourado na medida certa.',
        ingredients: [
          { name: 'Biscoito maizena triturado', qty: '200g' },
          { name: 'Manteiga derretida', qty: '100g' },
          { name: 'Leite condensado', qty: '2 latas' },
          { name: 'Suco de limão taiti fresco', qty: '1/2 xícara' },
          { name: 'Creme de leite', qty: '1 caixinha' },
          { name: 'Claras de ovos', qty: '3 unidades' },
          { name: 'Açúcar para o suspiro', qty: '6 colheres (sopa)' },
          { name: 'Raspas de limão para decorar', qty: 'A gosto' }
        ],
        steps: [
          'Misture o biscoito triturado com a manteiga até formar uma farofa úmida. Forre o fundo e laterais de uma forma de fundo removível.',
          'Asse a massa por 10 minutos a 180°C e deixe esfriar.',
          'No liquidificador ou tigela, bata o leite condensado, o suco de limão e o creme de leite até engrossar naturalmente.',
          'Bata as claras em neve com o açúcar até formar picos firmes de merengue.',
          'Despeje o creme sobre a massa assada, cubra com o merengue e leve ao forno rapidamente ou use um maçarico culinário para dourar o topo.'
        ],
        tip: '"Use limões bem frescos e adicione raspas fininhas apenas da parte verde para não amargar o creme."'
      },
      {
        id: 'coxinha-cremosa',
        title: 'Coxinha Cremosa de Frango',
        category: 'Salgados',
        emoji: '🥟',
        bg: '#FBE8D0',
        time: '1h 10 min',
        portions: '20 unidades',
        difficulty: 'Avançado',
        isExclusive: false,
        desc: 'Massa aveludada cozida no caldo do frango com recheio bem temperadinho com catupiry.',
        ingredients: [
          { name: 'Caldo de cozimento do frango', qty: '3 xícaras' },
          { name: 'Farinha de trigo', qty: '3 xícaras' },
          { name: 'Manteiga', qty: '2 colheres (sopa)' },
          { name: 'Peito de frango cozido e desfiado', qty: '500g' },
          { name: 'Requeijão cremoso', qty: '200g' },
          { name: 'Cebola, alho, cheiro-verde e colorau', qty: 'A gosto' },
          { name: 'Farinha de rosca para empanar', qty: '2 xícaras' }
        ],
        steps: [
          'Ferva o caldo de frango com a manteiga e o sal. Quando levantar fervura, junte a farinha toda de uma vez.',
          'Mexa vigorosamente em fogo médio até a massa soltar totalmente do fundo da panela e formar uma bola lisa.',
          'Deixe amornar e sove por 3 minutos na bancada untada.',
          'Refogue o frango desfiado com cebola, alho e cheiro-verde bem miúdo.',
          'Abra porções de massa na palma da mão, coloque o frango e um pouquinho de requeijão, modele as coxinhas, passe em água gelada, na farinha de rosca e frite em óleo quente.'
        ],
        tip: '"Passar a coxinha em água gelada antes da farinha de rosca deixa a casquinha incrivelmente sequinha e crocante sem precisar usar ovos para empanar!"'
      },
      {
        id: 'bolo-milho',
        title: 'Bolo de Milho Cremoso da Roça',
        category: 'Bolos e Doces',
        emoji: '🌽',
        bg: '#FEF6D8',
        time: '50 min',
        portions: '10 porções',
        difficulty: 'Fácil',
        isExclusive: true,
        desc: 'Fica com consistência de pamonha no meio. Uma viagem direta para a infância no interior.',
        ingredients: [
          { name: 'Milho verde em conserva (ou espigas)', qty: '1 lata' },
          { name: 'Leite integral', qty: '1 lata (mesma medida)' },
          { name: 'Açúcar', qty: '1 lata' },
          { name: 'Flocão de milho / milharina', qty: '1/2 lata' },
          { name: 'Óleo vegetal', qty: '1/2 lata' },
          { name: 'Ovos inteiros', qty: '3 unidades' },
          { name: 'Coco ralado úmido', qty: '50g' },
          { name: 'Fermento químico', qty: '1 colher (sopa)' }
        ],
        steps: [
          'Bata o milho, o leite, os ovos, o açúcar e o óleo no liquidificador por cerca de 3 minutos.',
          'Acrescente o flocão de milho e bata mais um minuto.',
          'Junte o coco ralado e o fermento, mexendo apenas com uma colher.',
          'A massa fica bem líquida mesmo, não se assuste!',
          'Asse em forma untada a 180°C por cerca de 45 a 50 minutos até dourar por cima.'
        ],
        tip: '"Sirva esse bolo ainda morno com um cafezinho passado na hora. O meio cremoso fica irresistível!"'
      },
      {
        id: 'empadao-frango',
        title: 'Empadão da Vovó com Massa Podre',
        category: 'Salgados',
        emoji: '🥧',
        bg: '#F5E6D3',
        time: '1h 15 min',
        portions: '8 porções',
        difficulty: 'Médio',
        isExclusive: false,
        desc: 'Massa amanteigada que derrete no céu da boca, com recheio cremoso e generoso de azeitonas e milho.',
        ingredients: [
          { name: 'Farinha de trigo', qty: '400g' },
          { name: 'Manteiga gelada em cubos', qty: '200g' },
          { name: 'Gema de ovo', qty: '1 unidade' },
          { name: 'Água gelada', qty: '4 a 5 colheres (sopa)' },
          { name: 'Sal', qty: '1 colher (chá)' },
          { name: 'Recheio de frango cremoso', qty: '600g' }
        ],
        steps: [
          'Misture a farinha com o sal e a manteiga com a ponta dos dedos até formar uma farofa.',
          'Acrescente a gema e a água gelada aos poucos, apenas unindo a massa sem sovar.',
          'Deixe descansar na geladeira por 30 minutos envolvida em plástico filme.',
          'Abra 2/3 da massa e forre o fundo e laterais de um refratário. Adicione o recheio já frio.',
          'Abra o restante da massa, cubra o empadão, pincele com gema batida e asse a 200°C por 40 minutos.'
        ],
        tip: '"Nunca sove a massa podre! Apenas una os ingredientes para que o glúten não desenvolva e ela continue quebrando fofinha."'
      },
      {
        id: 'brigadeiro-panelinha',
        title: 'Brigadeiro Puxa-Puxa de Panela',
        category: 'Receitas da Vovó',
        emoji: '🍫',
        bg: '#EBDCD8',
        time: '25 min',
        portions: '6 porções',
        difficulty: 'Fácil',
        isExclusive: false,
        desc: 'O autêntico brigadeiro de colher feito em panela grossa, brilhoso e sem segredos industriais.',
        ingredients: [
          { name: 'Leite condensado de boa qualidade', qty: '1 lata' },
          { name: 'Cacau em pó 50% peneirado', qty: '3 colheres (sopa)' },
          { name: 'Manteiga de verdade', qty: '1 colher (sopa bem cheia)' },
          { name: 'Creme de leite fresco ou caixinha', qty: '100g' }
        ],
        steps: [
          'Em uma panela de fundo grosso, junte o leite condensado, a manteiga e o cacau em pó.',
          'Misture tudo com a espátula antes de ligar o fogo até dissolver as pelotinhas de cacau.',
          'Ligue o fogo em temperatura média-baixa e mexa sem parar em movimentos circulares.',
          'Quando começar a ferver, adicione o creme de leite para dar aquele brilho acetinado.',
          'Cozinhe até desgrudar do fundo da panela. Despeje num prato fundo untado com manteiga.'
        ],
        tip: '"O toque especial da Vovó é acrescentar uma pitadinha quase invisível de sal. Ela realça o sabor do chocolate!"'
      },
      {
        id: 'sonho-padaria',
        title: 'Sonho Recheado com Creme de Baunilha',
        category: 'Receitas da Vovó',
        emoji: '🥯',
        bg: '#F6EBDD',
        time: '1h 30 min',
        portions: '15 unidades',
        difficulty: 'Avançado',
        isExclusive: true,
        desc: 'Frito e sequinho, polvilhado com açúcar de confeiteiro e recheado com creme de confeiteiro artesanal.',
        ingredients: [
          { name: 'Farinha de trigo', qty: '500g' },
          { name: 'Fermento biológico seco', qty: '10g' },
          { name: 'Leite morno', qty: '200ml' },
          { name: 'Açúcar', qty: '4 colheres (sopa)' },
          { name: 'Gemas de ovos', qty: '3 unidades' },
          { name: 'Manteiga', qty: '2 colheres (sopa)' },
          { name: 'Creme de confeiteiro aromatizado com baunilha', qty: '400g' },
          { name: 'Açúcar de confeiteiro para polvilhar', qty: 'A gosto' }
        ],
        steps: [
          'Prepare uma esponja com o fermento, 2 colheres de farinha e um pouco de leite. Aguarde crescer.',
          'Junte os demais ingredientes e sove até obter uma massa elástica e macia.',
          'Modele pequenas bolinhas e deixe crescer por 1 hora até ficarem bem leves.',
          'Frite em óleo não muito quente (cerca de 160°C) para não ficar cru por dentro.',
          'Corte ao meio sem separar totalmente, recheie com fartura com o creme e polvilhe açúcar.'
        ],
        tip: '"Frite com fogo brando para que a massa cozinhe por completo até o coração do sonho."'
      }
    ];

    // Estado da Aplicação
    let appState = {
      currentScreen: 'inicio',
      selectedCategory: 'all',
      searchQuery: '',
      isLoggedIn: false,
      user: {
        name: 'Maria Silva',
        email: 'maria.silva@exemplo.com',
        isSubscribed: true
      },
      currentRecipeDetailId: 'bolo-cenoura',
      favoriteIds: ['bolo-cenoura']
    };

    // Navegação entre Telas
    function navTo(screenId) {
      appState.currentScreen = screenId;

      // Ocultar todas as telas
      document.querySelectorAll('.screen-view').forEach(view => {
        view.classList.remove('is-visible');
      });

      // Exibir a tela solicitada
      const target = document.getElementById(`view-${screenId}`);
      if (target) {
        target.classList.add('is-visible');
      }

      // Atualizar classe ativa na navbar
      document.querySelectorAll('.main-nav .nav-btn').forEach(btn => {
        btn.classList.remove('active');
      });

      const activeNavBtn = document.getElementById(`nav-btn-${screenId}`);
      if (activeNavBtn) {
        activeNavBtn.classList.add('active');
      }

      // Rolar para o topo suavemente
      window.scrollTo({ top: 0, behavior: 'smooth' });

      // Se navegou para o catálogo, renderizar lista atualizada
      if (screenId === 'catalogo') {
        renderCatalog();
      }
    }

    // Filtrar categoria diretamente a partir de atalhos
    function filterAndOpen(categoryName) {
      appState.selectedCategory = categoryName;
      appState.searchQuery = '';
      const input = document.getElementById('recipe-search-input');
      if (input) input.value = '';

      navTo('catalogo');

      // Atualizar botões de categoria
      document.querySelectorAll('.cat-pill').forEach(btn => {
        if (btn.textContent.includes(categoryName)) {
          btn.classList.add('active');
        } else {
          btn.classList.remove('active');
        }
      });
      renderCatalog();
    }

    // Renderizar Catálogo de Receitas
    function renderCatalog() {
      const container = document.getElementById('recipes-catalog-grid');
      const countEl = document.getElementById('catalog-count');
      if (!container) return;

      const q = appState.searchQuery.toLowerCase().trim();
      const cat = appState.selectedCategory;

      const filtered = RECIPES_DATA.filter(recipe => {
        const matchesCat = (cat === 'all' || recipe.category === cat);
        const matchesSearch = !q || 
          recipe.title.toLowerCase().includes(q) || 
          recipe.desc.toLowerCase().includes(q) ||
          recipe.category.toLowerCase().includes(q) ||
          recipe.ingredients.some(i => i.name.toLowerCase().includes(q));
        return matchesCat && matchesSearch;
      });

      if (countEl) {
        countEl.textContent = `Mostrando ${filtered.length} de ${RECIPES_DATA.length} receitas encontradas`;
      }

      if (filtered.length === 0) {
        container.innerHTML = `
          <div style="grid-column: 1 / -1; text-align: center; padding: 3rem 1rem; background: #FFFDF9; border: 2px dashed var(--color-border); border-radius: 14px;">
            <span style="font-size: 3rem;">🔍👵</span>
            <h3 style="color: var(--accent); margin: 0.8rem 0 0.3rem;">Nenhuma receitinha encontrada</h3>
            <p style="color: var(--color-coffee-muted); margin: 0 0 1rem;">Tente pesquisar com outro nome ou escolher outra categoria.</p>
            <button class="btn-vovo-secondary" onclick="resetFilter()">Limpar pesquisa</button>
          </div>
        `;
        return;
      }

      container.innerHTML = filtered.map(recipe => {
        const isEx = recipe.isExclusive;
        const badgeHtml = isEx
          ? `<span class="badge-pill badge-lock" style="position: absolute; top: 12px; right: 12px; z-index: 3;">🔒 Exclusiva</span>`
          : `<span class="badge-pill badge-free" style="position: absolute; top: 12px; right: 12px;">🌱 Gratuita</span>`;

        const overlayHtml = isEx
          ? `<div class="exclusive-overlay">
              <span style="font-size: 1.8rem; margin-bottom: 0.2rem;">🔒</span>
              <strong style="font-size: 0.95rem;">Exclusiva para Assinantes</strong>
              <span style="font-size: 0.78rem; opacity: 0.9; margin-top: 0.2rem;">Caderno Secreto da Vovó</span>
            </div>`
          : '';

        const actionBtn = isEx
          ? `<button class="btn-vovo-secondary" style="width: 100%; justify-content: center;" onclick="showExclusiveModal('${escapeHtml(recipe.title)}')">
               🔒 Assinar para ver receita
             </button>`
          : `<button class="btn-vovo-primary" style="width: 100%; justify-content: center;" onclick="openRecipeDetail('${recipe.id}')">
               Ver receita completa 📖
             </button>`;

        return `
          <div class="vovo-card">
            <div class="recipe-art" style="background: ${recipe.bg};">
              <div class="${isEx ? 'recipe-art blurred' : ''}" style="width: 100%; height: 100%; display: flex; align-items: center; justify-content: center;">
                ${recipe.emoji}
              </div>
              ${overlayHtml}
              ${badgeHtml}
            </div>
            <div style="padding: 1.2rem; display: flex; flex-direction: column; flex-grow: 1;">
              <span style="font-size: 0.8rem; color: var(--color-coffee-muted); font-weight: 600;">${recipe.category}</span>
              <h3 style="font-size: 1.15rem; margin: 0.3rem 0 0.4rem; color: var(--accent); line-height: 1.25;">${recipe.title}</h3>
              <p style="font-size: 0.86rem; color: var(--color-coffee-muted); margin: 0 0 1rem; flex-grow: 1; line-height: 1.45;">
                ${recipe.desc}
              </p>
              <div style="display: flex; justify-content: space-between; align-items: center; font-size: 0.8rem; color: var(--color-coffee); margin-bottom: 1rem; padding-top: 0.5rem; border-top: 1px dashed var(--color-border);">
                <span>⏱️ ${recipe.time}</span>
                <span>🍽️ ${recipe.portions}</span>
                <span>⭐ ${recipe.difficulty}</span>
              </div>
              ${actionBtn}
            </div>
          </div>
        `;
      }).join('');
    }

    // Filtros de busca
    function setCategoryFilter(category, buttonEl) {
      appState.selectedCategory = category;
      document.querySelectorAll('.cat-pill').forEach(btn => btn.classList.remove('active'));
      if (buttonEl) buttonEl.classList.add('active');
      renderCatalog();
    }

    function applyFilter() {
      const input = document.getElementById('recipe-search-input');
      appState.searchQuery = input ? input.value : '';
      renderCatalog();
    }

    function resetFilter() {
      appState.selectedCategory = 'all';
      appState.searchQuery = '';
      const input = document.getElementById('recipe-search-input');
      if (input) input.value = '';
      document.querySelectorAll('.cat-pill').forEach((btn, idx) => {
        if (idx === 0) btn.classList.add('active');
        else btn.classList.remove('active');
      });
      renderCatalog();
    }

    // Tela de Detalhe de Receita
    function openRecipeDetail(recipeId) {
      const recipe = RECIPES_DATA.find(r => r.id === recipeId);
      if (!recipe) return;

      appState.currentRecipeDetailId = recipeId;

      document.getElementById('detail-title').textContent = recipe.title;
      document.getElementById('detail-desc').textContent = recipe.desc;
      document.getElementById('detail-category').textContent = recipe.category;
      document.getElementById('detail-time').textContent = `⏱️ ${recipe.time}`;
      document.getElementById('detail-portions').textContent = `🍽️ ${recipe.portions}`;
      document.getElementById('detail-difficulty').textContent = `⭐ ${recipe.difficulty}`;
      document.getElementById('detail-hero-art').textContent = recipe.emoji;
      document.getElementById('detail-hero-art').style.backgroundColor = recipe.bg;

      // Badge
      const badgeEl = document.getElementById('detail-badge');
      if (recipe.isExclusive) {
        badgeEl.className = 'badge-pill badge-lock';
        badgeEl.textContent = '🔒 Exclusiva';
      } else {
        badgeEl.className = 'badge-pill badge-free';
        badgeEl.textContent = '🌱 Gratuita';
      }

      // Tabela de ingredientes
      const tbody = document.getElementById('detail-ingredients-tbody');
      tbody.innerHTML = recipe.ingredients.map(ing => `
        <tr>
          <td style="font-weight: 600; color: var(--color-coffee);">${escapeHtml(ing.name)}</td>
          <td style="color: var(--color-coffee-muted);">${escapeHtml(ing.qty)}</td>
        </tr>
      `).join('');

      // Passos
      const stepsList = document.getElementById('detail-steps-list');
      stepsList.innerHTML = recipe.steps.map(step => `
        <li style="line-height: 1.55;">${escapeHtml(step)}</li>
      `).join('');

      // Dica da vovó
      document.getElementById('detail-tip').textContent = recipe.tip || '"O ingrediente secreto é sempre fazer com amor!"';

      // Atualizar estado do botão favoritar
      updateFavoriteButtonState();

      navTo('receita');
    }

    // Favoritar Receita
    function toggleFavorite(btn) {
      const curId = appState.currentRecipeDetailId;
      const idx = appState.favoriteIds.indexOf(curId);
      if (idx >= 0) {
        appState.favoriteIds.splice(idx, 1);
        showToast('Receita removida dos favoritos!');
      } else {
        appState.favoriteIds.push(curId);
        showToast('Receita guardada nos seus favoritos! ❤️');
      }
      updateFavoriteButtonState();
      updateAccountFavoritesDisplay();
    }

    function updateFavoriteButtonState() {
      const isFav = appState.favoriteIds.includes(appState.currentRecipeDetailId);
      const textSpan = document.querySelector('.fav-text');
      if (textSpan) {
        textSpan.textContent = isFav ? 'Salva no Coração' : 'Favoritar';
      }
    }

    function shareRecipe() {
      navigator.clipboard ? navigator.clipboard.writeText(window.location.href) : null;
      showToast('Link da receita copiado para compartilhar com quem você ama! 💌');
    }

    // Modal de Receita Exclusiva
    function showExclusiveModal(recipeTitle) {
      const descEl = document.getElementById('modal-exclusive-desc');
      if (descEl) {
        descEl.innerHTML = `A receita de <strong>"${escapeHtml(recipeTitle)}"</strong> faz parte do Caderno Secreto da Vovó Lili.`;
      }
      const modal = document.getElementById('modal-exclusive');
      if (modal) modal.classList.add('show');
    }

    function closeExclusiveModal() {
      const modal = document.getElementById('modal-exclusive');
      if (modal) modal.classList.remove('show');
    }

    // Fluxo de Assinatura
    function subscribeNowFlow() {
      if (!appState.isLoggedIn) {
        showToast('Faça login ou crie sua conta para concluir a assinatura!');
        navTo('login');
      } else {
        showToast('Você já é assinante do plano Netinho Querido! Aproveite ❤️');
        navTo('catalogo');
      }
    }

    // Login / Abas e Ações
    function switchAuthTab(tab) {
      const btnIn = document.getElementById('tab-btn-signin');
      const btnUp = document.getElementById('tab-btn-signup');
      const formIn = document.getElementById('form-signin');
      const formUp = document.getElementById('form-signup');

      if (tab === 'signin') {
        btnIn.style.borderBottomColor = 'var(--accent)';
        btnIn.style.color = 'var(--accent)';
        btnIn.style.fontWeight = '700';
        btnUp.style.borderBottomColor = 'transparent';
        btnUp.style.color = 'var(--color-coffee-muted)';
        btnUp.style.fontWeight = '600';
        formIn.style.display = 'block';
        formUp.style.display = 'none';
      } else {
        btnUp.style.borderBottomColor = 'var(--accent)';
        btnUp.style.color = 'var(--accent)';
        btnUp.style.fontWeight = '700';
        btnIn.style.borderBottomColor = 'transparent';
        btnIn.style.color = 'var(--color-coffee-muted)';
        btnIn.style.fontWeight = '600';
        formUp.style.display = 'block';
        formIn.style.display = 'none';
      }
    }

    function handleSignIn(e) {
      e.preventDefault();
      const email = document.getElementById('signin-email').value;
      appState.isLoggedIn = true;
      appState.user.email = email;
      appState.user.name = email.split('@')[0].replace('.', ' ').toUpperCase();

      applyLoginState();
      showToast('Bem-vindo(a) à cozinha da Vovó! Entrou com sucesso.');
    }

    function handleSignUp(e) {
      e.preventDefault();
      const name = document.getElementById('signup-name').value;
      const email = document.getElementById('signup-email').value;
      const pass = document.getElementById('signup-pass').value;
      const passConf = document.getElementById('signup-pass-confirm').value;

      if (pass !== passConf) {
        alert('As senhas não coincidem. Por favor, verifique!');
        return;
      }

      appState.isLoggedIn = true;
      appState.user.name = name;
      appState.user.email = email;
      applyLoginState();
      showToast('Conta criada com sucesso! Seja bem-vindo(a) à família!');
    }

    function applyLoginState() {
      // Atualizar Navbar
      const navLoginBtn = document.getElementById('nav-btn-login');
      if (navLoginBtn) {
        navLoginBtn.innerHTML = '👵 Minha Conta';
      }

      // Alternar visualização da tela login
      document.getElementById('auth-forms-container').style.display = 'none';
      document.getElementById('account-logged-container').style.display = 'block';
      document.getElementById('user-display-name').textContent = `Olá, ${appState.user.name}!`;

      updateAccountFavoritesDisplay();
    }

    function handleSignOut() {
      appState.isLoggedIn = false;
      const navLoginBtn = document.getElementById('nav-btn-login');
      if (navLoginBtn) {
        navLoginBtn.innerHTML = '👤 Entrar';
      }
      document.getElementById('auth-forms-container').style.display = 'block';
      document.getElementById('account-logged-container').style.display = 'none';
      showToast('Você saiu da conta. Volte logo para um cafezinho! ☕');
    }

    function updateAccountFavoritesDisplay() {
      const box = document.getElementById('favorites-box');
      if (!box) return;

      if (appState.favoriteIds.length === 0) {
        box.innerHTML = 'Você ainda não salvou receitas. Navegue no catálogo e clique em "Favoritar"!';
      } else {
        const names = appState.favoriteIds
          .map(id => {
            const r = RECIPES_DATA.find(x => x.id === id);
            return r ? `<strong>${r.title}</strong>` : null;
          })
          .filter(Boolean)
          .join(', ');
        box.innerHTML = `Suas receitas queridas: ${names}.`;
      }
    }

    // Formulário Dinâmico: Cadastrar Receita
    function addIngredientRow() {
      const list = document.getElementById('ingredients-dynamic-list');
      if (!list) return;

      const row = document.createElement('div');
      row.className = 'ingredient-row';
      row.style.cssText = 'display: flex; gap: 0.6rem; align-items: center;';
      row.innerHTML = `
        <input type="text" placeholder="Nome do ingrediente" class="input ing-name" required style="flex: 2; border: 1px solid var(--color-border); border-radius: 8px; padding: 0.55rem;">
        <input type="text" placeholder="Qtd" class="input ing-qty" required style="flex: 1; border: 1px solid var(--color-border); border-radius: 8px; padding: 0.55rem;">
        <input type="text" placeholder="Unidade" class="input ing-unit" required style="flex: 1; border: 1px solid var(--color-border); border-radius: 8px; padding: 0.55rem;">
        <button type="button" onclick="removeIngredientRow(this)" style="background: none; border: none; font-size: 1.2rem; cursor: pointer; color: #C0392B;" title="Remover">❌</button>
      `;
      list.appendChild(row);
    }

    function removeIngredientRow(btn) {
      const rows = document.querySelectorAll('.ingredient-row');
      if (rows.length <= 1) {
        alert('A receita precisa de pelo menos 1 ingrediente!');
        return;
      }
      btn.closest('.ingredient-row').remove();
    }

    function handleCadastrarReceita(e) {
      e.preventDefault();

      const title = document.getElementById('rec-title').value;
      const category = document.getElementById('rec-category').value;
      const desc = document.getElementById('rec-desc').value;
      const time = document.getElementById('rec-time').value;
      const portions = document.getElementById('rec-portions').value;
      const diff = document.getElementById('rec-diff').value;
      const prep = document.getElementById('rec-prep').value;
      const isExclusive = document.getElementById('rec-exclusive').checked;

      // Coletar ingredientes
      const ingRows = document.querySelectorAll('.ingredient-row');
      const ingredients = [];
      ingRows.forEach(row => {
        const name = row.querySelector('.ing-name').value;
        const qty = row.querySelector('.ing-qty').value;
        const unit = row.querySelector('.ing-unit').value;
        if (name) {
          ingredients.push({ name, qty: `${qty} ${unit}`.trim() });
        }
      });

      // Quebrar passos
      const steps = prep.split('\n').filter(s => s.trim().length > 0);

      // Inserir receita no início da lista local
      const newId = 'rec-' + Date.now();
      const emojis = ['🍲', '🥘', '🥧', '🥞', '🍮', '🥟', '🥨'];
      const randomEmoji = emojis[Math.floor(Math.random() * emojis.length)];

      RECIPES_DATA.unshift({
        id: newId,
        title,
        category,
        emoji: randomEmoji,
        bg: '#FDF2E9',
        time,
        portions,
        difficulty: diff,
        isExclusive,
        desc,
        ingredients,
        steps,
        tip: '"Receita caseira enviada com carinho pela nossa comunidade de netinhos e netinhas!"'
      });

      // Reset form
      document.getElementById('form-cadastrar-receita').reset();

      // Toast e navegação
      showToast('Receita enviada com amor! Ela já está disponível no catálogo de teste.');
      navTo('catalogo');
    }

    // Modal de Informações Institucionais
    function openInfoModal(type) {
      const titleEl = document.getElementById('modal-info-title');
      const bodyEl = document.getElementById('modal-info-body');

      if (type === 'sobre') {
        titleEl.textContent = 'Sobre a Vovó Lili';
        bodyEl.innerHTML = `
          <p>Dona Lili tem 76 anos, mãe de 4 filhos e avó de 9 netos. Passou grande parte de sua vida na cozinha de uma fazenda acolhedora no interior paulista, onde aprendeu que o calor de uma refeição feita com carinho é o melhor remédio para qualquer dia cansativo.</p>
          <p>O site <strong>Receitas da Vovó Lili</strong> nasceu do desejo de seus netos de digitalizar o lendário caderno de capa florida e folhas amareladas da vovó, para que seus truques e temperos nunca se perdessem.</p>
        `;
      } else if (type === 'contato') {
        titleEl.textContent = 'Contato & Recados';
        bodyEl.innerHTML = `
          <p>Quer mandar uma cartinha carinhosa ou sugerir uma receita antiga da sua bisavó?</p>
          <p><strong>E-mail:</strong> vovolili@receitasdavovo.exemplo.com<br>
          <strong>Endereço da Cozinha:</strong> Rua das Hortênsias, 120 — Vila Afeto</p>
          <p>A vovó costuma responder todas as cartas aos domingos à tarde, logo após o café!</p>
        `;
      } else if (type === 'termos') {
        titleEl.textContent = 'Termos de Uso';
        bodyEl.innerHTML = `
          <p>1. Todas as receitas compartilhadas são de uso doméstico e familiar.<br>
          2. Não é permitido republicar o caderno de receitas exclusivo em outros portais comerciais.<br>
          3. O cancelamento da assinatura pode ser realizado a qualquer momento pelo painel Minha Conta sem multas.</p>
        `;
      } else if (type === 'privacidade') {
        titleEl.textContent = 'Política de Privacidade';
        bodyEl.innerHTML = `
          <p>Nós respeitamos profundamente sua privacidade. Seus dados cadastrais (como e-mail e nome) são usados única e exclusivamente para entregar novidades da vovó e manter seu acesso de assinante ativo.</p>
          <p>Nenhum dado é vendido para terceiros. Aqui o único ingrediente comercializado é o amor pela boa comida!</p>
        `;
      }

      document.getElementById('modal-info').classList.add('show');
    }

    function closeInfoModal() {
      document.getElementById('modal-info').classList.remove('show');
    }

    // Toast Helper
    let toastTimeout;
    function showToast(message) {
      const toast = document.getElementById('app-toast');
      const text = document.getElementById('toast-text');
      if (!toast || !text) return;

      text.textContent = message;
      toast.classList.add('show');

      clearTimeout(toastTimeout);
      toastTimeout = setTimeout(() => {
        toast.classList.remove('show');
      }, 3500);
    }

    // Utility: Escape HTML
    function escapeHtml(str) {
      if (!str) return '';
      return String(str)
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#39;');
    }

    // Fechar modais ao clicar fora
    window.addEventListener('click', (e) => {
      const modExc = document.getElementById('modal-exclusive');
      const modInf = document.getElementById('modal-info');
      if (e.target === modExc) closeExclusiveModal();
      if (e.target === modInf) closeInfoModal();
    });

    // Inicialização ao carregar a página
    document.addEventListener('DOMContentLoaded', () => {
      // Iniciar na tela de início
      navTo('inicio');
      // Pré-renderizar detalhe padrão
      openRecipeDetail('bolo-cenoura');
      // Retornar à tela de início inicial
      navTo('inicio');
    });
  </script>
<script>
/* Skip artifact shell — fixed helpers served beside every artifact. */
(function () {
  "use strict";

  var fmt = {
    num: function (v, opts) { return new Intl.NumberFormat("pt-BR", opts || {}).format(v); },
    brl: function (v) { return new Intl.NumberFormat("pt-BR", { style: "currency", currency: "BRL" }).format(v); },
    pct: function (v) { return new Intl.NumberFormat("pt-BR", { style: "percent", maximumFractionDigits: 1 }).format(v); }
  };

  // axisFmt keeps axis tick labels short (compact notation) so long values
  // (e.g. full BRL amounts) never clip against the plot edge.
  function axisFmt(v) {
    return fmt.num(v, { notation: "compact", maximumFractionDigits: 1 });
  }

  // format accepts a function OR one of the fmt names ("num" | "brl" | "pct").
  function coerceFormat(spec) {
    if (typeof spec === "function") return spec;
    if (typeof spec === "string" && fmt[spec]) return fmt[spec];
    return function (v) { return fmt.num(v); };
  }

  function accent() {
    return getComputedStyle(document.documentElement).getPropertyValue("--accent").trim() || "#2563eb";
  }
  function mutedColor() {
    return getComputedStyle(document.documentElement).getPropertyValue("--text-muted").trim() || "#5b6472";
  }
  function svgEl(tag, attrs) {
    var el = document.createElementNS("http://www.w3.org/2000/svg", tag);
    for (var k in attrs) el.setAttribute(k, attrs[k]);
    return el;
  }
  function frame(el, w, h) {
    var svg = svgEl("svg", { viewBox: "0 0 " + w + " " + h, role: "img" });
    el.innerHTML = "";
    el.appendChild(svg);
    return svg;
  }

  // maxOf guards the axis scale: empty values would give -Infinity (truthy,
  // so "|| 1" can't catch it) and a non-positive max would flip the chart.
  function maxOf(values) {
    var m = values.length ? Math.max.apply(null, values) : 0;
    return m > 0 ? m : 1;
  }

  // bar(el, {labels:[], values:[], color?, format?}) — vertical bar chart.
  function bar(el, cfg) {
    var W = 640, H = 280, padL = 46, padB = 30, padT = 12;
    var svg = frame(el, W, H);
    var max = maxOf(cfg.values);
    var n = cfg.values.length;
    var plotW = W - padL - 12, plotH = H - padT - padB;
    var step = plotW / n, bw = Math.min(step * 0.62, 64);
    var color = cfg.color || accent();
    var f = coerceFormat(cfg.format);
    for (var g = 0; g <= 4; g++) {
      var gy = padT + plotH - (plotH * g) / 4;
      svg.appendChild(svgEl("line", { x1: padL, y1: gy, x2: W - 12, y2: gy, stroke: "currentColor", "stroke-opacity": 0.08 }));
      var lbl = svgEl("text", { x: padL - 8, y: gy + 4, "text-anchor": "end", "font-size": 10, fill: mutedColor() });
      lbl.textContent = axisFmt((max * g) / 4);
      svg.appendChild(lbl);
    }
    cfg.values.forEach(function (v, i) {
      var bh = Math.max(0, (v / max) * plotH);
      var x = padL + i * step + (step - bw) / 2;
      var y = padT + plotH - bh;
      var r = svgEl("rect", { x: x, y: y, width: bw, height: bh, rx: 4, fill: color });
      var t = svgEl("title", {});
      t.textContent = cfg.labels[i] + ": " + f(v);
      r.appendChild(t);
      svg.appendChild(r);
      var tx = svgEl("text", { x: x + bw / 2, y: H - 10, "text-anchor": "middle", "font-size": 11, fill: mutedColor() });
      tx.textContent = cfg.labels[i];
      svg.appendChild(tx);
    });
  }

  // line(el, {labels:[], values:[], color?, format?}) — single-series line.
  function line(el, cfg) {
    var W = 640, H = 280, padL = 46, padB = 30, padT = 12;
    var svg = frame(el, W, H);
    var max = maxOf(cfg.values);
    var n = cfg.values.length;
    var plotW = W - padL - 16, plotH = H - padT - padB;
    var color = cfg.color || accent();
    var f = coerceFormat(cfg.format);
    for (var g = 0; g <= 4; g++) {
      var gy = padT + plotH - (plotH * g) / 4;
      svg.appendChild(svgEl("line", { x1: padL, y1: gy, x2: W - 16, y2: gy, stroke: "currentColor", "stroke-opacity": 0.08 }));
      var lbl = svgEl("text", { x: padL - 8, y: gy + 4, "text-anchor": "end", "font-size": 10, fill: mutedColor() });
      lbl.textContent = axisFmt((max * g) / 4);
      svg.appendChild(lbl);
    }
    var pts = cfg.values.map(function (v, i) {
      var x = padL + (n === 1 ? plotW / 2 : (plotW * i) / (n - 1));
      var y = padT + plotH - (v / max) * plotH;
      return [x, y];
    });
    var d = pts.map(function (p, i) { return (i ? "L" : "M") + p[0].toFixed(1) + " " + p[1].toFixed(1); }).join(" ");
    svg.appendChild(svgEl("path", { d: d, fill: "none", stroke: color, "stroke-width": 2, "stroke-linejoin": "round" }));
    pts.forEach(function (p, i) {
      var c = svgEl("circle", { cx: p[0], cy: p[1], r: 3.5, fill: color });
      var t = svgEl("title", {});
      t.textContent = cfg.labels[i] + ": " + f(cfg.values[i]);
      c.appendChild(t);
      svg.appendChild(c);
      var tx = svgEl("text", { x: p[0], y: H - 10, "text-anchor": "middle", "font-size": 11, fill: mutedColor() });
      tx.textContent = cfg.labels[i];
      svg.appendChild(tx);
    });
  }

  // donut(el, {labels:[], values:[], colors?}) — donut with center total.
  function donut(el, cfg) {
    var W = 320, H = 280, cx = W / 2, cy = H / 2, R = 92, r = 58;
    var svg = frame(el, W, H);
    var total = cfg.values.reduce(function (a, b) { return a + b; }, 0) || 1;
    var palette = cfg.colors || [accent(), "#1baf7a", "#eda100", "#e34948", "#4a3aa7", "#e87ba4"];
    var a0 = -Math.PI / 2;
    cfg.values.forEach(function (v, i) {
      var a1 = a0 + (v / total) * Math.PI * 2;
      var large = a1 - a0 > Math.PI ? 1 : 0;
      var p = ["M", cx + R * Math.cos(a0), cy + R * Math.sin(a0),
        "A", R, R, 0, large, 1, cx + R * Math.cos(a1), cy + R * Math.sin(a1),
        "L", cx + r * Math.cos(a1), cy + r * Math.sin(a1),
        "A", r, r, 0, large, 0, cx + r * Math.cos(a0), cy + r * Math.sin(a0), "Z"].join(" ");
      var path = svgEl("path", { d: p, fill: palette[i % palette.length] });
      var t = svgEl("title", {});
      t.textContent = cfg.labels[i] + ": " + fmt.num(v) + " (" + fmt.pct(v / total) + ")";
      path.appendChild(t);
      svg.appendChild(path);
      a0 = a1;
    });
    var center = svgEl("text", { x: cx, y: cy + 5, "text-anchor": "middle", "font-size": 20, "font-weight": 650, fill: "currentColor" });
    center.textContent = fmt.num(total);
    svg.appendChild(center);
  }

  window.skipShell = { fmt: fmt };
  window.skipChart = { bar: bar, line: line, donut: donut };
})();

</script>
</body>
</html>