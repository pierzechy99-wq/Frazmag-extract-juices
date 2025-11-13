# Frazmag-extract-juices
:  FRAZMAG Extract Juices 🍹 Pure, fresh &amp; 100% natural fruit juices made from hand-picked Tanzanian fruits. No preservatives, no chemicals — just nature in every sip. 🌿 Motto: Healthy Juices for Healthy Growth. 
Absolutely! Here's the complete HTML code for your Frazmag Juice Bar website. Copy everything below:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Frazmag - Fresh Cold-Pressed Juices</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            color: #2d3436;
        }

        /* Navigation */
        nav {
            background: rgba(255, 255, 255, 0.98);
            padding: 1.2rem 5%;
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
            box-shadow: 0 2px 15px rgba(0,0,0,0.08);
            backdrop-filter: blur(10px);
        }

        nav ul {
            list-style: none;
            display: flex;
            justify-content: space-between;
            align-items: center;
            max-width: 1200px;
            margin: 0 auto;
        }

        .logo {
            font-size: 2rem;
            font-weight: bold;
            background: linear-gradient(135deg, #00b894, #55efc4);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            letter-spacing: 1px;
        }

        nav ul li a {
            color: #2d3436;
            text-decoration: none;
            padding: 0.5rem 1.2rem;
            transition: all 0.3s;
            border-radius: 25px;
            font-weight: 500;
        }

        nav ul li a:hover {
            background: #00b894;
            color: white;
        }

        .nav-links {
            display: flex;
            gap: 1rem;
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(135deg, #00b894 0%, #55efc4 100%);
            color: white;
            text-align: center;
            padding: 180px 5% 120px;
            margin-top: 80px;
            position: relative;
            overflow: hidden;
        }

        .hero::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: url('data:image/svg+xml,<svg width="100" height="100" xmlns="http://www.w3.org/2000/svg"><circle cx="50" cy="50" r="2" fill="rgba(255,255,255,0.1)"/></svg>');
            opacity: 0.3;
        }

        .hero-content {
            position: relative;
            z-index: 1;
        }

        .hero h1 {
            font-size: 4rem;
            margin-bottom: 1.5rem;
            animation: fadeInUp 1s ease;
            font-weight: 700;
        }

        .hero p {
            font-size: 1.4rem;
            margin-bottom: 2.5rem;
            animation: fadeInUp 1s ease 0.2s both;
            max-width: 600px;
            margin-left: auto;
            margin-right: auto;
        }

        .cta-button {
            background: white;
            color: #00b894;
            padding: 1.2rem 3rem;
            border: none;
            border-radius: 50px;
            font-size: 1.2rem;
            font-weight: 600;
            cursor: pointer;
            transition: transform 0.3s, box-shadow 0.3s;
            text-decoration: none;
            display: inline-block;
            animation: fadeInUp 1s ease 0.4s both;
        }

        .cta-button:hover {
            transform: translateY(-3px);
            box-shadow: 0 15px 35px rgba(0,0,0,0.2);
        }

        /* Menu Section */
        .menu {
            padding: 100px 5%;
            background: #fff;
        }

        .section-title {
            text-align: center;
            font-size: 3rem;
            margin-bottom: 1rem;
            color: #00b894;
            font-weight: 700;
        }

        .section-subtitle {
            text-align: center;
            font-size: 1.2rem;
            color: #636e72;
            margin-bottom: 4rem;
        }

        .menu-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
            gap: 2.5rem;
            max-width: 1200px;
            margin: 0 auto;
        }

        .juice-card {
            background: white;
            border-radius: 20px;
            overflow: hidden;
            box-shadow: 0 10px 30px rgba(0,0,0,0.08);
            transition: transform 0.3s, box-shadow 0.3s;
        }

        .juice-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 20px 50px rgba(0,0,0,0.12);
        }

        .juice-image {
            height: 250px;
            background: linear-gradient(135deg, #00b894, #55efc4);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 6rem;
            position: relative;
            overflow: hidden;
        }

        .juice-image::before {
            content: '';
            position: absolute;
            width: 200%;
            height: 200%;
            background: radial-gradient(circle, rgba(255,255,255,0.1) 0%, transparent 70%);
            animation: pulse 3s ease-in-out infinite;
        }

        .juice-content {
            padding: 2rem;
        }

        .juice-card h3 {
            font-size: 1.8rem;
            margin-bottom: 0.5rem;
            color: #2d3436;
        }

        .juice-price {
            font-size: 1.5rem;
            color: #00b894;
            font-weight: 700;
            margin-bottom: 1rem;
        }

        .juice-card p {
            color: #636e72;
            margin-bottom: 1rem;
            line-height: 1.6;
        }

        .juice-benefits {
            display: flex;
            flex-wrap: wrap;
            gap: 0.5rem;
        }

        .benefit-tag {
            background: #dfe6e9;
            padding: 0.4rem 0.8rem;
            border-radius: 15px;
            font-size: 0.85rem;
            color: #2d3436;
        }

        /* Benefits Section */
        .benefits {
            padding: 100px 5%;
            background: linear-gradient(135deg, #f8f9fa 0%, #e9ecef 100%);
        }

        .benefits-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 2.5rem;
            max-width: 1200px;
            margin: 3rem auto 0;
        }

        .benefit-card {
            background: white;
            padding: 2.5rem;
            border-radius: 20px;
            text-align: center;
            transition: transform 0.3s;
            box-shadow: 0 5px 20px rgba(0,0,0,0.05);
        }

        .benefit-card:hover {
            transform: translateY(-8px);
        }

        .benefit-icon {
            font-size: 4rem;
            margin-bottom: 1.5rem;
        }

        .benefit-card h3 {
            font-size: 1.5rem;
            margin-bottom: 1rem;
            color: #00b894;
        }

        /* Process Section */
        .process {
            padding: 100px 5%;
            background: white;
        }

        .process-steps {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 3rem;
            max-width: 1200px;
            margin: 3rem auto 0;
        }

        .step {
            text-align: center;
            position: relative;
        }

        .step-number {
            width: 80px;
            height: 80px;
            background: linear-gradient(135deg, #00b894, #55efc4);
            color: white;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 2rem;
            font-weight: 700;
            margin: 0 auto 1.5rem;
            box-shadow: 0 10px 30px rgba(0,184,148,0.3);
        }

        .step h3 {
            font-size: 1.5rem;
            margin-bottom: 1rem;
            color: #2d3436;
        }

        /* Contact Section */
        .contact {
            padding: 100px 5%;
            background: linear-gradient(135deg, #00b894 0%, #55efc4 100%);
            color: white;
        }

        .contact-container {
            max-width: 800px;
            margin: 0 auto;
            text-align: center;
        }

        .contact h2 {
            color: white;
            margin-bottom: 1rem;
        }

        .contact-info {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
            margin-top: 3rem;
        }

        .contact-card {
            background: rgba(255,255,255,0.15);
            padding: 2rem;
            border-radius: 15px;
            backdrop-filter: blur(10px);
        }

        .contact-card h3 {
            font-size: 1.3rem;
            margin-bottom: 1rem;
        }

        .contact-card p {
            font-size: 1.1rem;
        }

        /* Footer */
        footer {
            background: #2d3436;
            color: white;
            text-align: center;
            padding: 3rem 2rem;
        }

        footer p {
            margin: 0.5rem 0;
        }

        .social-links {
            margin-top: 1.5rem;
            display: flex;
            justify-content: center;
            gap: 1.5rem;
        }

        .social-links a {
            color: white;
            font-size: 1.8rem;
            transition: transform 0.3s;
            display: inline-block;
        }

        .social-links a:hover {
            transform: scale(1.2);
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

        @keyframes pulse {
            0%, 100% {
                transform: translate(-50%, -50%) scale(1);
                opacity: 0.5;
            }
            50% {
                transform: translate(-50%, -50%) scale(1.1);
                opacity: 0.8;
            }
        }

        /* Responsive */
        @media (max-width: 768px) {
            .hero h1 {
                font-size: 2.5rem;
            }

            .section-title {
                font-size: 2rem;
            }

            .nav-links {
                gap: 0.5rem;
            }

            nav ul li a {
                padding: 0.5rem 0.8rem;
                font-size: 0.9rem;
            }
        }
    </style>
</head>
<body>
    <!-- Navigation -->
    <nav>
        <ul>
            <li class="logo">Frazmag</li>
            <div class="nav-links">
                <li><a href="#home">Home</a></li>
                <li><a href="#menu">Menu</a></li>
                <li><a href="#benefits">Benefits</a></li>
                <li><a href="#process">Process</a></li>
                <li><a href="#contact">Contact</a></li>
            </div>
        </ul>
    </nav>

    <!-- Hero Section -->
    <section id="home" class="hero">
        <div class="hero-content">
            <h1>Fresh. Cold-Pressed. Daily.</h1>
            <p>Discover the power of pure, organic juice made fresh every morning from locally-sourced ingredients</p>
            <a href="#menu" class="cta-button">View Our Menu</a>
        </div>
    </section>

    <!-- Menu Section -->
    <section id="menu" class="menu">
        <h2 class="section-title">Our Signature Juices</h2>
        <p class="section-subtitle">All juices are cold-pressed daily with 100% organic ingredients</p>
        <div class="menu-grid">
            <div class="juice-card">
                <div class="juice-image">🍊</div>
                <div class="juice-content">
                    <h3>Sunrise Citrus</h3>
                    <div class="juice-price">$8.99</div>
                    <p>Fresh orange, grapefruit, lemon, and a hint of ginger. The perfect morning energy boost.</p>
                    <div class="juice-benefits">
                        <span class="benefit-tag">Vitamin C</span>
                        <span class="benefit-tag">Energy Boost</span>
                        <span class="benefit-tag">Immunity</span>
                    </div>
                </div>
            </div>

            <div class="juice-card">
                <div class="juice-image">🥬</div>
                <div class="juice-content">
                    <h3>Green Goddess</h3>
                    <div class="juice-price">$9.99</div>
                    <p>Kale, spinach, cucumber, celery, apple, and lemon. Maximum nutrition in every sip.</p>
                    <div class="juice-benefits">
                        <span class="benefit-tag">Detox
