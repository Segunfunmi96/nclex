<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>NCLEX Lakay | Premium Nursing Education</title>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=Playfair+Display:wght@600;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --navy: #0F172A;
            --navy-light: #1E293B;
            --burgundy: #991B1B;
            --burgundy-light: #B91C1C;
            --gold: #D97706;
            --gold-light: #F59E0B;
            --white: #FFFFFF;
            --cream: #F8F6F3;
            --gray: #64748B;
            --light-gray: #E2E8F0;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Inter', sans-serif;
            color: var(--navy);
            line-height: 1.6;
            background-color: var(--white);
        }

        /* Navigation */
        nav {
            position: fixed;
            top: 0;
            width: 100%;
            background: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(10px);
            z-index: 1000;
            border-bottom: 1px solid var(--light-gray);
        }

        .nav-container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 1rem 2rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-family: 'Playfair Display', serif;
            font-size: 1.5rem;
            font-weight: 700;
            color: var(--navy);
            text-decoration: none;
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }

        .logo-icon {
            width: 32px;
            height: 32px;
            background: linear-gradient(135deg, var(--navy) 0%, var(--burgundy) 100%);
            border-radius: 8px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--gold);
            font-weight: 700;
        }

        .nav-links {
            display: flex;
            gap: 2rem;
            align-items: center;
        }

        .nav-links a {
            text-decoration: none;
            color: var(--navy);
            font-weight: 500;
            font-size: 0.95rem;
            transition: color 0.3s;
        }

        .nav-links a:hover {
            color: var(--burgundy);
        }

        .nav-cta {
            background: var(--burgundy);
            color: var(--white) !important;
            padding: 0.5rem 1.25rem;
            border-radius: 6px;
            font-weight: 600;
            transition: all 0.3s;
        }

        .nav-cta:hover {
            background: var(--burgundy-light);
            transform: translateY(-1px);
        }

        .mobile-menu {
            display: none;
            flex-direction: column;
            gap: 4px;
            cursor: pointer;
        }

        .mobile-menu span {
            width: 24px;
            height: 2px;
            background: var(--navy);
            transition: all 0.3s;
        }

        /* Hero Section */
        .hero {
            margin-top: 80px;
            padding: 6rem 2rem;
            background: linear-gradient(135deg, var(--navy) 0%, var(--navy-light) 100%);
            color: var(--white);
            position: relative;
            overflow: hidden;
        }

        .hero::before {
            content: '';
            position: absolute;
            top: -50%;
            right: -10%;
            width: 600px;
            height: 600px;
            background: radial-gradient(circle, rgba(217, 119, 6, 0.1) 0%, transparent 70%);
            border-radius: 50%;
        }

        .hero-container {
            max-width: 1200px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 4rem;
            align-items: center;
            position: relative;
            z-index: 1;
        }

        .hero-content h1 {
            font-family: 'Playfair Display', serif;
            font-size: 3.5rem;
            line-height: 1.1;
            margin-bottom: 1.5rem;
            font-weight: 700;
        }

        .hero-content .subtitle {
            font-size: 1.25rem;
            color: rgba(255, 255, 255, 0.8);
            margin-bottom: 2rem;
            font-weight: 300;
        }

        .hero-badge {
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
            background: rgba(217, 119, 6, 0.2);
            border: 1px solid var(--gold);
            color: var(--gold);
            padding: 0.5rem 1rem;
            border-radius: 50px;
            font-size: 0.875rem;
            font-weight: 600;
            margin-bottom: 1.5rem;
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }

        .hero-cta-group {
            display: flex;
            flex-direction: column;
            gap: 1rem;
            max-width: 400px;
        }

        .btn-primary {
            background: var(--gold);
            color: var(--navy);
            padding: 1rem 2rem;
            border: none;
            border-radius: 8px;
            font-size: 1.1rem;
            font-weight: 700;
            cursor: pointer;
            transition: all 0.3s;
            text-decoration: none;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 0.5rem;
            box-shadow: 0 4px 6px -1px rgba(217, 119, 6, 0.3);
        }

        .btn-primary:hover {
            background: var(--gold-light);
            transform: translateY(-2px);
            box-shadow: 0 10px 15px -3px rgba(217, 119, 6, 0.4);
        }

        .btn-secondary {
            background: transparent;
            color: var(--white);
            padding: 1rem 2rem;
            border: 2px solid rgba(255, 255, 255, 0.3);
            border-radius: 8px;
            font-size: 1rem;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s;
            text-decoration: none;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 0.5rem;
        }

        .btn-secondary:hover {
            border-color: var(--white);
            background: rgba(255, 255, 255, 0.1);
        }

        .hero-stats {
            display: flex;
            gap: 3rem;
            margin-top: 3rem;
            padding-top: 2rem;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
        }

        .stat {
            text-align: center;
        }

        .stat-number {
            font-size: 2rem;
            font-weight: 700;
            color: var(--gold);
            display: block;
        }

        .stat-label {
            font-size: 0.875rem;
            color: rgba(255, 255, 255, 0.6);
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }

        .hero-visual {
            position: relative;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        .hero-image-container {
            position: relative;
            width: 100%;
            max-width: 500px;
        }

        .hero-image {
            width: 100%;
            height: 400px;
            background: linear-gradient(135deg, rgba(217, 119, 6, 0.3) 0%, rgba(153, 27, 27, 0.3) 100%);
            border-radius: 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            border: 2px solid rgba(217, 119, 6, 0.3);
            box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.5);
        }

        .hero-image-content {
            text-align: center;
            color: var(--white);
        }

        .hero-image-icon {
            font-size: 4rem;
            margin-bottom: 1rem;
            opacity: 0.9;
        }

        .floating-card {
            position: absolute;
            background: rgba(255, 255, 255, 0.95);
            padding: 1rem 1.5rem;
            border-radius: 12px;
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.2);
            color: var(--navy);
            font-weight: 600;
            font-size: 0.9rem;
            display: flex;
            align-items: center;
            gap: 0.75rem;
        }

        .floating-card-1 {
            top: 10%;
            right: -10%;
            animation: float 6s ease-in-out infinite;
        }

        .floating-card-2 {
            bottom: 15%;
            left: -10%;
            animation: float 6s ease-in-out infinite reverse;
        }

        @keyframes float {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-10px); }
        }

        /* Trust Bar */
        .trust-bar {
            background: var(--cream);
            padding: 2rem;
            border-bottom: 1px solid var(--light-gray);
        }

        .trust-container {
            max-width: 1200px;
            margin: 0 auto;
            text-align: center;
        }

        .trust-text {
            font-size: 0.875rem;
            color: var(--gray);
            text-transform: uppercase;
            letter-spacing: 1px;
            margin-bottom: 1rem;
        }

        .trust-logos {
            display: flex;
            justify-content: center;
            align-items: center;
            gap: 4rem;
            flex-wrap: wrap;
            opacity: 0.6;
        }

        .trust-logo {
            font-weight: 600;
            color: var(--navy);
            font-size: 1.1rem;
        }

        /* Services Section */
        .services {
            padding: 6rem 2rem;
            background: var(--white);
        }

        .services-container {
            max-width: 1200px;
            margin: 0 auto;
        }

        .section-header {
            text-align: center;
            margin-bottom: 4rem;
        }

        .section-header h2 {
            font-family: 'Playfair Display', serif;
            font-size: 2.5rem;
            color: var(--navy);
            margin-bottom: 1rem;
        }

        .section-header p {
            color: var(--gray);
            font-size: 1.125rem;
            max-width: 600px;
            margin: 0 auto;
        }

        .services-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 2rem;
        }

        .service-card {
            background: var(--white);
            border: 1px solid var(--light-gray);
            border-radius: 16px;
            padding: 2.5rem;
            transition: all 0.3s;
            position: relative;
            overflow: hidden;
        }

        .service-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 4px;
            background: linear-gradient(90deg, var(--gold) 0%, var(--burgundy) 100%);
            transform: scaleX(0);
            transition: transform 0.3s;
        }

        .service-card:hover::before {
            transform: scaleX(1);
        }

        .service-card:hover {
            box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1);
            transform: translateY(-5px);
            border-color: transparent;
        }

        .service-icon {
            width: 60px;
            height: 60px;
            background: linear-gradient(135deg, var(--navy) 0%, var(--navy-light) 100%);
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--gold);
            font-size: 1.5rem;
            margin-bottom: 1.5rem;
        }

        .service-card h3 {
            font-size: 1.25rem;
            margin-bottom: 0.75rem;
            color: var(--navy);
        }

        .service-card p {
            color: var(--gray);
            font-size: 0.95rem;
            margin-bottom: 1.5rem;
            line-height: 1.6;
        }

        .service-meta {
            display: flex;
            align-items: center;
            gap: 1rem;
            margin-bottom: 1.5rem;
            font-size: 0.875rem;
            color: var(--gray);
        }

        .service-meta span {
            display: flex;
            align-items: center;
            gap: 0.25rem;
        }

        .service-price {
            font-size: 1.5rem;
            font-weight: 700;
            color: var(--navy);
            margin-bottom: 1.5rem;
        }

        .service-price span {
            font-size: 0.875rem;
            color: var(--gray);
            font-weight: 400;
        }

        .btn-service {
            width: 100%;
            padding: 0.875rem;
            background: var(--white);
            color: var(--navy);
            border: 2px solid var(--navy);
            border-radius: 8px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s;
            text-decoration: none;
            display: inline-block;
            text-align: center;
        }

        .btn-service:hover {
            background: var(--navy);
            color: var(--white);
        }

        .service-card.featured {
            border: 2px solid var(--gold);
            position: relative;
        }

        .service-card.featured::after {
            content: 'Most Popular';
            position: absolute;
            top: 1rem;
            right: 1rem;
            background: var(--gold);
            color: var(--navy);
            padding: 0.25rem 0.75rem;
            border-radius: 20px;
            font-size: 0.75rem;
            font-weight: 700;
            text-transform: uppercase;
        }

        /* Summit Section */
        .summit {
            padding: 6rem 2rem;
            background: linear-gradient(135deg, var(--cream) 0%, var(--white) 100%);
            position: relative;
            overflow: hidden;
        }

        .summit::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none' fill-rule='evenodd'%3E%3Cg fill='%23991B1B' fill-opacity='0.03'%3E%3Cpath d='M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E");
            opacity: 0.5;
        }

        .summit-container {
            max-width: 1200px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 4rem;
            align-items: center;
            position: relative;
            z-index: 1;
        }

        .summit-content h2 {
            font-family: 'Playfair Display', serif;
            font-size: 2.5rem;
            color: var(--navy);
            margin-bottom: 1.5rem;
            line-height: 1.2;
        }

        .summit-date {
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
            background: var(--burgundy);
            color: var(--white);
            padding: 0.5rem 1rem;
            border-radius: 6px;
            font-weight: 600;
            margin-bottom: 1.5rem;
        }

        .summit-description {
            color: var(--gray);
            font-size: 1.125rem;
            margin-bottom: 2rem;
            line-height: 1.7;
        }

        .summit-features {
            list-style: none;
            margin-bottom: 2rem;
        }

        .summit-features li {
            display: flex;
            align-items: center;
            gap: 0.75rem;
            margin-bottom: 0.75rem;
            color: var(--navy);
            font-weight: 500;
        }

        .summit-features li::before {
            content: '✓';
            width: 24px;
            height: 24px;
            background: var(--gold);
            color: var(--navy);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 0.875rem;
            font-weight: 700;
        }

        .summit-visual {
            background: var(--navy);
            border-radius: 20px;
            padding: 3rem;
            color: var(--white);
            text-align: center;
            box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.25);
            border: 2px solid var(--gold);
        }

        .summit-badge {
            font-size: 0.875rem;
            text-transform: uppercase;
            letter-spacing: 2px;
            color: var(--gold);
            margin-bottom: 1rem;
            font-weight: 600;
        }

        .summit-title {
            font-family: 'Playfair Display', serif;
            font-size: 2rem;
            margin-bottom: 0.5rem;
        }

        .summit-location {
            font-size: 1.25rem;
            opacity: 0.9;
            margin-bottom: 2rem;
        }

        .countdown {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 1rem;
            margin-bottom: 2rem;
        }

        .countdown-item {
            background: rgba(255, 255, 255, 0.1);
            padding: 1rem;
            border-radius: 8px;
            border: 1px solid rgba(217, 119, 6, 0.3);
        }

        .countdown-number {
            font-size: 1.75rem;
            font-weight: 700;
            color: var(--gold);
            display: block;
        }

        .countdown-label {
            font-size: 0.75rem;
            text-transform: uppercase;
            opacity: 0.7;
        }

        .btn-summit {
            background: var(--gold);
            color: var(--navy);
            padding: 1rem 2rem;
            border: none;
            border-radius: 8px;
            font-size: 1.1rem;
            font-weight: 700;
            cursor: pointer;
            transition: all 0.3s;
            width: 100%;
            text-decoration: none;
            display: inline-block;
        }

        .btn-summit:hover {
            background: var(--gold-light);
            transform: translateY(-2px);
        }

        .spots-left {
            margin-top: 1rem;
            font-size: 0.875rem;
            color: rgba(255, 255, 255, 0.7);
        }

        .spots-left span {
            color: var(--gold);
            font-weight: 700;
        }

        /* Footer */
        footer {
            background: var(--navy);
            color: var(--white);
            padding: 4rem 2rem 2rem;
        }

        .footer-container {
            max-width: 1200px;
            margin: 0 auto;
        }

        .footer-grid {
            display: grid;
            grid-template-columns: 2fr 1fr 1fr 1fr;
            gap: 4rem;
            margin-bottom: 4rem;
        }

        .footer-brand h3 {
            font-family: 'Playfair Display', serif;
            font-size: 1.5rem;
            margin-bottom: 1rem;
            color: var(--gold);
        }

        .footer-brand p {
            color: rgba(255, 255, 255, 0.7);
            line-height: 1.6;
            margin-bottom: 1.5rem;
        }

        .footer-links h4 {
            font-size: 0.875rem;
            text-transform: uppercase;
            letter-spacing: 1px;
            margin-bottom: 1.5rem;
            color: var(--gold);
        }

        .footer-links ul {
            list-style: none;
        }

        .footer-links li {
            margin-bottom: 0.75rem;
        }

        .footer-links a {
            color: rgba(255, 255, 255, 0.7);
            text-decoration: none;
            transition: color 0.3s;
        }

        .footer-links a:hover {
            color: var(--gold);
        }

        .footer-bottom {
            border-top: 1px solid rgba(255, 255, 255, 0.1);
            padding-top: 2rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 1rem;
        }

        .footer-copyright {
            color: rgba(255, 255, 255, 0.5);
            font-size: 0.875rem;
        }

        .footer-social {
            display: flex;
            gap: 1rem;
        }

        .social-link {
            width: 40px;
            height: 40px;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--white);
            text-decoration: none;
            transition: all 0.3s;
        }

        .social-link:hover {
            background: var(--gold);
            color: var(--navy);
        }

        /* Mobile Responsive */
        @media (max-width: 968px) {
            .nav-links {
                display: none;
            }

            .mobile-menu {
                display: flex;
            }

            .hero-container {
                grid-template-columns: 1fr;
                text-align: center;
            }

            .hero-content h1 {
                font-size: 2.5rem;
            }

            .hero-stats {
                justify-content: center;
            }

            .hero-visual {
                order: -1;
            }

            .floating-card {
                display: none;
            }

            .services-grid {
                grid-template-columns: 1fr;
            }

            .summit-container {
                grid-template-columns: 1fr;
            }

            .footer-grid {
                grid-template-columns: 1fr 1fr;
            }
        }

        @media (max-width: 640px) {
            .hero {
                padding: 4rem 1.5rem;
            }

            .hero-content h1 {
                font-size: 2rem;
            }

            .section-header h2 {
                font-size: 1.75rem;
            }

            .services {
                padding: 4rem 1.5rem;
            }

            .summit {
                padding: 4rem 1.5rem;
            }

            .countdown {
                grid-template-columns: repeat(2, 1fr);
            }

            .footer-grid {
                grid-template-columns: 1fr;
                gap: 2rem;
            }

            .trust-logos {
                gap: 2rem;
            }
        }

        /* Smooth Scroll */
        html {
            scroll-behavior: smooth;
        }

        /* Utility Classes */
        .text-gold { color: var(--gold); }
        .text-burgundy { color: var(--burgundy); }
        .bg-navy { background-color: var(--navy); }
    </style>
<base target="_blank">
</head>
<body>
    <!-- Navigation -->
    <nav>
        <div class="nav-container">
            <a href="#" class="logo">
                <div class="logo-icon">N</div>
                NCLEX Lakay
            </a>
            <div class="nav-links">
                <a href="#services">Programs</a>
                <a href="#summit">Florida Summit</a>
                <a href="#about">About</a>
                <a href="#summit" class="nav-cta">Join Waitlist</a>
            </div>
            <div class="mobile-menu">
                <span></span>
                <span></span>
                <span></span>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <section class="hero">
        <div class="hero-container">
            <div class="hero-content">
                <div class="hero-badge">
                    <span>★</span> Premium Nursing Education
                </div>
                <h1>Clinical Reasoning Excellence for Future Nurses</h1>
                <p class="subtitle">Bilingual NCLEX preparation combining medical expertise with cultural understanding. Join the community where nursing dreams become reality.</p>

                <div class="hero-cta-group">
                    <a href="#summit" class="btn-primary">
                        Join Florida Summit Waitlist →
                    </a>
                    <a href="#services" class="btn-secondary">
                        Explore Programs
                    </a>
                </div>

                <div class="hero-stats">
                    <div class="stat">
                        <span class="stat-number">94%</span>
                        <span class="stat-label">Pass Rate</span>
                    </div>
                    <div class="stat">
                        <span class="stat-number">2,500+</span>
                        <span class="stat-label">Students Helped</span>
                    </div>
                    <div class="stat">
                        <span class="stat-number">50+</span>
                        <span class="stat-label">States Reached</span>
                    </div>
                </div>
            </div>

            <div class="hero-visual">
                <div class="hero-image-container">
                    <div class="hero-image">
                        <div class="hero-image-content">
                            <div class="hero-image-icon">⚕️</div>
                            <p>Clinical Excellence</p>
                        </div>
                    </div>
                    <div class="floating-card floating-card-1">
                        <span style="color: var(--burgundy);">●</span> Live Session Active
                    </div>
                    <div class="floating-card floating-card-2">
                        <span style="color: var(--gold);">★</span> 5-Star Rated
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Trust Bar -->
    <section class="trust-bar">
        <div class="trust-container">
            <p class="trust-text">Trusted by nursing students from leading institutions</p>
            <div class="trust-logos">
                <div class="trust-logo">University of Miami</div>
                <div class="trust-logo">FIU Nursing</div>
                <div class="trust-logo">Broward College</div>
                <div class="trust-logo">Miami Dade College</div>
            </div>
        </div>
    </section>

    <!-- Services Section -->
    <section class="services" id="services">
        <div class="services-container">
            <div class="section-header">
                <h2>Choose Your Path to Licensure</h2>
                <p>Structured programs designed for every stage of your NCLEX journey. From free community sessions to intensive private coaching.</p>
            </div>

            <div class="services-grid">
                <!-- Sunday Live -->
                <div class="service-card">
                    <div class="service-icon">📺</div>
                    <h3>Sunday Live Sessions</h3>
                    <p>Weekly free interactive sessions covering high-yield NCLEX topics. Join our community for clinical reasoning practice and Q&A.</p>
                    <div class="service-meta">
                        <span>🕐 Every Sunday</span>
                        <span>📍 Online</span>
                    </div>
                    <div class="service-price">Free <span>/ session</span></div>
                    <a href="#" class="btn-service">Register for Sunday Live</a>
                </div>

                <!-- Study Intensive -->
                <div class="service-card featured">
                    <div class="service-icon">🎯</div>
                    <h3>1-Hour Study Intensives</h3>
                    <p>Private, focused coaching sessions targeting your specific weak areas. Personalized strategy and clinical reasoning drills.</p>
                    <div class="service-meta">
                        <span>⏱️ 60 Minutes</span>
                        <span>👤 1-on-1</span>
                    </div>
                    <div class="service-price">$97 <span>/ session</span></div>
                    <a href="#" class="btn-service">Book Intensive</a>
                </div>

                <!-- Florida Summit -->
                <div class="service-card">
                    <div class="service-icon">🏆</div>
                    <h3>Florida Summit 2026</h3>
                    <p>3-day immersive experience in Florida. Intensive clinical reasoning training, networking, and exclusive NCLEX strategies.</p>
                    <div class="service-meta">
                        <span>📅 3 Days</span>
                        <span>✈️ Florida</span>
                    </div>
                    <div class="service-price">$497 <span>/ early bird</span></div>
                    <a href="#summit" class="btn-service">Join Waitlist</a>
                </div>
            </div>
        </div>
    </section>

    <!-- Summit Feature Section -->
    <section class="summit" id="summit">
        <div class="summit-container">
            <div class="summit-content">
                <div class="summit-date">📅 March 2026 • Miami, Florida</div>
                <h2>The Florida Summit Experience</h2>
                <p class="summit-description">
                    Join us for three transformative days of intensive clinical reasoning training. 
                    Limited to 50 nursing professionals for an intimate, high-impact learning environment.
                </p>
                <ul class="summit-features">
                    <li>Live patient scenario simulations</li>
                    <li>Pharmacology mastery workshops</li>
                    <li>Priority & delegation frameworks</li>
                    <li>Networking with clinical experts</li>
                    <li>Take-home study materials & resources</li>
                </ul>
                <a href="#" class="btn-summit" style="max-width: 300px;">Secure Your Spot →</a>
            </div>

            <div class="summit-visual">
                <div class="summit-badge">Limited Availability</div>
                <h3 class="summit-title">NCLEX Lakay Summit</h3>
                <p class="summit-location">Miami, Florida • March 2026</p>

                <div class="countdown">
                    <div class="countdown-item">
                        <span class="countdown-number" id="days">--</span>
                        <span class="countdown-label">Days</span>
                    </div>
                    <div class="countdown-item">
                        <span class="countdown-number" id="hours">--</span>
                        <span class="countdown-label">Hours</span>
                    </div>
                    <div class="countdown-item">
                        <span class="countdown-number" id="minutes">--</span>
                        <span class="countdown-label">Minutes</span>
                    </div>
                    <div class="countdown-item">
                        <span class="countdown-number" id="seconds">--</span>
                        <span class="countdown-label">Seconds</span>
                    </div>
                </div>

                <button class="btn-summit" onclick="alert('Thank you for your interest! The waitlist form would open here.')">
                    Join the Waitlist
                </button>
                <p class="spots-left">Only <span>12 spots</span> remaining at early bird pricing</p>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="footer-container">
            <div class="footer-grid">
                <div class="footer-brand">
                    <h3>NCLEX Lakay</h3>
                    <p>Premium bilingual nursing education platform dedicated to clinical reasoning excellence. Where your nursing career takes flight.</p>
                    <p style="font-size: 0.875rem; color: var(--gold);">"Lakay" — Home in Haitian Creole</p>
                </div>
                <div class="footer-links">
                    <h4>Programs</h4>
                    <ul>
                        <li><a href="#">Sunday Live</a></li>
                        <li><a href="#">Study Intensives</a></li>
                        <li><a href="#">Florida Summit</a></li>
                        <li><a href="#">Group Coaching</a></li>
                    </ul>
                </div>
                <div class="footer-links">
                    <h4>Resources</h4>
                    <ul>
                        <li><a href="#">NCLEX Tips</a></li>
                        <li><a href="#">Clinical Cases</a></li>
                        <li><a href="#">Blog</a></li>
                        <li><a href="#">Free Guides</a></li>
                    </ul>
                </div>
                <div class="footer-links">
                    <h4>Contact</h4>
                    <ul>
                        <li><a href="#">Support</a></li>
                        <li><a href="#">Partnerships</a></li>
                        <li><a href="#">Speaking</a></li>
                        <li><a href="#">Instagram</a></li>
                    </ul>
                </div>
            </div>
            <div class="footer-bottom">
                <p class="footer-copyright">© 2026 NCLEX Lakay. All rights reserved.</p>
                <div class="footer-social">
                    <a href="#" class="social-link">IG</a>
                    <a href="#" class="social-link">YT</a>
                    <a href="#" class="social-link">TT</a>
                </div>
            </div>
        </div>
    </footer>

    <script>
        // Countdown Timer for Summit
        function updateCountdown() {
            // Set date to March 15, 2026 (example date)
            const summitDate = new Date('March 15, 2026 09:00:00').getTime();
            const now = new Date().getTime();
            const distance = summitDate - now;

            const days = Math.floor(distance / (1000 * 60 * 60 * 24));
            const hours = Math.floor((distance % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
            const minutes = Math.floor((distance % (1000 * 60 * 60)) / (1000 * 60));
            const seconds = Math.floor((distance % (1000 * 60)) / 1000);

            document.getElementById('days').textContent = days > 0 ? days : '00';
            document.getElementById('hours').textContent = hours > 0 ? hours : '00';
            document.getElementById('minutes').textContent = minutes > 0 ? minutes : '00';
            document.getElementById('seconds').textContent = seconds > 0 ? seconds : '00';
        }

        setInterval(updateCountdown, 1000);
        updateCountdown();

        // Mobile Menu Toggle
        const mobileMenu = document.querySelector('.mobile-menu');
        const navLinks = document.querySelector('.nav-links');

        mobileMenu.addEventListener('click', () => {
            navLinks.style.display = navLinks.style.display === 'flex' ? 'none' : 'flex';
            navLinks.style.position = 'absolute';
            navLinks.style.top = '100%';
            navLinks.style.left = '0';
            navLinks.style.right = '0';
            navLinks.style.background = 'white';
            navLinks.style.flexDirection = 'column';
            navLinks.style.padding = '2rem';
            navLinks.style.boxShadow = '0 10px 25px rgba(0,0,0,0.1)';
        });

        // Smooth scroll for anchor links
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

        // Add scroll effect to nav
        window.addEventListener('scroll', () => {
            const nav = document.querySelector('nav');
            if (window.scrollY > 50) {
                nav.style.boxShadow = '0 4px 6px -1px rgba(0, 0, 0, 0.1)';
            } else {
                nav.style.boxShadow = 'none';
            }
        });
    </script>
</body>
</html>
