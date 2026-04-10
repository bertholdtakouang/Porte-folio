# Porte-folio
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Takouang Berthold — Ingénieur Cybersécurité</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;500;700;800&family=DM+Mono:wght@300;400;500&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #0a0e0d;
    --surface: #111714;
    --surface2: #161e1b;
    --teal: #1fffb4;
    --teal-dim: #0d9e67;
    --teal-muted: #0a4d35;
    --teal-glow: rgba(31,255,180,0.08);
    --text: #e8f2ee;
    --text-muted: #6b8a7d;
    --text-dim: #3d5549;
    --border: rgba(31,255,180,0.12);
    --border-strong: rgba(31,255,180,0.25);
    --font-head: 'Syne', sans-serif;
    --font-mono: 'DM Mono', monospace;
  }

  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  html { scroll-behavior: smooth; }

  body {
    background: var(--bg);
    color: var(--text);
    font-family: var(--font-mono);
    font-size: 14px;
    line-height: 1.7;
    overflow-x: hidden;
  }

  /* Grid background */
  body::before {
    content: '';
    position: fixed;
    inset: 0;
    background-image:
      linear-gradient(rgba(31,255,180,0.03) 1px, transparent 1px),
      linear-gradient(90deg, rgba(31,255,180,0.03) 1px, transparent 1px);
    background-size: 40px 40px;
    pointer-events: none;
    z-index: 0;
  }

  /* NAV */
  nav {
    position: fixed;
    top: 0; left: 0; right: 0;
    z-index: 100;
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 1rem 3rem;
    border-bottom: 1px solid var(--border);
    background: rgba(10,14,13,0.92);
    backdrop-filter: blur(12px);
  }

  .nav-logo {
    font-family: var(--font-head);
    font-weight: 800;
    font-size: 16px;
    color: var(--teal);
    letter-spacing: -0.02em;
  }

  .nav-links { display: flex; gap: 2rem; list-style: none; }
  .nav-links a {
    color: var(--text-muted);
    text-decoration: none;
    font-size: 12px;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    transition: color 0.2s;
  }
  .nav-links a:hover { color: var(--teal); }

  /* MAIN LAYOUT */
  main { position: relative; z-index: 1; }

  section { padding: 5rem 3rem; max-width: 1100px; margin: 0 auto; }

  /* HERO */
  #hero {
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    padding-top: 8rem;
    max-width: 1100px;
    margin: 0 auto;
  }

  .hero-label {
    font-size: 11px;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--teal);
    margin-bottom: 1.5rem;
    display: flex;
    align-items: center;
    gap: 10px;
  }
  .hero-label::before {
    content: '';
    display: inline-block;
    width: 24px;
    height: 1px;
    background: var(--teal);
  }

  h1 {
    font-family: var(--font-head);
    font-size: clamp(52px, 8vw, 96px);
    font-weight: 800;
    line-height: 0.95;
    letter-spacing: -0.03em;
    color: var(--text);
    margin-bottom: 1.5rem;
  }

  h1 span { color: var(--teal); }

  .hero-sub {
    font-size: 15px;
    color: var(--text-muted);
    max-width: 560px;
    line-height: 1.8;
    margin-bottom: 2.5rem;
  }

  .hero-cta {
    display: flex;
    gap: 1rem;
    flex-wrap: wrap;
  }

  .btn {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    padding: 0.75rem 1.5rem;
    font-family: var(--font-mono);
    font-size: 12px;
    letter-spacing: 0.08em;
    text-transform: uppercase;
    text-decoration: none;
    border-radius: 2px;
    transition: all 0.2s;
    cursor: pointer;
    border: none;
  }

  .btn-primary {
    background: var(--teal);
    color: #0a0e0d;
    font-weight: 500;
  }
  .btn-primary:hover { background: #fff; }

  .btn-outline {
    background: transparent;
    color: var(--teal);
    border: 1px solid var(--border-strong);
  }
  .btn-outline:hover { background: var(--teal-glow); border-color: var(--teal); }

  .hero-stats {
    display: flex;
    gap: 3rem;
    margin-top: 4rem;
    padding-top: 3rem;
    border-top: 1px solid var(--border);
  }

  .stat-item {}
  .stat-num {
    font-family: var(--font-head);
    font-size: 32px;
    font-weight: 800;
    color: var(--teal);
    line-height: 1;
  }
  .stat-label {
    font-size: 11px;
    color: var(--text-muted);
    letter-spacing: 0.08em;
    text-transform: uppercase;
    margin-top: 4px;
  }

  /* SECTION HEADERS */
  .section-header {
    display: flex;
    align-items: center;
    gap: 16px;
    margin-bottom: 3rem;
  }

  .section-num {
    font-size: 11px;
    color: var(--teal);
    letter-spacing: 0.1em;
  }

  h2 {
    font-family: var(--font-head);
    font-size: 36px;
    font-weight: 800;
    letter-spacing: -0.02em;
    color: var(--text);
  }

  .section-line {
    flex: 1;
    height: 1px;
    background: var(--border);
  }

  /* ABOUT */
  #about {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 5rem;
    align-items: start;
    padding-top: 5rem;
  }

  .about-text p {
    color: var(--text-muted);
    line-height: 1.9;
    margin-bottom: 1rem;
  }

  .about-text p strong {
    color: var(--text);
    font-weight: 500;
  }

  .contact-list { list-style: none; margin-top: 2rem; }
  .contact-list li {
    display: flex;
    align-items: center;
    gap: 12px;
    padding: 10px 0;
    border-bottom: 1px solid var(--border);
    font-size: 13px;
    color: var(--text-muted);
  }
  .contact-list li:last-child { border-bottom: none; }
  .contact-list .c-label {
    font-size: 10px;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: var(--teal-dim);
    min-width: 70px;
  }
  .contact-list a { color: var(--text); text-decoration: none; }
  .contact-list a:hover { color: var(--teal); }

  /* SKILLS */
  #skills { background: none; }

  .skills-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 1px;
    border: 1px solid var(--border);
  }

  .skill-group {
    padding: 1.5rem;
    background: var(--surface);
    transition: background 0.2s;
  }
  .skill-group:hover { background: var(--surface2); }

  .skill-group-title {
    font-size: 10px;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: var(--teal);
    margin-bottom: 1rem;
    padding-bottom: 0.5rem;
    border-bottom: 1px solid var(--border);
  }

  .skill-tags { display: flex; flex-wrap: wrap; gap: 6px; }

  .tag {
    display: inline-block;
    padding: 4px 10px;
    font-size: 11px;
    border: 1px solid var(--border);
    border-radius: 1px;
    color: var(--text-muted);
    background: transparent;
    transition: all 0.2s;
  }
  .tag:hover { border-color: var(--teal); color: var(--teal); background: var(--teal-glow); }
  .tag.highlight { border-color: var(--teal-muted); color: var(--teal); background: rgba(31,255,180,0.05); }

  /* EXPERIENCE */
  .exp-list { display: flex; flex-direction: column; gap: 0; }

  .exp-item {
    display: grid;
    grid-template-columns: 180px 1fr;
    gap: 2rem;
    padding: 2.5rem 0;
    border-bottom: 1px solid var(--border);
    position: relative;
  }
  .exp-item:first-child { padding-top: 0; }

  .exp-meta {}
  .exp-date {
    font-size: 11px;
    letter-spacing: 0.06em;
    color: var(--teal-dim);
    margin-bottom: 4px;
  }
  .exp-company {
    font-size: 12px;
    color: var(--text-muted);
  }
  .exp-type {
    display: inline-block;
    margin-top: 8px;
    font-size: 10px;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    padding: 3px 8px;
    border: 1px solid var(--border);
    color: var(--text-dim);
  }

  .exp-content {}
  .exp-title {
    font-family: var(--font-head);
    font-size: 18px;
    font-weight: 700;
    color: var(--text);
    margin-bottom: 1rem;
    letter-spacing: -0.01em;
  }

  .exp-bullets { list-style: none; }
  .exp-bullets li {
    padding: 4px 0;
    padding-left: 16px;
    position: relative;
    color: var(--text-muted);
    font-size: 13px;
    line-height: 1.7;
  }
  .exp-bullets li::before {
    content: '›';
    position: absolute;
    left: 0;
    color: var(--teal);
  }

  /* PROJECTS */
  .projects-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 1px;
    border: 1px solid var(--border);
  }

  .project-card {
    background: var(--surface);
    padding: 2rem;
    transition: background 0.2s;
    position: relative;
    overflow: hidden;
  }
  .project-card:hover { background: var(--surface2); }
  .project-card::after {
    content: '';
    position: absolute;
    top: 0; left: 0;
    width: 3px;
    height: 0;
    background: var(--teal);
    transition: height 0.3s;
  }
  .project-card:hover::after { height: 100%; }

  .project-num {
    font-size: 10px;
    letter-spacing: 0.15em;
    color: var(--text-dim);
    margin-bottom: 1rem;
  }

  .project-title {
    font-family: var(--font-head);
    font-size: 18px;
    font-weight: 700;
    color: var(--text);
    margin-bottom: 0.75rem;
    letter-spacing: -0.01em;
  }

  .project-desc {
    font-size: 13px;
    color: var(--text-muted);
    line-height: 1.8;
    margin-bottom: 1.25rem;
  }

  .project-tags { display: flex; flex-wrap: wrap; gap: 6px; }

  /* CERTS */
  .certs-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 1px;
    border: 1px solid var(--border);
  }

  .cert-card {
    background: var(--surface);
    padding: 1.5rem;
    transition: background 0.2s;
  }
  .cert-card:hover { background: var(--surface2); }

  .cert-icon {
    font-size: 10px;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: var(--teal);
    margin-bottom: 0.75rem;
  }

  .cert-name {
    font-family: var(--font-head);
    font-size: 16px;
    font-weight: 700;
    color: var(--text);
    margin-bottom: 0.25rem;
    letter-spacing: -0.01em;
  }

  .cert-detail {
    font-size: 12px;
    color: var(--text-muted);
  }

  .cert-status {
    display: inline-block;
    margin-top: 10px;
    font-size: 10px;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    padding: 3px 8px;
    border: 1px solid var(--teal-muted);
    color: var(--teal);
    background: rgba(31,255,180,0.04);
  }
  .cert-status.pending {
    border-color: var(--border);
    color: var(--text-dim);
    background: transparent;
  }

  /* FORMATION */
  .edu-list { display: flex; flex-direction: column; gap: 1px; border: 1px solid var(--border); }

  .edu-item {
    display: grid;
    grid-template-columns: 100px 1fr;
    gap: 2rem;
    padding: 1.75rem;
    background: var(--surface);
    align-items: start;
    transition: background 0.2s;
  }
  .edu-item:hover { background: var(--surface2); }

  .edu-year {
    font-size: 11px;
    color: var(--teal);
    letter-spacing: 0.06em;
    padding-top: 3px;
  }

  .edu-degree {
    font-family: var(--font-head);
    font-size: 16px;
    font-weight: 700;
    color: var(--text);
    letter-spacing: -0.01em;
    margin-bottom: 4px;
  }

  .edu-school {
    font-size: 12px;
    color: var(--text-muted);
  }

  /* FOOTER */
  footer {
    position: relative;
    z-index: 1;
    border-top: 1px solid var(--border);
    padding: 2rem 3rem;
    display: flex;
    justify-content: space-between;
    align-items: center;
    max-width: 100%;
  }

  .footer-copy { font-size: 11px; color: var(--text-dim); }
  .footer-email {
    font-size: 13px;
    color: var(--teal);
    text-decoration: none;
    letter-spacing: 0.04em;
  }
  .footer-email:hover { text-decoration: underline; }

  /* ANIMATIONS */
  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(20px); }
    to { opacity: 1; transform: translateY(0); }
  }

  .fade-up { animation: fadeUp 0.6s ease forwards; opacity: 0; }
  .delay-1 { animation-delay: 0.1s; }
  .delay-2 { animation-delay: 0.2s; }
  .delay-3 { animation-delay: 0.3s; }
  .delay-4 { animation-delay: 0.4s; }
  .delay-5 { animation-delay: 0.6s; }

  /* RESPONSIVE */
  @media (max-width: 768px) {
    nav { padding: 1rem 1.5rem; }
    .nav-links { display: none; }
    section { padding: 3rem 1.5rem; }
    #hero { padding: 7rem 1.5rem 3rem; }
    #about { grid-template-columns: 1fr; gap: 2rem; }
    .skills-grid { grid-template-columns: 1fr 1fr; }
    .exp-item { grid-template-columns: 1fr; gap: 0.5rem; }
    .projects-grid { grid-template-columns: 1fr; }
    .certs-grid { grid-template-columns: 1fr; }
    .hero-stats { gap: 2rem; flex-wrap: wrap; }
    footer { flex-direction: column; gap: 1rem; text-align: center; }
  }

  /* SCROLLBAR */
  ::-webkit-scrollbar { width: 4px; }
  ::-webkit-scrollbar-track { background: var(--bg); }
  ::-webkit-scrollbar-thumb { background: var(--teal-muted); }
</style>
</head>
<body>

<nav>
  <div class="nav-logo">BT<span style="color:var(--text-muted)">_</span></div>
  <ul class="nav-links">
    <li><a href="#about">À propos</a></li>
    <li><a href="#skills">Compétences</a></li>
    <li><a href="#experience">Expériences</a></li>
    <li><a href="#projects">Projets</a></li>
    <li><a href="#certs">Certifications</a></li>
    <li><a href="#education">Formation</a></li>
  </ul>
</nav>

<main>

  <!-- HERO -->
  <div id="hero" style="padding-left:3rem;padding-right:3rem;">
    <div class="hero-label fade-up">Disponible · CDI · Cybersécurité</div>
    <h1 class="fade-up delay-1">Takouang<br><span>Berthold</span></h1>
    <p class="hero-sub fade-up delay-2">
      Ingénieur Systèmes, Réseaux & Cybersécurité. Spécialisé Microsoft 365, SOC, MDM et sécurité des réseaux. Basé à Dijon, mobile toute la France.
    </p>
    <div class="hero-cta fade-up delay-3">
      <a href="mailto:bertholdtakouang@gmail.com" class="btn btn-primary">Contact →</a>
      <a href="https://linkedin.com/in/berthold-takouang" target="_blank" class="btn btn-outline">LinkedIn</a>
    </div>
    <div class="hero-stats fade-up delay-5">
      <div class="stat-item">
        <div class="stat-num">2+</div>
        <div class="stat-label">Années d'expérience</div>
      </div>
      <div class="stat-item">
        <div class="stat-num">3</div>
        <div class="stat-label">Certifications</div>
      </div>
      <div class="stat-item">
        <div class="stat-num">860</div>
        <div class="stat-label">Score TOEIC</div>
      </div>
      <div class="stat-item">
        <div class="stat-num">M365</div>
        <div class="stat-label">Environnement principal</div>
      </div>
    </div>
  </div>

  <!-- ABOUT -->
  <section id="about">
    <div class="about-text">
      <div class="section-header">
        <span class="section-num">01</span>
        <h2>À propos</h2>
        <div class="section-line"></div>
      </div>
      <p>Ingénieur cybersécurité diplômé, je me spécialise en <strong>sécurité et qualité des réseaux</strong>. Je maîtrise les environnements Microsoft 365, la gestion MDM via Intune et l'administration systèmes.</p>
      <p>Mon appétence pour la <strong>détection des menaces et les opérations SOC</strong> me permet d'apporter une vision défensive concrète, renforcée par une expérience terrain en alternance.</p>
      <p>Je recherche un <strong>premier CDI</strong> pour contribuer à la sécurisation d'un système d'information d'envergure.</p>
    </div>
    <div>
      <ul class="contact-list">
        <li><span class="c-label">Email</span><a href="mailto:bertholdtakouang@gmail.com">bertholdtakouang@gmail.com</a></li>
        <li><span class="c-label">Tél.</span><a href="tel:0776089484">07 76 08 94 84</a></li>
        <li><span class="c-label">Lieu</span>Dijon · Mobile France entière</li>
        <li><span class="c-label">LinkedIn</span><a href="https://linkedin.com/in/berthold-takouang" target="_blank">berthold takouang</a></li>
        <li><span class="c-label">Langues</span>Français (courant) · Anglais B2</li>
        <li><span class="c-label">Dispo.</span>CDI — 2026</li>
      </ul>
    </div>
  </section>

  <!-- SKILLS -->
  <section id="skills">
    <div class="section-header">
      <span class="section-num">02</span>
      <h2>Compétences</h2>
      <div class="section-line"></div>
    </div>
    <div class="skills-grid">
      <div class="skill-group">
        <div class="skill-group-title">Sécurité & SOC</div>
        <div class="skill-tags">
          <span class="tag highlight">Microsoft Defender</span>
          <span class="tag highlight">Sentinel</span>
          <span class="tag highlight">Purview</span>
          <span class="tag">Watchguard</span>
          <span class="tag">VPN SSL</span>
          <span class="tag">Keeper (MDP)</span>
          <span class="tag">Segmentation réseau</span>
        </div>
      </div>
      <div class="skill-group">
        <div class="skill-group-title">Cloud & Infra</div>
        <div class="skill-tags">
          <span class="tag highlight">Microsoft 365</span>
          <span class="tag highlight">Intune MDM</span>
          <span class="tag">Active Directory</span>
          <span class="tag">Windows Server</span>
          <span class="tag">DHCP / DNS</span>
          <span class="tag">Veeam Backup</span>
        </div>
      </div>
      <div class="skill-group">
        <div class="skill-group-title">Pentest & Audit</div>
        <div class="skill-tags">
          <span class="tag">PTES</span>
          <span class="tag">OWASP</span>
          <span class="tag">DVWA</span>
          <span class="tag">SQLi / XSS / CSRF</span>
          <span class="tag">Analyse vulnérabilités</span>
        </div>
      </div>
      <div class="skill-group">
        <div class="skill-group-title">Réseaux</div>
        <div class="skill-tags">
          <span class="tag">Switching / Routing</span>
          <span class="tag">VLAN</span>
          <span class="tag">TCP/IP</span>
          <span class="tag">Cisco</span>
          <span class="tag">GPO</span>
        </div>
      </div>
    </div>
  </section>

  <!-- EXPERIENCE -->
  <section id="experience">
    <div class="section-header">
      <span class="section-num">03</span>
      <h2>Expériences</h2>
      <div class="section-line"></div>
    </div>
    <div class="exp-list">

      <div class="exp-item">
        <div class="exp-meta">
          <div class="exp-date">Sept. 2025 – Présent</div>
          <div class="exp-company">GAFIC 1965<br>Genlis, BFC</div>
          <div class="exp-type">Alternance</div>
        </div>
        <div class="exp-content">
          <div class="exp-title">Ingénieur Réseaux & Cybersécurité Microsoft 365</div>
          <ul class="exp-bullets">
            <li>Administration des tenants Microsoft 365 et gestion du parc via Intune (conformité, sécurité, inscription postes & mobiles)</li>
            <li>Configuration du firewall Watchguard, VPN Mobile SSL et segmentation réseau</li>
            <li>Déploiement du gestionnaire de mots de passe Keeper ; participation à la rédaction du PCA</li>
            <li>Gestion des incidents via Microsoft Defender ; support IT N1 & N2</li>
            <li>Gestion des sauvegardes avec Veeam Backup</li>
            <li>Rédaction des procédures de sécurité : onboarding/offboarding, bonnes pratiques postes de travail</li>
          </ul>
        </div>
      </div>

      <div class="exp-item">
        <div class="exp-meta">
          <div class="exp-date">Juin – Sept. 2025</div>
          <div class="exp-company">BLOOMING<br>Strasbourg</div>
          <div class="exp-type">Stage</div>
        </div>
        <div class="exp-content">
          <div class="exp-title">Stagiaire Administration Systèmes & Réseaux</div>
          <ul class="exp-bullets">
            <li>Création et déploiement d'un Master Windows (image standardisée pour déploiement à grande échelle)</li>
            <li>Rédaction de la documentation technique associée (procédures, guides d'exploitation)</li>
          </ul>
        </div>
      </div>

    </div>
  </section>

  <!-- PROJECTS -->
  <section id="projects">
    <div class="section-header">
      <span class="section-num">04</span>
      <h2>Projets</h2>
      <div class="section-line"></div>
    </div>
    <div class="projects-grid">
      <div class="project-card">
        <div class="project-num">Projet 01</div>
        <div class="project-title">Pentest · Application Web DVWA</div>
        <p class="project-desc">Analyse et exploitation de vulnérabilités (SQLi, XSS, CSRF) sur DVWA selon les méthodologies PTES et OWASP. Rapport d'audit complet avec recommandations de remédiation.</p>
        <div class="project-tags">
          <span class="tag">PTES</span>
          <span class="tag">OWASP</span>
          <span class="tag">SQLi</span>
          <span class="tag">XSS</span>
          <span class="tag">CSRF</span>
        </div>
      </div>
      <div class="project-card">
        <div class="project-num">Projet 02</div>
        <div class="project-title">Infrastructure Windows Server locale</div>
        <p class="project-desc">Déploiement d'un serveur Windows avec Active Directory, DHCP et DNS. Intégration de postes Windows et Linux dans le domaine, gestion des GPO et des utilisateurs.</p>
        <div class="project-tags">
          <span class="tag">Active Directory</span>
          <span class="tag">DHCP</span>
          <span class="tag">DNS</span>
          <span class="tag">GPO</span>
          <span class="tag">Windows Server</span>
        </div>
      </div>
    </div>
  </section>

  <!-- CERTIFICATIONS -->
  <section id="certs">
    <div class="section-header">
      <span class="section-num">05</span>
      <h2>Certifications</h2>
      <div class="section-line"></div>
    </div>
    <div class="certs-grid">
      <div class="cert-card">
        <div class="cert-icon">Cisco</div>
        <div class="cert-name">CCNA 1, 2 & 3</div>
        <div class="cert-detail">Introduction, Switching & Routing, Enterprise Networking</div>
        <div class="cert-status">Obtenu</div>
      </div>
      <div class="cert-card">
        <div class="cert-icon">ETS Global</div>
        <div class="cert-name">TOEIC — 860 / 990</div>
        <div class="cert-detail">Niveau B2 — Anglais professionnel</div>
        <div class="cert-status">Obtenu</div>
      </div>
      <div class="cert-card">
        <div class="cert-icon">Microsoft</div>
        <div class="cert-name">SC-200</div>
        <div class="cert-detail">Security Operations Analyst — En cours de préparation</div>
        <div class="cert-status pending">En cours</div>
      </div>
    </div>
  </section>

  <!-- EDUCATION -->
  <section id="education">
    <div class="section-header">
      <span class="section-num">06</span>
      <h2>Formation</h2>
      <div class="section-line"></div>
    </div>
    <div class="edu-list">
      <div class="edu-item">
        <div class="edu-year">2023 – 2026</div>
        <div>
          <div class="edu-degree">Diplôme d'Ingénieur — Sécurité & Qualité des Réseaux Informatiques</div>
          <div class="edu-school">Polytech Dijon · Université de Bourgogne Europe</div>
        </div>
      </div>
      <div class="edu-item">
        <div class="edu-year">2020 – 2023</div>
        <div>
          <div class="edu-degree">Classes Préparatoires aux Grandes Écoles d'Ingénieurs</div>
          <div class="edu-school">IUC (Institut Universitaire de la Côte) · Douala, Cameroun</div>
        </div>
      </div>
    </div>
  </section>

</main>

<footer>
  <div class="footer-copy">© 2026 Takouang Berthold — Ingénieur Cybersécurité</div>
  <a href="mailto:bertholdtakouang@gmail.com" class="footer-email">bertholdtakouang@gmail.com</a>
</footer>

<script>
  // Smooth reveal on scroll
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.style.opacity = '1';
        entry.target.style.transform = 'translateY(0)';
      }
    });
  }, { threshold: 0.1 });

  document.querySelectorAll('section').forEach(el => {
    el.style.opacity = '0';
    el.style.transform = 'translateY(16px)';
    el.style.transition = 'opacity 0.6s ease, transform 0.6s ease';
    observer.observe(el);
  });
</script>

</body>
</html>
