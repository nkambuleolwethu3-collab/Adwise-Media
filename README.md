import { useState, useEffect, useRef } from "react";

/* ─── COLOUR PALETTE & TOKENS ───────────────────────────────────────────────
   --gold-bright : #D4AF37   (primary gold)
   --gold-soft   : #C9A84C   (warm gold)
   --gold-dim    : #8B6914   (muted gold)
   --white       : #F5F5F0   (warm off-white)
   --grey-light  : #A0A0A0
   --grey-mid    : #3A3A3A
   --black-rich  : #080808   (background)
   --black-card  : #101010
   --black-glass : rgba(255,255,255,0.04)
   Font: Cormorant Garamond (headings) + DM Sans (body)
─────────────────────────────────────────────────────────────────────────── */

const style = `
  @import url('https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;0,700;1,300;1,400&family=DM+Sans:opsz,wght@9..40,300;9..40,400;9..40,500&display=swap');

  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  :root {
    --gold: #D4AF37;
    --gold-soft: #C9A84C;
    --gold-dim: #8B6914;
    --gold-glow: rgba(212,175,55,0.15);
    --white: #F5F5F0;
    --grey: #808080;
    --grey-light: #BDBDBD;
    --black: #080808;
    --card: #0E0E0E;
    --border: rgba(212,175,55,0.18);
    --glass: rgba(255,255,255,0.03);
  }

  html { scroll-behavior: smooth; }

  body {
    background: var(--black);
    color: var(--white);
    font-family: 'DM Sans', sans-serif;
    font-weight: 300;
    overflow-x: hidden;
    line-height: 1.7;
  }

  /* Scrollbar */
  ::-webkit-scrollbar { width: 4px; }
  ::-webkit-scrollbar-track { background: var(--black); }
  ::-webkit-scrollbar-thumb { background: var(--gold-dim); border-radius: 2px; }

  /* ── NAV ── */
  .nav {
    position: fixed; top: 0; left: 0; right: 0; z-index: 100;
    padding: 22px 48px;
    display: flex; align-items: center; justify-content: space-between;
    transition: all 0.5s ease;
  }
  .nav.scrolled {
    background: rgba(8,8,8,0.88);
    backdrop-filter: blur(20px);
    border-bottom: 1px solid var(--border);
    padding: 16px 48px;
  }
  .nav-logo {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.5rem;
    font-weight: 600;
    letter-spacing: 0.12em;
    color: var(--white);
  }
  .nav-logo span { color: var(--gold); }
  .nav-links { display: flex; gap: 36px; list-style: none; }
  .nav-links a {
    font-size: 0.78rem;
    letter-spacing: 0.14em;
    text-transform: uppercase;
    color: var(--grey-light);
    text-decoration: none;
    transition: color 0.3s;
  }
  .nav-links a:hover { color: var(--gold); }
  .nav-cta {
    padding: 10px 24px;
    border: 1px solid var(--gold);
    border-radius: 2px;
    font-size: 0.75rem;
    letter-spacing: 0.14em;
    text-transform: uppercase;
    color: var(--gold);
    background: transparent;
    cursor: pointer;
    transition: all 0.3s;
    text-decoration: none;
  }
  .nav-cta:hover { background: var(--gold); color: var(--black); }

  /* Mobile nav */
  .hamburger { display: none; flex-direction: column; gap: 5px; cursor: pointer; }
  .hamburger span {
    display: block; width: 22px; height: 1px;
    background: var(--white); transition: all 0.3s;
  }

  /* ── HERO ── */
  .hero {
    min-height: 100vh;
    display: flex; align-items: center; justify-content: center;
    position: relative; overflow: hidden;
    padding: 120px 48px 80px;
  }
  .hero-bg {
    position: absolute; inset: 0;
    background:
      radial-gradient(ellipse 60% 50% at 50% 0%, rgba(212,175,55,0.10) 0%, transparent 65%),
      radial-gradient(ellipse 40% 40% at 80% 60%, rgba(212,175,55,0.06) 0%, transparent 60%),
      radial-gradient(ellipse 30% 30% at 20% 80%, rgba(212,175,55,0.04) 0%, transparent 60%),
      var(--black);
  }
  .hero-grid {
    position: absolute; inset: 0;
    background-image:
      linear-gradient(rgba(212,175,55,0.04) 1px, transparent 1px),
      linear-gradient(90deg, rgba(212,175,55,0.04) 1px, transparent 1px);
    background-size: 80px 80px;
    mask-image: radial-gradient(ellipse 80% 80% at 50% 50%, black 0%, transparent 75%);
  }
  .hero-orb {
    position: absolute;
    border-radius: 50%;
    filter: blur(80px);
    animation: float 8s ease-in-out infinite;
  }
  .hero-orb-1 {
    width: 400px; height: 400px;
    background: radial-gradient(circle, rgba(212,175,55,0.12) 0%, transparent 70%);
    top: -100px; right: -100px;
    animation-delay: 0s;
  }
  .hero-orb-2 {
    width: 300px; height: 300px;
    background: radial-gradient(circle, rgba(212,175,55,0.08) 0%, transparent 70%);
    bottom: 0px; left: -80px;
    animation-delay: -4s;
  }
  @keyframes float {
    0%, 100% { transform: translateY(0px) scale(1); }
    50% { transform: translateY(-30px) scale(1.05); }
  }
  .hero-inner {
    position: relative; z-index: 2;
    max-width: 900px; margin: 0 auto; text-align: center;
  }
  .hero-badge {
    display: inline-flex; align-items: center; gap: 8px;
    border: 1px solid var(--border);
    background: var(--glass);
    backdrop-filter: blur(10px);
    padding: 7px 18px;
    border-radius: 100px;
    font-size: 0.72rem;
    letter-spacing: 0.16em;
    text-transform: uppercase;
    color: var(--gold);
    margin-bottom: 36px;
  }
  .hero-badge-dot {
    width: 6px; height: 6px;
    border-radius: 50%;
    background: var(--gold);
    animation: pulse 2s ease-in-out infinite;
  }
  @keyframes pulse {
    0%, 100% { opacity: 1; transform: scale(1); }
    50% { opacity: 0.4; transform: scale(0.8); }
  }
  .hero h1 {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(3rem, 8vw, 6.5rem);
    font-weight: 300;
    line-height: 1.05;
    letter-spacing: -0.02em;
    margin-bottom: 28px;
    color: var(--white);
  }
  .hero h1 em {
    font-style: italic;
    color: var(--gold);
  }
  .hero-sub {
    font-size: clamp(1rem, 2vw, 1.2rem);
    font-weight: 300;
    color: var(--grey-light);
    max-width: 560px;
    margin: 0 auto 48px;
    line-height: 1.8;
  }
  .hero-btns {
    display: flex; gap: 16px; justify-content: center; flex-wrap: wrap;
  }
  .btn-primary {
    padding: 16px 36px;
    background: var(--gold);
    color: var(--black);
    font-size: 0.8rem;
    font-weight: 500;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    border: none; border-radius: 2px;
    cursor: pointer;
    transition: all 0.3s;
    text-decoration: none;
    display: inline-block;
  }
  .btn-primary:hover {
    background: #E8C84A;
    transform: translateY(-2px);
    box-shadow: 0 12px 40px rgba(212,175,55,0.3);
  }
  .btn-secondary {
    padding: 16px 36px;
    background: transparent;
    color: var(--white);
    font-size: 0.8rem;
    font-weight: 400;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    border: 1px solid rgba(255,255,255,0.2);
    border-radius: 2px;
    cursor: pointer;
    transition: all 0.3s;
    text-decoration: none;
    display: inline-block;
  }
  .btn-secondary:hover {
    border-color: var(--gold);
    color: var(--gold);
    transform: translateY(-2px);
  }
  .hero-scroll {
    margin-top: 72px;
    display: flex; flex-direction: column; align-items: center; gap: 8px;
    font-size: 0.68rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--grey);
  }
  .hero-scroll-line {
    width: 1px; height: 48px;
    background: linear-gradient(to bottom, var(--gold), transparent);
    animation: scrollLine 2s ease-in-out infinite;
  }
  @keyframes scrollLine {
    0% { transform: scaleY(0); transform-origin: top; opacity: 1; }
    50% { transform: scaleY(1); transform-origin: top; opacity: 1; }
    100% { transform: scaleY(1); transform-origin: bottom; opacity: 0; }
  }

  /* ── SECTION COMMONS ── */
  section { padding: 120px 48px; }
  .section-label {
    display: inline-block;
    font-size: 0.7rem;
    letter-spacing: 0.22em;
    text-transform: uppercase;
    color: var(--gold);
    margin-bottom: 16px;
  }
  .section-title {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(2.4rem, 5vw, 4rem);
    font-weight: 300;
    line-height: 1.1;
    letter-spacing: -0.01em;
  }
  .section-title em { font-style: italic; color: var(--gold); }
  .section-sub {
    font-size: 1rem;
    color: var(--grey-light);
    max-width: 540px;
    margin-top: 16px;
    line-height: 1.8;
  }
  .gold-line {
    width: 48px; height: 1px;
    background: var(--gold);
    margin: 28px 0;
  }
  .max-w { max-width: 1200px; margin: 0 auto; }

  /* ── TRUST STRIP ── */
  .trust {
    padding: 60px 48px;
    border-top: 1px solid var(--border);
    border-bottom: 1px solid var(--border);
    background: rgba(212,175,55,0.02);
  }
  .trust-inner {
    max-width: 1200px; margin: 0 auto;
    display: flex; align-items: center; justify-content: center;
    gap: 0; flex-wrap: wrap;
  }
  .trust-item {
    flex: 1 1 200px;
    text-align: center;
    padding: 24px 32px;
    border-right: 1px solid var(--border);
    position: relative;
  }
  .trust-item:last-child { border-right: none; }
  .trust-icon {
    font-size: 1.6rem;
    margin-bottom: 12px;
    display: block;
  }
  .trust-title {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.1rem;
    font-weight: 600;
    color: var(--white);
    margin-bottom: 6px;
  }
  .trust-desc {
    font-size: 0.78rem;
    color: var(--grey);
    letter-spacing: 0.04em;
  }

  /* ── SERVICES ── */
  .services-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 1px;
    background: var(--border);
    border: 1px solid var(--border);
    margin-top: 64px;
  }
  .service-card {
    background: var(--card);
    padding: 48px 40px;
    position: relative;
    overflow: hidden;
    cursor: default;
    transition: background 0.4s;
  }
  .service-card::before {
    content: '';
    position: absolute; inset: 0;
    background: linear-gradient(135deg, rgba(212,175,55,0.06) 0%, transparent 60%);
    opacity: 0;
    transition: opacity 0.4s;
  }
  .service-card:hover { background: #121212; }
  .service-card:hover::before { opacity: 1; }
  .service-card:hover .service-num { color: var(--gold); }
  .service-card:hover .service-arrow { transform: translateX(6px); opacity: 1; }
  .service-num {
    font-family: 'Cormorant Garamond', serif;
    font-size: 0.9rem;
    color: var(--gold-dim);
    letter-spacing: 0.1em;
    margin-bottom: 20px;
    transition: color 0.3s;
  }
  .service-icon-wrap {
    width: 48px; height: 48px;
    border: 1px solid var(--border);
    border-radius: 8px;
    display: flex; align-items: center; justify-content: center;
    font-size: 1.3rem;
    margin-bottom: 24px;
    transition: border-color 0.3s, background 0.3s;
  }
  .service-card:hover .service-icon-wrap {
    border-color: var(--gold);
    background: var(--gold-glow);
  }
  .service-name {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.4rem;
    font-weight: 600;
    color: var(--white);
    margin-bottom: 12px;
  }
  .service-desc {
    font-size: 0.85rem;
    color: var(--grey);
    line-height: 1.8;
    margin-bottom: 24px;
  }
  .service-outcomes {
    list-style: none;
    display: flex; flex-direction: column; gap: 8px;
    margin-bottom: 28px;
  }
  .service-outcomes li {
    font-size: 0.78rem;
    color: var(--grey-light);
    display: flex; align-items: center; gap: 10px;
  }
  .service-outcomes li::before {
    content: '';
    width: 16px; height: 1px;
    background: var(--gold);
    flex-shrink: 0;
  }
  .service-arrow {
    font-size: 1rem;
    color: var(--gold);
    opacity: 0;
    transition: all 0.3s;
    display: inline-block;
  }

  /* ── WHY US ── */
  .why-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 80px;
    align-items: center;
    margin-top: 0;
  }
  .why-left { }
  .why-points {
    display: flex; flex-direction: column; gap: 32px;
    margin-top: 48px;
  }
  .why-point {
    display: flex; gap: 20px; align-items: flex-start;
  }
  .why-point-num {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.8rem;
    font-weight: 300;
    color: var(--gold);
    line-height: 1;
    min-width: 36px;
    padding-top: 4px;
  }
  .why-point-title {
    font-size: 1rem;
    font-weight: 500;
    color: var(--white);
    margin-bottom: 6px;
  }
  .why-point-desc {
    font-size: 0.84rem;
    color: var(--grey);
    line-height: 1.8;
  }
  .why-visual {
    position: relative;
    aspect-ratio: 4/5;
    border: 1px solid var(--border);
    border-radius: 4px;
    overflow: hidden;
    background: var(--card);
  }
  .why-visual-img {
    width: 100%; height: 100%;
    object-fit: cover;
    opacity: 0.6;
    filter: grayscale(30%);
  }
  .why-visual-overlay {
    position: absolute; inset: 0;
    background:
      linear-gradient(to top, rgba(8,8,8,0.8) 0%, transparent 50%),
      linear-gradient(135deg, rgba(212,175,55,0.06) 0%, transparent 60%);
  }
  .why-visual-stat {
    position: absolute; bottom: 32px; left: 32px; right: 32px;
    border: 1px solid var(--border);
    background: rgba(8,8,8,0.7);
    backdrop-filter: blur(12px);
    padding: 20px 24px;
    border-radius: 4px;
  }
  .why-stat-val {
    font-family: 'Cormorant Garamond', serif;
    font-size: 2.4rem;
    font-weight: 300;
    color: var(--gold);
    line-height: 1;
    margin-bottom: 4px;
  }
  .why-stat-label { font-size: 0.75rem; color: var(--grey-light); letter-spacing: 0.1em; }

  /* ── RESULTS ── */
  .results { background: #050505; }
  .results-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 24px;
    margin-top: 64px;
  }
  .result-card {
    border: 1px solid var(--border);
    border-radius: 4px;
    padding: 40px 36px;
    background: var(--card);
    position: relative;
    overflow: hidden;
    transition: transform 0.3s, box-shadow 0.3s;
  }
  .result-card:hover {
    transform: translateY(-4px);
    box-shadow: 0 24px 60px rgba(212,175,55,0.08);
  }
  .result-card::after {
    content: '';
    position: absolute; top: 0; left: 0; right: 0;
    height: 1px;
    background: linear-gradient(90deg, transparent, var(--gold), transparent);
    opacity: 0;
    transition: opacity 0.3s;
  }
  .result-card:hover::after { opacity: 1; }
  .result-tag {
    display: inline-block;
    font-size: 0.68rem;
    letter-spacing: 0.16em;
    text-transform: uppercase;
    color: var(--gold);
    border: 1px solid var(--border);
    padding: 4px 12px;
    border-radius: 100px;
    margin-bottom: 24px;
  }
  .result-brand {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.3rem;
    font-weight: 600;
    color: var(--white);
    margin-bottom: 8px;
  }
  .result-type {
    font-size: 0.78rem;
    color: var(--grey);
    margin-bottom: 28px;
    letter-spacing: 0.06em;
  }
  .result-metrics {
    display: flex; flex-direction: column; gap: 16px;
    margin-bottom: 28px;
  }
  .result-metric {
    display: flex; justify-content: space-between; align-items: center;
    padding-bottom: 16px;
    border-bottom: 1px solid rgba(255,255,255,0.05);
  }
  .result-metric:last-child { border-bottom: none; padding-bottom: 0; }
  .result-metric-label { font-size: 0.78rem; color: var(--grey); }
  .result-metric-val {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.3rem;
    font-weight: 600;
    color: var(--gold);
  }
  .result-quote {
    font-size: 0.82rem;
    color: var(--grey-light);
    line-height: 1.7;
    font-style: italic;
    border-left: 2px solid var(--gold);
    padding-left: 16px;
  }

  /* ── ABOUT ── */
  .about-inner {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 80px;
    align-items: center;
  }
  .about-img-wrap {
    position: relative;
    aspect-ratio: 3/4;
    border: 1px solid var(--border);
    border-radius: 4px;
    overflow: hidden;
    background: var(--card);
  }
  .about-img {
    width: 100%; height: 100%;
    object-fit: cover;
    opacity: 0.55;
    filter: grayscale(20%);
  }
  .about-img-overlay {
    position: absolute; inset: 0;
    background:
      linear-gradient(to top, rgba(8,8,8,0.6) 0%, transparent 50%),
      linear-gradient(135deg, rgba(212,175,55,0.08) 0%, transparent 50%);
  }
  .about-badge {
    position: absolute; bottom: 32px; left: 32px;
    border: 1px solid var(--border);
    background: rgba(8,8,8,0.75);
    backdrop-filter: blur(12px);
    padding: 16px 20px;
    border-radius: 4px;
    display: flex; gap: 12px; align-items: center;
  }
  .about-badge-icon { font-size: 1.4rem; }
  .about-badge-text { font-size: 0.78rem; color: var(--grey-light); }
  .about-badge-text strong { color: var(--white); display: block; font-size: 0.9rem; }
  .about-right { }
  .about-body {
    font-size: 1.05rem;
    color: var(--grey-light);
    line-height: 1.9;
    margin-top: 24px;
  }
  .about-body p + p { margin-top: 20px; }
  .about-stats {
    display: flex; gap: 40px; margin-top: 48px;
    padding-top: 40px;
    border-top: 1px solid var(--border);
  }
  .about-stat-val {
    font-family: 'Cormorant Garamond', serif;
    font-size: 2.4rem;
    font-weight: 300;
    color: var(--gold);
    line-height: 1;
    margin-bottom: 4px;
  }
  .about-stat-label { font-size: 0.75rem; color: var(--grey); letter-spacing: 0.08em; }

  /* ── TESTIMONIALS ── */
  .testimonials { background: #050505; }
  .testi-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 24px;
    margin-top: 64px;
  }
  .testi-card {
    border: 1px solid var(--border);
    border-radius: 4px;
    padding: 40px 36px;
    background: var(--card);
    transition: transform 0.3s;
  }
  .testi-card:hover { transform: translateY(-3px); }
  .testi-stars {
    display: flex; gap: 4px; margin-bottom: 20px;
  }
  .testi-star { color: var(--gold); font-size: 0.85rem; }
  .testi-text {
    font-size: 0.9rem;
    color: var(--grey-light);
    line-height: 1.8;
    font-style: italic;
    margin-bottom: 28px;
  }
  .testi-divider {
    width: 32px; height: 1px;
    background: var(--gold);
    margin-bottom: 20px;
  }
  .testi-author { display: flex; align-items: center; gap: 14px; }
  .testi-avatar {
    width: 42px; height: 42px;
    border-radius: 50%;
    background: linear-gradient(135deg, var(--gold-dim), var(--gold));
    display: flex; align-items: center; justify-content: center;
    font-size: 1rem;
    font-weight: 600;
    color: var(--black);
    font-family: 'Cormorant Garamond', serif;
  }
  .testi-name {
    font-size: 0.88rem;
    font-weight: 500;
    color: var(--white);
    margin-bottom: 2px;
  }
  .testi-role { font-size: 0.75rem; color: var(--grey); }

  /* ── FINAL CTA ── */
  .final-cta {
    text-align: center;
    background:
      radial-gradient(ellipse 70% 60% at 50% 50%, rgba(212,175,55,0.08) 0%, transparent 70%),
      var(--black);
    border-top: 1px solid var(--border);
    border-bottom: 1px solid var(--border);
  }
  .final-cta h2 {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(2.8rem, 6vw, 5.5rem);
    font-weight: 300;
    line-height: 1.1;
    margin-bottom: 20px;
  }
  .final-cta h2 em { font-style: italic; color: var(--gold); }
  .final-cta p {
    font-size: 1rem;
    color: var(--grey-light);
    max-width: 480px;
    margin: 0 auto 48px;
    line-height: 1.8;
  }
  .final-note {
    margin-top: 20px;
    font-size: 0.75rem;
    color: var(--grey);
    letter-spacing: 0.08em;
  }

  /* ── FOOTER ── */
  footer {
    padding: 80px 48px 40px;
    border-top: 1px solid var(--border);
  }
  .footer-top {
    max-width: 1200px; margin: 0 auto;
    display: grid;
    grid-template-columns: 2fr 1fr 1fr 1fr;
    gap: 60px;
    padding-bottom: 60px;
    border-bottom: 1px solid var(--border);
  }
  .footer-brand p {
    font-size: 0.82rem;
    color: var(--grey);
    line-height: 1.8;
    margin-top: 16px;
    max-width: 280px;
  }
  .footer-col-title {
    font-size: 0.7rem;
    letter-spacing: 0.18em;
    text-transform: uppercase;
    color: var(--gold);
    margin-bottom: 20px;
  }
  .footer-links { list-style: none; display: flex; flex-direction: column; gap: 10px; }
  .footer-links a {
    font-size: 0.82rem;
    color: var(--grey);
    text-decoration: none;
    transition: color 0.3s;
  }
  .footer-links a:hover { color: var(--white); }
  .footer-bottom {
    max-width: 1200px; margin: 0 auto;
    padding-top: 32px;
    display: flex; justify-content: space-between; align-items: center;
    flex-wrap: wrap; gap: 16px;
  }
  .footer-bottom p { font-size: 0.75rem; color: var(--grey); }
  .footer-socials { display: flex; gap: 16px; }
  .footer-social {
    width: 36px; height: 36px;
    border: 1px solid var(--border);
    border-radius: 4px;
    display: flex; align-items: center; justify-content: center;
    font-size: 0.85rem;
    color: var(--grey);
    text-decoration: none;
    transition: all 0.3s;
  }
  .footer-social:hover {
    border-color: var(--gold);
    color: var(--gold);
    background: var(--gold-glow);
  }

  /* ── FADE-IN ANIMATIONS ── */
  .fade-up {
    opacity: 0;
    transform: translateY(32px);
    transition: opacity 0.7s ease, transform 0.7s ease;
  }
  .fade-up.visible {
    opacity: 1;
    transform: translateY(0);
  }
  .fade-up-delay-1 { transition-delay: 0.1s; }
  .fade-up-delay-2 { transition-delay: 0.2s; }
  .fade-up-delay-3 { transition-delay: 0.3s; }
  .fade-up-delay-4 { transition-delay: 0.4s; }
  .fade-up-delay-5 { transition-delay: 0.5s; }

  /* ── RESPONSIVE ── */
  @media (max-width: 1024px) {
    .services-grid { grid-template-columns: repeat(2, 1fr); }
    .results-grid { grid-template-columns: repeat(2, 1fr); }
    .testi-grid { grid-template-columns: repeat(2, 1fr); }
    .why-grid { grid-template-columns: 1fr; gap: 48px; }
    .why-visual { aspect-ratio: 16/9; }
    .about-inner { grid-template-columns: 1fr; }
    .about-img-wrap { aspect-ratio: 16/9; }
    .footer-top { grid-template-columns: 1fr 1fr; }
  }
  @media (max-width: 768px) {
    section { padding: 80px 24px; }
    .nav { padding: 20px 24px; }
    .nav.scrolled { padding: 14px 24px; }
    .nav-links, .nav-cta { display: none; }
    .hamburger { display: flex; }
    .hero { padding: 100px 24px 60px; }
    .services-grid { grid-template-columns: 1fr; }
    .results-grid { grid-template-columns: 1fr; }
    .testi-grid { grid-template-columns: 1fr; }
    .trust-item { border-right: none; border-bottom: 1px solid var(--border); }
    .trust-item:last-child { border-bottom: none; }
    .about-stats { gap: 24px; }
    .footer-top { grid-template-columns: 1fr; gap: 32px; }
    .footer { padding: 60px 24px 32px; }
    footer { padding: 60px 24px 32px; }
    .trust { padding: 40px 24px; }
  }
`;

const SERVICES = [
  {
    num: "01",
    icon: "📱",
    name: "Social Media Management",
    desc: "Full-service social management powered by AI scheduling, strategy, and creative systems — so your brand stays consistent and visible without you lifting a finger.",
    outcomes: ["Daily content scheduling", "Community management", "Monthly analytics reports", "Platform-specific strategy"]
  },
  {
    num: "02",
    icon: "🎯",
    name: "Paid Advertising",
    desc: "Data-driven Meta, TikTok, and Google ad campaigns engineered for ROI. We test relentlessly and scale what works — no wasted budget.",
    outcomes: ["Campaign architecture", "A/B creative testing", "ROAS optimisation", "Retargeting systems"]
  },
  {
    num: "03",
    icon: "🎬",
    name: "Short-Form Video Editing",
    desc: "High-retention Reels, TikToks, and YouTube Shorts crafted by expert editors. Hooks that stop the scroll. Stories that convert.",
    outcomes: ["4–8 videos per month", "Captions & motion graphics", "Platform-native formats", "Trend-aware production"]
  },
  {
    num: "04",
    icon: "✦",
    name: "Content Strategy",
    desc: "AI-assisted content calendars and brand narratives that position you as an authority and keep your audience engaged every single week.",
    outcomes: ["Monthly content calendar", "Brand voice development", "SEO-aligned strategy", "Performance tracking"]
  },
  {
    num: "05",
    icon: "◈",
    name: "Branding & Identity",
    desc: "From logo and visual identity to tone-of-voice and brand guidelines — we build brands that command premium positioning in any market.",
    outcomes: ["Logo & visual system", "Brand guidelines", "Competitor positioning", "Market differentiation"]
  },
  {
    num: "06",
    icon: "⚡",
    name: "AI Automation Systems",
    desc: "Custom workflows, CRMs, and automation stacks built to save your team hundreds of hours — so you can focus on the work only you can do.",
    outcomes: ["Lead capture automation", "AI content pipelines", "CRM integrations", "Reporting dashboards"]
  }
];

const RESULTS = [
  {
    tag: "E-Commerce",
    brand: "Kova Skincare",
    type: "Meta Ads + Content Strategy",
    metrics: [
      { label: "ROAS", val: "6.4×" },
      { label: "Revenue Growth", val: "+284%" },
      { label: "Cost Per Purchase", val: "−61%" }
    ],
    quote: "Adwise completely transformed our paid ads. We scaled from R40k/month to over R200k in 90 days."
  },
  {
    tag: "B2B Services",
    brand: "Apex Advisory",
    type: "LinkedIn + Content Engine",
    metrics: [
      { label: "Inbound Leads", val: "+430%" },
      { label: "Engagement Rate", val: "12.4%" },
      { label: "Qualified Calls Booked", val: "47/mo" }
    ],
    quote: "Within 60 days we had more qualified pipeline than we'd generated in the previous year."
  },
  {
    tag: "Lifestyle Brand",
    brand: "Melo Athletics",
    type: "TikTok + UGC + Paid",
    metrics: [
      { label: "TikTok Followers", val: "+82k" },
      { label: "Organic Reach", val: "3.2M" },
      { label: "Sales Attributed", val: "R1.8M" }
    ],
    quote: "We went viral twice in one month. The short-form strategy Adwise built us is our top acquisition channel."
  }
];

const TESTIMONIALS = [
  {
    text: "Working with Adwise Media was a turning point. Their AI-powered content system kept us posting at scale without losing quality. The ROI speaks for itself — we tripled our online revenue in under 6 months.",
    name: "Sarah Botha",
    role: "Founder, Lumière Beauty",
    initial: "SB"
  },
  {
    text: "I've worked with three agencies before. None of them moved as fast, communicated as clearly, or delivered like Adwise. The team is sharp, proactive, and genuinely invested in growth.",
    name: "Michael Osei",
    role: "CEO, Zenith Capital Group",
    initial: "MO"
  },
  {
    text: "Our social media went from an afterthought to our best sales channel. The short-form video strategy alone paid for the retainer five times over in the first quarter.",
    name: "Liana van der Merwe",
    role: "Co-Founder, The Raw Co.",
    initial: "LV"
  },
  {
    text: "Adwise built us an automation system that saves our team over 20 hours a week. The reporting is clear, the strategy is sharp, and results keep improving month over month.",
    name: "James Nkosi",
    role: "CMO, Stride Logistics",
    initial: "JN"
  },
  {
    text: "We came to Adwise for social media and left with a completely new brand identity, an ad machine, and a content system that actually works. Genuinely one of the best investments we've made.",
    name: "Amara Dlamini",
    role: "Founder, Noora Collective",
    initial: "AD"
  },
  {
    text: "The team is unlike any agency I've encountered. They think like business owners, not order-takers. Our paid social ROAS went from 1.8× to 5.9× in under two months.",
    name: "Ryan Muller",
    role: "Director, Hype Digital",
    initial: "RM"
  }
];

export default function AdwiseMedia() {
  const [scrolled, setScrolled] = useState(false);

  useEffect(() => {
    const handleScroll = () => setScrolled(window.scrollY > 50);
    window.addEventListener("scroll", handleScroll);

    // Intersection observer for fade-up animations
    const observer = new IntersectionObserver(
      (entries) => {
        entries.forEach((entry) => {
          if (entry.isIntersecting) entry.target.classList.add("visible");
        });
      },
      { threshold: 0.12 }
    );
    document.querySelectorAll(".fade-up").forEach((el) => observer.observe(el));

    return () => {
      window.removeEventListener("scroll", handleScroll);
      observer.disconnect();
    };
  }, []);

  return (
    <>
      <style>{style}</style>

      {/* ── META (comment for SEO reference) ──
          Title: Adwise Media | AI-Powered Social Media Marketing Agency in Cape Town
          Description: Adwise Media is a premium AI-powered SMMA helping brands scale with paid ads,
          content creation, short-form video, and automation systems. Based in Cape Town, South Africa.
      */}

      {/* ── NAVIGATION ── */}
      <nav className={`nav ${scrolled ? "scrolled" : ""}`}>
        <div className="nav-logo">ADWISE <span>MEDIA</span></div>
        <ul className="nav-links">
          {["Services", "Results", "About", "Contact"].map(link => (
            <li key={link}>
              <a href={`#${link.toLowerCase()}`}>{link}</a>
            </li>
          ))}
        </ul>
        <a href="#contact" className="nav-cta">Book A Call</a>
        <div className="hamburger">
          <span /><span /><span />
        </div>
      </nav>

      {/* ── HERO ── */}
      <section className="hero" id="home">
        <div className="hero-bg" />
        <div className="hero-grid" />
        <div className="hero-orb hero-orb-1" />
        <div className="hero-orb hero-orb-2" />
        <div className="hero-inner">
          <div className="hero-badge">
            <span className="hero-badge-dot" />
            AI-Powered Marketing Agency · Cape Town
          </div>
          <h1>
            AI-Powered Growth<br />
            For <em>Modern Brands</em>
          </h1>
          <p className="hero-sub">
            We help ambitious businesses scale with premium content, paid advertising,
            intelligent automation, and social media systems built for the digital age.
          </p>
          <div className="hero-btns">
            <a href="#contact" className="btn-primary">Book A Strategy Call</a>
            <a href="#results" className="btn-secondary">View Our Work</a>
          </div>
          <div className="hero-scroll">
            <div className="hero-scroll-line" />
            Scroll
          </div>
        </div>
      </section>

      {/* ── TRUST STRIP ── */}
      <div className="trust">
        <div className="trust-inner">
          {[
            { icon: "⚡", title: "AI-Powered Workflows", desc: "Built for speed & scale" },
            { icon: "⏱", title: "Fast Turnaround", desc: "Agile, no agency lag" },
            { icon: "📊", title: "Data-Driven Strategy", desc: "Every decision is tracked" },
            { icon: "🎨", title: "Creative Excellence", desc: "Premium quality, always" },
            { icon: "🌍", title: "Global Contractor Network", desc: "Elite specialists on demand" },
          ].map((item, i) => (
            <div className={`trust-item fade-up fade-up-delay-${i + 1}`} key={item.title}>
              <span className="trust-icon">{item.icon}</span>
              <div className="trust-title">{item.title}</div>
              <div className="trust-desc">{item.desc}</div>
            </div>
          ))}
        </div>
      </div>

      {/* ── SERVICES ── */}
      <section id="services" style={{ background: "#060606" }}>
        <div className="max-w">
          <div className="fade-up">
            <span className="section-label">What We Do</span>
            <h2 className="section-title">
              Services Built for<br /><em>Measurable Results</em>
            </h2>
            <div className="gold-line" />
            <p className="section-sub">
              Every service is designed as a system — not a one-off task.
              We architect growth engines that compound over time.
            </p>
          </div>
          <div className="services-grid">
            {SERVICES.map((s, i) => (
              <div className={`service-card fade-up fade-up-delay-${(i % 3) + 1}`} key={s.num}>
                <div className="service-num">{s.num}</div>
                <div className="service-icon-wrap">{s.icon}</div>
                <div className="service-name">{s.name}</div>
                <p className="service-desc">{s.desc}</p>
                <ul className="service-outcomes">
                  {s.outcomes.map(o => <li key={o}>{o}</li>)}
                </ul>
                <span className="service-arrow">→</span>
              </div>
            ))}
          </div>
        </div>
      </section>

      {/* ── WHY CHOOSE US ── */}
      <section id="why" style={{ background: "#080808" }}>
        <div className="max-w">
          <div className="why-grid">
            <div className="why-left">
              <div className="fade-up">
                <span className="section-label">Why Adwise Media</span>
                <h2 className="section-title">
                  A Different Kind<br />of <em>Agency</em>
                </h2>
                <div className="gold-line" />
                <p className="section-sub">
                  We didn't build a traditional agency. We built a growth system —
                  faster, smarter, and more efficient than anything that came before.
                </p>
              </div>
              <div className="why-points">
                {[
                  { n: "01", title: "Faster Because of AI", desc: "Our AI-assisted workflows mean you get content, copy, and creative faster than any traditional agency. Strategy meets automation." },
                  { n: "02", title: "Infinitely Scalable", desc: "Built on a contractor network and automation stack — we scale your output without scaling your costs. Add capacity when you need it." },
                  { n: "03", title: "Cost-Efficient by Design", desc: "No bloated retainers. No account managers who don't produce. Just lean, high-output teams delivering measurable ROI." },
                  { n: "04", title: "Creative Meets Analytical", desc: "We're equally at home building a brand identity and reading attribution data. Left brain and right brain, working together." },
                ].map((p, i) => (
                  <div className={`why-point fade-up fade-up-delay-${i + 1}`} key={p.n}>
                    <div className="why-point-num">{p.n}</div>
                    <div>
                      <div className="why-point-title">{p.title}</div>
                      <div className="why-point-desc">{p.desc}</div>
                    </div>
                  </div>
                ))}
              </div>
            </div>
            <div className="why-visual fade-up fade-up-delay-2">
              <img
                className="why-visual-img"
                src="https://images.unsplash.com/photo-1551434678-e076c223a692?w=600&q=80"
                alt="Modern workspace"
              />
              <div className="why-visual-overlay" />
              <div className="why-visual-stat">
                <div className="why-stat-val">3.8×</div>
                <div className="why-stat-label">Average client ROAS improvement in 90 days</div>
              </div>
            </div>
          </div>
        </div>
      </section>

      {/* ── RESULTS ── */}
      <section id="results" className="results">
        <div className="max-w">
          <div className="fade-up" style={{ textAlign: "center", maxWidth: 600, margin: "0 auto 0" }}>
            <span className="section-label">Case Studies</span>
            <h2 className="section-title">
              Results That <em>Speak</em>
            </h2>
            <div className="gold-line" style={{ margin: "28px auto" }} />
            <p className="section-sub" style={{ margin: "0 auto" }}>
              Real outcomes for real businesses. Every number is earned — no vanity metrics,
              no misleading attribution.
            </p>
          </div>
          <div className="results-grid">
            {RESULTS.map((r, i) => (
              <div className={`result-card fade-up fade-up-delay-${i + 1}`} key={r.brand}>
                <div className="result-tag">{r.tag}</div>
                <div className="result-brand">{r.brand}</div>
                <div className="result-type">{r.type}</div>
                <div className="result-metrics">
                  {r.metrics.map(m => (
                    <div className="result-metric" key={m.label}>
                      <span className="result-metric-label">{m.label}</span>
                      <span className="result-metric-val">{m.val}</span>
                    </div>
                  ))}
                </div>
                <p className="result-quote">"{r.quote}"</p>
              </div>
            ))}
          </div>
        </div>
      </section>

      {/* ── ABOUT ── */}
      <section id="about">
        <div className="max-w">
          <div className="about-inner">
            <div className="about-img-wrap fade-up">
              <img
                className="about-img"
                src="https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?w=600&q=80"
                alt="Founder"
              />
              <div className="about-img-overlay" />
              <div className="about-badge">
                <span className="about-badge-icon">📍</span>
                <div className="about-badge-text">
                  <strong>Cape Town, South Africa</strong>
                  Building the next generation of marketing
                </div>
              </div>
            </div>
            <div className="about-right fade-up fade-up-delay-2">
              <span className="section-label">Our Story</span>
              <h2 className="section-title">
                Built By Someone<br />Who <em>Thinks Differently</em>
              </h2>
              <div className="gold-line" />
              <div className="about-body">
                <p>
                  Adwise Media was born from a simple frustration: brands were paying too much,
                  waiting too long, and getting too little from their marketing agencies.
                  There had to be a better way.
                </p>
                <p>
                  From Cape Town, a city that punches above its weight in creativity and ambition,
                  our founder built Adwise with one goal in mind — to create the kind of agency
                  that he wished existed. One that moves fast, thinks strategically,
                  and uses every tool available to drive real results.
                </p>
                <p>
                  By combining AI systems, automation, a vetted global network of creative specialists,
                  and deep analytical thinking, Adwise delivers work that most agencies couldn't
                  produce with twice the team and three times the budget.
                </p>
                <p>
                  This isn't just a business. It's a movement — to modernise marketing for the next
                  decade and give brands the unfair advantage they deserve.
                </p>
              </div>
              <div className="about-stats">
                <div>
                  <div className="about-stat-val">50+</div>
                  <div className="about-stat-label">Brands Served</div>
                </div>
                <div>
                  <div className="about-stat-val">R12M+</div>
                  <div className="about-stat-label">Ad Spend Managed</div>
                </div>
                <div>
                  <div className="about-stat-val">4.7×</div>
                  <div className="about-stat-label">Avg ROAS</div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      {/* ── TESTIMONIALS ── */}
      <section id="testimonials" className="testimonials">
        <div className="max-w">
          <div className="fade-up" style={{ textAlign: "center", maxWidth: 600, margin: "0 auto 64px" }}>
            <span className="section-label">Client Stories</span>
            <h2 className="section-title">
              What Our <em>Clients Say</em>
            </h2>
            <div className="gold-line" style={{ margin: "28px auto" }} />
          </div>
          <div className="testi-grid">
            {TESTIMONIALS.map((t, i) => (
              <div className={`testi-card fade-up fade-up-delay-${(i % 3) + 1}`} key={t.name}>
                <div className="testi-stars">
                  {[...Array(5)].map((_, j) => (
                    <span key={j} className="testi-star">★</span>
                  ))}
                </div>
                <p className="testi-text">"{t.text}"</p>
                <div className="testi-divider" />
                <div className="testi-author">
                  <div className="testi-avatar">{t.initial}</div>
                  <div>
                    <div className="testi-name">{t.name}</div>
                    <div className="testi-role">{t.role}</div>
                  </div>
                </div>
              </div>
            ))}
          </div>
        </div>
      </section>

      {/* ── FINAL CTA ── */}
      <section id="contact" className="final-cta">
        <div className="max-w" style={{ textAlign: "center" }}>
          <div className="fade-up">
            <span className="section-label">Start Growing</span>
            <h2 style={{
              fontFamily: "'Cormorant Garamond', serif",
              fontSize: "clamp(2.8rem, 6vw, 5.5rem)",
              fontWeight: 300, lineHeight: 1.1, marginBottom: 20
            }}>
              Ready To Scale<br /><em style={{ fontStyle: "italic", color: "var(--gold)" }}>Your Brand?</em>
            </h2>
            <div className="gold-line" style={{ margin: "28px auto" }} />
            <p style={{ fontSize: "1rem", color: "var(--grey-light)", maxWidth: 480, margin: "0 auto 48px", lineHeight: 1.8 }}>
              Book a free 30-minute strategy call. We'll audit your current marketing,
              identify your biggest growth levers, and map out exactly what we'd do to scale your brand.
            </p>
            <a
              href="mailto:hello@adwisemedia.co.za?subject=Strategy Call Request"
              className="btn-primary"
              style={{ fontSize: "0.85rem", padding: "18px 48px" }}
            >
              Book Your Free Strategy Call
            </a>
            <p className="final-note">No commitment. No sales pressure. Just strategy.</p>
          </div>
        </div>
      </section>

      {/* ── FOOTER ── */}
      <footer>
        <div className="footer-top">
          <div className="footer-brand">
            <div className="nav-logo">ADWISE <span style={{ color: "var(--gold)" }}>MEDIA</span></div>
            <p>AI-powered social media marketing for modern brands. Based in Cape Town, South Africa — working with clients globally.</p>
          </div>
          <div>
            <div className="footer-col-title">Services</div>
            <ul className="footer-links">
              {["Social Media Management", "Paid Advertising", "Short-Form Video", "Content Strategy", "Branding", "AI Automation"].map(s => (
                <li key={s}><a href="#services">{s}</a></li>
              ))}
            </ul>
          </div>
          <div>
            <div className="footer-col-title">Company</div>
            <ul className="footer-links">
              {["About Us", "Results", "Testimonials", "Blog", "Careers", "Contact"].map(s => (
                <li key={s}><a href="#">{s}</a></li>
              ))}
            </ul>
          </div>
          <div>
            <div className="footer-col-title">Contact</div>
            <ul className="footer-links">
              <li><a href="mailto:hello@adwisemedia.co.za">hello@adwisemedia.co.za</a></li>
              <li><a href="#">Cape Town, South Africa</a></li>
              <li><a href="#">Book A Call</a></li>
            </ul>
          </div>
        </div>
        <div className="footer-bottom">
          <p>© 2025 Adwise Media. All rights reserved. Cape Town, South Africa.</p>
          <div className="footer-socials">
            {["𝕏", "in", "IG", "TT"].map(s => (
              <a key={s} href="#" className="footer-social">{s}</a>
            ))}
          </div>
        </div>
      </footer>
    </>
  );
}
