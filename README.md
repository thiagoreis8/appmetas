[meu_plano_de_vida.html](https://github.com/user-attachments/files/27841918/meu_plano_de_vida.html)
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Meu Plano de Vida</title>
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;500;600;700;800&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet">
<style>
:root {
  --bg: #0d0f14;
  --bg2: #13161e;
  --bg3: #1a1e28;
  --card: #1e2230;
  --border: rgba(255,255,255,0.07);
  --text: #eef0f5;
  --muted: #6b7280;
  --accent: #4f9cf9;
  --accent2: #7c3aed;
  --green: #22c55e;
  --red: #ef4444;
  --yellow: #f59e0b;
  --pink: #ec4899;
  --purple: #a855f7;
  --teal: #14b8a6;
}
* { box-sizing: border-box; margin: 0; padding: 0; }
body {
  font-family: 'DM Sans', sans-serif;
  background: var(--bg);
  color: var(--text);
  min-height: 100vh;
  overflow-x: hidden;
}
h1,h2,h3 { font-family: 'Syne', sans-serif; }

/* NAV */
.nav {
  position: fixed; top: 0; left: 0; right: 0; z-index: 100;
  background: rgba(13,15,20,0.85);
  backdrop-filter: blur(20px);
  border-bottom: 1px solid var(--border);
  display: flex; align-items: center; justify-content: space-between;
  padding: 0 24px; height: 60px;
}
.nav-logo { font-family: 'Syne', sans-serif; font-size: 16px; font-weight: 700; color: var(--text); letter-spacing: -0.02em; }
.nav-logo span { color: var(--accent); }
.nav-tabs { display: flex; gap: 2px; }
.nav-tab {
  font-size: 12px; font-weight: 500; padding: 6px 14px;
  border-radius: 8px; cursor: pointer; color: var(--muted);
  border: none; background: transparent; transition: all .2s;
  font-family: 'DM Sans', sans-serif;
}
.nav-tab:hover { color: var(--text); background: rgba(255,255,255,0.05); }
.nav-tab.active { color: var(--text); background: rgba(79,156,249,0.12); }
.nav-date { font-size: 12px; color: var(--muted); }

/* MAIN */
.main { padding: 80px 24px 40px; max-width: 900px; margin: 0 auto; }
.page { display: none; }
.page.active { display: block; animation: fadeIn .3s ease; }
@keyframes fadeIn { from { opacity:0; transform:translateY(8px); } to { opacity:1; transform:translateY(0); } }

/* HERO */
.hero { margin-bottom: 32px; }
.hero-greeting { font-size: 13px; color: var(--muted); margin-bottom: 6px; letter-spacing: 0.05em; text-transform: uppercase; }
.hero-title { font-size: 32px; font-weight: 800; line-height: 1.1; letter-spacing: -0.03em; margin-bottom: 8px; }
.hero-title span { color: var(--accent); }
.hero-sub { font-size: 14px; color: var(--muted); line-height: 1.6; }

/* GRID */
.grid2 { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; margin-bottom: 14px; }
.grid3 { display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 14px; margin-bottom: 14px; }
.grid1 { margin-bottom: 14px; }

/* CARDS */
.card {
  background: var(--card);
  border: 1px solid var(--border);
  border-radius: 16px;
  padding: 20px;
  position: relative;
  overflow: hidden;
}
.card-label { font-size: 11px; color: var(--muted); text-transform: uppercase; letter-spacing: 0.08em; margin-bottom: 8px; }
.card-value { font-family: 'Syne', sans-serif; font-size: 26px; font-weight: 700; letter-spacing: -0.02em; }
.card-sub { font-size: 12px; color: var(--muted); margin-top: 4px; }
.card-accent { position: absolute; top: 0; right: 0; width: 60px; height: 60px; border-radius: 0 16px 0 60px; opacity: 0.15; }

/* SECTION TITLE */
.sec-title {
  font-family: 'Syne', sans-serif;
  font-size: 13px; font-weight: 600;
  letter-spacing: 0.06em; text-transform: uppercase;
  color: var(--muted); margin: 28px 0 14px;
  display: flex; align-items: center; gap: 10px;
}
.sec-title::after { content:''; flex:1; height:1px; background:var(--border); }

/* DEBT CARDS */
.debt-card {
  background: var(--card);
  border: 1px solid var(--border);
  border-radius: 14px;
  padding: 16px 20px;
  margin-bottom: 10px;
  transition: border-color .2s;
}
.debt-card:hover { border-color: rgba(255,255,255,0.15); }
.debt-header { display: flex; align-items: center; justify-content: space-between; margin-bottom: 12px; }
.debt-name { font-size: 14px; font-weight: 500; }
.debt-bank { font-size: 11px; color: var(--muted); margin-top: 2px; }
.badge {
  font-size: 10px; font-weight: 600; padding: 3px 10px;
  border-radius: 20px; letter-spacing: 0.04em;
}
.badge-red { background: rgba(239,68,68,.15); color: #f87171; }
.badge-yellow { background: rgba(245,158,11,.15); color: #fbbf24; }
.badge-green { background: rgba(34,197,94,.15); color: #4ade80; }
.badge-blue { background: rgba(79,156,249,.15); color: #7db8fb; }
.debt-row { display: flex; justify-content: space-between; align-items: center; }
.debt-amount { font-family: 'Syne', sans-serif; font-size: 22px; font-weight: 700; }
.debt-info { font-size: 12px; color: var(--muted); text-align: right; }
.progress-wrap { margin-top: 12px; }
.progress-label { display: flex; justify-content: space-between; font-size: 11px; color: var(--muted); margin-bottom: 6px; }
.progress-bar { height: 5px; border-radius: 3px; background: rgba(255,255,255,0.06); overflow: hidden; }
.progress-fill { height: 100%; border-radius: 3px; transition: width 1s ease; }
.debt-action { font-size: 11px; color: var(--muted); margin-top: 10px; padding-top: 10px; border-top: 1px solid var(--border); line-height: 1.5; }
.debt-action b { color: var(--accent); font-weight: 500; }

/* CHECKBOX STEPS */
.step-list { list-style: none; }
.step-item {
  display: flex; gap: 14px; align-items: flex-start;
  padding: 12px 0; border-bottom: 1px solid var(--border);
}
.step-item:last-child { border-bottom: none; }
.step-check {
  width: 20px; height: 20px; border-radius: 6px;
  border: 1.5px solid var(--border); cursor: pointer;
  flex-shrink: 0; margin-top: 1px; transition: all .15s;
  display: flex; align-items: center; justify-content: center;
  font-size: 11px;
}
.step-check.done { background: var(--green); border-color: var(--green); }
.step-check.done::after { content: '✓'; color: #0d0f14; font-weight: 700; }
.step-text { flex: 1; }
.step-title { font-size: 13px; font-weight: 500; line-height: 1.4; }
.step-title.done-text { text-decoration: line-through; color: var(--muted); }
.step-desc { font-size: 12px; color: var(--muted); margin-top: 3px; line-height: 1.5; }
.step-tag { font-size: 10px; padding: 2px 8px; border-radius: 10px; margin-top: 5px; display: inline-block; font-weight: 500; }

/* GOALS */
.goal-card {
  background: var(--card);
  border: 1px solid var(--border);
  border-radius: 14px;
  padding: 20px;
  margin-bottom: 12px;
}
.goal-header { display: flex; gap: 14px; align-items: flex-start; margin-bottom: 12px; }
.goal-icon { font-size: 28px; flex-shrink: 0; }
.goal-title { font-family: 'Syne', sans-serif; font-size: 16px; font-weight: 700; margin-bottom: 4px; }
.goal-desc { font-size: 12px; color: var(--muted); line-height: 1.6; }
.goal-meta { display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px; margin-top: 14px; padding-top: 14px; border-top: 1px solid var(--border); }
.goal-meta-item { }
.gml { font-size: 10px; color: var(--muted); text-transform: uppercase; letter-spacing: 0.05em; margin-bottom: 3px; }
.gmv { font-size: 13px; font-weight: 500; }

/* TIMELINE */
.timeline { position: relative; padding-left: 20px; }
.timeline::before { content:''; position:absolute; left:6px; top:0; bottom:0; width:1px; background:var(--border); }
.tl-item { position: relative; padding: 0 0 24px 24px; }
.tl-item:last-child { padding-bottom: 0; }
.tl-dot {
  position: absolute; left: -14px; top: 2px;
  width: 14px; height: 14px; border-radius: 50%;
  border: 2px solid var(--bg);
  flex-shrink: 0;
}
.tl-month { font-size: 11px; font-weight: 600; color: var(--muted); text-transform: uppercase; letter-spacing: 0.06em; margin-bottom: 4px; }
.tl-title { font-size: 14px; font-weight: 500; margin-bottom: 4px; }
.tl-desc { font-size: 12px; color: var(--muted); line-height: 1.6; }
.tl-tags { display: flex; flex-wrap: wrap; gap: 5px; margin-top: 6px; }
.tl-tag { font-size: 10px; padding: 2px 8px; border-radius: 10px; font-weight: 500; }

/* RAQUEL */
.raquel-card {
  background: linear-gradient(135deg, rgba(168,85,247,0.08), rgba(236,72,153,0.08));
  border: 1px solid rgba(168,85,247,0.2);
  border-radius: 14px; padding: 20px; margin-bottom: 12px;
}
.raquel-title { font-family: 'Syne', sans-serif; font-size: 15px; font-weight: 700; margin-bottom: 8px; }
.raquel-desc { font-size: 13px; color: rgba(238,240,245,0.7); line-height: 1.6; margin-bottom: 12px; }

/* ORCAMENTO */
.orc-row {
  display: flex; justify-content: space-between; align-items: center;
  padding: 10px 0; border-bottom: 1px solid var(--border); font-size: 13px;
}
.orc-row:last-child { border-bottom: none; }
.orc-name { color: var(--text); }
.orc-sub { font-size: 11px; color: var(--muted); margin-top: 1px; }
.orc-val { font-weight: 500; white-space: nowrap; }

/* NUBANK STEPS */
.nubank-step {
  display: flex; gap: 14px; margin-bottom: 16px; align-items: flex-start;
}
.nubank-num {
  width: 28px; height: 28px; border-radius: 50%;
  background: rgba(79,156,249,0.15); color: var(--accent);
  font-size: 13px; font-weight: 700; display: flex;
  align-items: center; justify-content: center; flex-shrink: 0;
}
.nubank-text { font-size: 13px; line-height: 1.6; flex: 1; }
.nubank-text b { color: var(--text); font-weight: 500; }

/* INFO BOX */
.info-box {
  border-radius: 12px; padding: 14px 16px; font-size: 13px;
  line-height: 1.6; margin-bottom: 14px;
}
.info-box.blue { background: rgba(79,156,249,0.08); border: 1px solid rgba(79,156,249,0.2); color: #93c5fd; }
.info-box.yellow { background: rgba(245,158,11,0.08); border: 1px solid rgba(245,158,11,0.2); color: #fcd34d; }
.info-box.green { background: rgba(34,197,94,0.08); border: 1px solid rgba(34,197,94,0.2); color: #86efac; }
.info-box.purple { background: rgba(168,85,247,0.08); border: 1px solid rgba(168,85,247,0.2); color: #c4b5fd; }

/* SALARY DISTRIBUTOR */
.salary-viz { display: flex; height: 12px; border-radius: 6px; overflow: hidden; margin: 14px 0; }
.sv-seg { height: 100%; transition: width .5s; }
.sv-legend { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; margin-top: 12px; }
.sv-item { display: flex; align-items: center; gap: 8px; font-size: 12px; }
.sv-dot { width: 10px; height: 10px; border-radius: 3px; flex-shrink: 0; }

/* RESPONSIVE */
@media (max-width: 600px) {
  .grid2, .grid3 { grid-template-columns: 1fr; }
  .nav-tabs { display: none; }
  .mobile-nav {
    position: fixed; bottom: 0; left: 0; right: 0;
    background: rgba(13,15,20,0.95); backdrop-filter: blur(20px);
    border-top: 1px solid var(--border);
    display: flex; justify-content: space-around; padding: 8px 0 20px;
    z-index: 100;
  }
  .m-tab { display: flex; flex-direction: column; align-items: center; gap: 3px; font-size: 10px; color: var(--muted); cursor: pointer; padding: 4px 8px; border-radius: 8px; border: none; background: transparent; }
  .m-tab.active { color: var(--accent); }
  .m-tab-icon { font-size: 18px; }
  .main { padding: 70px 16px 90px; }
}
@media (min-width: 601px) { .mobile-nav { display: none; } }

/* EDIT MODE */
.edit-btn {
  font-size: 11px; padding: 4px 10px; border-radius: 8px;
  border: 1px solid var(--border); background: transparent;
  color: var(--muted); cursor: pointer; transition: all .15s;
  font-family: 'DM Sans', sans-serif;
}
.edit-btn:hover { color: var(--text); border-color: rgba(255,255,255,0.2); }
.editable { outline: none; border-bottom: 1px dashed rgba(79,156,249,0.4); }
</style>
</head>
<body>

<nav class="nav">
  <div class="nav-logo">Meu<span>Plano</span></div>
  <div class="nav-tabs">
    <button class="nav-tab active" onclick="goTo('dashboard')">Visão Geral</button>
    <button class="nav-tab" onclick="goTo('dividas')">Dívidas</button>
    <button class="nav-tab" onclick="goTo('acoes')">Ações</button>
    <button class="nav-tab" onclick="goTo('renda')">Renda</button>
    <button class="nav-tab" onclick="goTo('metas')">Metas</button>
    <button class="nav-tab" onclick="goTo('raquel')">Raquel</button>
    <button class="nav-tab" onclick="goTo('linha')">Linha do Tempo</button>
  </div>
  <div class="nav-date" id="nav-date"></div>
</nav>

<div class="main">

  <!-- ===== DASHBOARD ===== -->
  <div class="page active" id="page-dashboard">
    <div class="hero">
      <div class="hero-greeting">Bem-vindo de volta</div>
      <h1 class="hero-title">Seu plano de <span>vida</span> em dia</h1>
      <p class="hero-sub">Dívidas, metas, renda e sonhos — tudo num só lugar. Atualizado com sua realidade.</p>
    </div>

    <div class="grid3">
      <div class="card">
        <div class="card-accent" style="background:var(--red)"></div>
        <div class="card-label">Total em dívidas</div>
        <div class="card-value" style="color:#f87171">R$ 12.650</div>
        <div class="card-sub">4 dívidas ativas</div>
      </div>
      <div class="card">
        <div class="card-accent" style="background:var(--accent)"></div>
        <div class="card-label">Renda CLT líquida</div>
        <div class="card-value">R$ 3.200</div>
        <div class="card-sub">mensal garantida</div>
      </div>
      <div class="card">
        <div class="card-accent" style="background:var(--green)"></div>
        <div class="card-label">Meta renda extra</div>
        <div class="card-value" style="color:#4ade80">R$ 6.800</div>
        <div class="card-sub">para chegar em R$10k</div>
      </div>
    </div>

    <div class="sec-title">Próximo salário — o que fazer</div>
    <div class="card">
      <div class="salary-viz">
        <div class="sv-seg" style="width:10.9%;background:#ef4444"></div>
        <div class="sv-seg" style="width:5%;background:#f59e0b"></div>
        <div class="sv-seg" style="width:6.25%;background:#a855f7"></div>
        <div class="sv-seg" style="width:6.25%;background:#14b8a6"></div>
        <div class="sv-seg" style="width:3.1%;background:#4f9cf9"></div>
        <div class="sv-seg" style="width:28.1%;background:#22c55e"></div>
        <div class="sv-seg" style="width:40.35%;background:rgba(255,255,255,0.06)"></div>
      </div>
      <div class="sv-legend">
        <div class="sv-item"><div class="sv-dot" style="background:#ef4444"></div><span>Itaú quitação R$350</span></div>
        <div class="sv-item"><div class="sv-dot" style="background:#f59e0b"></div><span>Itaú escola R$160</span></div>
        <div class="sv-item"><div class="sv-dot" style="background:#a855f7"></div><span>Fundo bebê R$200</span></div>
        <div class="sv-item"><div class="sv-dot" style="background:#14b8a6"></div><span>Porto Seguro R$200</span></div>
        <div class="sv-item"><div class="sv-dot" style="background:#4f9cf9"></div><span>Negócio R$100</span></div>
        <div class="sv-item"><div class="sv-dot" style="background:#22c55e"></div><span>Essencial R$900</span></div>
        <div class="sv-item"><div class="sv-dot" style="background:rgba(255,255,255,0.2)"></div><span>Dívidas R$1.290</span></div>
      </div>
    </div>

    <div class="grid2">
      <div class="card" style="cursor:pointer" onclick="goTo('metas')">
        <div class="card-label">🏖️ Porto Seguro — mai/2027</div>
        <div class="card-value" style="color:var(--teal); font-size:20px">R$ 200 / R$ 4.500</div>
        <div class="progress-bar" style="margin-top:10px"><div class="progress-fill" style="width:4.4%;background:var(--teal)"></div></div>
        <div class="card-sub" style="margin-top:6px">Clique para ver detalhes</div>
      </div>
      <div class="card" style="cursor:pointer" onclick="goTo('metas')">
        <div class="card-label">👶 Fundo bebê</div>
        <div class="card-value" style="color:var(--purple); font-size:20px">R$ 0 / R$ 1.500</div>
        <div class="progress-bar" style="margin-top:10px"><div class="progress-fill" style="width:0%;background:var(--purple)"></div></div>
        <div class="card-sub" style="margin-top:6px">Bebê chega em 6-9 meses</div>
      </div>
    </div>

    <div class="sec-title">Situação da família</div>
    <div class="grid2">
      <div class="card">
        <div class="card-label">👨‍👩‍👧‍👶 Família</div>
        <div style="font-size:13px; line-height:1.8; color:rgba(238,240,245,0.8); margin-top:6px">
          Você + Raquel (grávida)<br>
          Filha mais velha (escola)<br>
          Bebê chegando em 6-9 meses<br>
          <span style="color:var(--green)">✓ Sem aluguel — morando com família</span>
        </div>
      </div>
      <div class="card">
        <div class="card-label">💼 Fontes de renda</div>
        <div style="font-size:13px; line-height:1.8; color:rgba(238,240,245,0.8); margin-top:6px">
          CLT ativo — R$3.200/mês<br>
          Sites, apps e páginas de bio<br>
          Ebooks da Raquel (alimentação infantil)<br>
          Suplementação COD/after pay
        </div>
      </div>
    </div>
  </div>

  <!-- ===== DÍVIDAS ===== -->
  <div class="page" id="page-dividas">
    <div class="hero">
      <h1 class="hero-title">Suas <span>dívidas</span></h1>
      <p class="hero-sub">Mapeadas por prioridade. Ataque na ordem certa.</p>
    </div>

    <div class="grid3">
      <div class="card">
        <div class="card-label">Total</div>
        <div class="card-value" style="color:#f87171">R$ 12.650</div>
      </div>
      <div class="card">
        <div class="card-label">Juros estimado/mês</div>
        <div class="card-value" style="color:#fbbf24; font-size:22px">~R$ 550</div>
      </div>
      <div class="card">
        <div class="card-label">Previsão de quitação</div>
        <div class="card-value" style="font-size:18px">14-16 meses</div>
      </div>
    </div>

    <div class="sec-title">Prioridade de pagamento</div>

    <div class="debt-card">
      <div class="debt-header">
        <div>
          <div class="debt-name">🟣 Nubank — fatura concentrada</div>
          <div class="debt-bank">Supermercado, contas, parcelamentos</div>
        </div>
        <span class="badge badge-red">Agir hoje</span>
      </div>
      <div class="debt-row">
        <div class="debt-amount" style="color:#f87171">R$ 2.300</div>
        <div class="debt-info">Parcelar em 12x<br>~R$ 210/mês</div>
      </div>
      <div class="progress-wrap">
        <div class="progress-label"><span>Pago</span><span>0%</span></div>
        <div class="progress-bar"><div class="progress-fill" style="width:0%;background:#ef4444"></div></div>
      </div>
      <div class="debt-action">
        <b>→ Ação agora:</b> Abra o app Nubank → Cartão → Fatura → "Parcelar fatura" → escolha 12x ou mais. Efeito imediato. Se não aparecer: ligue <b>0800 591 2087</b>.
      </div>
    </div>

    <div class="debt-card">
      <div class="debt-header">
        <div>
          <div class="debt-name">👤 Pessoa física</div>
          <div class="debt-bank">Risco de relacionamento e legal</div>
        </div>
        <span class="badge badge-red">Crítico</span>
      </div>
      <div class="debt-row">
        <div class="debt-amount" style="color:#f87171">R$ 5.000</div>
        <div class="debt-info">Propor 8x de<br>R$ 625/mês</div>
      </div>
      <div class="progress-wrap">
        <div class="progress-label"><span>Pago</span><span>0%</span></div>
        <div class="progress-bar"><div class="progress-fill" style="width:0%;background:#ef4444"></div></div>
      </div>
      <div class="debt-action">
        <b>→ Ação esta semana:</b> Conversa pessoal e respeitosa. Proponha parcelamento em 8x. Mostre que tem intenção real de pagar.
      </div>
    </div>

    <div class="debt-card">
      <div class="debt-header">
        <div>
          <div class="debt-name">🔵 Itaú — material escolar</div>
          <div class="debt-bank">R$ 350 para quitar + R$ 160/mês por 6 meses</div>
        </div>
        <span class="badge badge-yellow">Controlado</span>
      </div>
      <div class="debt-row">
        <div class="debt-amount" style="color:#fbbf24">R$ 1.310</div>
        <div class="debt-info">Acaba em<br>novembro/26</div>
      </div>
      <div class="progress-wrap">
        <div class="progress-label"><span>Pago</span><span>0%</span></div>
        <div class="progress-bar"><div class="progress-fill" style="width:0%;background:#f59e0b"></div></div>
      </div>
      <div class="debt-action">
        <b>→ Ação no próximo salário:</b> Quitar os R$350 e pagar R$160/mês até novembro. <b>Não renegociar</b> — já está organizado.
      </div>
    </div>

    <div class="debt-card">
      <div class="debt-header">
        <div>
          <div class="debt-name">🟡 PicPay — em atraso</div>
          <div class="debt-bank">Negociar desconto de 40-50% agora</div>
        </div>
        <span class="badge badge-yellow">Negociar</span>
      </div>
      <div class="debt-row">
        <div class="debt-amount" style="color:#fbbf24">R$ 5.000</div>
        <div class="debt-info">Meta: pagar<br>R$ 2.500-3.000</div>
      </div>
      <div class="progress-wrap">
        <div class="progress-label"><span>Pago</span><span>0%</span></div>
        <div class="progress-bar"><div class="progress-fill" style="width:0%;background:#f59e0b"></div></div>
      </div>
      <div class="debt-action">
        <b>→ Ação:</b> App PicPay → Menu → Cartão → Fatura → "Negociar dívida". Ou ligue 3003-3720. Peça o maior desconto possível. Não aceite a primeira oferta.
      </div>
    </div>

    <div class="info-box yellow" style="margin-top:6px">
      ⚠️ Não espere a dívida do PicPay ser vendida para terceiros. Isso piora a situação — aumenta a dificuldade de negociar e pode virar processo judicial.
    </div>
  </div>

  <!-- ===== AÇÕES ===== -->
  <div class="page" id="page-acoes">
    <div class="hero">
      <h1 class="hero-title">Suas <span>ações</span></h1>
      <p class="hero-sub">O que fazer agora, esta semana e este mês. Marque conforme for concluindo.</p>
    </div>

    <div class="sec-title">Hoje — urgente</div>
    <div class="card">
      <ul class="step-list" id="steps-hoje"></ul>
    </div>

    <div class="sec-title">Esta semana</div>
    <div class="card">
      <ul class="step-list" id="steps-semana"></ul>
    </div>

    <div class="sec-title">Este mês</div>
    <div class="card">
      <ul class="step-list" id="steps-mes"></ul>
    </div>
  </div>

  <!-- ===== RENDA ===== -->
  <div class="page" id="page-renda">
    <div class="hero">
      <h1 class="hero-title">Meta de <span>renda</span></h1>
      <p class="hero-sub">R$ 10.000/mês em 3 meses. Três frentes, uma família.</p>
    </div>

    <div class="sec-title">Composição da meta — mês 3</div>
    <div class="card">
      <div class="orc-row">
        <div><div class="orc-name">CLT — base garantida</div><div class="orc-sub">Não largar até ter R$6k extra/mês consistente</div></div>
        <div class="orc-val">R$ 3.200</div>
      </div>
      <div class="orc-row">
        <div><div class="orc-name">Sites, apps e páginas de bio</div><div class="orc-sub">3 clientes/mês × R$800 ticket médio</div></div>
        <div class="orc-val" style="color:#7db8fb">+ R$ 2.400</div>
      </div>
      <div class="orc-row">
        <div><div class="orc-name">Ebooks da Raquel</div><div class="orc-sub">50 vendas/mês × R$47</div></div>
        <div class="orc-val" style="color:#4ade80">+ R$ 2.350</div>
      </div>
      <div class="orc-row">
        <div><div class="orc-name">Raquel — social media (2 clientes)</div><div class="orc-sub">2 × R$400/mês, 100% remoto</div></div>
        <div class="orc-val" style="color:#4ade80">+ R$ 800</div>
      </div>
      <div class="orc-row">
        <div><div class="orc-name">Suplementação COD/after pay</div><div class="orc-sub">Reativar no mês 2 se tiver capital</div></div>
        <div class="orc-val" style="color:#fbbf24">+ R$ 1.200</div>
      </div>
      <div class="orc-row" style="margin-top:8px">
        <div><div class="orc-name" style="font-size:15px;font-weight:600">Total projetado mês 3</div></div>
        <div class="orc-val" style="font-size:20px;color:#4ade80;font-family:'Syne',sans-serif">R$ 9.950</div>
      </div>
    </div>

    <div class="sec-title">Plano semana a semana</div>

    <div class="card" style="margin-bottom:12px">
      <div style="font-size:12px;font-weight:600;color:var(--accent);text-transform:uppercase;letter-spacing:.06em;margin-bottom:12px">Semanas 1-2 — maio agora</div>
      <div class="orc-row" style="padding:6px 0"><div class="orc-name" style="font-size:13px">→ Parcelar Nubank pelo app</div></div>
      <div class="orc-row" style="padding:6px 0"><div class="orc-name" style="font-size:13px">→ Quitar Itaú (R$350)</div></div>
      <div class="orc-row" style="padding:6px 0"><div class="orc-name" style="font-size:13px">→ Montar página de vendas do ebook da Raquel (Hotmart/Kiwify)</div></div>
      <div class="orc-row" style="padding:6px 0;border-bottom:none"><div class="orc-name" style="font-size:13px">→ Criar portfólio com 3 projetos num link de bio próprio</div></div>
    </div>

    <div class="card" style="margin-bottom:12px">
      <div style="font-size:12px;font-weight:600;color:var(--yellow);text-transform:uppercase;letter-spacing:.06em;margin-bottom:12px">Semanas 3-4 — final de maio</div>
      <div class="orc-row" style="padding:6px 0"><div class="orc-name" style="font-size:13px">→ Prospectar: 10 mensagens/dia para negócios locais sem site</div></div>
      <div class="orc-row" style="padding:6px 0"><div class="orc-name" style="font-size:13px">→ Pacote "página de bio + mini site" por R$350 — venda rápida</div></div>
      <div class="orc-row" style="padding:6px 0"><div class="orc-name" style="font-size:13px">→ Raquel: perfil no ar, primeiros reels publicados</div></div>
      <div class="orc-row" style="padding:6px 0;border-bottom:none"><div class="orc-name" style="font-size:13px">→ Negociar PicPay e pessoa física</div></div>
    </div>

    <div class="card" style="margin-bottom:12px">
      <div style="font-size:12px;font-weight:600;color:var(--green);text-transform:uppercase;letter-spacing:.06em;margin-bottom:12px">Mês 2 — junho</div>
      <div class="orc-row" style="padding:6px 0"><div class="orc-name" style="font-size:13px">→ 2 clientes de site. Ticket subindo para R$800+</div></div>
      <div class="orc-row" style="padding:6px 0"><div class="orc-name" style="font-size:13px">→ Raquel: 1 cliente social media (R$400). Meta: 20 vendas do ebook</div></div>
      <div class="orc-row" style="padding:6px 0"><div class="orc-name" style="font-size:13px">→ Tráfego pago no ebook: R$10/dia no Meta Ads</div></div>
      <div class="orc-row" style="padding:6px 0;border-bottom:none"><div class="orc-name" style="font-size:13px">→ Suplementação: reativar se sobrar R$300+ de capital</div></div>
    </div>

    <div class="card">
      <div style="font-size:12px;font-weight:600;color:var(--purple);text-transform:uppercase;letter-spacing:.06em;margin-bottom:12px">Mês 3 — julho</div>
      <div class="orc-row" style="padding:6px 0"><div class="orc-name" style="font-size:13px">→ 3 clientes + manutenção mensal (R$200-300/cliente)</div></div>
      <div class="orc-row" style="padding:6px 0"><div class="orc-name" style="font-size:13px">→ Raquel: 2 clientes social media + 40-50 vendas do ebook</div></div>
      <div class="orc-row" style="padding:6px 0;border-bottom:none"><div class="orc-name" style="font-size:13px">→ Dobrar o que funcionou melhor</div></div>
    </div>

    <div class="info-box green" style="margin-top:6px">
      ✓ Mesmo que chegue em R$6k-7k no mês 3, já muda tudo. As dívidas viram uma fração pequena da renda e o plano inteiro acelera.
    </div>
  </div>

  <!-- ===== METAS ===== -->
  <div class="page" id="page-metas">
    <div class="hero">
      <h1 class="hero-title">Seus <span>sonhos</span></h1>
      <p class="hero-sub">Com número e data. Assim o cérebro não trava.</p>
    </div>

    <div class="goal-card">
      <div class="goal-header">
        <div class="goal-icon">🏖️</div>
        <div>
          <div class="goal-title">Viagem — Porto Seguro, BA</div>
          <div class="goal-desc">5 dias, família completa (casal + filha + bebê de 3-6 meses). Data: maio de 2027. Arraial d'Ajuda, praia, descanso real. Sem dívidas, sem culpa.</div>
        </div>
      </div>
      <div class="progress-bar"><div class="progress-fill" style="width:4.4%;background:var(--teal)"></div></div>
      <div style="display:flex;justify-content:space-between;font-size:11px;color:var(--muted);margin-top:6px"><span>R$ 200 guardados</span><span>Meta: R$ 4.500</span></div>
      <div class="goal-meta">
        <div class="goal-meta-item"><div class="gml">Custo estimado</div><div class="gmv">R$ 3.400–4.500</div></div>
        <div class="goal-meta-item"><div class="gml">Guardar/mês</div><div class="gmv">R$ 300-400</div></div>
        <div class="goal-meta-item"><div class="gml">Comprar passagens</div><div class="gmv">Novembro 2026</div></div>
      </div>
      <div class="info-box blue" style="margin-top:14px;margin-bottom:0">
        Bebê no colo até 2 anos geralmente não paga passagem. Confirme com a companhia aérea na hora da compra.
      </div>
    </div>

    <div class="goal-card">
      <div class="goal-header">
        <div class="goal-icon">👶</div>
        <div>
          <div class="goal-title">Fundo chegada do bebê</div>
          <div class="goal-desc">Bebê previsto em 6-9 meses (novembro 2026 – fevereiro 2027). Enxoval, parto, primeiros meses. Reserve antes que chegue.</div>
        </div>
      </div>
      <div class="progress-bar"><div class="progress-fill" style="width:0%;background:var(--purple)"></div></div>
      <div style="display:flex;justify-content:space-between;font-size:11px;color:var(--muted);margin-top:6px"><span>R$ 0 guardados</span><span>Meta: R$ 1.500</span></div>
      <div class="goal-meta">
        <div class="goal-meta-item"><div class="gml">Meta mínima</div><div class="gmv">R$ 1.500</div></div>
        <div class="goal-meta-item"><div class="gml">Guardar/mês</div><div class="gmv">R$ 200</div></div>
        <div class="goal-meta-item"><div class="gml">Prazo</div><div class="gmv">6-9 meses</div></div>
      </div>
    </div>

    <div class="goal-card">
      <div class="goal-header">
        <div class="goal-icon">🏠</div>
        <div>
          <div class="goal-title">Casa própria — R$ 50.000 de entrada</div>
          <div class="goal-desc">Só começa de verdade depois de quitar as dívidas (mês 14-16). Com renda de R$10k, poupa R$2.000/mês e chega em 2 anos. Com CLT só, leva mais tempo.</div>
        </div>
      </div>
      <div class="progress-bar"><div class="progress-fill" style="width:0%;background:var(--accent)"></div></div>
      <div style="display:flex;justify-content:space-between;font-size:11px;color:var(--muted);margin-top:6px"><span>R$ 0 guardados</span><span>Meta: R$ 50.000</span></div>
      <div class="goal-meta">
        <div class="goal-meta-item"><div class="gml">Início real</div><div class="gmv">Mês 15+</div></div>
        <div class="goal-meta-item"><div class="gml">Guardar/mês</div><div class="gmv">R$ 2.000</div></div>
        <div class="goal-meta-item"><div class="gml">Prazo estimado</div><div class="gmv">2 anos pós-dívidas</div></div>
      </div>
    </div>

    <div class="goal-card">
      <div class="goal-header">
        <div class="goal-icon">📈</div>
        <div>
          <div class="goal-title">Renda de R$ 10.000/mês</div>
          <div class="goal-desc">Três frentes: serviços digitais seus + ebooks da Raquel + suplementação. Prazo: 3 meses para chegar perto. 6 meses para consolidar.</div>
        </div>
      </div>
      <div class="progress-bar"><div class="progress-fill" style="width:32%;background:var(--green)"></div></div>
      <div style="display:flex;justify-content:space-between;font-size:11px;color:var(--muted);margin-top:6px"><span>R$ 3.200 (CLT)</span><span>Meta: R$ 10.000/mês</span></div>
      <div class="goal-meta">
        <div class="goal-meta-item"><div class="gml">Fase atual</div><div class="gmv">Estruturar</div></div>
        <div class="goal-meta-item"><div class="gml">Prazo meta</div><div class="gmv">3 meses</div></div>
        <div class="goal-meta-item"><div class="gml">Falta</div><div class="gmv">R$ 6.800/mês</div></div>
      </div>
    </div>
  </div>

  <!-- ===== RAQUEL ===== -->
  <div class="page" id="page-raquel">
    <div class="hero">
      <h1 class="hero-title">Plano da <span>Raquel</span></h1>
      <p class="hero-sub">Grávida, em casa, com produto pronto e experiência em conteúdo. Mais forte do que parece.</p>
    </div>

    <div class="info-box purple">
      Grávida + ebooks de alimentação infantil + experiência com redes sociais = credibilidade que nenhum concorrente compra. Ela está vivendo exatamente o que o público dela quer aprender.
    </div>

    <div class="sec-title">Frente 1 — Ebooks (começa esta semana)</div>
    <div class="raquel-card">
      <div class="raquel-title">📚 Vender os ebooks de alimentação infantil</div>
      <div class="raquel-desc">Você monta a página de vendas (já sabe fazer). Ela sobe na Hotmart ou Kiwify — gratuito, sem mensalidade. Preço sugerido: R$37 a R$67. Meta inicial: 20 vendas/mês = R$740-1.340.</div>
      <div style="display:flex;gap:8px;flex-wrap:wrap">
        <span class="step-tag" style="background:rgba(168,85,247,.15);color:#c4b5fd">Hotmart/Kiwify grátis</span>
        <span class="step-tag" style="background:rgba(34,197,94,.15);color:#86efac">Margem quase 100%</span>
        <span class="step-tag" style="background:rgba(79,156,249,.15);color:#93c5fd">Você faz a página</span>
      </div>
    </div>

    <div class="sec-title">Frente 2 — Instagram (semanas 1-2)</div>
    <div class="raquel-card">
      <div class="raquel-title">📱 Perfil de alimentação infantil + gestação</div>
      <div class="raquel-desc">Ela tem experiência com conteúdo — isso é a base. 1 reel por dia com dicas práticas. CTA sempre para o ebook. Conteúdo que ela pode fazer em casa, deitada se precisar. A gestação é parte do conteúdo — autenticidade que não se finge.</div>
      <div style="display:flex;gap:8px;flex-wrap:wrap">
        <span class="step-tag" style="background:rgba(168,85,247,.15);color:#c4b5fd">Reels diários</span>
        <span class="step-tag" style="background:rgba(34,197,94,.15);color:#86efac">Conteúdo da rotina dela</span>
        <span class="step-tag" style="background:rgba(79,156,249,.15);color:#93c5fd">Cresce orgânico</span>
      </div>
    </div>

    <div class="sec-title">Frente 3 — Social media (mês 2-3)</div>
    <div class="raquel-card">
      <div class="raquel-title">💼 Gerenciar Instagram de pequenos negócios</div>
      <div class="raquel-desc">Com experiência em redes sociais, ela pode gerenciar 2-3 pequenos negócios locais por R$300-500/cliente/mês. Trabalho 100% remoto, no celular, no próprio ritmo. Gestante faz tranquilamente.</div>
      <div style="display:flex;gap:8px;flex-wrap:wrap">
        <span class="step-tag" style="background:rgba(168,85,247,.15);color:#c4b5fd">100% remoto</span>
        <span class="step-tag" style="background:rgba(34,197,94,.15);color:#86efac">R$600-1.500/mês</span>
        <span class="step-tag" style="background:rgba(79,156,249,.15);color:#93c5fd">No ritmo dela</span>
      </div>
    </div>

    <div class="sec-title">Projeção de renda da Raquel</div>
    <div class="card">
      <div class="orc-row"><div><div class="orc-name">Mês 1 — ebook no ar + perfil ativo</div></div><div class="orc-val" style="color:#7db8fb">R$ 300–700</div></div>
      <div class="orc-row"><div><div class="orc-name">Mês 2 — 1 cliente social media + vendas crescendo</div></div><div class="orc-val" style="color:#fbbf24">R$ 700–1.500</div></div>
      <div class="orc-row"><div><div class="orc-name">Mês 3 — 2 clientes + 40 vendas do ebook</div></div><div class="orc-val" style="color:#4ade80">R$ 1.500–3.000</div></div>
      <div class="orc-row"><div><div class="orc-name">Após o bebê — escala com autoridade real</div></div><div class="orc-val" style="color:#a855f7">R$ 3.000+</div></div>
    </div>
  </div>

  <!-- ===== LINHA DO TEMPO ===== -->
  <div class="page" id="page-linha">
    <div class="hero">
      <h1 class="hero-title">Linha do <span>tempo</span></h1>
      <p class="hero-sub">Os próximos 15 meses — visão completa da família.</p>
    </div>

    <div class="card">
      <div class="timeline">
        <div class="tl-item">
          <div class="tl-dot" style="background:#ef4444;border-color:var(--bg)"></div>
          <div>
            <div class="tl-month">Maio 2026 — agora</div>
            <div class="tl-title">Arrumar a casa</div>
            <div class="tl-desc">Parcelar Nubank. Quitar Itaú (R$350). Negociar PicPay e pessoa física. Montar página do ebook da Raquel. Criar portfólio de sites.</div>
            <div class="tl-tags">
              <span class="tl-tag" style="background:rgba(239,68,68,.15);color:#f87171">Urgente</span>
            </div>
          </div>
        </div>
        <div class="tl-item">
          <div class="tl-dot" style="background:#f59e0b;border-color:var(--bg)"></div>
          <div>
            <div class="tl-month">Junho 2026</div>
            <div class="tl-title">Primeiros resultados</div>
            <div class="tl-desc">1-2 clientes de site fechados. Ebook da Raquel vendendo. Primeiras parcelas negociadas pagas. Fundo bebê: R$200. Fundo viagem: R$200.</div>
          </div>
        </div>
        <div class="tl-item">
          <div class="tl-dot" style="background:#f59e0b;border-color:var(--bg)"></div>
          <div>
            <div class="tl-month">Julho 2026</div>
            <div class="tl-title">Renda extra R$3k-5k</div>
            <div class="tl-desc">3 frentes rodando. Raquel com 1 cliente social media. Suplementação reativada. Dívidas sendo pagas com folga.</div>
            <div class="tl-tags">
              <span class="tl-tag" style="background:rgba(34,197,94,.15);color:#4ade80">Meta R$10k perto</span>
            </div>
          </div>
        </div>
        <div class="tl-item">
          <div class="tl-dot" style="background:#4f9cf9;border-color:var(--bg)"></div>
          <div>
            <div class="tl-month">Agosto – Outubro 2026</div>
            <div class="tl-title">Aceleração</div>
            <div class="tl-desc">Renda extra consolidada acima de R$5k. Nubank quitado antecipado. Atacar pessoa física com parcelas maiores. Guardar para o bebê.</div>
          </div>
        </div>
        <div class="tl-item">
          <div class="tl-dot" style="background:#a855f7;border-color:var(--bg)"></div>
          <div>
            <div class="tl-month">Novembro – Dezembro 2026</div>
            <div class="tl-title">Bebê chegando 👶</div>
            <div class="tl-desc">Bebê nasce nessa janela. R$1.500 reservados. Comprar passagens de Porto Seguro. Raquel gera renda mesmo no puerpério — ebooks vendem no automático.</div>
            <div class="tl-tags">
              <span class="tl-tag" style="background:rgba(168,85,247,.15);color:#c4b5fd">Comprar passagens Porto Seguro</span>
            </div>
          </div>
        </div>
        <div class="tl-item">
          <div class="tl-dot" style="background:#4f9cf9;border-color:var(--bg)"></div>
          <div>
            <div class="tl-month">Janeiro – Março 2027</div>
            <div class="tl-title">Última reta das dívidas</div>
            <div class="tl-desc">PicPay quitado. Pessoa física quitada. CLT vira poupança de casa. Renda total acima de R$8k. Reservar hospedagem de Porto Seguro.</div>
            <div class="tl-tags">
              <span class="tl-tag" style="background:rgba(20,184,166,.15);color:#5eead4">Reservar pousada</span>
            </div>
          </div>
        </div>
        <div class="tl-item" style="padding-bottom:0">
          <div class="tl-dot" style="background:#22c55e;border-color:var(--bg)"></div>
          <div>
            <div class="tl-month">Maio 2027</div>
            <div class="tl-title">Porto Seguro 🏖️ — família livre</div>
            <div class="tl-desc">Zero dívidas. Renda familiar R$8k-10k+. Bebê com 3-6 meses. Filha mais velha. 5 dias em Porto Seguro. Começa a poupar para a entrada da casa.</div>
            <div class="tl-tags">
              <span class="tl-tag" style="background:rgba(34,197,94,.15);color:#4ade80">A viagem acontece</span>
              <span class="tl-tag" style="background:rgba(79,156,249,.15);color:#93c5fd">Sem dívidas</span>
              <span class="tl-tag" style="background:rgba(168,85,247,.15);color:#c4b5fd">Família completa</span>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="info-box green" style="margin-top:6px">
      Você mora sem aluguel, tem habilidade técnica, a Raquel tem produto e experiência com conteúdo, e vocês dois têm um propósito real — dois filhos e uma família para construir. Isso é combustível, não peso.
    </div>
  </div>

</div><!-- /main -->

<!-- MOBILE NAV -->
<div class="mobile-nav">
  <button class="m-tab active" onclick="goTo('dashboard')"><span class="m-tab-icon">⌂</span>Início</button>
  <button class="m-tab" onclick="goTo('dividas')"><span class="m-tab-icon">💳</span>Dívidas</button>
  <button class="m-tab" onclick="goTo('acoes')"><span class="m-tab-icon">✓</span>Ações</button>
  <button class="m-tab" onclick="goTo('renda')"><span class="m-tab-icon">📈</span>Renda</button>
  <button class="m-tab" onclick="goTo('metas')"><span class="m-tab-icon">🎯</span>Metas</button>
  <button class="m-tab" onclick="goTo('raquel')"><span class="m-tab-icon">💜</span>Raquel</button>
  <button class="m-tab" onclick="goTo('linha')"><span class="m-tab-icon">🗓</span>Tempo</button>
</div>

<script>
// DATA
const stepsData = {
  hoje: [
    { id:'h1', title:'Parcelar fatura no app Nubank', desc:'Cartão → Fatura → "Parcelar fatura" → escolha 12x ou mais. Efeito imediato.', tag:'Nubank', tagColor:'rgba(168,85,247,.2)', tagText:'#c4b5fd' },
    { id:'h2', title:'Separar R$350 para quitar o Itaú', desc:'Já deixar separado para não gastar junto com o resto do salário.', tag:'Itaú', tagColor:'rgba(79,156,249,.2)', tagText:'#7db8fb' },
    { id:'h3', title:'Abrir caixinha "Fundo Bebê" no Nubank', desc:'R$200 entram agora. Não toca até o bebê nascer.', tag:'Bebê 👶', tagColor:'rgba(168,85,247,.2)', tagText:'#c4b5fd' },
    { id:'h4', title:'Abrir caixinha "Porto Seguro 2027"', desc:'R$200 entram agora. Conta separada da Raquel é ainda melhor.', tag:'Viagem 🏖️', tagColor:'rgba(20,184,166,.2)', tagText:'#5eead4' },
  ],
  semana: [
    { id:'s1', title:'Quitar Itaú (R$350)', desc:'Zera essa dívida. Para de ocupar sua cabeça.', tag:'Itaú', tagColor:'rgba(79,156,249,.2)', tagText:'#7db8fb' },
    { id:'s2', title:'Ligar ou acessar PicPay para negociar', desc:'App → Menu → Cartão → "Negociar dívida". Peça 50% de desconto. Não aceite a primeira oferta.', tag:'PicPay 🟡', tagColor:'rgba(245,158,11,.2)', tagText:'#fbbf24' },
    { id:'s3', title:'Conversar com a pessoa física', desc:'Propor parcelamento em 8x de R$625. Respeitoso, direto, com data de início.', tag:'Pessoa física', tagColor:'rgba(239,68,68,.2)', tagText:'#f87171' },
    { id:'s4', title:'Criar portfólio com 3 projetos seus', desc:'Num link de bio próprio que você mesmo faz. É sua vitrine para novos clientes.', tag:'Negócio', tagColor:'rgba(34,197,94,.2)', tagText:'#4ade80' },
    { id:'s5', title:'Montar página de vendas do ebook da Raquel', desc:'Hotmart ou Kiwify — gratuito. Você já sabe fazer isso. Coloca no ar essa semana.', tag:'Raquel 💜', tagColor:'rgba(168,85,247,.2)', tagText:'#c4b5fd' },
  ],
  mes: [
    { id:'m1', title:'Prospectar 10 negócios por dia no Instagram', desc:'Negócios locais sem site: salões, clínicas, lojas, restaurantes. Você tem o produto certo.', tag:'Clientes', tagColor:'rgba(34,197,94,.2)', tagText:'#4ade80' },
    { id:'m2', title:'Raquel: perfil no ar e primeiro reel publicado', desc:'Alimentação infantil + gestação. 1 reel por dia. Link do ebook na bio.', tag:'Raquel 💜', tagColor:'rgba(168,85,247,.2)', tagText:'#c4b5fd' },
    { id:'m3', title:'Criar pacote "página de bio + mini site" por R$350', desc:'Produto rápido de criar e de vender. Ticket acessível para qualquer negócio local.', tag:'Produto', tagColor:'rgba(79,156,249,.2)', tagText:'#7db8fb' },
    { id:'m4', title:'Fechar primeiro cliente de site', desc:'Meta: pelo menos 1 cliente fechado até o fim do mês. R$500-1.000.', tag:'Meta maio', tagColor:'rgba(245,158,11,.2)', tagText:'#fbbf24' },
    { id:'m5', title:'Guardar R$160 para parcela de junho do Itaú', desc:'Material escolar da sua filha. Já deixar separado para não esquecer.', tag:'Escola 📚', tagColor:'rgba(79,156,249,.2)', tagText:'#7db8fb' },
  ]
};

// Load steps with localStorage
function loadSteps() {
  const saved = JSON.parse(localStorage.getItem('meuPlanoSteps') || '{}');
  ['hoje','semana','mes'].forEach(group => {
    const ul = document.getElementById('steps-' + group);
    ul.innerHTML = '';
    stepsData[group].forEach(step => {
      const done = saved[step.id] || false;
      const li = document.createElement('li');
      li.className = 'step-item';
      li.innerHTML = `
        <div class="step-check ${done?'done':''}" onclick="toggleStep('${step.id}', this)"></div>
        <div class="step-text">
          <div class="step-title ${done?'done-text':''}">${step.title}</div>
          <div class="step-desc">${step.desc}</div>
          <span class="step-tag" style="background:${step.tagColor};color:${step.tagText}">${step.tag}</span>
        </div>`;
      ul.appendChild(li);
    });
  });
}

function toggleStep(id, el) {
  const saved = JSON.parse(localStorage.getItem('meuPlanoSteps') || '{}');
  saved[id] = !saved[id];
  localStorage.setItem('meuPlanoSteps', JSON.stringify(saved));
  loadSteps();
}

// Navigation
function goTo(page) {
  document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
  document.querySelectorAll('.nav-tab').forEach(t => t.classList.remove('active'));
  document.querySelectorAll('.m-tab').forEach(t => t.classList.remove('active'));
  document.getElementById('page-' + page).classList.add('active');
  document.querySelectorAll('.nav-tab, .m-tab').forEach(t => {
    if (t.getAttribute('onclick') && t.getAttribute('onclick').includes("'"+page+"'")) {
      t.classList.add('active');
    }
  });
  window.scrollTo(0,0);
}

// Date
const d = new Date();
const months = ['jan','fev','mar','abr','mai','jun','jul','ago','set','out','nov','dez'];
document.getElementById('nav-date').textContent = d.getDate() + ' ' + months[d.getMonth()] + ' ' + d.getFullYear();

// Init
loadSteps();
</script>
</body>
</html>
