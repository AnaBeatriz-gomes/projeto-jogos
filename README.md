# projeto-jogos
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>ByteCare | Soluções em Tecnologia</title>
  <meta name="description" content="Manutenção, reparo e otimização de computadores e notebooks. Atendimento transparente e orçamento sem compromisso.">
  <meta name="keywords" content="manutenção de computador, conserto de notebook, assistência técnica, otimização de PC">
  <meta name="author" content="ByteCare">
  <meta property="og:type" content="website">
  <meta property="og:title" content="ByteCare | Soluções em Tecnologia">
  <meta property="og:description" content="Seu equipamento funcionando melhor, com cuidado e transparência.">
  <meta property="og:locale" content="pt_BR">
  <style>
    :root {
      --navy: #14213d;
      --navy-2: #1d3557;
      --teal: #0f9d8a;
      --teal-dark: #087f70;
      --mint: #e7f7f3;
      --orange: #f4a261;
      --ink: #202b3c;
      --muted: #687588;
      --paper: #ffffff;
      --soft: #f4f7fa;
      --line: #e1e7ee;
      --shadow: 0 12px 35px rgba(20, 33, 61, .09);
      --radius: 18px;
      --max: 1120px;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    html { scroll-behavior: smooth; }
    body { font-family: Inter, "Segoe UI", Arial, sans-serif; color: var(--ink); background: var(--paper); line-height: 1.65; }
    a { color: inherit; text-decoration: none; }
    button, input, select, textarea { font: inherit; }
    button, a { -webkit-tap-highlight-color: transparent; }
    .container { width: min(var(--max), calc(100% - 40px)); margin: auto; }
    .skip { position: absolute; left: -9999px; top: 8px; background: white; padding: 10px; z-index: 99; }
    .skip:focus { left: 8px; }
    .topbar { background: var(--navy); color: #dce6f4; font-size: .82rem; padding: 8px 0; }
    .topbar .container { display: flex; justify-content: space-between; gap: 12px; flex-wrap: wrap; }
    header { position: sticky; top: 0; z-index: 20; background: rgba(255,255,255,.96); backdrop-filter: blur(12px); border-bottom: 1px solid var(--line); }
    .header-inner { min-height: 76px; display: flex; align-items: center; justify-content: space-between; gap: 20px; }
    .brand { display: flex; align-items: center; gap: 11px; font-weight: 900; color: var(--navy); font-size: 1.25rem; letter-spacing: -.5px; }
    .brand-mark { display: grid; place-items: center; width: 42px; height: 42px; border-radius: 13px; color: white; background: linear-gradient(145deg, var(--teal), #42b7a5); font-size: 1.2rem; }
    .brand small { display: block; font-size: .66rem; color: var(--muted); letter-spacing: 1.4px; text-transform: uppercase; font-weight: 700; }
    nav { display: flex; align-items: center; gap: 8px; }
    nav a { padding: 10px 13px; color: var(--muted); font-size: .9rem; font-weight: 700; border-radius: 9px; }
    nav a:hover { color: var(--teal-dark); background: var(--mint); }
    .nav-cta, .btn { display: inline-flex; justify-content: center; align-items: center; gap: 8px; border: 0; border-radius: 999px; padding: 13px 21px; background: var(--teal); color: white; font-weight: 800; cursor: pointer; transition: .2s ease; }
    .nav-cta:hover, .btn:hover { background: var(--teal-dark); transform: translateY(-2px); }
    .menu-btn { display: none; background: white; border: 1px solid var(--line); border-radius: 10px; padding: 9px 12px; color: var(--navy); cursor: pointer; font-size: 1.2rem; }
    .hero { padding: 76px 0 68px; background: radial-gradient(circle at 85% 20%, #d8f4ed 0, transparent 32%), linear-gradient(120deg, #f3f8fc, #edf8f6); overflow: hidden; }
    .hero-grid { display: grid; grid-template-columns: 1.2fr .8fr; gap: 55px; align-items: center; }
    .eyebrow { color: var(--teal-dark); font-size: .78rem; font-weight: 900; text-transform: uppercase; letter-spacing: 1.8px; margin-bottom: 14px; }
    h1 { color: var(--navy); font-size: clamp(2.25rem, 5vw, 3.65rem); line-height: 1.08; letter-spacing: -1.8px; margin-bottom: 20px; }
    h1 span { color: var(--teal); }
    .hero-copy { color: var(--muted); font-size: 1.08rem; max-width: 590px; margin-bottom: 27px; }
    .hero-actions { display: flex; flex-wrap: wrap; gap: 12px; }
    .btn-outline { display: inline-flex; align-items: center; justify-content: center; border: 2px solid var(--navy); color: var(--navy); border-radius: 999px; padding: 11px 20px; font-weight: 800; }
    .btn-outline:hover { background: white; }
    .feature-box { background: white; border: 1px solid #e3eeec; padding: 28px; border-radius: 24px; box-shadow: var(--shadow); transform: rotate(1deg); }
    .feature-top { display: flex; justify-content: space-between; align-items: center; margin-bottom: 22px; }
    .feature-top strong { color: var(--navy); font-size: 1.05rem; }
    .feature-icon { display: grid; place-items: center; width: 48px; height: 48px; background: var(--mint); border-radius: 15px; font-size: 1.5rem; }
    .feature-list { list-style: none; display: grid; gap: 15px; }
    .feature-list li { display: flex; gap: 12px; align-items: center; color: var(--muted); font-weight: 600; }
    .check { display: grid; place-items: center; flex: 0 0 25px; height: 25px; border-radius: 50%; background: var(--mint); color: var(--teal-dark); font-weight: 900; }
    section { padding: 76px 0; }
    .section-head { max-width: 680px; margin: 0 auto 38px; text-align: center; }
    .section-head h2 { color: var(--navy); font-size: clamp(1.7rem, 3vw, 2.35rem); line-height: 1.2; margin-bottom: 12px; letter-spacing: -.7px; }
    .section-head p { color: var(--muted); }
    .services { background: var(--soft); }
    .cards { display: grid; grid-template-columns: repeat(4, 1fr); gap: 17px; }
    .card { background: white; border: 1px solid var(--line); border-radius: var(--radius); padding: 25px 22px; transition: .22s ease; }
    .card:hover { transform: translateY(-5px); box-shadow: var(--shadow); border-color: #b9e6dc; }
    .card-icon { width: 52px; height: 52px; display: grid; place-items: center; background: var(--mint); border-radius: 15px; font-size: 1.55rem; margin-bottom: 18px; }
    .card h3 { color: var(--navy); font-size: 1.03rem; margin-bottom: 8px; }
    .card p { color: var(--muted); font-size: .9rem; }
    .article-layout { display: grid; grid-template-columns: 1fr .75fr; gap: 42px; align-items: start; }
    .article h2 { color: var(--navy); font-size: 1.8rem; line-height: 1.2; margin-bottom: 14px; }
    .article p { color: var(--muted); margin-bottom: 15px; }
    .article h3 { color: var(--navy); font-size: 1.08rem; margin: 22px 0 7px; }
    .tips-box { background: var(--navy); color: white; padding: 28px; border-radius: var(--radius); }
    .tips-box h3 { font-size: 1.2rem; margin-bottom: 13px; }
    .tips-box ul { padding-left: 20px; color: #d7e2ef; }
    .tips-box li { margin: 9px 0; }
    .contact { background: linear-gradient(140deg, #f0f8f7, #f5f7fb); }
    .form-card { max-width: 680px; margin: auto; background: white; padding: 34px; border: 1px solid var(--line); border-radius: 22px; box-shadow: var(--shadow); }
    .form-card h3 { text-align: center; color: var(--navy); font-size: 1.45rem; margin-bottom: 5px; }
    .form-intro { text-align: center; color: var(--muted); font-size: .92rem; margin-bottom: 25px; }
    .form-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; }
    .field { margin-bottom: 16px; }
    .field.full { grid-column: 1 / -1; }
    label { display: block; color: var(--navy); font-size: .84rem; font-weight: 800; margin-bottom: 6px; }
    input, select, textarea { width: 100%; border: 1.5px solid var(--line); border-radius: 10px; padding: 12px 13px; color: var(--ink); background: #fff; outline: none; }
    input:focus, select:focus, textarea:focus { border-color: var(--teal); box-shadow: 0 0 0 3px rgba(15,157,138,.12); }
    textarea { min-height: 105px; resize: vertical; }
    .error { display: none; color: #c0392b; font-size: .76rem; margin-top: 5px; }
    .field.invalid .error { display: block; }
    .field.invalid input { border-color: #c0392b; }
    .form-card .btn { width: 100%; margin-top: 4px; }
    .success { display: none; margin-top: 15px; padding: 14px; border-radius: 10px; background: var(--mint); color: var(--teal-dark); font-weight: 800; text-align: center; }
    .success.visible { display: block; }
    footer { background: var(--navy); color: #c9d5e5; padding: 48px 0 22px; }
    .footer-grid { display: grid; grid-template-columns: 2fr 1fr 1fr; gap: 35px; margin-bottom: 35px; }
    footer h3, footer h4 { color: white; margin-bottom: 12px; }
    footer p, footer a { color: #b5c4d7; font-size: .9rem; }
    footer a { display: block; margin: 7px 0; }
    footer a:hover { color: white; }
    .copyright { border-top: 1px solid #30415e; padding-top: 19px; text-align: center; color: #91a3bb; font-size: .8rem; }
    .analytics-button { position: fixed; right: 22px; bottom: 22px; z-index: 40; width: 54px; height: 54px; border: 0; border-radius: 50%; background: var(--orange); color: var(--navy); font-size: 1.35rem; cursor: pointer; box-shadow: 0 8px 22px rgba(20,33,61,.22); }
    .analytics { display: none; position: fixed; right: 22px; bottom: 88px; z-index: 39; width: 330px; max-width: calc(100vw - 44px); padding: 18px; background: var(--navy); color: white; border: 1px solid #49617f; border-radius: 16px; box-shadow: 0 15px 40px rgba(0,0,0,.25); }
    .analytics.open { display: block; }
    .analytics h3 { margin-bottom: 12px; }
    .stat { display: flex; justify-content: space-between; gap: 12px; padding: 7px 0; border-bottom: 1px solid #30415e; font-size: .82rem; }
    .stat strong { color: #71d7c5; }
    .analytics-actions { display: grid; grid-template-columns: 1fr 1fr; gap: 7px; margin-top: 13px; }
    .analytics-actions button { border: 1px solid #50627c; border-radius: 8px; padding: 8px; color: white; background: #263b5b; cursor: pointer; font-size: .76rem; font-weight: 700; }
    .analytics-actions button:hover { background: #345071; }
    #jsonPreview { margin-top: 10px; height: 105px; background: #0d172a; color: #dce6f4; font: .68rem monospace; }
    @media (max-width: 900px) { .cards { grid-template-columns: repeat(2, 1fr); } .hero-grid { gap: 28px; } }
    @media (max-width: 680px) {
      .topbar .container { justify-content: center; text-align: center; }
      .menu-btn { display: block; }
      nav { display: none; position: absolute; top: 100%; left: 0; right: 0; background: white; padding: 12px 20px 18px; border-bottom: 1px solid var(--line); box-shadow: var(--shadow); flex-direction: column; align-items: stretch; }
      nav.open { display: flex; }
      nav a { text-align: center; }
      .hero { padding: 55px 0; }
      .hero-grid, .article-layout { grid-template-columns: 1fr; }
      .feature-box { transform: none; }
      section { padding: 58px 0; }
      .footer-grid { grid-template-columns: 1fr; gap: 24px; }
      .form-card { padding: 25px 19px; }
    }
    @media (max-width: 480px) { .container { width: min(var(--max), calc(100% - 28px)); } .cards, .form-grid { grid-template-columns: 1fr; } .field.full { grid-column: auto; } .hero-actions a { width: 100%; } }
  </style>
</head>
<body>
  <a class="skip" href="#principal">Pular para o conteúdo</a>
  <div class="topbar"><div class="container"><span>🛠️ Suporte técnico com atendimento transparente</span><span>Segunda a sábado · 9h às 18h</span></div></div>

  <header>
    <div class="container header-inner">
      <a class="brand" href="#inicio" aria-label="ByteCare - início">
        <span class="brand-mark">B</span><span>ByteCare<small>soluções em tecnologia</small></span>
      </a>
      <button class="menu-btn" id="menuBtn" aria-label="Abrir menu" aria-expanded="false">☰</button>
      <nav id="mainNav" aria-label="Navegação principal">
        <a href="#servicos">Serviços</a>
        <a href="#dicas">Dicas</a>
        <a href="#contato">Orçamento</a>
      </nav>
      <a class="nav-cta" href="#contato">Fale com a equipe ↗</a>
    </div>
  </header>

  <main id="principal">
    <section class="hero" id="inicio" data-section="inicio">
      <div class="container hero-grid">
        <div>
          <div class="eyebrow">Tecnologia sem complicação</div>
          <h1>Seu computador merece <span>uma nova chance.</span></h1>
          <p class="hero-copy">Cuidamos do seu computador ou notebook com diagnóstico cuidadoso, soluções práticas e explicações claras em cada etapa.</p>
          <div class="hero-actions">
            <a class="btn" href="#contato" data-track="hero-orcamento">Pedir orçamento gratuito →</a>
            <a class="btn-outline" href="#servicos" data-track="hero-servicos">Conhecer serviços</a>
          </div>
        </div>
        <aside class="feature-box" aria-label="Vantagens da ByteCare">
          <div class="feature-top"><strong>Nosso compromisso</strong><span class="feature-icon">💻</span></div>
          <ul class="feature-list">
            <li><span class="check">✓</span> Diagnóstico explicado com clareza</li>
            <li><span class="check">✓</span> Orçamento antes de qualquer reparo</li>
            <li><span class="check">✓</span> Cuidado com seus arquivos e dados</li>
            <li><span class="check">✓</span> Orientação para evitar novos problemas</li>
          </ul>
        </aside>
      </div>
    </section>

    <section class="services" id="servicos" data-section="servicos">
      <div class="container">
        <div class="section-head"><div class="eyebrow">Como podemos ajudar</div><h2>Soluções para o dia a dia</h2><p>Do cuidado preventivo à recuperação do desempenho, encontre o serviço ideal para seu equipamento.</p></div>
        <div class="cards">
          <article class="card"><div class="card-icon">🧹</div><h3>Manutenção preventiva</h3><p>Limpeza, revisão de componentes e cuidados para reduzir falhas e superaquecimento.</p></article>
          <article class="card"><div class="card-icon">🚀</div><h3>Melhoria de desempenho</h3><p>Avaliação de memória, armazenamento e configurações para deixar o equipamento mais ágil.</p></article>
          <article class="card"><div class="card-icon">🛡️</div><h3>Segurança digital</h3><p>Verificação de ameaças, remoção de programas indesejados e orientações de proteção.</p></article>
          <article class="card"><div class="card-icon">📁</div><h3>Recuperação de arquivos</h3><p>Análise de problemas de acesso e tentativa de recuperação de documentos importantes.</p></article>
        </div>
      </div>
    </section>

    <section id="dicas" data-section="dicas">
      <div class="container article-layout">
        <article class="article">
          <div class="eyebrow">Dica ByteCare</div>
          <h2>4 hábitos que ajudam a conservar seu computador</h2>
          <p>Pequenos cuidados no uso diário podem contribuir para o bom funcionamento do computador e prolongar a vida útil dos componentes.</p>
          <h3>1. Mantenha o sistema atualizado</h3><p>Atualizações ajudam a corrigir falhas e manter os recursos do sistema funcionando adequadamente.</p>
          <h3>2. Organize seus arquivos</h3><p>Evite acumular arquivos desnecessários e mantenha cópias de segurança do que for importante.</p>
          <h3>3. Tenha atenção à ventilação</h3><p>Use o notebook em superfícies firmes e mantenha as saídas de ar desobstruídas.</p>
          <h3>4. Desconfie de links desconhecidos</h3><p>Não abra anexos ou links suspeitos e mantenha uma solução de segurança confiável.</p>
        </article>
        <aside class="tips-box"><h3>Quando procurar assistência?</h3><ul><li>O computador desliga sozinho.</li><li>O equipamento apresenta lentidão constante.</li><li>Há ruídos ou aquecimento fora do normal.</li><li>Arquivos importantes deixaram de abrir.</li></ul></aside>
      </div>
    </section>

    <section class="contact" id="contato" data-section="contato">
      <div class="container">
        <div class="section-head"><div class="eyebrow">Vamos conversar</div><h2>Conte o que está acontecendo</h2><p>Preencha os campos abaixo para registrar sua solicitação de orçamento.</p></div>
        <div class="form-card">
          <h3>Solicitação de atendimento</h3>
          <p class="form-intro">Os campos com * são obrigatórios.</p>
          <form id="quoteForm" novalidate>
            <div class="form-grid">
              <div class="field" id="nameField"><label for="name">Nome *</label><input id="name" name="name" type="text" placeholder="Seu nome"><span class="error">Informe pelo menos 2 caracteres.</span></div>
              <div class="field" id="emailField"><label for="email">E-mail *</label><input id="email" name="email" type="email" placeholder="voce@email.com"><span class="error">Digite um e-mail válido.</span></div>
              <div class="field" id="phoneField"><label for="phone">Telefone / WhatsApp *</label><input id="phone" name="phone" type="tel" placeholder="(31) 99999-9999"><span class="error">Informe um telefone válido com DDD.</span></div>
              <div class="field"><label for="service">Serviço desejado</label><select id="service" name="service"><option value="">Selecione uma opção</option><option>Manutenção preventiva</option><option>Melhoria de desempenho</option><option>Segurança digital</option><option>Recuperação de arquivos</option><option>Outro / Não sei ainda</option></select></div>
              <div class="field full"><label for="message">Descreva o problema</label><textarea id="message" name="message" placeholder="Conte brevemente o que acontece com seu equipamento..."></textarea></div>
            </div>
            <button class="btn" type="submit">Enviar solicitação →</button>
            <div class="success" id="successMessage" role="status">Solicitação registrada! Esta é uma demonstração: nenhum dado foi enviado para um servidor.</div>
          </form>
        </div>
      </div>
    </section>
  </main>

  <footer>
    <div class="container">
      <div class="footer-grid">
        <div><h3>ByteCare</h3><p>Assistência e orientação em tecnologia, com atendimento simples e transparente.</p></div>
        <div><h4>Explore</h4><a href="#servicos">Serviços</a><a href="#dicas">Dicas</a><a href="#contato">Solicitar orçamento</a></div>
        <div><h4>Contato demonstrativo</h4><p>✉️ contato@bytecare.com.br</p><p>📍 Belo Horizonte — MG</p><p>🕒 Seg. a sáb., 9h às 18h</p></div>
      </div>
      <div class="copyright">© 2026 ByteCare — Projeto demonstrativo para fins educacionais.</div>
    </div>
  </footer>

  <button class="analytics-button" id="analyticsToggle" aria-label="Abrir painel de métricas" title="Painel de métricas">📊</button>
  <aside class="analytics" id="analyticsPanel" aria-label="Painel de métricas">
    <h3>📊 Métricas desta visita</h3>
    <div class="stat"><span>Eventos registrados</span><strong id="eventCount">0</strong></div>
    <div class="stat"><span>Tempo na página</span><strong id="timeCount">0s</strong></div>
    <div class="stat"><span>Maior rolagem</span><strong id="scrollCount">0%</strong></div>
    <div class="stat"><span>Solicitações válidas</span><strong id="formCount">0</strong></div>
    <div class="analytics-actions">
      <button type="button" id="showJson">Ver JSON</button>
      <button type="button" id="exportJson">Exportar JSON</button>
      <button type="button" id="refreshStats">Atualizar</button>
      <button type="button" id="clearStats">Limpar dados</button>
    </div>
    <textarea id="jsonPreview" readonly placeholder="Os eventos aparecerão aqui..."></textarea>
  </aside>

  <script>
    (() => {
      const storageKey = "bytecare_metrics";
      const sessionId = "visit_" + Date.now().toString(36);
      const startedAt = Date.now();
      let maxScroll = 0;
      let validForms = 0;
      let currentSection = "inicio";
      const events = [];

      function record(type, details = {}) {
        const item = {
          session: sessionId,
          event: type,
          date: new Date().toISOString(),
          page: location.pathname,
          screen: { width: innerWidth, height: innerHeight },
          details
        };
        events.push(item);
        try { localStorage.setItem(storageKey, JSON.stringify(events)); } catch (error) {}
        updateStats();
      }

      function updateStats() {
        document.getElementById("eventCount").textContent = events.length;
        document.getElementById("timeCount").textContent = Math.floor((Date.now() - startedAt) / 1000) + "s";
        document.getElementById("scrollCount").textContent = maxScroll + "%";
        document.getElementById("formCount").textContent = validForms;
      }

      record("page_view", { title: document.title });

      document.addEventListener("click", (event) => {
        const tracked = event.target.closest("[data-track]");
        if (tracked) record("interaction", { element: tracked.dataset.track, text: tracked.textContent.trim().slice(0, 70) });
      });

      addEventListener("scroll", () => {
        const total = document.documentElement.scrollHeight - innerHeight;
        const percent = total > 0 ? Math.round((scrollY / total) * 100) : 0;
        if (percent > maxScroll) {
          maxScroll = percent;
          if (percent === 25 || percent === 50 || percent === 75 || percent >= 95) record("scroll_depth", { percent });
          updateStats();
        }
      }, { passive: true });

      if ("IntersectionObserver" in window) {
        const observer = new IntersectionObserver((entries) => {
          entries.forEach((entry) => {
            if (entry.isIntersecting) {
              currentSection = entry.target.dataset.section;
              record("section_view", { section: currentSection });
            }
          });
        }, { threshold: 0.55 });
        document.querySelectorAll("[data-section]").forEach((section) => observer.observe(section));
      }

      const menuBtn = document.getElementById("menuBtn");
      const nav = document.getElementById("mainNav");
      menuBtn.addEventListener("click", () => {
        const open = nav.classList.toggle("open");
        menuBtn.setAttribute("aria-expanded", String(open));
        menuBtn.textContent = open ? "✕" : "☰";
      });
      nav.querySelectorAll("a").forEach((link) => link.addEventListener("click", () => {
        nav.classList.remove("open");
        menuBtn.setAttribute("aria-expanded", "false");
        menuBtn.textContent = "☰";
      }));

      const form = document.getElementById("quoteForm");
      const success = document.getElementById("successMessage");
      const emailIsValid = (value) => /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(value);
      const phoneIsValid = (value) => value.replace(/\D/g, "").length >= 10 && value.replace(/\D/g, "").length <= 11;

      form.addEventListener("submit", (event) => {
        event.preventDefault();
        const name = document.getElementById("name").value.trim();
        const email = document.getElementById("email").value.trim();
        const phone = document.getElementById("phone").value.trim();
        const service = document.getElementById("service").value;
        const message = document.getElementById("message").value.trim();

        document.querySelectorAll(".field").forEach((field) => field.classList.remove("invalid"));
        let valid = true;
        if (name.length < 2) { document.getElementById("nameField").classList.add("invalid"); valid = false; }
        if (!emailIsValid(email)) { document.getElementById("emailField").classList.add("invalid"); valid = false; }
        if (!phoneIsValid(phone)) { document.getElementById("phoneField").classList.add("invalid"); valid = false; }

        if (!valid) {
          record("form_validation_error", {});
          form.querySelector(".field.invalid input").focus();
          return;
        }

        validForms++;
        record("form_submit", {
          first_name: name.split(" ")[0],
          email_domain: email.split("@")[1],
          service: service || "Não selecionado",
          message_provided: message.length > 0
        });
        success.classList.add("visible");
        form.reset();
        updateStats();
      });

      form.querySelectorAll("input, select, textarea").forEach((input) => {
        input.addEventListener("input", () => input.closest(".field")?.classList.remove("invalid"));
        input.addEventListener("change", () => input.closest(".field")?.classList.remove("invalid"));
      });

      const panel = document.getElementById("analyticsPanel");
      document.getElementById("analyticsToggle").addEventListener("click", () => {
        panel.classList.toggle("open");
        updateStats();
      });
      document.getElementById("refreshStats").addEventListener("click", updateStats);
      document.getElementById("showJson").addEventListener("click", () => {
        document.getElementById("jsonPreview").value = JSON.stringify(events, null, 2);
      });
      document.getElementById("exportJson").addEventListener("click", () => {
        const file = new Blob([JSON.stringify(events, null, 2)], { type: "application/json" });
        const url = URL.createObjectURL(file);
        const link = document.createElement("a");
        link.href = url;
        link.download = "bytecare-metricas.json";
        link.click();
        URL.revokeObjectURL(url);
      });
      document.getElementById("clearStats").addEventListener("click", () => {
        if (confirm("Deseja apagar as métricas desta visita?")) {
          events.length = 0;
          try { localStorage.removeItem(storageKey); } catch (error) {}
          document.getElementById("jsonPreview").value = "";
          updateStats();
        }
      });

      updateStats();
      setInterval(updateStats, 1000);
    })();
  </script>
</body>
</html>
