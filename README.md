<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>СтройСтимул - Строительство частных домов в Калининграде</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --primary-color: #2c5f8d;
            --secondary-color: #e67e22;
            --dark-color: #2c3e50;
            --light-color: #ecf0f1;
            --white: #ffffff;
            --shadow: 0 5px 20px rgba(0,0,0,0.1);
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            color: var(--dark-color);
            overflow-x: hidden;
        }

        /* Header */
        header {
            background: linear-gradient(135deg, var(--primary-color), #1a3a52);
            color: var(--white);
            padding: 1rem 0;
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
            box-shadow: var(--shadow);
        }

        .header-content {
            max-width: 1200px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 0 2rem;
        }

        .logo {
            font-size: 1.8rem;
            font-weight: bold;
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }

        .logo-icon {
            width: 40px;
            height: 40px;
            background: var(--secondary-color);
            border-radius: 8px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.5rem;
        }

        nav ul {
            display: flex;
            list-style: none;
            gap: 2rem;
        }

        nav a {
            color: var(--white);
            text-decoration: none;
            font-weight: 500;
            transition: color 0.3s;
            padding: 0.5rem 1rem;
            border-radius: 5px;
        }

        nav a:hover {
            background: rgba(255,255,255,0.1);
            color: var(--secondary-color);
        }

        .mobile-menu {
            display: none;
            cursor: pointer;
            font-size: 1.5rem;
        }

        /* Hero Section */
        .hero {
            margin-top: 70px;
            background: linear-gradient(rgba(44, 95, 141, 0.8), rgba(26, 58, 82, 0.8)), 
                        url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 600"><rect fill="%232c5f8d" width="1200" height="600"/></svg>');
            background-size: cover;
            background-position: center;
            color: var(--white);
            padding: 6rem 2rem;
            text-align: center;
        }

        .hero h1 {
            font-size: 3rem;
            margin-bottom: 1rem;
            animation: fadeInDown 1s;
        }

        .hero p {
            font-size: 1.3rem;
            margin-bottom: 2rem;
            animation: fadeInUp 1s;
        }

        .cta-button {
            display: inline-block;
            background: var(--secondary-color);
            color: var(--white);
            padding: 1rem 2.5rem;
            text-decoration: none;
            border-radius: 50px;
            font-weight: bold;
            font-size: 1.1rem;
            transition: all 0.3s;
            box-shadow: 0 5px 15px rgba(230, 126, 34, 0.3);
            animation: fadeInUp 1.2s;
        }

        .cta-button:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 25px rgba(230, 126, 34, 0.4);
        }

        /* Container */
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 2rem;
        }

        section {
            padding: 5rem 0;
        }

        .section-title {
            text-align: center;
            font-size: 2.5rem;
            margin-bottom: 1rem;
            color: var(--primary-color);
            position: relative;
            padding-bottom: 1rem;
        }

        .section-title::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 50%;
            transform: translateX(-50%);
            width: 100px;
            height: 4px;
            background: var(--secondary-color);
            border-radius: 2px;
        }

        .section-subtitle {
            text-align: center;
            color: #7f8c8d;
            margin-bottom: 3rem;
            font-size: 1.1rem;
        }

        /* About Section */
        #about {
            background: var(--light-color);
        }

        .about-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 3rem;
            align-items: center;
        }

        .about-text h3 {
            color: var(--primary-color);
            font-size: 1.8rem;
            margin-bottom: 1rem;
        }

        .about-text p {
            margin-bottom: 1rem;
            line-height: 1.8;
        }

        .stats {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 2rem;
            margin-top: 2rem;
        }

        .stat-item {
            text-align: center;
            padding: 2rem;
            background: var(--white);
            border-radius: 10px;
            box-shadow: var(--shadow);
        }

        .stat-number {
            font-size: 2.5rem;
            font-weight: bold;
            color: var(--secondary-color);
            display: block;
        }

        .stat-label {
            color: #7f8c8d;
            font-size: 0.9rem;
            margin-top: 0.5rem;
        }

        /* Owner Section */
        .owner-section {
            background: var(--white);
            padding: 3rem;
            border-radius: 15px;
            box-shadow: var(--shadow);
            display: grid;
            grid-template-columns: 300px 1fr;
            gap: 3rem;
            align-items: center;
            margin-top: 3rem;
        }

        .owner-image {
            width: 100%;
            height: 350px;
            background: linear-gradient(135deg, var(--primary-color), var(--secondary-color));
            border-radius: 15px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 6rem;
            color: var(--white);
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
        }

        .owner-info h3 {
            color: var(--primary-color);
            font-size: 2rem;
            margin-bottom: 0.5rem;
        }

        .owner-position {
            color: var(--secondary-color);
            font-size: 1.2rem;
            margin-bottom: 1.5rem;
            font-weight: 600;
        }

        .guarantee-badge {
            background: linear-gradient(135deg, var(--secondary-color), #d35400);
            color: var(--white);
            padding: 1.5rem;
            border-radius: 10px;
            margin-top: 1.5rem;
            font-weight: bold;
            text-align: center;
            font-size: 1.1rem;
            box-shadow: 0 5px 15px rgba(230, 126, 34, 0.3);
        }

        /* Services */
        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
        }

        .service-card {
            background: var(--white);
            padding: 2.5rem;
            border-radius: 15px;
            box-shadow: var(--shadow);
            text-align: center;
            transition: all 0.3s;
            border-top: 4px solid var(--secondary-color);
        }

        .service-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 40px rgba(0,0,0,0.15);
        }

        .service-icon {
            font-size: 3rem;
            color: var(--secondary-color);
            margin-bottom: 1rem;
        }

        .service-card h3 {
            color: var(--primary-color);
            font-size: 1.5rem;
            margin-bottom: 1rem;
        }

        /* Gallery */
        #gallery {
            background: var(--light-color);
        }

        .gallery-tabs {
            display: flex;
            justify-content: center;
            gap: 1rem;
            margin-bottom: 3rem;
            flex-wrap: wrap;
        }

        .tab-button {
            background: var(--white);
            border: 2px solid var(--primary-color);
            color: var(--primary-color);
            padding: 0.8rem 2rem;
            border-radius: 50px;
            cursor: pointer;
            font-weight: 600;
            transition: all 0.3s;
        }

        .tab-button:hover,
        .tab-button.active {
            background: var(--primary-color);
            color: var(--white);
        }

        .gallery-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
            gap: 2rem;
        }

        .gallery-item {
            position: relative;
            border-radius: 15px;
            overflow: hidden;
            box-shadow: var(--shadow);
            height: 400px;
            cursor: pointer;
            transition: all 0.3s;
        }

        .gallery-item:hover {
            transform: scale(1.03);
            box-shadow: 0 15px 40px rgba(0,0,0,0.2);
        }

        .gallery-item img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .gallery-overlay {
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            background: linear-gradient(to top, rgba(0,0,0,0.8), transparent);
            color: var(--white);
            padding: 2rem;
            transform: translateY(100%);
            transition: transform 0.3s;
        }

        .gallery-item:hover .gallery-overlay {
            transform: translateY(0);
        }

        .gallery-overlay h3 {
            font-size: 1.3rem;
            margin-bottom: 0.5rem;
        }

        /* Contact */
        #contact {
            background: var(--primary-color);
            color: var(--white);
        }

        #contact .section-title {
            color: var(--white);
        }

        #contact .section-title::after {
            background: var(--secondary-color);
        }

        .contact-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 3rem;
        }

        .contact-info {
            display: flex;
            flex-direction: column;
            gap: 2rem;
        }

        .contact-item {
            display: flex;
            align-items: flex-start;
            gap: 1.5rem;
            background: rgba(255,255,255,0.1);
            padding: 1.5rem;
            border-radius: 10px;
        }

        .contact-icon {
            font-size: 2rem;
            color: var(--secondary-color);
            min-width: 40px;
        }

        .contact-item h3 {
            font-size: 1.2rem;
            margin-bottom: 0.5rem;
        }

        .contact-item a {
            color: var(--white);
            text-decoration: none;
            transition: color 0.3s;
        }

        .contact-item a:hover {
            color: var(--secondary-color);
        }

        .contact-form {
            background: var(--white);
            padding: 2.5rem;
            border-radius: 15px;
            box-shadow: var(--shadow);
        }

        .form-group {
            margin-bottom: 1.5rem;
        }

        .form-group label {
            display: block;
            color: var(--dark-color);
            margin-bottom: 0.5rem;
            font-weight: 600;
        }

        .form-group input,
        .form-group textarea {
            width: 100%;
            padding: 1rem;
            border: 2px solid var(--light-color);
            border-radius: 8px;
            font-family: inherit;
            font-size: 1rem;
            transition: border-color 0.3s;
        }

        .form-group input:focus,
        .form-group textarea:focus {
            outline: none;
            border-color: var(--primary-color);
        }

        .form-group textarea {
            resize: vertical;
            min-height: 150px;
        }

        .submit-button {
            background: var(--secondary-color);
            color: var(--white);
            padding: 1rem 3rem;
            border: none;
            border-radius: 50px;
            font-size: 1.1rem;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s;
            width: 100%;
        }

        .submit-button:hover {
            background: #d35400;
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(230, 126, 34, 0.3);
        }

        /* Footer */
        footer {
            background: var(--dark-color);
            color: var(--white);
            text-align: center;
            padding: 2rem;
        }

        footer p {
            margin-bottom: 0.5rem;
        }

        /* Animations */
        @keyframes fadeInDown {
            from {
                opacity: 0;
                transform: translateY(-30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        /* Responsive */
        @media (max-width: 968px) {
            nav ul {
                display: none;
            }

            .mobile-menu {
                display: block;
            }

            .hero h1 {
                font-size: 2rem;
            }

            .hero p {
                font-size: 1.1rem;
            }

            .about-content,
            .contact-content,
            .owner-section {
                grid-template-columns: 1fr;
            }

            .stats {
                grid-template-columns: 1fr;
            }

            .gallery-grid {
                grid-template-columns: 1fr;
            }

            .section-title {
                font-size: 2rem;
            }
        }

        @media (max-width: 480px) {
            .hero h1 {
                font-size: 1.5rem;
            }

            .cta-button {
                padding: 0.8rem 1.5rem;
                font-size: 1rem;
            }

            .header-content {
                padding: 0 1rem;
            }

            .container {
                padding: 0 1rem;
            }
        }

        /* Utility Classes */
        .hidden {
            display: none;
        }

        .text-center {
            text-align: center;
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <div class="header-content">
            <div class="logo">
                <div class="logo-icon">🏗️</div>
                <span>СтройСтимул</span>
            </div>
            <nav>
                <ul>
                    <li><a href="#home">Главная</a></li>
                    <li><a href="#about">О нас</a></li>
                    <li><a href="#services">Услуги</a></li>
                    <li><a href="#gallery">Проекты</a></li>
                    <li><a href="#contact">Контакты</a></li>
                </ul>
            </nav>
            <div class="mobile-menu">☰</div>
        </div>
    </header>

    <!-- Hero Section -->
    <section id="home" class="hero">
        <div class="container">
            <h1>Строительство частных домов в Калининграде</h1>
            <p>Более 12 лет создаём дома вашей мечты с гарантией качества</p>
            <a href="#contact" class="cta-button">Получить консультацию</a>
        </div>
    </section>

    <!-- About Section -->
    <section id="about">
        <div class="container">
            <h2 class="section-title">О компании СтройСтимул</h2>
            <p class="section-subtitle">Надёжный партнёр в строительстве с 2012 года</p>
            
            <div class="about-content">
                <div class="about-text">
                    <h3>Ваш дом — наша гордость</h3>
                    <p>ООО «СтройСтимул» — это действующая строительная компания в Калининграде, основанная в 2012 году. Мы специализируемся на строительстве жилых домов, отделочных работах и управлении недвижимостью.</p>
                    <p>Наша команда профессионалов с необходимыми лицензиями выполняет все работы согласно договору и смете. Мы гарантируем качество каждого проекта и соблюдение сроков.</p>
                    <p><strong>Все работы ведутся согласно договору и смете с полным соблюдением строительных норм и правил.</strong></p>
                </div>
                <div>
                    <div class="stats">
                        <div class="stat-item">
                            <span class="stat-number">12+</span>
                            <span class="stat-label">лет на рынке</span>
                        </div>
                        <div class="stat-item">
                            <span class="stat-number">150+</span>
                            <span class="stat-label">построенных домов</span>
                        </div>
                        <div class="stat-item">
                            <span class="stat-number">100%</span>
                            <span class="stat-label">гарантия качества</span>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Owner Section -->
            <div class="owner-section">
                <div class="owner-image">
                    👤
                </div>
                <div class="owner-info">
                    <h3>Степанян Н.Р.</h3>
                    <p class="owner-position">Директор ООО «СтройСтимул»</p>
                    <p><em>"Каждый дом, который мы строим — это не просто здание, это будущее семьи, место, где будут расти дети и храниться самые тёплые воспоминания. Именно поэтому мы подходим к каждому проекту с максимальной ответственностью и вниманием к деталям."</em></p>
                    <div class="guarantee-badge">
                        ✓ ЛИЧНАЯ ГАРАНТИЯ КАЧЕСТВА ОТ ДИРЕКТОРА
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Services Section -->
    <section id="services">
        <div class="container">
            <h2 class="section-title">Наши услуги</h2>
            <p class="section-subtitle">Полный цикл строительных работ</p>
            
            <div class="services-grid">
                <div class="service-card">
                    <div class="service-icon">🏗️</div>
                    <h3>Строительство домов</h3>
                    <p>Возведение частных домов под ключ. Работаем с различными материалами: кирпич, газобетон, каркасные технологии.</p>
                    <p><strong>От проекта до сдачи объекта</strong></p>
                </div>

                <div class="service-card">
                    <div class="service-icon">🎨</div>
                    <h3>Ремонт и отделка</h3>
                    <p>Малярные, штукатурные работы, устройство покрытий полов, облицовка стен. Современные материалы и технологии.</p>
                    <p><strong>Любая сложность работ</strong></p>
                </div>

                <div class="service-card">
                    <div class="service-icon">🏘️</div>
                    <h3>Аренда недвижимости</h3>
                    <p>Сдаём в аренду качественные жилые и нежилые помещения в Калининграде с готовой отделкой.</p>
                    <p><strong>Выгодные условия</strong></p>
                </div>

                <div class="service-card">
                    <div class="service-icon">🏡</div>
                    <h3>Продажа недвижимости</h3>
                    <p>Готовые дома и квартиры от застройщика. Юридическая чистота и прозрачность сделок.</p>
                    <p><strong>Прямые продажи</strong></p>
                </div>

                <div class="service-card">
                    <div class="service-icon">⚡</div>
                    <h3>Инженерные системы</h3>
                    <p>Электромонтажные и санитарно-технические работы. Отопление, водоснабжение, канализация.</p>
                    <p><strong>Современные решения</strong></p>
                </div>

                <div class="service-card">
                    <div class="service-icon">📋</div>
                    <h3>Индивидуальные проекты</h3>
                    <p>Разработка индивидуальных проектов с учётом всех пожеланий клиента. Архитектурное проектирование.</p>
                    <p><strong>Уникальный дизайн</strong></p>
                </div>
            </div>
        </div>
    </section>

    <!-- Gallery Section -->
    <section id="gallery">
        <div class="container">
            <h2 class="section-title">Наши проекты</h2>
            <p class="section-subtitle">Примеры реализованных объектов</p>
            
            <div class="gallery-tabs">
                <button class="tab-button active" data-tab="all">Все проекты</button>
                <button class="tab-button" data-tab="construction">Строительство</button>
                <button class="tab-button" data-tab="rent">Аренда</button>
                <button class="tab-button" data-tab="sale">Продажа</button>
            </div>

            <div class="gallery-grid">
                <!-- Exterior Photo -->
                <div class="gallery-item" data-category="construction sale">
                    <img src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 800 600'%3E%3Cdefs%3E%3ClinearGradient id='brick' x1='0' y1='0' x2='0' y2='1'%3E%3Cstop offset='0%25' style='stop-color:%238B4513'/%3E%3Cstop offset='100%25' style='stop-color:%23654321'/%3E%3C/linearGradient%3E%3C/defs%3E%3Crect fill='%2387CEEB' width='800' height='300'/%3E%3Crect fill='%23FFFFFF' y='300' width='800' height='300'/%3E%3Cpath fill='url(%23brick)' d='M200,250 L400,150 L600,250 L600,550 L200,550 Z'/%3E%3Cpath fill='%23333' d='M380,150 L420,150 L420,250 L380,250 Z'/%3E%3Crect fill='%23FFF' x='250' y='300' width='80' height='100'/%3E%3Crect fill='%23FFF' x='470' y='300' width='80' height='100'/%3E%3Crect fill='%238B4513' x='360' y='450' width='80' height='100'/%3E%3Ctext x='400' y='580' font-family='Arial' font-size='24' fill='%23666' text-anchor='middle'%3EДвухэтажный дом из кирпича%3C/text%3E%3C/svg%3E" alt="Двухэтажный кирпичный дом">
                    <div class="gallery-overlay">
                        <h3>Двухэтажный кирпичный дом</h3>
                        <p>Современный дом с отделкой под ключ</p>
                        <p><strong>Доступен для продажи</strong></p>
                    </div>
                </div>

                <!-- Living Room -->
                <div class="gallery-item" data-category="construction rent">
                    <img src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 800 600'%3E%3Crect fill='%23F5F5DC' width='800' height='600'/%3E%3Crect fill='%23D2B48C' y='450' width='800' height='150'/%3E%3Crect fill='%23FFF' x='100' y='100' width='600' height='300' stroke='%23CCC' stroke-width='2'/%3E%3Cpath fill='%23FFD700' d='M250,80 L550,80 L550,120 L250,120 Z'/%3E%3Crect fill='%23696969' x='200' y='350' width='150' height='100'/%3E%3Crect fill='%23696969' x='450' y='350' width='150' height='100'/%3E%3Ctext x='400' y='550' font-family='Arial' font-size='22' fill='%23666' text-anchor='middle'%3EСовременная гостиная с отделкой%3C/text%3E%3C/svg%3E" alt="Гостиная с отделкой">
                    <div class="gallery-overlay">
                        <h3>Премиальная отделка</h3>
                        <p>Гостиная с дизайнерским потолком и качественными материалами</p>
                        <p><strong>Доступна аренда</strong></p>
                    </div>
                </div>

                <!-- Staircase -->
                <div class="gallery-item" data-category="construction">
                    <img src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 800 600'%3E%3Crect fill='%23F0E6D2' width='800' height='600'/%3E%3Cpath fill='%23D2B48C' d='M200,550 L300,550 L300,450 L400,450 L400,350 L500,350 L500,250 L600,250 L600,150'/%3E%3Cpath fill='%23333' d='M150,200 C150,180 180,180 180,200 L180,500 C180,520 150,520 150,500 Z M150,200 Q165,190 180,200'/%3E%3Ctext x='400' y='580' font-family='Arial' font-size='22' fill='%23666' text-anchor='middle'%3EЛестница с коваными перилами%3C/text%3E%3C/svg%3E" alt="Лестница">
                    <div class="gallery-overlay">
                        <h3>Элитная лестница</h3>
                        <p>Кованые перила ручной работы</p>
                    </div>
                </div>

                <!-- Attic Room 1 -->
                <div class="gallery-item" data-category="construction rent">
                    <img src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 800 600'%3E%3Crect fill='%23E8DCC8' width='800' height='600'/%3E%3Cpath fill='%23CCC' d='M0,300 L400,50 L800,300 Z'/%3E%3Crect fill='%23D2B48C' y='500' width='800' height='100'/%3E%3Crect fill='%23FFF' x='150' y='250' width='120' height='180' stroke='%23999' stroke-width='2'/%3E%3Crect fill='%238B4513' x='50' y='350' width='80' height='150'/%3E%3Ctext x='400' y='580' font-family='Arial' font-size='22' fill='%23666' text-anchor='middle'%3EМансардная комната%3C/text%3E%3C/svg%3E" alt="Мансарда">
                    <div class="gallery-overlay">
                        <h3>Мансардный этаж</h3>
                        <p>Уютная комната под крышей с панорамным окном</p>
                        <p><strong>Аренда или продажа</strong></p>
                    </div>
                </div>

                <!-- Attic Room 2 -->
                <div class="gallery-item" data-category="construction sale">
                    <img src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 800 600'%3E%3Crect fill='%23E8DCC8' width='800' height='600'/%3E%3Cpath fill='%23CCC' d='M0,200 L400,50 L800,200 Z'/%3E%3Crect fill='%23D2B48C' y='500' width='800' height='100'/%3E%3Crect fill='%2387CEEB' x='200' y='200' width='180' height='200' stroke='%23666' stroke-width='3'/%3E%3Crect fill='%238B4513' x='600' y='300' width='100' height='200'/%3E%3Ctext x='400' y='580' font-family='Arial' font-size='22' fill='%23666' text-anchor='middle'%3EМансарда с балконом%3C/text%3E%3C/svg%3E" alt="Мансарда с балконом">
                    <div class="gallery-overlay">
                        <h3>Мансарда с балконом</h3>
                        <p>Просторная комната с выходом на балкон</p>
                        <p><strong>Доступна для покупки</strong></p>
                    </div>
                </div>

                <!-- Kitchen -->
                <div class="gallery-item" data-category="construction rent sale">
                    <img src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 800 600'%3E%3Crect fill='%23808080' width='800' height='600'/%3E%3Crect fill='%23D2B48C' y='500' width='800' height='100'/%3E%3Crect fill='%23F5F5F5' x='100' y='200' width='600' height='250'/%3E%3Crect fill='%23333' x='450' y='300' width='80' height='80' rx='10'/%3E%3Crect fill='%23FFF' x='150' y='150' width='120' height='180'/%3E%3Crect fill='%23FFF' x='530' y='150' width='120' height='180'/%3E%3Ctext x='400' y='580' font-family='Arial' font-size='22' fill='%23FFF' text-anchor='middle'%3EСовременная кухня%3C/text%3E%3C/svg%3E" alt="Кухня">
                    <div class="gallery-overlay">
                        <h3>Современная кухня</h3>
                        <p>Встроенная кухня с техникой премиум класса</p>
                        <p><strong>Аренда и продажа</strong></p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact">
        <div class="container">
            <h2 class="section-title">Свяжитесь с нами</h2>
            <p class="section-subtitle">Мы всегда готовы ответить на ваши вопросы</p>
            
            <div class="contact-content">
                <div class="contact-info">
                    <div class="contact-item">
                        <div class="contact-icon">📍</div>
                        <div>
                            <h3>Адрес</h3>
                            <p>г. Калининград<br>ул. Бассейная, д. 59Б, 2-й этаж</p>
                        </div>
                    </div>

                    <div class="contact-item">
                        <div class="contact-icon">📞</div>
                        <div>
                            <h3>Телефон</h3>
                            <p><a href="tel:+79118540321">+7 (911) 854-03-21</a></p>
                        </div>
                    </div>

                    <div class="contact-item">
                        <div class="contact-icon">🌐</div>
                        <div>
                            <h3>Веб-сайт</h3>
                            <p><a href="http://www.grandstroy39.ru" target="_blank">grandstroy39.ru</a></p>
                        </div>
                    </div>

                    <div class="contact-item">
                        <div class="contact-icon">🕐</div>
                        <div>
                            <h3>Режим работы</h3>
                            <p>Понедельник - Пятница<br>08:30 - 17:30</p>
                        </div>
                    </div>
                </div>

                <div class="contact-form">
                    <form id="contactForm">
                        <div class="form-group">
                            <label for="name">Ваше имя</label>
                            <input type="text" id="name" name="name" required placeholder="Иван Иванов">
                        </div>

                        <div class="form-group">
                            <label for="phone">Телефон</label>
                            <input type="tel" id="phone" name="phone" required placeholder="+7 (___) ___-__-__">
                        </div>

                        <div class="form-group">
                            <label for="message">Сообщение</label>
                            <textarea id="message" name="message" required placeholder="Опишите ваш проект или задайте вопрос..."></textarea>
                        </div>

                        <button type="submit" class="submit-button">Отправить заявку</button>
                    </form>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <p><strong>ООО "СтройСтимул"</strong></p>
            <p>ИНН 3906269775 | Основана в 2012 году</p>
            <p>&copy; 2024 СтройСтимул. Все права защищены.</p>
            <p style="margin-top: 1rem; font-size: 0.9rem; opacity: 0.8;">
                Строительство частных домов | Ремонт и отделка | Аренда и продажа недвижимости в Калининграде
            </p>
        </div>
    </footer>

    <script>
        // Smooth Scrolling
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({
                        behavior: 'smooth',
                        block: 'start'
                    });
                }
            });
        });

        // Gallery Tabs
        const tabButtons = document.querySelectorAll('.tab-button');
        const galleryItems = document.querySelectorAll('.gallery-item');

        tabButtons.forEach(button => {
            button.addEventListener('click', () => {
                // Remove active class from all buttons
                tabButtons.forEach(btn => btn.classList.remove('active'));
                // Add active class to clicked button
                button.classList.add('active');

                const category = button.getAttribute('data-tab');

                galleryItems.forEach(item => {
                    if (category === 'all') {
                        item.style.display = 'block';
                    } else {
                        const itemCategories = item.getAttribute('data-category');
                        if (itemCategories && itemCategories.includes(category)) {
                            item.style.display = 'block';
                        } else {
                            item.style.display = 'none';
                        }
                    }
                });
            });
        });

        // Form Submission
        document.getElementById('contactForm').addEventListener('submit', function(e) {
            e.preventDefault();
            
            // Here you would normally send the form data to a server
            alert('Спасибо за вашу заявку! Мы свяжемся с вами в ближайшее время.');
            this.reset();
        });

        // Mobile Menu Toggle
        const mobileMenu = document.querySelector('.mobile-menu');
        const nav = document.querySelector('nav ul');

        mobileMenu.addEventListener('click', () => {
            nav.style.display = nav.style.display === 'flex' ? 'none' : 'flex';
            if (nav.style.display === 'flex') {
                nav.style.flexDirection = 'column';
                nav.style.position = 'absolute';
                nav.style.top = '60px';
                nav.style.right = '20px';
                nav.style.background = 'var(--primary-color)';
                nav.style.padding = '1rem';
                nav.style.borderRadius = '10px';
                nav.style.boxShadow = 'var(--shadow)';
            }
        });

        // Header Shadow on Scroll
        window.addEventListener('scroll', () => {
            const header = document.querySelector('header');
            if (window.scrollY > 100) {
                header.style.boxShadow = '0 5px 30px rgba(0,0,0,0.2)';
            } else {
                header.style.boxShadow = 'var(--shadow)';
            }
        });

        // Animate on Scroll
        const observerOptions = {
            threshold: 0.1,
            rootMargin: '0px 0px -50px 0px'
        };

        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.style.opacity = '1';
                    entry.target.style.transform = 'translateY(0)';
                }
            });
        }, observerOptions);

        // Observe all sections
        document.querySelectorAll('section').forEach(section => {
            section.style.opacity = '0';
            section.style.transform = 'translateY(30px)';
            section.style.transition = 'all 0.6s ease-out';
            observer.observe(section);
        });
    </script>
</body>
</html>
