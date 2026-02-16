<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=yes">
    <title>Terminator Social Boost</title>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Poppins', sans-serif;
            background: #f5f7fa;
            color: #1e293b;
            line-height: 1.5;
        }

        :root {
            --primary: #2563eb;
            --primary-dark: #1d4ed8;
            --secondary: #7c3aed;
            --accent: #ea580c;
            --success: #16a34a;
            --dark: #0f172a;
            --light: #f8fafc;
            --gray: #64748b;
            --instagram: #d62976;
            --tiktok: #000000;
            --facebook: #1877f2;
            --kwai: #ff6b00;
            --account: #9333ea;
            --gold: #fbbf24;
        }

        .container {
            width: 100%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 15px;
        }

        /* Header fixo */
        header {
            background: white;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            z-index: 1000;
            padding: 12px 0;
        }

        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 8px;
            font-size: 1.4rem;
            font-weight: 700;
            color: var(--primary);
        }

        .logo i {
            color: var(--accent);
            font-size: 1.6rem;
        }

        .nav-links {
            display: flex;
            gap: 20px;
        }

        .nav-links a {
            text-decoration: none;
            color: var(--dark);
            font-weight: 500;
            font-size: 0.95rem;
            padding: 5px 0;
        }

        .nav-links a:hover {
            color: var(--primary);
        }

        .mobile-menu-btn {
            display: none;
            font-size: 1.5rem;
            cursor: pointer;
            color: var(--dark);
        }

        /* Hero Section */
        .hero {
            padding: 100px 0 60px;
            background: linear-gradient(135deg, #dbeafe 0%, white 100%);
            margin-top: 60px;
        }

        .hero-content {
            max-width: 700px;
        }

        .hero h1 {
            font-size: 2.2rem;
            margin-bottom: 15px;
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .hero p {
            font-size: 1rem;
            color: var(--gray);
            margin-bottom: 25px;
        }

        .btn {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            background: var(--primary);
            color: white;
            padding: 12px 24px;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 600;
            font-size: 0.95rem;
            border: none;
            cursor: pointer;
            transition: 0.3s;
            width: fit-content;
        }

        .btn:hover {
            background: var(--primary-dark);
            transform: translateY(-2px);
        }

        .btn-accent {
            background: var(--accent);
        }

        .btn-account {
            background: var(--account);
        }

        .btn-sm {
            padding: 8px 16px;
            font-size: 0.85rem;
        }

        section {
            padding: 60px 0;
        }

        .section-title {
            text-align: center;
            margin-bottom: 40px;
        }

        .section-title h2 {
            font-size: 1.8rem;
            color: var(--dark);
            margin-bottom: 10px;
        }

        .section-title p {
            color: var(--gray);
            font-size: 1rem;
        }

        .benefits-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
        }

        .benefit-card {
            background: white;
            padding: 25px 20px;
            border-radius: 15px;
            text-align: center;
            box-shadow: 0 4px 12px rgba(0,0,0,0.05);
        }

        .benefit-icon {
            width: 60px;
            height: 60px;
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto 15px;
            color: white;
            font-size: 1.4rem;
        }

        .platform-selector {
            display: flex;
            justify-content: center;
            gap: 10px;
            margin-bottom: 30px;
            flex-wrap: wrap;
        }

        .platform-btn {
            background: white;
            border: 2px solid var(--primary);
            color: var(--primary);
            padding: 10px 20px;
            border-radius: 50px;
            font-weight: 600;
            font-size: 0.9rem;
            cursor: pointer;
            transition: 0.3s;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .platform-btn.active {
            background: var(--primary);
            color: white;
        }

        .platform-btn.tiktok.active {
            background: var(--tiktok);
            border-color: var(--tiktok);
        }

        .platform-btn.instagram.active {
            background: var(--instagram);
            border-color: var(--instagram);
        }

        .platform-btn.facebook.active {
            background: var(--facebook);
            border-color: var(--facebook);
        }

        .platform-btn.kwai.active {
            background: var(--kwai);
            border-color: var(--kwai);
        }

        .platform-btn.account.active {
            background: var(--account);
            border-color: var(--account);
        }

        .services-grid {
            display: none;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 20px;
        }

        .services-grid.active {
            display: grid;
        }

        .service-card {
            background: white;
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 4px 12px rgba(0,0,0,0.08);
            position: relative;
            transition: 0.3s;
            height: fit-content;
            display: flex;
            flex-direction: column;
        }

        .service-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 8px 20px rgba(0,0,0,0.12);
        }

        .service-card.popular {
            border: 2px solid var(--accent);
        }

        .popular-badge {
            position: absolute;
            top: 10px;
            right: 10px;
            background: var(--accent);
            color: white;
            padding: 4px 12px;
            border-radius: 20px;
            font-size: 0.7rem;
            font-weight: 600;
            z-index: 1;
        }

        .service-header {
            padding: 20px 20px 15px;
            border-bottom: 1px solid #e2e8f0;
        }

        .service-header h3 {
            font-size: 1.2rem;
            margin-bottom: 5px;
        }

        .service-price {
            font-size: 2rem;
            font-weight: 700;
            color: var(--primary);
            line-height: 1.2;
        }

        .service-details {
            padding: 15px 20px;
            flex: 1;
        }

        .service-features {
            list-style: none;
            margin-bottom: 15px;
        }

        .service-features li {
            margin: 8px 0;
            padding-left: 25px;
            position: relative;
            font-size: 0.9rem;
        }

        .service-features li::before {
            content: "✓";
            position: absolute;
            left: 0;
            color: var(--success);
            font-weight: bold;
        }

        .service-features li.highlight::before {
            content: "🔥";
            color: var(--accent);
        }

        .service-features li.super-highlight::before {
            content: "⚡";
            color: var(--gold);
        }

        /* Vantagens extras no card */
        .vantagens-rapidas {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
            margin: 10px 0 15px;
            padding-top: 10px;
            border-top: 1px dashed #e2e8f0;
        }

        .vantagem-item-mini {
            display: flex;
            align-items: center;
            gap: 5px;
            font-size: 0.75rem;
            background: #f1f5f9;
            padding: 4px 8px;
            border-radius: 20px;
            color: var(--dark);
        }

        .vantagem-item-mini i {
            color: var(--primary);
            font-size: 0.8rem;
        }

        .processo-mini {
            display: flex;
            align-items: center;
            justify-content: space-between;
            background: #f8fafc;
            padding: 8px 12px;
            border-radius: 30px;
            margin: 10px 0;
            font-size: 0.7rem;
            color: var(--gray);
        }

        .processo-mini span {
            display: flex;
            align-items: center;
            gap: 3px;
        }

        .processo-mini i {
            color: var(--primary);
        }

        .service-footer {
            padding: 15px 20px 20px;
            background: #f8fafc;
            text-align: center;
        }

        .service-footer .btn {
            width: 100%;
            font-size: 1rem;
            padding: 12px;
        }

        .process-steps {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 15px;
        }

        .process-step {
            text-align: center;
            background: white;
            padding: 20px 15px;
            border-radius: 15px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.05);
        }

        .step-number {
            width: 45px;
            height: 45px;
            background: var(--primary);
            color: white;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.2rem;
            font-weight: 700;
            margin: 0 auto 12px;
        }

        /* FAQ aprimorado */
        .faq-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 20px;
        }

        .faq-item {
            background: white;
            border-radius: 12px;
            padding: 20px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.05);
            transition: 0.3s;
            border-left: 4px solid var(--primary);
        }

        .faq-item.seguranca {
            border-left-color: var(--accent);
            background: linear-gradient(145deg, white, #fff4e6);
        }

        .faq-item:hover {
            transform: translateX(5px);
            box-shadow: 0 8px 20px rgba(37,99,235,0.15);
        }

        .faq-pergunta {
            display: flex;
            align-items: center;
            gap: 12px;
            margin-bottom: 8px;
        }

        .faq-pergunta i {
            font-size: 1.4rem;
            color: var(--primary);
            background: #dbeafe;
            padding: 8px;
            border-radius: 10px;
        }

        .faq-item.seguranca .faq-pergunta i {
            color: var(--accent);
            background: #fee2d6;
        }

        .faq-pergunta h4 {
            font-size: 1rem;
        }

        .faq-resposta {
            padding-left: 44px;
            font-size: 0.9rem;
            color: var(--gray);
        }

        .faq-resposta strong {
            color: var(--primary);
        }

        .faq-item.seguranca .faq-resposta strong {
            color: var(--accent);
        }

        .contact-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 30px;
            background: white;
            border-radius: 20px;
            padding: 30px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.05);
        }

        .contact-item {
            display: flex;
            align-items: center;
            gap: 15px;
            margin-bottom: 20px;
        }

        .contact-icon {
            width: 45px;
            height: 45px;
            background: #dbeafe;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--primary);
            font-size: 1.2rem;
        }

        footer {
            background: var(--dark);
            color: white;
            padding: 40px 0 20px;
        }

        .footer-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
            gap: 30px;
            margin-bottom: 30px;
        }

        .footer-links {
            list-style: none;
        }

        .footer-links a {
            color: #94a3b8;
            text-decoration: none;
            font-size: 0.9rem;
            transition: 0.3s;
        }

        .footer-links a:hover {
            color: white;
        }

        .copyright {
            text-align: center;
            padding-top: 20px;
            border-top: 1px solid #334155;
            color: #94a3b8;
            font-size: 0.9rem;
        }

        /* Botão flutuante WhatsApp */
        .whatsapp-float {
            position: fixed;
            bottom: 30px;
            right: 30px;
            background: #25D366;
            color: white;
            width: 60px;
            height: 60px;
            border-radius: 50%;
            text-align: center;
            font-size: 30px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.2);
            z-index: 1000;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: all 0.3s ease;
            text-decoration: none;
        }

        .whatsapp-float:hover {
            background: #128C7E;
            transform: scale(1.1);
            box-shadow: 0 6px 16px rgba(0,0,0,0.3);
        }

        @media (max-width: 768px) {
            .nav-links {
                display: none;
                position: absolute;
                top: 100%;
                left: 0;
                right: 0;
                background: white;
                flex-direction: column;
                padding: 20px;
                gap: 15px;
                box-shadow: 0 4px 12px rgba(0,0,0,0.1);
            }
            .nav-links.active { display: flex; }
            .mobile-menu-btn { display: block; }
            .hero h1 { font-size: 1.8rem; }
            .process-steps { grid-template-columns: repeat(2, 1fr); }
            .faq-grid { grid-template-columns: 1fr; }
            .contact-grid { grid-template-columns: 1fr; }
            .platform-selector { flex-direction: column; align-items: stretch; }
            .platform-btn { justify-content: center; }
            .whatsapp-float {
                bottom: 20px;
                right: 20px;
                width: 50px;
                height: 50px;
                font-size: 26px;
            }
        }

        @media (max-width: 480px) {
            .hero h1 { font-size: 1.6rem; }
            .process-steps { grid-template-columns: 1fr; }
            .benefits-grid { grid-template-columns: 1fr; }
            .services-grid { grid-template-columns: 1fr; }
            .btn { width: 100%; }
        }

        .flex { display: flex; gap: 15px; flex-wrap: wrap; }
    </style>
</head>
<body>
    <header>
        <div class="container">
            <nav>
                <div class="logo">
                    <i class="fas fa-bolt"></i>
                    <span>Terminator</span>
                </div>
                <div class="nav-links" id="navLinks">
                    <a href="#beneficios">Benefícios</a>
                    <a href="#servicos">Serviços</a>
                    <a href="#contas">Contas</a>
                    <a href="#faq">FAQ</a>
                    <a href="#contato">Contato</a>
                </div>
                <div class="mobile-menu-btn" id="mobileMenuBtn">
                    <i class="fas fa-bars"></i>
                </div>
            </nav>
        </div>
    </header>

    <section class="hero">
        <div class="container">
            <div class="hero-content">
                <h1>Engajamento Premium + Contas Verificadas</h1>
                <p>Pacotes com métricas acima da média. Visualizações, seguidores e engajamentos reais com entrega ultra-rápida.</p>
                <div class="flex">
                    <a href="#servicos" class="btn"><i class="fas fa-rocket"></i> Ver Pacotes</a>
                    <a href="#contas" class="btn btn-account"><i class="fas fa-users"></i> Comprar Contas</a>
                </div>
            </div>
        </div>
    </section>

    <section id="beneficios">
        <div class="container">
            <div class="section-title">
                <h2>Por que escolher a Terminator?</h2>
                <p>Métricas superiores com qualidade incomparável</p>
            </div>
            <div class="benefits-grid">
                <div class="benefit-card">
                    <div class="benefit-icon"><i class="fas fa-chart-line"></i></div>
                    <h3>+300% Mais</h3>
                    <p>Até 3x mais visualizações que a concorrência</p>
                </div>
                <div class="benefit-card">
                    <div class="benefit-icon"><i class="fas fa-tachometer-alt"></i></div>
                    <h3>Entrega em 2h</h3>
                    <p>Começamos em até 2 horas</p>
                </div>
                <div class="benefit-card">
                    <div class="benefit-icon"><i class="fas fa-headset"></i></div>
                    <h3>Suporte 24/7</h3>
                    <p>Atendimento em 5 minutos</p>
                </div>
            </div>
        </div>
    </section>

    <section id="servicos" style="background: #dbeafe;">
        <div class="container">
            <div class="section-title">
                <h2>🔥 Pacotes de Engajamento</h2>
                <p>Escolha sua plataforma</p>
            </div>
            
            <div class="platform-selector">
                <button class="platform-btn tiktok active" data-platform="tiktok"><i class="fab fa-tiktok"></i> TikTok</button>
                <button class="platform-btn instagram" data-platform="instagram"><i class="fab fa-instagram"></i> Instagram</button>
                <button class="platform-btn facebook" data-platform="facebook"><i class="fab fa-facebook"></i> Facebook</button>
                <button class="platform-btn kwai" data-platform="kwai"><i class="fas fa-video"></i> Kwai</button>
            </div>

            <!-- TikTok -->
            <div class="services-grid active" id="tiktok-plans">
                <div class="service-card">
                    <div class="service-header"><h3>Básico</h3><div class="service-price">R$14,99</div></div>
                    <div class="service-details">
                        <ul class="service-features">
                            <li class="super-highlight">5.000 views</li>
                            <li class="highlight">1.000 curtidas</li>
                            <li>500 compartilhamentos</li>
                            <li>Entrega 12-24h</li>
                        </ul>
                        <!-- Vantagens extras -->
                        <div class="vantagens-rapidas">
                            <span class="vantagem-item-mini"><i class="fas fa-bolt"></i> Entrega rápida</span>
                            <span class="vantagem-item-mini"><i class="fas fa-shield-alt"></i> Garantia 200%</span>
                            <span class="vantagem-item-mini"><i class="fas fa-chart-line"></i> Relatórios</span>
                        </div>
                        <!-- Processo resumido -->
                        <div class="processo-mini">
                            <span><i class="fas fa-mouse-pointer"></i> Clique</span>
                            <span><i class="fas fa-credit-card"></i> Pague</span>
                            <span><i class="fas fa-truck"></i> Receba</span>
                        </div>
                    </div>
                    <div class="service-footer">
                        <a href="https://mpago.li/2XWaRRi" target="_blank" class="btn btn-sm">Adquirir Agora</a>
                    </div>
                </div>
                <div class="service-card popular">
                    <div class="popular-badge">⭐ MAIS VENDIDO</div>
                    <div class="service-header"><h3>Intermediário</h3><div class="service-price">R$29,99</div></div>
                    <div class="service-details">
                        <ul class="service-features">
                            <li class="super-highlight">15.000 views</li>
                            <li class="super-highlight">3.000 curtidas</li>
                            <li class="highlight">1.500 comentários</li>
                            <li>Entrega 8-16h</li>
                        </ul>
                        <div class="vantagens-rapidas">
                            <span class="vantagem-item-mini"><i class="fas fa-bolt"></i> Entrega rápida</span>
                            <span class="vantagem-item-mini"><i class="fas fa-shield-alt"></i> Garantia 200%</span>
                            <span class="vantagem-item-mini"><i class="fas fa-chart-line"></i> Relatórios</span>
                        </div>
                        <div class="processo-mini">
                            <span><i class="fas fa-mouse-pointer"></i> Clique</span>
                            <span><i class="fas fa-credit-card"></i> Pague</span>
                            <span><i class="fas fa-truck"></i> Receba</span>
                        </div>
                    </div>
                    <div class="service-footer">
                        <a href="https://mpago.li/1CoDAae" target="_blank" class="btn btn-accent btn-sm">Adquirir Agora</a>
                    </div>
                </div>
                <div class="service-card">
                    <div class="service-header"><h3>Avançado</h3><div class="service-price">R$59,99</div></div>
                    <div class="service-details">
                        <ul class="service-features">
                            <li class="super-highlight">50.000 views</li>
                            <li class="super-highlight">10.000 curtidas</li>
                            <li class="super-highlight">5.000 comentários</li>
                            <li>Entrega 4-8h</li>
                        </ul>
                        <div class="vantagens-rapidas">
                            <span class="vantagem-item-mini"><i class="fas fa-bolt"></i> Entrega rápida</span>
                            <span class="vantagem-item-mini"><i class="fas fa-shield-alt"></i> Garantia 200%</span>
                            <span class="vantagem-item-mini"><i class="fas fa-chart-line"></i> Relatórios</span>
                        </div>
                        <div class="processo-mini">
                            <span><i class="fas fa-mouse-pointer"></i> Clique</span>
                            <span><i class="fas fa-credit-card"></i> Pague</span>
                            <span><i class="fas fa-truck"></i> Receba</span>
                        </div>
                    </div>
                    <div class="service-footer">
                        <a href="https://mpago.li/2DYuVs8" target="_blank" class="btn btn-sm">Adquirir Agora</a>
                    </div>
                </div>
                <div class="service-card">
                    <div class="service-header"><h3>Master</h3><div class="service-price">R$119,99</div></div>
                    <div class="service-details">
                        <ul class="service-features">
                            <li class="super-highlight">150.000 views</li>
                            <li class="super-highlight">30.000 curtidas</li>
                            <li class="super-highlight">15.000 comentários</li>
                            <li>Entrega 2-4h</li>
                        </ul>
                        <div class="vantagens-rapidas">
                            <span class="vantagem-item-mini"><i class="fas fa-bolt"></i> Entrega rápida</span>
                            <span class="vantagem-item-mini"><i class="fas fa-shield-alt"></i> Garantia 200%</span>
                            <span class="vantagem-item-mini"><i class="fas fa-chart-line"></i> Relatórios</span>
                        </div>
                        <div class="processo-mini">
                            <span><i class="fas fa-mouse-pointer"></i> Clique</span>
                            <span><i class="fas fa-credit-card"></i> Pague</span>
                            <span><i class="fas fa-truck"></i> Receba</span>
                        </div>
                    </div>
                    <div class="service-footer">
                        <a href="https://mpago.li/2ZQXGRU" target="_blank" class="btn btn-sm" style="background: #000;">Adquirir Agora</a>
                    </div>
                </div>
            </div>

            <!-- Instagram -->
            <div class="services-grid" id="instagram-plans">
                <div class="service-card">
                    <div class="service-header"><h3>Básico</h3><div class="service-price">R$19,99</div></div>
                    <div class="service-details">
                        <ul class="service-features">
                            <li class="super-highlight">2.500 seguidores</li>
                            <li class="highlight">5.000 curtidas</li>
                            <li>1.000 comentários</li>
                            <li>Entrega 12-24h</li>
                        </ul>
                        <div class="vantagens-rapidas">
                            <span class="vantagem-item-mini"><i class="fas fa-bolt"></i> Entrega rápida</span>
                            <span class="vantagem-item-mini"><i class="fas fa-shield-alt"></i> Garantia 200%</span>
                            <span class="vantagem-item-mini"><i class="fas fa-chart-line"></i> Relatórios</span>
                        </div>
                        <div class="processo-mini">
                            <span><i class="fas fa-mouse-pointer"></i> Clique</span>
                            <span><i class="fas fa-credit-card"></i> Pague</span>
                            <span><i class="fas fa-truck"></i> Receba</span>
                        </div>
                    </div>
                    <div class="service-footer">
                        <a href="https://mpago.li/14PpxQA" target="_blank" class="btn btn-sm">Adquirir Agora</a>
                    </div>
                </div>
                <div class="service-card popular">
                    <div class="popular-badge">⭐ MAIS VENDIDO</div>
                    <div class="service-header"><h3>Intermediário</h3><div class="service-price">R$39,99</div></div>
                    <div class="service-details">
                        <ul class="service-features">
                            <li class="super-highlight">7.000 seguidores</li>
                            <li class="super-highlight">12.000 curtidas</li>
                            <li class="highlight">3.000 comentários</li>
                            <li>Entrega 8-16h</li>
                        </ul>
                        <div class="vantagens-rapidas">
                            <span class="vantagem-item-mini"><i class="fas fa-bolt"></i> Entrega rápida</span>
                            <span class="vantagem-item-mini"><i class="fas fa-shield-alt"></i> Garantia 200%</span>
                            <span class="vantagem-item-mini"><i class="fas fa-chart-line"></i> Relatórios</span>
                        </div>
                        <div class="processo-mini">
                            <span><i class="fas fa-mouse-pointer"></i> Clique</span>
                            <span><i class="fas fa-credit-card"></i> Pague</span>
                            <span><i class="fas fa-truck"></i> Receba</span>
                        </div>
                    </div>
                    <div class="service-footer">
                        <a href="https://mpago.li/2fyqF1m" target="_blank" class="btn btn-accent btn-sm">Adquirir Agora</a>
                    </div>
                </div>
                <div class="service-card">
                    <div class="service-header"><h3>Avançado</h3><div class="service-price">R$79,99</div></div>
                    <div class="service-details">
                        <ul class="service-features">
                            <li class="super-highlight">15.000 seguidores</li>
                            <li class="super-highlight">25.000 curtidas</li>
                            <li class="super-highlight">7.000 comentários</li>
                            <li>Entrega 4-8h</li>
                        </ul>
                        <div class="vantagens-rapidas">
                            <span class="vantagem-item-mini"><i class="fas fa-bolt"></i> Entrega rápida</span>
                            <span class="vantagem-item-mini"><i class="fas fa-shield-alt"></i> Garantia 200%</span>
                            <span class="vantagem-item-mini"><i class="fas fa-chart-line"></i> Relatórios</span>
                        </div>
                        <div class="processo-mini">
                            <span><i class="fas fa-mouse-pointer"></i> Clique</span>
                            <span><i class="fas fa-credit-card"></i> Pague</span>
                            <span><i class="fas fa-truck"></i> Receba</span>
                        </div>
                    </div>
                    <div class="service-footer">
                        <a href="https://mpago.li/1i43ioc" target="_blank" class="btn btn-sm">Adquirir Agora</a>
                    </div>
                </div>
                <div class="service-card">
                    <div class="service-header"><h3>Master</h3><div class="service-price">R$149,99</div></div>
                    <div class="service-details">
                        <ul class="service-features">
                            <li class="super-highlight">35.000 seguidores</li>
                            <li class="super-highlight">60.000 curtidas</li>
                            <li class="super-highlight">20.000 comentários</li>
                            <li>Entrega 2-4h</li>
                        </ul>
                        <div class="vantagens-rapidas">
                            <span class="vantagem-item-mini"><i class="fas fa-bolt"></i> Entrega rápida</span>
                            <span class="vantagem-item-mini"><i class="fas fa-shield-alt"></i> Garantia 200%</span>
                            <span class="vantagem-item-mini"><i class="fas fa-chart-line"></i> Relatórios</span>
                        </div>
                        <div class="processo-mini">
                            <span><i class="fas fa-mouse-pointer"></i> Clique</span>
                            <span><i class="fas fa-credit-card"></i> Pague</span>
                            <span><i class="fas fa-truck"></i> Receba</span>
                        </div>
                    </div>
                    <div class="service-footer">
                        <a href="https://mpago.li/1ofpEA9" target="_blank" class="btn btn-sm" style="background: linear-gradient(135deg, #d62976, #962fbf);">Adquirir Agora</a>
                    </div>
                </div>
            </div>

            <!-- Facebook -->
            <div class="services-grid" id="facebook-plans">
                <div class="service-card">
                    <div class="service-header"><h3>Básico</h3><div class="service-price">R$19,99</div></div>
                    <div class="service-details">
                        <ul class="service-features">
                            <li class="super-highlight">1.500 curtidas</li>
                            <li class="highlight">3.000 views</li>
                            <li>500 compartilhamentos</li>
                            <li>Entrega 12-24h</li>
                        </ul>
                        <div class="vantagens-rapidas">
                            <span class="vantagem-item-mini"><i class="fas fa-bolt"></i> Entrega rápida</span>
                            <span class="vantagem-item-mini"><i class="fas fa-shield-alt"></i> Garantia 200%</span>
                            <span class="vantagem-item-mini"><i class="fas fa-chart-line"></i> Relatórios</span>
                        </div>
                        <div class="processo-mini">
                            <span><i class="fas fa-mouse-pointer"></i> Clique</span>
                            <span><i class="fas fa-credit-card"></i> Pague</span>
                            <span><i class="fas fa-truck"></i> Receba</span>
                        </div>
                    </div>
                    <div class="service-footer">
                        <a href="https://mpago.li/14PpxQA" target="_blank" class="btn btn-sm">Adquirir Agora</a>
                    </div>
                </div>
                <div class="service-card popular">
                    <div class="popular-badge">⭐ MAIS VENDIDO</div>
                    <div class="service-header"><h3>Intermediário</h3><div class="service-price">R$49,99</div></div>
                    <div class="service-details">
                        <ul class="service-features">
                            <li class="super-highlight">4.000 curtidas</li>
                            <li class="super-highlight">8.000 views</li>
                            <li class="highlight">2.000 compartilhamentos</li>
                            <li>Entrega 8-16h</li>
                        </ul>
                        <div class="vantagens-rapidas">
                            <span class="vantagem-item-mini"><i class="fas fa-bolt"></i> Entrega rápida</span>
                            <span class="vantagem-item-mini"><i class="fas fa-shield-alt"></i> Garantia 200%</span>
                            <span class="vantagem-item-mini"><i class="fas fa-chart-line"></i> Relatórios</span>
                        </div>
                        <div class="processo-mini">
                            <span><i class="fas fa-mouse-pointer"></i> Clique</span>
                            <span><i class="fas fa-credit-card"></i> Pague</span>
                            <span><i class="fas fa-truck"></i> Receba</span>
                        </div>
                    </div>
                    <div class="service-footer">
                        <a href="https://mpago.li/2UoUcN3" target="_blank" class="btn btn-accent btn-sm">Adquirir Agora</a>
                    </div>
                </div>
                <div class="service-card">
                    <div class="service-header"><h3>Avançado</h3><div class="service-price">R$89,99</div></div>
                    <div class="service-details">
                        <ul class="service-features">
                            <li class="super-highlight">10.000 curtidas</li>
                            <li class="super-highlight">20.000 views</li>
                            <li class="super-highlight">5.000 compartilhamentos</li>
                            <li>Entrega 4-8h</li>
                        </ul>
                        <div class="vantagens-rapidas">
                            <span class="vantagem-item-mini"><i class="fas fa-bolt"></i> Entrega rápida</span>
                            <span class="vantagem-item-mini"><i class="fas fa-shield-alt"></i> Garantia 200%</span>
                            <span class="vantagem-item-mini"><i class="fas fa-chart-line"></i> Relatórios</span>
                        </div>
                        <div class="processo-mini">
                            <span><i class="fas fa-mouse-pointer"></i> Clique</span>
                            <span><i class="fas fa-credit-card"></i> Pague</span>
                            <span><i class="fas fa-truck"></i> Receba</span>
                        </div>
                    </div>
                    <div class="service-footer">
                        <a href="https://mpago.li/1uSixPk" target="_blank" class="btn btn-sm">Adquirir Agora</a>
                    </div>
                </div>
                <div class="service-card">
                    <div class="service-header"><h3>Master</h3><div class="service-price">R$169,99</div></div>
                    <div class="service-details">
                        <ul class="service-features">
                            <li class="super-highlight">25.000 curtidas</li>
                            <li class="super-highlight">50.000 views</li>
                            <li class="super-highlight">15.000 compartilhamentos</li>
                            <li>Entrega 2-4h</li>
                        </ul>
                        <div class="vantagens-rapidas">
                            <span class="vantagem-item-mini"><i class="fas fa-bolt"></i> Entrega rápida</span>
                            <span class="vantagem-item-mini"><i class="fas fa-shield-alt"></i> Garantia 200%</span>
                            <span class="vantagem-item-mini"><i class="fas fa-chart-line"></i> Relatórios</span>
                        </div>
                        <div class="processo-mini">
                            <span><i class="fas fa-mouse-pointer"></i> Clique</span>
                            <span><i class="fas fa-credit-card"></i> Pague</span>
                            <span><i class="fas fa-truck"></i> Receba</span>
                        </div>
                    </div>
                    <div class="service-footer">
                        <a href="https://mpago.li/1C6M7oQ" target="_blank" class="btn btn-sm" style="background: #1877f2;">Adquirir Agora</a>
                    </div>
                </div>
            </div>

            <!-- Kwai -->
            <div class="services-grid" id="kwai-plans">
                <div class="service-card">
                    <div class="service-header"><h3>Básico</h3><div class="service-price">R$12,99</div></div>
                    <div class="service-details">
                        <ul class="service-features">
                            <li class="super-highlight">8.000 views</li>
                            <li class="highlight">2.000 curtidas</li>
                            <li>800 comentários</li>
                            <li>Entrega 12-24h</li>
                        </ul>
                        <div class="vantagens-rapidas">
                            <span class="vantagem-item-mini"><i class="fas fa-bolt"></i> Entrega rápida</span>
                            <span class="vantagem-item-mini"><i class="fas fa-shield-alt"></i> Garantia 200%</span>
                            <span class="vantagem-item-mini"><i class="fas fa-chart-line"></i> Relatórios</span>
                        </div>
                        <div class="processo-mini">
                            <span><i class="fas fa-mouse-pointer"></i> Clique</span>
                            <span><i class="fas fa-credit-card"></i> Pague</span>
                            <span><i class="fas fa-truck"></i> Receba</span>
                        </div>
                    </div>
                    <div class="service-footer">
                        <a href="https://mpago.li/29Nq9WY" target="_blank" class="btn btn-sm">Adquirir Agora</a>
                    </div>
                </div>
                <div class="service-card popular">
                    <div class="popular-badge">⭐ MAIS VENDIDO</div>
                    <div class="service-header"><h3>Intermediário</h3><div class="service-price">R$29,99</div></div>
                    <div class="service-details">
                        <ul class="service-features">
                            <li class="super-highlight">20.000 views</li>
                            <li class="super-highlight">5.000 curtidas</li>
                            <li class="highlight">2.000 comentários</li>
                            <li>Entrega 8-16h</li>
                        </ul>
                        <div class="vantagens-rapidas">
                            <span class="vantagem-item-mini"><i class="fas fa-bolt"></i> Entrega rápida</span>
                            <span class="vantagem-item-mini"><i class="fas fa-shield-alt"></i> Garantia 200%</span>
                            <span class="vantagem-item-mini"><i class="fas fa-chart-line"></i> Relatórios</span>
                        </div>
                        <div class="processo-mini">
                            <span><i class="fas fa-mouse-pointer"></i> Clique</span>
                            <span><i class="fas fa-credit-card"></i> Pague</span>
                            <span><i class="fas fa-truck"></i> Receba</span>
                        </div>
                    </div>
                    <div class="service-footer">
                        <a href="https://mpago.li/1CoDAae" target="_blank" class="btn btn-accent btn-sm">Adquirir Agora</a>
                    </div>
                </div>
                <div class="service-card">
                    <div class="service-header"><h3>Avançado</h3><div class="service-price">R$59,99</div></div>
                    <div class="service-details">
                        <ul class="service-features">
                            <li class="super-highlight">50.000 views</li>
                            <li class="super-highlight">12.000 curtidas</li>
                            <li class="super-highlight">5.000 comentários</li>
                            <li>Entrega 4-8h</li>
                        </ul>
                        <div class="vantagens-rapidas">
                            <span class="vantagem-item-mini"><i class="fas fa-bolt"></i> Entrega rápida</span>
                            <span class="vantagem-item-mini"><i class="fas fa-shield-alt"></i> Garantia 200%</span>
                            <span class="vantagem-item-mini"><i class="fas fa-chart-line"></i> Relatórios</span>
                        </div>
                        <div class="processo-mini">
                            <span><i class="fas fa-mouse-pointer"></i> Clique</span>
                            <span><i class="fas fa-credit-card"></i> Pague</span>
                            <span><i class="fas fa-truck"></i> Receba</span>
                        </div>
                    </div>
                    <div class="service-footer">
                        <a href="https://mpago.li/2DYuVs8" target="_blank" class="btn btn-sm">Adquirir Agora</a>
                    </div>
                </div>
                <div class="service-card">
                    <div class="service-header"><h3>Master</h3><div class="service-price">R$129,99</div></div>
                    <div class="service-details">
                        <ul class="service-features">
                            <li class="super-highlight">120.000 views</li>
                            <li class="super-highlight">30.000 curtidas</li>
                            <li class="super-highlight">15.000 comentários</li>
                            <li>Entrega 2-4h</li>
                        </ul>
                        <div class="vantagens-rapidas">
                            <span class="vantagem-item-mini"><i class="fas fa-bolt"></i> Entrega rápida</span>
                            <span class="vantagem-item-mini"><i class="fas fa-shield-alt"></i> Garantia 200%</span>
                            <span class="vantagem-item-mini"><i class="fas fa-chart-line"></i> Relatórios</span>
                        </div>
                        <div class="processo-mini">
                            <span><i class="fas fa-mouse-pointer"></i> Clique</span>
                            <span><i class="fas fa-credit-card"></i> Pague</span>
                            <span><i class="fas fa-truck"></i> Receba</span>
                        </div>
                    </div>
                    <div class="service-footer">
                        <a href="https://mpago.li/2UBkZvf" target="_blank" class="btn btn-sm" style="background: #ff6b00;">Adquirir Agora</a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <section id="contas" style="background: #f5f0ff;">
        <div class="container">
            <div class="section-title">
                <h2 style="color: #9333ea;">📱 Contas Premium</h2>
                <p>Contas verificadas prontas para monetizar</p>
            </div>

            <div class="platform-selector">
                <button class="platform-btn account active" data-account-platform="instagram"><i class="fab fa-instagram"></i> Instagram</button>
                <button class="platform-btn account" data-account-platform="tiktok"><i class="fab fa-tiktok"></i> TikTok</button>
                <button class="platform-btn account" data-account-platform="facebook"><i class="fab fa-facebook"></i> Facebook</button>
            </div>

            <!-- Contas Instagram -->
            <div class="services-grid active" id="instagram-accounts">
                <div class="service-card">
                    <div class="service-header"><h3>Iniciante</h3><div class="service-price">R$89,99</div></div>
                    <div class="service-details">
                        <ul class="service-features">
                            <li>1.000 - 1.500 seguidores</li>
                            <li>Perfil 6+ meses</li>
                            <li>Entrega imediata</li>
                        </ul>
                        <div class="vantagens-rapidas">
                            <span class="vantagem-item-mini"><i class="fas fa-bolt"></i> Entrega imediata</span>
                            <span class="vantagem-item-mini"><i class="fas fa-shield-alt"></i> Troca garantida</span>
                            <span class="vantagem-item-mini"><i class="fas fa-chart-line"></i> Histórico limpo</span>
                        </div>
                        <div class="processo-mini">
                            <span><i class="fas fa-mouse-pointer"></i> Clique</span>
                            <span><i class="fas fa-credit-card"></i> Pague</span>
                            <span><i class="fas fa-key"></i> Receba dados</span>
                        </div>
                    </div>
                    <div class="service-footer">
                        <a href="https://mpago.li/1uSixPk" target="_blank" class="btn btn-account btn-sm">Adquirir Agora</a>
                    </div>
                </div>
                <div class="service-card">
                    <div class="service-header"><h3>Intermediário</h3><div class="service-price">R$119,99</div></div>
                    <div class="service-details">
                        <ul class="service-features">
                            <li>3.000 - 4.000 seguidores</li>
                            <li>Perfil 1+ ano</li>
                            <li>Selo cinza</li>
                        </ul>
                        <div class="vantagens-rapidas">
                            <span class="vantagem-item-mini"><i class="fas fa-bolt"></i> Entrega imediata</span>
                            <span class="vantagem-item-mini"><i class="fas fa-shield-alt"></i> Troca garantida</span>
                            <span class="vantagem-item-mini"><i class="fas fa-chart-line"></i> Histórico limpo</span>
                        </div>
                        <div class="processo-mini">
                            <span><i class="fas fa-mouse-pointer"></i> Clique</span>
                            <span><i class="fas fa-credit-card"></i> Pague</span>
                            <span><i class="fas fa-key"></i> Receba dados</span>
                        </div>
                    </div>
                    <div class="service-footer">
                        <a href="https://mpago.li/2ZQXGRU" target="_blank" class="btn btn-account btn-sm">Adquirir Agora</a>
                    </div>
                </div>
                <div class="service-card popular">
                    <div class="popular-badge">⭐ MAIS VENDIDA</div>
                    <div class="service-header"><h3>Avançado</h3><div class="service-price">R$229,99</div></div>
                    <div class="service-details">
                        <ul class="service-features">
                            <li>8.000 - 10.000 seguidores</li>
                            <li>Perfil 2+ anos</li>
                            <li>Pronto monetizar</li>
                        </ul>
                        <div class="vantagens-rapidas">
                            <span class="vantagem-item-mini"><i class="fas fa-bolt"></i> Entrega imediata</span>
                            <span class="vantagem-item-mini"><i class="fas fa-shield-alt"></i> Troca garantida</span>
                            <span class="vantagem-item-mini"><i class="fas fa-chart-line"></i> Histórico limpo</span>
                        </div>
                        <div class="processo-mini">
                            <span><i class="fas fa-mouse-pointer"></i> Clique</span>
                            <span><i class="fas fa-credit-card"></i> Pague</span>
                            <span><i class="fas fa-key"></i> Receba dados</span>
                        </div>
                    </div>
                    <div class="service-footer">
                        <a href="https://mpago.li/1sHenmy" target="_blank" class="btn btn-accent btn-sm">Adquirir Agora</a>
                    </div>
                </div>
                <div class="service-card">
                    <div class="service-header"><h3>Premium</h3><div class="service-price">R$434,99</div></div>
                    <div class="service-details">
                        <ul class="service-features">
                            <li>20.000 - 25.000 seguidores</li>
                            <li>Perfil 3+ anos</li>
                            <li>Engajamento alto</li>
                        </ul>
                        <div class="vantagens-rapidas">
                            <span class="vantagem-item-mini"><i class="fas fa-bolt"></i> Entrega imediata</span>
                            <span class="vantagem-item-mini"><i class="fas fa-shield-alt"></i> Troca garantida</span>
                            <span class="vantagem-item-mini"><i class="fas fa-chart-line"></i> Histórico limpo</span>
                        </div>
                        <div class="processo-mini">
                            <span><i class="fas fa-mouse-pointer"></i> Clique</span>
                            <span><i class="fas fa-credit-card"></i> Pague</span>
                            <span><i class="fas fa-key"></i> Receba dados</span>
                        </div>
                    </div>
                    <div class="service-footer">
                        <a href="https://mpago.li/2uFgfmS" target="_blank" class="btn btn-account btn-sm">Adquirir Agora</a>
                    </div>
                </div>
            </div>

            <!-- Contas TikTok -->
            <div class="services-grid" id="tiktok-accounts">
                <div class="service-card">
                    <div class="service-header"><h3>Iniciante</h3><div class="service-price">R$89,99</div></div>
                    <div class="service-details">
                        <ul class="service-features">
                            <li>2.000 - 2.500 seguidores</li>
                            <li>Perfil 3+ meses</li>
                            <li>Creator fund</li>
                        </ul>
                        <div class="vantagens-rapidas">
                            <span class="vantagem-item-mini"><i class="fas fa-bolt"></i> Entrega imediata</span>
                            <span class="vantagem-item-mini"><i class="fas fa-shield-alt"></i> Troca garantida</span>
                            <span class="vantagem-item-mini"><i class="fas fa-chart-line"></i> Histórico limpo</span>
                        </div>
                        <div class="processo-mini">
                            <span><i class="fas fa-mouse-pointer"></i> Clique</span>
                            <span><i class="fas fa-credit-card"></i> Pague</span>
                            <span><i class="fas fa-key"></i> Receba dados</span>
                        </div>
                    </div>
                    <div class="service-footer">
                        <a href="https://mpago.li/1uSixPk" target="_blank" class="btn btn-account btn-sm">Adquirir Agora</a>
                    </div>
                </div>
                <div class="service-card">
                    <div class="service-header"><h3>Intermediário</h3><div class="service-price">R$119,99</div></div>
                    <div class="service-details">
                        <ul class="service-features">
                            <li>5.000 - 6.000 seguidores</li>
                            <li>Perfil 8+ meses</li>
                            <li>Conta verificada</li>
                        </ul>
                        <div class="vantagens-rapidas">
                            <span class="vantagem-item-mini"><i class="fas fa-bolt"></i> Entrega imediata</span>
                            <span class="vantagem-item-mini"><i class="fas fa-shield-alt"></i> Troca garantida</span>
                            <span class="vantagem-item-mini"><i class="fas fa-chart-line"></i> Histórico limpo</span>
                        </div>
                        <div class="processo-mini">
                            <span><i class="fas fa-mouse-pointer"></i> Clique</span>
                            <span><i class="fas fa-credit-card"></i> Pague</span>
                            <span><i class="fas fa-key"></i> Receba dados</span>
                        </div>
                    </div>
                    <div class="service-footer">
                        <a href="https://mpago.li/2ZQXGRU" target="_blank" class="btn btn-account btn-sm">Adquirir Agora</a>
                    </div>
                </div>
                <div class="service-card popular">
                    <div class="popular-badge">⭐ MAIS VENDIDA</div>
                    <div class="service-header"><h3>Avançado</h3><div class="service-price">R$229,99</div></div>
                    <div class="service-details">
                        <ul class="service-features">
                            <li>12.000 - 15.000 seguidores</li>
                            <li>Perfil 1.5+ anos</li>
                            <li>Pronto lives</li>
                        </ul>
                        <div class="vantagens-rapidas">
                            <span class="vantagem-item-mini"><i class="fas fa-bolt"></i> Entrega imediata</span>
                            <span class="vantagem-item-mini"><i class="fas fa-shield-alt"></i> Troca garantida</span>
                            <span class="vantagem-item-mini"><i class="fas fa-chart-line"></i> Histórico limpo</span>
                        </div>
                        <div class="processo-mini">
                            <span><i class="fas fa-mouse-pointer"></i> Clique</span>
                            <span><i class="fas fa-credit-card"></i> Pague</span>
                            <span><i class="fas fa-key"></i> Receba dados</span>
                        </div>
                    </div>
                    <div class="service-footer">
                        <a href="https://mpago.li/1sHenmy" target="_blank" class="btn btn-accent btn-sm">Adquirir Agora</a>
                    </div>
                </div>
            </div>

            <!-- Contas Facebook -->
            <div class="services-grid" id="facebook-accounts">
                <div class="service-card">
                    <div class="service-header"><h3>Iniciante</h3><div class="service-price">R$89,99</div></div>
                    <div class="service-details">
                        <ul class="service-features">
                            <li>1.500 - 2.000 curtidas</li>
                            <li>Página 1+ ano</li>
                            <li>Nome personalizado</li>
                        </ul>
                        <div class="vantagens-rapidas">
                            <span class="vantagem-item-mini"><i class="fas fa-bolt"></i> Entrega imediata</span>
                            <span class="vantagem-item-mini"><i class="fas fa-shield-alt"></i> Troca garantida</span>
                            <span class="vantagem-item-mini"><i class="fas fa-chart-line"></i> Histórico limpo</span>
                        </div>
                        <div class="processo-mini">
                            <span><i class="fas fa-mouse-pointer"></i> Clique</span>
                            <span><i class="fas fa-credit-card"></i> Pague</span>
                            <span><i class="fas fa-key"></i> Receba dados</span>
                        </div>
                    </div>
                    <div class="service-footer">
                        <a href="https://mpago.li/1uSixPk" target="_blank" class="btn btn-account btn-sm">Adquirir Agora</a>
                    </div>
                </div>
                <div class="service-card">
                    <div class="service-header"><h3>Intermediário</h3><div class="service-price">R$119,99</div></div>
                    <div class="service-details">
                        <ul class="service-features">
                            <li>4.000 - 5.000 curtidas</li>
                            <li>Página 2+ anos</li>
                            <li>Ideal negócios</li>
                        </ul>
                        <div class="vantagens-rapidas">
                            <span class="vantagem-item-mini"><i class="fas fa-bolt"></i> Entrega imediata</span>
                            <span class="vantagem-item-mini"><i class="fas fa-shield-alt"></i> Troca garantida</span>
                            <span class="vantagem-item-mini"><i class="fas fa-chart-line"></i> Histórico limpo</span>
                        </div>
                        <div class="processo-mini">
                            <span><i class="fas fa-mouse-pointer"></i> Clique</span>
                            <span><i class="fas fa-credit-card"></i> Pague</span>
                            <span><i class="fas fa-key"></i> Receba dados</span>
                        </div>
                    </div>
                    <div class="service-footer">
                        <a href="https://mpago.li/2ZQXGRU" target="_blank" class="btn btn-account btn-sm">Adquirir Agora</a>
                    </div>
                </div>
                <div class="service-card popular">
                    <div class="popular-badge">⭐ MAIS VENDIDA</div>
                    <div class="service-header"><h3>Avançado</h3><div class="service-price">R$229,99</div></div>
                    <div class="service-details">
                        <ul class="service-features">
                            <li>10.000 - 12.000 curtidas</li>
                            <li>Página 3+ anos</li>
                            <li>Monetização ativa</li>
                        </ul>
                        <div class="vantagens-rapidas">
                            <span class="vantagem-item-mini"><i class="fas fa-bolt"></i> Entrega imediata</span>
                            <span class="vantagem-item-mini"><i class="fas fa-shield-alt"></i> Troca garantida</span>
                            <span class="vantagem-item-mini"><i class="fas fa-chart-line"></i> Histórico limpo</span>
                        </div>
                        <div class="processo-mini">
                            <span><i class="fas fa-mouse-pointer"></i> Clique</span>
                            <span><i class="fas fa-credit-card"></i> Pague</span>
                            <span><i class="fas fa-key"></i> Receba dados</span>
                        </div>
                    </div>
                    <div class="service-footer">
                        <a href="https://mpago.li/1sHenmy" target="_blank" class="btn btn-accent btn-sm">Adquirir Agora</a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <section id="processo">
        <div class="container">
            <div class="section-title">
                <h2>Como Funciona</h2>
                <p>Processo simples em 4 passos</p>
            </div>
            <div class="process-steps">
                <div class="process-step"><div class="step-number">1</div><h4>Escolha</h4><p>Selecione seu plano</p></div>
                <div class="process-step"><div class="step-number">2</div><h4>Clique</h4><p>No botão de compra</p></div>
                <div class="process-step"><div class="step-number">3</div><h4>Pague</h4><p>Via Mercado Pago</p></div>
                <div class="process-step"><div class="step-number">4</div><h4>Receba</h4><p>Em até 24h</p></div>
            </div>
        </div>
    </section>

    <!-- FAQ Aprimorado com mais perguntas e foco em segurança -->
    <section id="faq" style="background: #f8fafc;">
        <div class="container">
            <div class="section-title">
                <h2>❓ Perguntas Frequentes</h2>
                <p>Segurança, garantia e tudo o que você precisa saber</p>
            </div>
            <div class="faq-grid">
                <!-- Pergunta 1 -->
                <div class="faq-item">
                    <div class="faq-pergunta">
                        <i class="fas fa-bolt"></i>
                        <h4>Os seguidores são reais?</h4>
                    </div>
                    <div class="faq-resposta">
                        Sim! Trabalhamos apenas com perfis <strong>reais e ativos</strong>. Nossa taxa de retenção é de 98% — muito acima da média do mercado.
                    </div>
                </div>
                <!-- Pergunta 2 -->
                <div class="faq-item">
                    <div class="faq-pergunta">
                        <i class="fas fa-clock"></i>
                        <h4>Entrega em quanto tempo?</h4>
                    </div>
                    <div class="faq-resposta">
                        Iniciamos o processo em <strong>até 2 horas</strong> após a confirmação do pagamento. Pacotes VIP começam ainda mais rápido.
                    </div>
                </div>
                <!-- Pergunta 3 -->
                <div class="faq-item seguranca">
                    <div class="faq-pergunta">
                        <i class="fas fa-shield-alt"></i>
                        <h4>É seguro comprar contas?</h4>
                    </div>
                    <div class="faq-resposta">
                        Totalmente. Todas as contas são entregues com <strong>troca de e-mail e senha garantida</strong>. Você recebe os dados e pode alterar imediatamente. Mais de 350 contas vendidas sem nenhum problema.
                    </div>
                </div>
                <!-- Pergunta 4 -->
                <div class="faq-item seguranca">
                    <div class="faq-pergunta">
                        <i class="fas fa-gem"></i>
                        <h4>Como funciona a garantia de 200%?</h4>
                    </div>
                    <div class="faq-resposta">
                        Se não entregarmos as quantidades prometidas no prazo estipulado, devolvemos <strong>200% do valor pago</strong>. É a nossa forma de demonstrar confiança no serviço.
                    </div>
                </div>
                <!-- Pergunta 5 -->
                <div class="faq-item">
                    <div class="faq-pergunta">
                        <i class="fas fa-credit-card"></i>
                        <h4>Posso parcelar no cartão?</h4>
                    </div>
                    <div class="faq-resposta">
                        Sim! O Mercado Pago oferece parcelamento em até <strong>12x</strong> no cartão de crédito. Você escolhe a melhor forma na hora do pagamento.
                    </div>
                </div>
                <!-- Pergunta 6 -->
                <div class="faq-item">
                    <div class="faq-pergunta">
                        <i class="fas fa-key"></i>
                        <h4>Como recebo os dados da conta?</h4>
                    </div>
                    <div class="faq-resposta">
                        Após a confirmação, enviamos automaticamente o <strong>e-mail, senha e instruções</strong> pelo WhatsApp. Tudo em até 10 minutos.
                    </div>
                </div>
                <!-- Pergunta 7 -->
                <div class="faq-item seguranca">
                    <div class="faq-pergunta">
                        <i class="fas fa-database"></i>
                        <h4>Meus dados estão protegidos?</h4>
                    </div>
                    <div class="faq-resposta">
                        Absolutamente. Utilizamos criptografia de ponta a ponta e não armazenamos informações sensíveis. Seu pagamento é processado diretamente pelo <strong>Mercado Pago</strong>, uma das plataformas mais seguras do país.
                    </div>
                </div>
                <!-- Pergunta 8 -->
                <div class="faq-item">
                    <div class="faq-pergunta">
                        <i class="fas fa-headset"></i>
                        <h4>Vocês têm canal de reclamações?</h4>
                    </div>
                    <div class="faq-resposta">
                        Claro! Nosso suporte está disponível 24h no WhatsApp. Se houver qualquer problema, respondemos em <strong>até 5 minutos</strong> e resolvemos na hora. A satisfação é nossa prioridade.
                    </div>
                </div>
            </div>
            <!-- Chamada final da FAQ -->
            <div style="text-align: center; margin-top: 40px; background: white; padding: 30px; border-radius: 20px; box-shadow: 0 4px 12px rgba(0,0,0,0.05);">
                <h3 style="color: var(--primary); margin-bottom: 15px;">🔒 Compre com confiança</h3>
                <p style="color: var(--gray); margin-bottom: 20px;">Mais de 10.000 clientes atendidos • Garantia de 200% • Pagamento 100% seguro via Mercado Pago</p>
                <a href="https://wa.me/5594991525557" target="_blank" class="btn btn-accent" style="font-size: 1rem;">
                    <i class="fab fa-whatsapp"></i> Fale com a gente agora
                </a>
            </div>
        </div>
    </section>

    <section id="contato">
        <div class="container">
            <div class="section-title">
                <h2>Fale Conosco</h2>
                <p>Estamos aqui para ajudar</p>
            </div>
            <div class="contact-grid">
                <div>
                    <div class="contact-item">
                        <div class="contact-icon"><i class="fab fa-whatsapp"></i></div>
                        <div>
                            <h4>WhatsApp 24h</h4>
                            <a href="https://wa.me/5594991525557" target="_blank" style="color: var(--primary);">(94) 99152-5557</a>
                        </div>
                    </div>
                    <div class="contact-item">
                        <div class="contact-icon"><i class="fas fa-clock"></i></div>
                        <div>
                            <h4>Atendimento</h4>
                            <p>24h por dia, 7 dias</p>
                        </div>
                    </div>
                </div>
                <div>
                    <h3 style="margin-bottom: 20px;">Pagamentos</h3>
                    <div style="display: flex; gap: 20px; font-size: 2rem;">
                        <i class="fab fa-pix" style="color: #32BCAD;"></i>
                        <i class="fas fa-credit-card" style="color: #64748b;"></i>
                        <i class="fas fa-barcode" style="color: #64748b;"></i>
                    </div>
                    <p style="margin-top: 15px; color: var(--gray);">Parcelamento em até 12x no cartão</p>
                </div>
            </div>
        </div>
    </section>

    <footer>
        <div class="container">
            <div class="footer-grid">
                <div>
                    <h4>Terminator</h4>
                    <p style="color: #94a3b8;">Crescimento real para redes</p>
                </div>
                <div>
                    <h4>Links</h4>
                    <ul class="footer-links">
                        <li><a href="#beneficios">Benefícios</a></li>
                        <li><a href="#servicos">Serviços</a></li>
                        <li><a href="#contas">Contas</a></li>
                        <li><a href="#faq">FAQ</a></li>
                    </ul>
                </div>
                <div>
                    <h4>Contato</h4>
                    <ul class="footer-links">
                        <li><a href="https://wa.me/5594991525557" target="_blank">WhatsApp</a></li>
                    </ul>
                </div>
            </div>
            <div class="copyright">
                © 2026 Terminator · WhatsApp: (94) 99152-5557 · Todos os direitos reservados
            </div>
        </div>
    </footer>

    <!-- Botão flutuante do WhatsApp -->
    <a href="https://wa.me/5594991525557" target="_blank" class="whatsapp-float" aria-label="Fale conosco no WhatsApp">
        <i class="fab fa-whatsapp"></i>
    </a>

    <script>
        // Mobile menu
        document.getElementById('mobileMenuBtn').addEventListener('click', function() {
            document.getElementById('navLinks').classList.toggle('active');
        });

        // Platform selector - Engagement
        const platformButtons = document.querySelectorAll('.platform-selector .platform-btn[data-platform]');
        const platformPlans = {
            tiktok: document.getElementById('tiktok-plans'),
            instagram: document.getElementById('instagram-plans'),
            facebook: document.getElementById('facebook-plans'),
            kwai: document.getElementById('kwai-plans')
        };

        if (platformButtons.length > 0) {
            platformButtons.forEach(btn => {
                btn.addEventListener('click', function() {
                    platformButtons.forEach(b => b.classList.remove('active'));
                    this.classList.add('active');
                    
                    const platform = this.dataset.platform;
                    Object.values(platformPlans).forEach(plan => {
                        if(plan) plan.classList.remove('active');
                    });
                    if(platformPlans[platform]) {
                        platformPlans[platform].classList.add('active');
                    }
                });
            });
        }

        // Account selector
        const accountButtons = document.querySelectorAll('.platform-selector .platform-btn[data-account-platform]');
        const accountPlans = {
            instagram: document.getElementById('instagram-accounts'),
            tiktok: document.getElementById('tiktok-accounts'),
            facebook: document.getElementById('facebook-accounts')
        };

        if (accountButtons.length > 0) {
            accountButtons.forEach(btn => {
                btn.addEventListener('click', function() {
                    accountButtons.forEach(b => b.classList.remove('active'));
                    this.classList.add('active');
                    
                    const platform = this.dataset.accountPlatform;
                    Object.values(accountPlans).forEach(plan => {
                        if(plan) plan.classList.remove('active');
                    });
                    if(accountPlans[platform]) {
                        accountPlans[platform].classList.add('active');
                    }
                });
            });
        }

        // Smooth scroll
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function(e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if(target) {
                    window.scrollTo({
                        top: target.offsetTop - 70,
                        behavior: 'smooth'
                    });
                }
                document.getElementById('navLinks').classList.remove('active');
            });
        });
    </script>
</body>
</html>
