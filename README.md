<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AFTERWEAR — Lujo Real, Precio Inteligente</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,500;0,600;0,700;1,300;1,400&family=Poppins:wght@200;300;400;500;600&display=swap" rel="stylesheet">
    <script src="https://code.iconify.design/iconify-icon/1.0.7/iconify-icon.min.js"></script>
    <style>
        *, *::before, *::after { margin: 0; padding: 0; box-sizing: border-box; }

        :root {
            --rose: #d4a1a9;
            --rose-light: #e4bec4;
            --rose-lighter: #f2dce0;
            --rose-pale: #f9eef0;
            --bone: #f5f0eb;
            --bone-light: #faf7f4;
            --dark: #4b4b4b;
            --darker: #2a2a2a;
            --black: #1a1a1a;
            --white: #ffffff;
            --font-display: 'Cormorant Garamond', Georgia, serif;
            --font-body: 'Poppins', sans-serif;
        }

        html { scroll-behavior: smooth; }

        body {
            font-family: var(--font-body);
            background: var(--bone-light);
            color: var(--dark);
            overflow-x: hidden;
            line-height: 1.7;
        }

        ::selection { background: var(--rose-light); color: var(--darker); }

        ::-webkit-scrollbar { width: 6px; }
        ::-webkit-scrollbar-track { background: var(--bone); }
        ::-webkit-scrollbar-thumb { background: var(--rose); border-radius: 3px; }

        /* ─── NAV ─── */
        nav {
            position: fixed; top: 0; left: 0; right: 0; z-index: 1000;
            display: flex; align-items: center; justify-content: space-between;
            padding: 20px 40px;
            transition: all 0.5s cubic-bezier(0.4, 0, 0.2, 1);
        }
        nav.scrolled {
            background: rgba(250, 247, 244, 0.95);
            backdrop-filter: blur(12px);
            box-shadow: 0 1px 20px rgba(0,0,0,0.06);
            padding: 14px 40px;
        }
        .nav-logo {
            font-family: var(--font-display);
            font-size: 26px; font-weight: 600;
            color: var(--white); letter-spacing: 4px;
            text-decoration: none; text-transform: uppercase;
            transition: color 0.5s;
        }
        nav.scrolled .nav-logo { color: var(--darker); }
        .nav-links { display: flex; gap: 36px; list-style: none; }
        .nav-links a {
            font-family: var(--font-body); font-size: 11px; font-weight: 400;
            color: rgba(255,255,255,0.85); text-decoration: none;
            letter-spacing: 2.5px; text-transform: uppercase;
            transition: color 0.3s; position: relative;
        }
        .nav-links a::after {
            content: ''; position: absolute; bottom: -4px; left: 0;
            width: 0; height: 1px; background: var(--rose);
            transition: width 0.4s cubic-bezier(0.4, 0, 0.2, 1);
        }
        .nav-links a:hover::after, .nav-links a.active::after { width: 100%; }
        nav.scrolled .nav-links a { color: var(--dark); }
        .nav-links a:hover { color: var(--rose); }
        .nav-right { display: flex; align-items: center; gap: 20px; }
        
        /* Estilo general para botones del nav */
        .nav-cta {
            display: inline-flex; align-items: center; gap: 6px;
            font-size: 10px; letter-spacing: 2px; text-transform: uppercase;
            color: var(--white); text-decoration: none;
            padding: 8px 18px; border: 1px solid rgba(255,255,255,0.4);
            border-radius: 50px; transition: all 0.3s;
        }
        .nav-cta:hover { background: var(--rose); border-color: var(--rose); color: var(--white); }
        nav.scrolled .nav-cta { color: var(--dark); border-color: var(--rose); }
        nav.scrolled .nav-cta:hover { background: var(--rose); color: var(--white); }
        
        .hamburger {
            display: none; flex-direction: column; gap: 5px;
            cursor: pointer; background: none; border: none; padding: 4px;
        }
        .hamburger span {
            width: 24px; height: 1.5px; background: var(--white);
            transition: all 0.3s;
        }
        nav.scrolled .hamburger span { background: var(--dark); }

        /* ─── MOBILE MENU ─── */
        .mobile-menu {
            position: fixed; top: 0; right: -100%; width: 100%; height: 100vh;
            background: var(--bone-light); z-index: 999;
            display: flex; flex-direction: column; align-items: center; justify-content: center;
            gap: 32px; transition: right 0.5s cubic-bezier(0.4, 0, 0.2, 1);
        }
        .mobile-menu.open { right: 0; }
        .mobile-menu a {
            font-family: var(--font-display); font-size: 32px;
            color: var(--darker); text-decoration: none; letter-spacing: 3px;
            transition: color 0.3s;
        }
        .mobile-menu a:hover { color: var(--rose); }
        .mobile-close {
            position: absolute; top: 24px; right: 32px;
            background: none; border: none; cursor: pointer;
            color: var(--dark); font-size: 28px;
        }

        /* ─── HERO ─── */
        #hero {
            position: relative; height: 100vh; min-height: 700px;
            display: flex; align-items: flex-end;
            overflow: hidden;
        }
        .hero-bg {
            position: absolute; inset: 0; z-index: 0;
        }
        .hero-bg img {
            width: 100%; height: 100%; object-fit: cover;
            transition: transform 8s ease-out;
        }
        #hero:hover .hero-bg img { transform: scale(1.03); }
        .hero-overlay {
            position: absolute; inset: 0;
            background: linear-gradient(
                to top,
                rgba(26, 26, 26, 0.85) 0%,
                rgba(26, 26, 26, 0.4) 40%,
                rgba(26, 26, 26, 0.15) 70%,
                rgba(26, 26, 26, 0.1) 100%
            );
            z-index: 1;
        }
        .hero-content {
            position: relative; z-index: 2;
            padding: 0 60px 80px;
            max-width: 800px;
        }
        .hero-label {
            font-size: 10px; letter-spacing: 4px; text-transform: uppercase;
            color: var(--rose-light); margin-bottom: 20px;
            opacity: 0; transform: translateY(20px);
            animation: fadeUp 0.8s 0.3s forwards;
        }
        .hero-title {
            font-family: var(--font-display); font-size: 72px;
            font-weight: 300; color: var(--white);
            line-height: 0.95; letter-spacing: 6px; text-transform: uppercase;
            margin-bottom: 24px;
            opacity: 0; transform: translateY(30px);
            animation: fadeUp 0.8s 0.5s forwards;
        }
        .hero-title em {
            font-style: italic; font-weight: 400;
            color: var(--rose-light);
        }
        .hero-subtitle {
            font-size: 15px; font-weight: 300; color: rgba(255,255,255,0.8);
            line-height: 1.8; max-width: 520px; margin-bottom: 40px;
            opacity: 0; transform: translateY(20px);
            animation: fadeUp 0.8s 0.7s forwards;
        }
        .hero-buttons {
            display: flex; gap: 16px; flex-wrap: wrap;
            opacity: 0; transform: translateY(20px);
            animation: fadeUp 0.8s 0.9s forwards;
        }
        .btn-primary {
            display: inline-flex; align-items: center; gap: 10px;
            padding: 16px 36px; background: var(--rose);
            color: var(--white); border: none; border-radius: 50px;
            font-family: var(--font-body); font-size: 11px;
            font-weight: 500; letter-spacing: 2px; text-transform: uppercase;
            text-decoration: none; cursor: pointer;
            transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
        }
        .btn-primary:hover {
            background: var(--darker); transform: translateY(-2px);
            box-shadow: 0 8px 30px rgba(0,0,0,0.2);
        }
        .btn-outline {
            display: inline-flex; align-items: center; gap: 10px;
            padding: 16px 36px; background: transparent;
            color: var(--white); border: 1px solid rgba(255,255,255,0.4);
            border-radius: 50px; font-family: var(--font-body);
            font-size: 11px; font-weight: 400; letter-spacing: 2px;
            text-transform: uppercase; text-decoration: none; cursor: pointer;
            transition: all 0.4s;
        }
        .btn-outline:hover {
            background: rgba(255,255,255,0.1); border-color: var(--rose-light);
            color: var(--rose-light);
        }
        .hero-scroll {
            position: absolute; bottom: 30px; left: 50%; transform: translateX(-50%);
            z-index: 2; display: flex; flex-direction: column; align-items: center;
            gap: 8px; color: rgba(255,255,255,0.5);
            font-size: 9px; letter-spacing: 3px; text-transform: uppercase;
            animation: float 3s ease-in-out infinite;
        }
        .hero-edit-btn {
            position: absolute; top: 80px; right: 40px; z-index: 3;
            background: rgba(0,0,0,0.4); border: 1px solid rgba(255,255,255,0.2);
            border-radius: 50%; width: 40px; height: 40px;
            display: flex; align-items: center; justify-content: center;
            cursor: pointer; color: rgba(255,255,255,0.7); font-size: 16px;
            transition: all 0.3s; backdrop-filter: blur(8px);
        }
        .hero-edit-btn:hover { background: var(--rose); color: white; border-color: var(--rose); }

        /* ─── SECTION COMMON ─── */
        section { padding: 100px 40px; }
        .section-label {
            font-size: 10px; letter-spacing: 4px; text-transform: uppercase;
            color: var(--rose); margin-bottom: 16px;
        }
        .section-title {
            font-family: var(--font-display); font-size: 48px;
            font-weight: 300; color: var(--darker); line-height: 1.1;
            letter-spacing: 2px; margin-bottom: 20px;
        }
        .section-title em { font-style: italic; color: var(--rose); }
        .section-subtitle {
            font-size: 14px; font-weight: 300; color: rgba(75,75,75,0.7);
            max-width: 560px; line-height: 1.8;
        }
        .divider {
            width: 60px; height: 1px; background: var(--rose-light);
            margin: 32px 0;
        }

        /* ─── ABOUT ─── */
        #about { background: var(--white); }
        .about-grid {
            display: grid; grid-template-columns: 1fr 1fr;
            gap: 80px; max-width: 1200px; margin: 60px auto 0;
            align-items: start;
        }
        .about-image {
            position: relative; border-radius: 4px; overflow: hidden;
        }
        .about-image img {
            width: 100%; height: 560px; object-fit: cover;
            transition: transform 0.8s;
        }
        .about-image:hover img { transform: scale(1.03); }
        .about-image-overlay {
            position: absolute; bottom: 0; left: 0; right: 0;
            padding: 30px; background: linear-gradient(to top, rgba(0,0,0,0.6), transparent);
        }
        .about-image-overlay p {
            font-family: var(--font-display); font-style: italic;
            font-size: 18px; color: rgba(255,255,255,0.9);
        }
        .about-text { padding-top: 20px; }
        .about-quote {
            font-family: var(--font-display); font-size: 22px;
            font-style: italic; color: var(--darker); line-height: 1.7;
            margin-bottom: 40px; padding-left: 24px;
            border-left: 2px solid var(--rose-light);
        }
        .pillars {
            display: grid; grid-template-columns: 1fr 1fr 1fr;
            gap: 24px; margin-top: 40px;
        }
        .pillar {
            padding: 28px 20px; background: var(--bone-light);
            border-radius: 4px; text-align: center;
            transition: all 0.4s; border: 1px solid transparent;
        }
        .pillar:hover {
            transform: translateY(-4px); border-color: var(--rose-light);
            box-shadow: 0 12px 40px rgba(212,161,169,0.12);
        }
        .pillar-icon {
            font-size: 28px; color: var(--rose); margin-bottom: 14px;
        }
        .pillar h4 {
            font-family: var(--font-display); font-size: 18px;
            font-weight: 500; color: var(--darker); letter-spacing: 1px;
            margin-bottom: 8px;
        }
        .pillar p {
            font-size: 12px; color: rgba(75,75,75,0.65);
            line-height: 1.7;
        }

        /* ─── STATS ─── */
        .stats-bar {
            display: grid; grid-template-columns: repeat(3, 1fr);
            gap: 0; max-width: 900px; margin: 80px auto 0;
            background: var(--darker); border-radius: 4px; overflow: hidden;
        }
        .stat {
            padding: 36px 24px; text-align: center;
            border-right: 1px solid rgba(255,255,255,0.08);
        }
        .stat:last-child { border-right: none; }
        .stat-number {
            font-family: var(--font-display); font-size: 42px;
            font-weight: 300; color: var(--rose-light); margin-bottom: 6px;
        }
        .stat-label {
            font-size: 10px; letter-spacing: 2px; text-transform: uppercase;
            color: rgba(255,255,255,0.5);
        }

        /* ─── PRODUCTS ─── */
        #products { background: var(--bone-light); }
        .products-header {
            display: flex; justify-content: space-between; align-items: flex-end;
            max-width: 1200px; margin: 0 auto 50px; flex-wrap: wrap; gap: 20px;
        }
        .products-grid {
            display: grid; grid-template-columns: repeat(3, 1fr);
            gap: 28px; max-width: 1200px; margin: 0 auto;
        }
        .product-card {
            background: var(--white); border-radius: 4px; overflow: hidden;
            transition: all 0.5s cubic-bezier(0.4, 0, 0.2, 1);
            position: relative;
        }
        .product-card:hover {
            transform: translateY(-6px);
            box-shadow: 0 20px 60px rgba(0,0,0,0.08);
        }
        .product-image-wrap {
            position: relative; overflow: hidden;
            aspect-ratio: 3/4; background: var(--bone);
            cursor: pointer;
        }
        .product-image-wrap img {
            width: 100%; height: 100%; object-fit: cover;
            transition: transform 0.7s cubic-bezier(0.4, 0, 0.2, 1);
        }
        .product-card:hover .product-image-wrap img { transform: scale(1.06); }
        .product-tag {
            position: absolute; top: 16px; left: 16px;
            padding: 5px 14px; background: var(--darker);
            color: var(--rose-light); font-size: 9px;
            letter-spacing: 2px; text-transform: uppercase;
            border-radius: 50px; z-index: 2;
        }
        .product-edit-btn {
            position: absolute; top: 16px; right: 16px; z-index: 3;
            background: rgba(255,255,255,0.9); border: none;
            border-radius: 50%; width: 36px; height: 36px;
            display: flex; align-items: center; justify-content: center;
            cursor: pointer; color: var(--dark); font-size: 16px;
            transition: all 0.3s; opacity: 0;
            backdrop-filter: blur(8px);
        }
        .product-card:hover .product-edit-btn { opacity: 1; }
        .product-edit-btn:hover { background: var(--rose); color: white; }
        .product-info { padding: 22px 20px; }
        .product-brand {
            font-size: 9px; letter-spacing: 2.5px; text-transform: uppercase;
            color: var(--rose); margin-bottom: 4px;
        }
        .product-name {
            font-family: var(--font-display); font-size: 20px;
            font-weight: 400; color: var(--darker); margin-bottom: 10px;
            letter-spacing: 0.5px;
        }
        .product-prices {
            display: flex; align-items: center; gap: 12px;
        }
        .price-original {
            font-size: 13px; color: rgba(75,75,75,0.4);
            text-decoration: line-through;
        }
        .price-afterwear {
            font-size: 16px; font-weight: 500; color: var(--darker);
        }
        .product-cta {
            display: flex; align-items: center; justify-content: center;
            gap: 8px; width: 100%; padding: 14px;
            background: transparent; border: 1px solid var(--rose-light);
            border-radius: 50px; font-family: var(--font-body);
            font-size: 10px; letter-spacing: 2px; text-transform: uppercase;
            color: var(--dark); cursor: pointer; margin-top: 14px;
            transition: all 0.3s;
        }
        .product-cta:hover {
            background: var(--rose); border-color: var(--rose); color: white;
        }

        /* ─── CONTACT ─── */
        #contact { background: var(--white); }
        .contact-grid {
            display: grid; grid-template-columns: 1fr 1fr;
            gap: 80px; max-width: 1000px; margin: 60px auto 0;
        }
        .contact-form { display: flex; flex-direction: column; gap: 20px; }
        .form-group { display: flex; flex-direction: column; gap: 6px; }
        .form-group label {
            font-size: 10px; letter-spacing: 2px; text-transform: uppercase;
            color: var(--rose);
        }
        .form-group input, .form-group textarea, .form-group select {
            padding: 14px 18px; border: 1px solid rgba(212,161,169,0.3);
            border-radius: 4px; font-family: var(--font-body);
            font-size: 14px; color: var(--darker); background: var(--bone-light);
            outline: none; transition: border-color 0.3s;
            resize: none;
        }
        .form-group input:focus, .form-group textarea:focus, .form-group select:focus {
            border-color: var(--rose);
        }
        .form-row { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; }
        .contact-info { display: flex; flex-direction: column; gap: 28px; }
        .contact-item { display: flex; gap: 16px; align-items: flex-start; }
        .contact-item-icon {
            width: 44px; height: 44px; border-radius: 50%;
            background: var(--rose-pale); display: flex;
            align-items: center; justify-content: center;
            color: var(--rose); font-size: 18px; flex-shrink: 0;
        }
        .contact-item h4 {
            font-size: 13px; font-weight: 500; color: var(--darker);
            margin-bottom: 4px;
        }
        .contact-item p {
            font-size: 13px; color: rgba(75,75,75,0.65); line-height: 1.6;
        }
        .contact-item a {
            color: var(--rose); text-decoration: none;
            transition: color 0.3s;
        }
        .contact-item a:hover { color: var(--darker); }
        .social-links { display: flex; gap: 12px; margin-top: 12px; }
        .social-link {
            width: 44px; height: 44px; border-radius: 50%;
            border: 1px solid var(--rose-light); display: flex;
            align-items: center; justify-content: center;
            color: var(--rose); font-size: 18px;
            text-decoration: none; transition: all 0.3s;
        }
        .social-link:hover {
            background: var(--rose); color: white; border-color: var(--rose);
        }
        .sustainability-quote {
            margin-top: auto; padding: 28px;
            background: var(--darker); border-radius: 4px;
        }
        .sustainability-quote p {
            font-family: var(--font-display); font-style: italic;
            font-size: 16px; color: rgba(255,255,255,0.85); line-height: 1.7;
        }
        .sustainability-quote span {
            font-size: 11px; letter-spacing: 2px; text-transform: uppercase;
            color: var(--rose-light); display: block; margin-top: 12px;
            font-style: normal; font-family: var(--font-body);
        }

        /* ─── FOOTER ─── */
        footer {
            background: var(--black); padding: 60px 40px 30px;
        }
        .footer-top {
            display: grid; grid-template-columns: 2fr 1fr 1fr 1fr;
            gap: 60px; max-width: 1200px; margin: 0 auto 50px;
        }
        .footer-brand .nav-logo { color: var(--white); font-size: 22px; }
        .footer-brand p {
            font-size: 13px; color: rgba(255,255,255,0.5);
            line-height: 1.8; margin-top: 16px; max-width: 300px;
        }
        .footer-col h5 {
            font-size: 10px; letter-spacing: 2.5px; text-transform: uppercase;
            color: var(--rose-light); margin-bottom: 20px;
        }
        .footer-col a {
            display: block; font-size: 13px; color: rgba(255,255,255,0.5);
            text-decoration: none; margin-bottom: 10px; transition: color 0.3s;
        }
        .footer-col a:hover { color: var(--rose-light); }
        .footer-bottom {
            border-top: 1px solid rgba(255,255,255,0.08);
            padding-top: 24px; max-width: 1200px; margin: 0 auto;
            display: flex; justify-content: space-between; align-items: center;
        }
        .footer-bottom p {
            font-size: 11px; color: rgba(255,255,255,0.3);
            letter-spacing: 1px;
        }

        /* ─── FLOATING INSTAGRAM BUTTON (NUEVO) ─── */
        .floating-ig-btn {
            position: fixed; bottom: 90px; right: 28px; z-index: 900;
            width: 56px; height: 56px; border-radius: 50%;
            background: radial-gradient(circle at 30% 107%, #fdf497 0%, #fdf497 5%, #fd5949 45%, #d6249f 60%, #285AEB 90%);
            display: flex; align-items: center; justify-content: center;
            color: white; font-size: 28px;
            text-decoration: none; box-shadow: 0 4px 20px rgba(214, 36, 159, 0.4);
            transition: all 0.3s; animation: pulse-ig 2s infinite;
        }
        .floating-ig-btn:hover { transform: scale(1.1); }

        /* ─── WHATSAPP FLOAT ─── */
        .whatsapp-float {
            position: fixed; bottom: 28px; right: 28px; z-index: 900;
            width: 56px; height: 56px; border-radius: 50%;
            background: #25D366; display: flex; align-items: center;
            justify-content: center; color: white; font-size: 28px;
            text-decoration: none; box-shadow: 0 4px 20px rgba(37,211,102,0.4);
            transition: all 0.3s; animation: pulse-wa 2s infinite;
        }
        .whatsapp-float:hover { transform: scale(1.1); }

        /* ─── TOAST ─── */
        .toast {
            position: fixed; bottom: 30px; left: 50%;
            transform: translateX(-50%) translateY(100px);
            background: var(--darker); color: white;
            padding: 14px 28px; border-radius: 50px;
            font-size: 13px; z-index: 2000;
            display: flex; align-items: center; gap: 10px;
            transition: transform 0.4s cubic-bezier(0.4, 0, 0.2, 1);
            box-shadow: 0 10px 40px rgba(0,0,0,0.2);
        }
        .toast.show { transform: translateX(-50%) translateY(0); }
        .toast iconify-icon { color: var(--rose-light); font-size: 18px; }

        /* ─── ANIMATIONS ─── */
        @keyframes fadeUp {
            to { opacity: 1; transform: translateY(0); }
        }
        @keyframes float {
            0%, 100% { transform: translateX(-50%) translateY(0); }
            50% { transform: translateX(-50%) translateY(-8px); }
        }
        @keyframes pulse-wa {
            0%, 100% { box-shadow: 0 4px 20px rgba(37,211,102,0.4); }
            50% { box-shadow: 0 4px 30px rgba(37,211,102,0.6); }
        }
        @keyframes pulse-ig {
            0%, 100% { box-shadow: 0 4px 20px rgba(214, 36, 159, 0.4); }
            50% { box-shadow: 0 4px 30px rgba(214, 36, 159, 0.6); }
        }

        .reveal {
            opacity: 0; transform: translateY(30px);
            transition: opacity 0.8s cubic-bezier(0.4, 0, 0.2, 1),
                        transform 0.8s cubic-bezier(0.4, 0, 0.2, 1);
        }
        .reveal.visible { opacity: 1; transform: translateY(0); }
        .reveal-delay-1 { transition-delay: 0.15s; }
        .reveal-delay-2 { transition-delay: 0.3s; }
        .reveal-delay-3 { transition-delay: 0.45s; }
        .reveal-delay-4 { transition-delay: 0.6s; }
        .reveal-delay-5 { transition-delay: 0.75s; }

        /* ─── RESPONSIVE ─── */
        @media (max-width: 1024px) {
            .hero-title { font-size: 52px; }
            .section-title { font-size: 40px; }
            .about-grid { grid-template-columns: 1fr; gap: 40px; }
            .about-image img { height: 400px; }
            .products-grid { grid-template-columns: repeat(2, 1fr); }
            .footer-top { grid-template-columns: 1fr 1fr; gap: 40px; }
            .stats-bar { grid-template-columns: repeat(3, 1fr); }
        }
        @media (max-width: 768px) {
            section { padding: 70px 24px; }
            nav { padding: 16px 24px; }
            .nav-links, .nav-cta { display: none; }
            .hamburger { display: flex; }
            .hero-content { padding: 0 28px 60px; }
            .hero-title { font-size: 40px; letter-spacing: 3px; }
            .hero-subtitle { font-size: 14px; }
            .hero-edit-btn { top: 70px; right: 20px; }
            .section-title { font-size: 34px; }
            .products-grid { grid-template-columns: 1fr; max-width: 420px; margin: 0 auto; }
            .contact-grid { grid-template-columns: 1fr; gap: 50px; }
            .form-row { grid-template-columns: 1fr; }
            .pillars { grid-template-columns: 1fr; }
            .stats-bar { grid-template-columns: 1fr; }
            .stat { border-right: none; border-bottom: 1px solid rgba(255,255,255,0.08); }
            .stat:last-child { border-bottom: none; }
            .footer-top { grid-template-columns: 1fr; gap: 32px; }
            .footer-bottom { flex-direction: column; gap: 8px; text-align: center; }
        }
        @media (max-width: 480px) {
            .hero-title { font-size: 32px; }
            .hero-buttons { flex-direction: column; }
            .btn-primary, .btn-outline { width: 100%; justify-content: center; }
        }
    </style>
</head>
<body>

    <!-- ─── NAVIGATION ─── -->
    <nav id="navbar">
        <a href="#hero" class="nav-logo">AFTERWEAR</a>
        <ul class="nav-links">
            <li><a href="#hero" class="active">Inicio</a></li>
            <li><a href="#about">Nosotros</a></li>
            <li><a href="#products">Colección</a></li>
            <li><a href="#contact">Contacto</a></li>
        </ul>
        <div class="nav-right">
            <!-- BOTÓN WHATSAPP EN EL NAV -->
            <a href="https://wa.me/573001234567" target="_blank" class="nav-cta">
                <iconify-icon icon="mdi:whatsapp"></iconify-icon> WhatsApp
            </a>
            <!-- BOTÓN INSTAGRAM AGREGADO AL NAV (Para que sea visible arriba) -->
            <a href="https://www.instagram.com/aft_erwear/" target="_blank" class="nav-cta" style="border-color: rgba(255,255,255,0.2); background: rgba(255,255,255,0.1);">
                <iconify-icon icon="mdi:instagram"></iconify-icon> IG
            </a>

            <button class="hamburger" id="menuBtn" aria-label="Menú">
                <span></span><span></span><span></span>
            </button>
        </div>
    </nav>

    <!-- ─── MOBILE MENU ─── -->
    <div class="mobile-menu" id="mobileMenu">
        <button class="mobile-close" id="menuClose">
            <iconify-icon icon="lucide:x"></iconify-icon>
        </button>
        <a href="#hero" class="mobile-link">Inicio</a>
        <a href="#about" class="mobile-link">Nosotros</a>
        <a href="#products" class="mobile-link">Colección</a>
        <a href="#contact" class="mobile-link">Contacto</a>
    </div>

    <!-- ─── HERO ─── -->
    <section id="hero">
        <div class="hero-bg">
            <img src="https://picsum.photos/seed/afterwear-luxury-hero/1920/1080.jpg" alt="AFTERWEAR Hero" id="heroImg">
        </div>
        <div class="hero-overlay"></div>
        <button class="hero-edit-btn" onclick="editImage('heroImg')" title="Cambiar imagen">
            <iconify-icon icon="lucide:camera"></iconify-icon>
        </button>
        <div class="hero-content">
            <p class="hero-label">Moda circular de lujo</p>
            <h1 class="hero-title">After<em>wear</em></h1>
            <p class="hero-subtitle">Lujo real, precio inteligente. Segunda vida, primer nivel. Transformamos el pasado de la moda en piezas con propósito y futuro.</p>
            <div class="hero-buttons">
                <a href="#products" class="btn-primary">
                    Descubre la Colección <iconify-icon icon="lucide:arrow-right"></iconify-icon>
                </a>
                <a href="#about" class="btn-outline">
                    Nuestra Historia
                </a>
            </div>
        </div>
        <div class="hero-scroll">
            <span>Scroll</span>
            <iconify-icon icon="lucide:chevron-down" style="font-size:16px"></iconify-icon>
        </div>
    </section>

    <!-- ─── ABOUT ─── -->
    <section id="about">
        <div style="max-width:1200px; margin:0 auto;">
            <p class="section-label reveal">Nuestra Esencia</p>
            <h2 class="section-title reveal">Redención <em>Textil</em></h2>
            <div class="divider reveal"></div>
            <p class="section-subtitle reveal">
                AFTERWEAR rescata el legado de casas icónicas y lo transforma en piezas únicas de autor. Somos el puente entre el diseño de alta gama y la sostenibilidad creativa.
            </p>
        </div>

        <div class="about-grid">
            <div class="about-image reveal">
                <img src="https://picsum.photos/seed/afterwear-artisan/800/1000.jpg" alt="Artesanía AFTERWEAR" id="aboutImg">
                <div class="about-image-overlay">
                    <p>"No es usado, es revalorizado."</p>
                </div>
                <button class="hero-edit-btn" style="top:16px;right:16px;" onclick="editImage('aboutImg')" title="Cambiar imagen">
                    <iconify-icon icon="lucide:camera"></iconify-icon>
                </button>
            </div>
            <div class="about-text">
                <p class="about-quote reveal">
                    Cada pieza es one-of-a-kind. Sin réplicas, sin series masivas. Intervenidas por manos creativas colombianas que transforman la historia en arte.
                </p>
                <div class="pillars">
                    <div class="pillar reveal reveal-delay-1">
                        <div class="pillar-icon">
                            <iconify-icon icon="lucide:leaf"></iconify-icon>
                        </div>
                        <h4>Sostenibilidad</h4>
                        <p>Upcycling certificado con trazabilidad de ahorro hídrico y CO₂</p>
                    </div>
                    <div class="pillar reveal reveal-delay-2">
                        <div class="pillar-icon">
                            <iconify-icon icon="lucide:shield-check"></iconify-icon>
                        </div>
                        <h4>Autenticidad</h4>
                        <p>Piezas con historia, verificadas y restauradas artesanalmente</p>
                    </div>
                    <div class="pillar reveal reveal-delay-3">
                        <div class="pillar-icon">
                            <iconify-icon icon="lucide:diamond"></iconify-icon>
                        </div>
                        <h4>Exclusividad</h4>
                        <p>Cada prenda es única. Edición limitada, cero réplicas</p>
                    </div>
                </div>
            </div>
        </div>

        <div class="stats-bar reveal">
            <div class="stat">
                <div class="stat-number">80%</div>
                <div class="stat-label">Menos residuos textiles</div>
            </div>
            <div class="stat">
                <div class="stat-number">92%</div>
                <div class="stat-label">Menos emisiones CO₂</div>
            </div>
            <div class="stat">
                <div class="stat-number">100%</div>
                <div class="stat-label">Artesanía ética</div>
            </div>
        </div>
    </section>

    <!-- ─── PRODUCTS ─── -->
    <section id="products">
        <div class="products-header">
            <div>
                <p class="section-label reveal">Colección</p>
                <h2 class="section-title reveal">Piezas <em>Únicas</em></h2>
                <div class="divider reveal"></div>
                <p class="section-subtitle reveal">
                    Cada pieza es one-of-a-kind. Sin réplicas, sin series masivas. Seleccionada, restaurada y revalorizada por manos artesanales colombianas.
                </p>
            </div>
        </div>

        <div class="products-grid">
            <!-- Product 1 -->
            <div class="product-card reveal reveal-delay-1">
                <div class="product-image-wrap">
                    <img src="https://picsum.photos/seed/aw-bag-gucci/600/800.jpg" alt="Bolso Gucci Marmont" id="prodImg1">
                    <span class="product-tag">Restaurado</span>
                    <button class="product-edit-btn" onclick="editImage('prodImg1')" title="Cambiar imagen">
                        <iconify-icon icon="lucide:camera"></iconify-icon>
                    </button>
                </div>
                <div class="product-info">
                    <p class="product-brand">Gucci</p>
                    <h3 class="product-name">Bolso Marmont Revalorizado</h3>
                    <div class="product-prices">
                        <span class="price-original">$4.200.000</span>
                        <span class="price-afterwear">$1.680.000</span>
                    </div>
                    <button class="product-cta" onclick="inquireProduct('Bolso Gucci Marmont')">
                        Consultar <iconify-icon icon="lucide:message-circle"></iconify-icon>
                    </button>
                </div>
            </div>

            <!-- Product 2 -->
            <div class="product-card reveal reveal-delay-2">
                <div class="product-image-wrap">
                    <img src="https://picsum.photos/seed/aw-blazer-prada/600/800.jpg" alt="Blazer Prada" id="prodImg2">
                    <span class="product-tag">Intervenido</span>
                    <button class="product-edit-btn" onclick="editImage('prodImg2')" title="Cambiar imagen">
                        <iconify-icon icon="lucide:camera"></iconify-icon>
                    </button>
                </div>
                <div class="product-info">
                    <p class="product-brand">Prada</p>
                    <h3 class="product-name">Blazer Oversized Vintage</h3>
                    <div class="product-prices">
                        <span class="price-original">$5.800.000</span>
                        <span class="price-afterwear">$2.320.000</span>
                    </div>
                    <button class="product-cta" onclick="inquireProduct('Blazer Prada Oversized')">
                        Consultar <iconify-icon icon="lucide:message-circle"></iconify-icon>
                    </button>
                </div>
            </div>

            <!-- Product 3 -->
            <div class="product-card reveal reveal-delay-3">
                <div class="product-image-wrap">
                    <img src="https://picsum.photos/seed/aw-dress-dior/600/800.jpg" alt="Falda Dior" id="prodImg3">
                    <span class="product-tag">Redimido</span>
                    <button class="product-edit-btn" onclick="editImage('prodImg3')" title="Cambiar imagen">
                        <iconify-icon icon="lucide:camera"></iconify-icon>
                    </button>
                </div>
                <div class="product-info">
                    <p class="product-brand">Dior</p>
                    <h3 class="product-name">Falda Sillage Restaurada</h3>
                    <div class="product-prices">
                        <span class="price-original">$3.600.000</span>
                        <span class="price-afterwear">$1.440.000</span>
                    </div>
                    <button class="product-cta" onclick="inquireProduct('Falda Dior Sillage')">
                        Consultar <iconify-icon icon="lucide:message-circle"></iconify-icon>
                    </button>
                </div>
            </div>

            <!-- Product 4 -->
            <div class="product-card reveal reveal-delay-1">
                <div class="product-image-wrap">
                    <img src="https://picsum.photos/seed/aw-lv-pochette/600/800.jpg" alt="Bolso LV" id="prodImg4">
                    <span class="product-tag">Restaurado</span>
                    <button class="product-edit-btn" onclick="editImage('prodImg4')" title="Cambiar imagen">
                        <iconify-icon icon="lucide:camera"></iconify-icon>
                    </button>
                </div>
                <div class="product-info">
                    <p class="product-brand">Louis Vuitton</p>
                    <h3 class="product-name">Pochette Renacida</h3>
                    <div class="product-prices">
                        <span class="price-original">$3.900.000</span>
                        <span class="price-afterwear">$1.560.000</span>
                    </div>
                    <button class="product-cta" onclick="inquireProduct('Bolso LV Pochette')">
                        Consultar <iconify-icon icon="lucide:message-circle"></iconify-icon>
                    </button>
                </div>
            </div>

            <!-- Product 5 -->
            <div class="product-card reveal reveal-delay-2">
                <div class="product-image-wrap">
                    <img src="https://picsum.photos/seed/aw-chanel-tweed/600/800.jpg" alt="Chanel Tweed" id="prodImg5">
                    <span class="product-tag">Intervenido</span>
                    <button class="product-edit-btn" onclick="editImage('prodImg5')" title="Cambiar imagen">
                        <iconify-icon icon="lucide:camera"></iconify-icon>
                    </button>
                </div>
                <div class="product-info">
                    <p class="product-brand">Chanel</p>
                    <h3 class="product-name">Camisa Tweed Renovada</h3>
                    <div class="product-prices">
                        <span class="price-original">$6.200.000</span>
                        <span class="price-afterwear">$2.480.000</span>
                    </div>
                    <button class="product-cta" onclick="inquireProduct('Camisa Chanel Tweed')">
                        Consultar <iconify-icon icon="lucide:message-circle"></iconify-icon>
                    </button>
                </div>
            </div>

            <!-- Product 6 -->
            <div class="product-card reveal reveal-delay-3">
                <div class="product-image-wrap">
                    <img src="https://picsum.photos/seed/aw-valentino-dress/600/800.jpg" alt="Vestido Valentino" id="prodImg6">
                    <span class="product-tag">Transformado</span>
                    <button class="product-edit-btn" onclick="editImage('prodImg6')" title="Cambiar imagen">
                        <iconify-icon icon="lucide:camera"></iconify-icon>
                    </button>
                </div>
                <div class="product-info">
                    <p class="product-brand">Valentino</p>
                    <h3 class="product-name">Vestido Transformado</h3>
                    <div class="product-prices">
                        <span class="price-original">$7.400.000</span>
                        <span class="price-afterwear">$2.960.000</span>
                    </div>
                    <button class="product-cta" onclick="inquireProduct('Vestido Valentino')">
                        Consultar <iconify-icon icon="lucide:message-circle"></iconify-icon>
                    </button>
                </div>
            </div>
        </div>
    </section>

    <!-- ─── CONTACT ─── -->
    <section id="contact">
        <div style="max-width:1200px; margin:0 auto;">
            <p class="section-label reveal">Contáctanos</p>
            <h2 class="section-title reveal">Hablemos de <em>lujo</em></h2>
            <div class="divider reveal"></div>
        </div>

        <div class="contact-grid">
            <form class="contact-form reveal" id="contactForm" onsubmit="handleSubmit(event)">
                <div class="form-row">
                    <div class="form-group">
                        <label for="name">Nombre</label>
                        <input type="text" id="name" placeholder="Tu nombre completo" required>
                    </div>
                    <div class="form-group">
                        <label for="email">Email</label>
                        <input type="email" id="email" placeholder="tu@email.com" required>
                    </div>
                </div>
                <div class="form-row">
                    <div class="form-group">
                        <label for="phone">Teléfono</label>
                        <input type="tel" id="phone" placeholder="+57 300 123 4567">
                    </div>
                    <div class="form-group">
                        <label for="interest">Interés</label>
                        <select id="interest">
                            <option value="">Selecciona una opción</option>
                            <option value="comprar">Comprar una pieza</option>
                            <option value="consignar">Consignar mis prendas</option>
                            <option value="restaurar">Restauración artesanal</option>
                            <option value="aliado">Alianza comercial</option>
                        </select>
                    </div>
                </div>
                <div class="form-group">
                    <label for="message">Mensaje</label>
                    <textarea id="message" rows="5" placeholder="Cuéntanos en qué podemos ayudarte..." required></textarea>
                </div>
                <button type="submit" class="btn-primary" style="align-self:flex-start;">
                    Enviar Mensaje <iconify-icon icon="lucide:send"></iconify-icon>
                </button>
            </form>

            <div class="contact-info reveal">
                <div class="contact-item">
                    <div class="contact-item-icon">
                        <iconify-icon icon="lucide:map-pin"></iconify-icon>
                    </div>
                    <div>
                        <h4>Showroom</h4>
                        <p>Bogotá, Colombia<br>Chico / El Nogal<br>Cita previa</p>
                    </div>
                </div>
                <div class="contact-item">
                    <div class="contact-item-icon">
                        <iconify-icon icon="lucide:phone"></iconify-icon>
                    </div>
                    <div>
                        <h4>WhatsApp</h4>
                        <p><a href="https://wa.me/573001234567" target="_blank">+57 300 123 4567</a><br>Respuesta en menos de 2 horas</p>
                    </div>
                </div>
                <div class="contact-item">
                    <div class="contact-item-icon">
                        <iconify-icon icon="lucide:mail"></iconify-icon>
                    </div>
                    <div>
                        <h4>Email</h4>
                        <p><a href="mailto:hola@afterwear.co">hola@afterwear.co</a></p>
                    </div>
                </div>

                <div>
                    <h4 style="font-size:13px;font-weight:500;color:var(--darker);margin-bottom:12px;">Síguenos</h4>
                    <div class="social-links">
                        <!-- AQUÍ ESTÁ EL BOTÓN DE INSTAGRAM EN CONTACTO (ARREGLADO) -->
                        <a href="https://www.instagram.com/aft_erwear/" target="_blank" class="social-link" title="Instagram">
                            <iconify-icon icon="mdi:instagram"></iconify-icon>
                        </a>
                        <a href="#" class="social-link" title="TikTok">
                            <iconify-icon icon="ic:baseline-tiktok"></iconify-icon>
                        </a>
                        <a href="#" class="social-link" title="Pinterest">
                            <iconify-icon icon="mdi:pinterest"></iconify-icon>
                        </a>
                    </div>
                </div>

                <div class="sustainability-quote">
                    <p>"Cada bolso que vendemos es un árbol que no se tala, un químico que no se vierte, un salario justo que se paga."</p>
                    <span>Manifiesto AFTERWEAR</span>
                </div>
            </div>
        </div>
    </section>

    <!-- ─── FOOTER ─── -->
    <footer>
        <div class="footer-top">
            <div class="footer-brand">
                <a href="#hero" class="nav-logo">AFTERWEAR</a>
                <p>La única curaduría de lujo sostenible con restauración artesanal en Colombia. Lujo real, precio inteligente.</p>
            </div>
            <div class="footer-col">
                <h5>Navegar</h5>
                <a href="#hero">Inicio</a>
                <a href="#about">Nosotros</a>
                <a href="#products">Colección</a>
                <a href="#contact">Contacto</a>
            </div>
            <div class="footer-col">
                <h5>Servicios</h5>
                <a href="#">Curaduría de Lujo</a>
                <a href="#">Restauración Artesanal</a>
                <a href="#">Consignación</a>
                <a href="#">Sala VIP</a>
            </div>
            <div class="footer-col">
                <h5>Legal</h5>
                <a href="#">Política de Privacidad</a>
                <a href="#">Términos y Condiciones</a>
                <a href="#">Certificado de Autenticidad</a>
            </div>
        </div>
        <div class="footer-bottom">
            <p>©️ 2025 AFTERWEAR. Todos los derechos reservados.</p>
            <p>Hecho con <iconify-icon icon="lucide:heart" style="color:var(--rose);vertical-align:middle;font-size:12px;"></iconify-icon> en Colombia</p>
        </div>
    </footer>

    <!-- ─── FLOATING INSTAGRAM BUTTON (NUEVO BOTÓN FLOTANTE) ─── -->
    <a href="https://www.instagram.com/aft_erwear/" target="_blank" class="floating-ig-btn" title="Síguenos en Instagram">
        <iconify-icon icon="mdi:instagram"></iconify-icon>
    </a>

    <!-- ─── WHATSAPP FLOAT ─── -->
    <a href="https://wa.me/573001234567?text=Hola%20AFTERWEAR%2C%20me%20interesa%20conocer%20más%20sobre%20sus%20piezas" target="_blank" class="whatsapp-float" title="Escríbenos por WhatsApp">
        <iconify-icon icon="mdi:whatsapp"></iconify-icon>
    </a>

    <!-- ─── TOAST ─── -->
    <div class="toast" id="toast">
        <iconify-icon icon="lucide:check-circle"></iconify-icon>
        <span id="toastMsg">Acción completada</span>
    </div>

    <!-- ─── HIDDEN FILE INPUT ─── -->
    <input type="file" id="imageUploader" accept="image/*" style="display:none;">

    <script>
        // ─── NAV SCROLL ───
        const navbar = document.getElementById('navbar');
        const sections = document.querySelectorAll('section[id]');
        const navLinks = document.querySelectorAll('.nav-links a');

        window.addEventListener('scroll', () => {
            // Navbar background
            if (window.scrollY > 80) {
                navbar.classList.add('scrolled');
            } else {
                navbar.classList.remove('scrolled');
            }

            // Active section
            let current = '';
            sections.forEach(section => {
                const top = section.offsetTop - 120;
                if (window.scrollY >= top) {
                    current = section.getAttribute('id');
                }
            });
            navLinks.forEach(link => {
                link.classList.remove('active');
                if (link.getAttribute('href') === '#' + current) {
                    link.classList.add('active');
                }
            });
        });

        // ─── MOBILE MENU ───
        const menuBtn = document.getElementById('menuBtn');
        const mobileMenu = document.getElementById('mobileMenu');
        const menuClose = document.getElementById('menuClose');
        const mobileLinks = document.querySelectorAll('.mobile-link');

        menuBtn.addEventListener('click', () => mobileMenu.classList.add('open'));
        menuClose.addEventListener('click', () => mobileMenu.classList.remove('open'));
        mobileLinks.forEach(link => {
            link.addEventListener('click', () => mobileMenu.classList.remove('open'));
        });

        // ─── SCROLL REVEAL ───
        const observerOptions = {
            threshold: 0.1,
            rootMargin: '0px 0px -40px 0px'
        };

        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('visible');
                }
            });
        }, observerOptions);

        document.querySelectorAll('.reveal').forEach(el => observer.observe(el));

        // ─── EDITABLE IMAGES ───
        let currentEditTarget = null;
        const imageUploader = document.getElementById('imageUploader');

        function editImage(imgId) {
            currentEditTarget = imgId;
            imageUploader.click();
        }

        imageUploader.addEventListener('change', function(e) {
            const file = e.target.files[0];
            if (!file || !currentEditTarget) return;

            const reader = new FileReader();
            reader.onload = function(ev) {
                const img = document.getElementById(currentEditTarget);
                if (img) {
                    img.src = ev.target.result;
                    showToast('Imagen actualizada correctamente');
                }
            };
            reader.readAsDataURL(file);

            // Reset input
            this.value = '';
            currentEditTarget = null;
        });

        // ─── TOAST ───
        function showToast(message) {
            const toast = document.getElementById('toast');
            const toastMsg = document.getElementById('toastMsg');
            toastMsg.textContent = message;
            toast.classList.add('show');
            setTimeout(() => toast.classList.remove('show'), 3000);
        }

        // ─── INQUIRE PRODUCT (WhatsApp) ───
        function inquireProduct(productName) {
            const message = encodeURIComponent(`Hola AFTERWEAR, me interesa la pieza: ${productName}. ¿Está disponible?`);
            window.open(`https://wa.me/573001234567?text=${message}`, '_blank');
        }

        // ─── CONTACT FORM ───
        function handleSubmit(e) {
            e.preventDefault();
            const name = document.getElementById('name').value;
            const email = document.getElementById('email').value;
            const interest = document.getElementById('interest').value;
            const message = document.getElementById('message').value;

            // Build WhatsApp message
            let waMessage = `Hola AFTERWEAR, soy ${name}.`;
            if (interest) waMessage += ` Me interesa: ${interest}.`;
            waMessage += ` ${message} — Mi email: ${email}`;

            const waUrl = `https://wa.me/573001234567?text=${encodeURIComponent(waMessage)}`;
            window.open(waUrl, '_blank');

            showToast('¡Mensaje enviado! Te redirigimos a WhatsApp');

            // Reset form
            e.target.reset();
        }

        // ─── SMOOTH SCROLL ───
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function(e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({ behavior: 'smooth', block: 'start' });
                }
            });
        });
    </script>
</body>
</html>
