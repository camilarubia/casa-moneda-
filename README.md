<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MonedaViva · Casa Moneda de Chile</title>
<style>
/* ── RESET & BASE ── */
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

:root {
  --gold: #B8860B;
  --gold-lt: #D4A017;
  --gold-pale: #FAF3E0;
  --dark: #1A1A18;
  --dark2: #2C2C2A;
  --dark3: #3A3A38;
  --text: #1A1A18;
  --text2: #5F5E5A;
  --text3: #888780;
  --bg: #F8F7F4;
  --bg2: #F0EEE8;
  --bg3: #E8E5DC;
  --border: rgba(0,0,0,0.10);
  --border2: rgba(0,0,0,0.18);
  --radius: 10px;
  --radius-lg: 16px;
  --green-bg: #EAF3DE; --green-text: #3B6D11; --green-border: #97C459;
  --blue-bg: #E6F1FB; --blue-text: #185FA5; --blue-border: #85B7EB;
  --amber-bg: #FAEEDA; --amber-text: #633806; --amber-border: #FAC775;
}
@media (prefers-color-scheme: dark) {
  :root {
    --text: #F0EEE8; --text2: #B4B2A9; --text3: #888780;
    --bg: #1A1A18; --bg2: #242422; --bg3: #2C2C2A;
    --border: rgba(255,255,255,0.08); --border2: rgba(255,255,255,0.16);
    --gold-pale: #2A2207;
    --green-bg: #173404; --green-text: #97C459; --green-border: #3B6D11;
    --blue-bg: #042C53; --blue-text: #85B7EB; --blue-border: #185FA5;
    --amber-bg: #412402; --amber-text: #FAC775; --amber-border: #854F0B;
  }
}

html { scroll-behavior: smooth; }
body { font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif; background: var(--bg); color: var(--text); line-height: 1.6; }

a { color: inherit; text-decoration: none; }
img { display: block; max-width: 100%; }

/* ── HEADER / NAV ── */
.site-header {
  background: var(--dark);
  position: sticky; top: 0; z-index: 100;
  border-bottom: 1px solid rgba(212,160,23,0.2);
}
.nav-inner {
  max-width: 1100px; margin: 0 auto; padding: 0 1.5rem;
  display: flex; align-items: center; justify-content: space-between;
  height: 64px;
}
.logo-wrap { display: flex; align-items: center; gap: 12px; }
.logo-coin {
  width: 38px; height: 38px; border-radius: 50%;
  background: radial-gradient(circle at 35% 35%, #F5D68C, #B8860B 55%, #7A5800);
  border: 1.5px solid var(--gold-lt);
  flex-shrink: 0;
  display: flex; align-items: center; justify-content: center;
  font-size: 9px; font-weight: 700; color: #4A3800; text-align: center; line-height: 1.2;
}
.logo-text { line-height: 1.2; }
.logo-text strong { display: block; font-size: 16px; font-weight: 600; color: var(--gold-lt); letter-spacing: .02em; }
.logo-text span { font-size: 10px; color: #888780; letter-spacing: .08em; text-transform: uppercase; }

.nav-links { display: flex; align-items: center; gap: 2rem; }
.nav-links a { font-size: 13px; color: #B4B2A9; transition: color .15s; }
.nav-links a:hover { color: var(--gold-lt); }
.nav-cta {
  background: var(--gold-lt); color: var(--dark) !important; font-weight: 600 !important;
  padding: 7px 16px; border-radius: var(--radius); font-size: 13px !important;
  transition: opacity .15s !important;
}
.nav-cta:hover { opacity: .85; }

/* Mobile nav */
.nav-mobile-btn { display: none; background: none; border: none; color: var(--gold-lt); font-size: 22px; cursor: pointer; }
@media (max-width: 700px) {
  .nav-links { display: none; }
  .nav-mobile-btn { display: block; }
}

/* ── HERO ── */
.hero {
  background: var(--dark);
  padding: 5rem 1.5rem 4rem;
  text-align: center;
  position: relative;
  overflow: hidden;
  border-bottom: 1px solid rgba(212,160,23,0.15);
}
.hero::before {
  content: '';
  position: absolute; inset: 0;
  background: radial-gradient(ellipse 60% 60% at 50% 100%, rgba(184,134,11,0.12) 0%, transparent 70%);
  pointer-events: none;
}
.hero-eyebrow {
  display: inline-flex; align-items: center; gap: 6px;
  font-size: 11px; color: var(--gold-lt); text-transform: uppercase; letter-spacing: .12em;
  border: 1px solid rgba(212,160,23,0.3); border-radius: 20px; padding: 4px 12px;
  margin-bottom: 1.5rem;
}
.hero-dot { width: 6px; height: 6px; border-radius: 50%; background: #4CAF50; animation: blink 1.5s infinite; }
@keyframes blink { 0%,100%{opacity:1} 50%{opacity:.3} }
.hero h1 { font-size: clamp(2rem, 5vw, 3.5rem); font-weight: 700; color: #F0EEE8; line-height: 1.15; margin-bottom: 1rem; }
.hero h1 em { color: var(--gold-lt); font-style: normal; }
.hero p { font-size: 18px; color: #888780; max-width: 540px; margin: 0 auto 2.5rem; line-height: 1.7; }
.hero-actions { display: flex; gap: 12px; justify-content: center; flex-wrap: wrap; }
.btn-hero-primary {
  background: var(--gold-lt); color: var(--dark); font-weight: 700;
  padding: 13px 28px; border-radius: var(--radius); font-size: 15px;
  border: none; cursor: pointer; transition: opacity .15s; display: inline-block;
}
.btn-hero-primary:hover { opacity: .85; }
.btn-hero-sec {
  background: transparent; color: #B4B2A9; font-weight: 500;
  padding: 13px 28px; border-radius: var(--radius); font-size: 15px;
  border: 1px solid rgba(255,255,255,0.15); cursor: pointer; transition: all .15s; display: inline-block;
}
.btn-hero-sec:hover { border-color: rgba(212,160,23,0.4); color: var(--gold-lt); }

/* Monedas flotantes decorativas */
.hero-coins {
  display: flex; align-items: center; justify-content: center; gap: 2rem;
  margin-top: 3.5rem; margin-bottom: -1rem;
}
.hero-coin {
  border-radius: 50%;
  background: radial-gradient(circle at 35% 35%, #F5D68C, #B8860B 55%, #7A5800);
  border: 2px solid var(--gold-lt);
  display: flex; align-items: center; justify-content: center;
  font-weight: 700; color: #4A3800; text-align: center; line-height: 1.3;
  flex-shrink: 0;
}
.coin-lg { width: 110px; height: 110px; font-size: 12px; animation: float 3s ease-in-out infinite; }
.coin-md { width: 80px; height: 80px; font-size: 10px; animation: float 3.4s ease-in-out infinite .4s; opacity: .85; }
.coin-sm { width: 60px; height: 60px; font-size: 9px; animation: float 2.8s ease-in-out infinite .8s; opacity: .7; }
@keyframes float { 0%,100%{transform:translateY(0)} 50%{transform:translateY(-8px)} }

/* QR badge */
.qr-badge {
  position: absolute; right: 6%; top: 20%;
  background: var(--dark2); border: 1px solid rgba(212,160,23,0.3);
  border-radius: var(--radius); padding: 12px 14px;
  text-align: center; display: none;
}
@media (min-width: 900px) { .qr-badge { display: block; } }
.qr-grid-mini { display: grid; grid-template-columns: repeat(5,1fr); gap: 2px; width: 50px; height: 50px; margin-bottom: 6px; }
.qr-grid-mini span { border-radius: 1px; background: var(--gold-lt); }
.qr-badge p { font-size: 9px; color: #888780; text-transform: uppercase; letter-spacing: .08em; }

/* ── STATS BAR ── */
.stats-bar { background: var(--dark2); border-bottom: 1px solid rgba(212,160,23,0.1); padding: 1.25rem 1.5rem; }
.stats-inner { max-width: 1100px; margin: 0 auto; display: flex; align-items: center; justify-content: space-around; gap: 1rem; flex-wrap: wrap; }
.stat-item { text-align: center; }
.stat-num { font-size: 22px; font-weight: 700; color: var(--gold-lt); }
.stat-lbl { font-size: 11px; color: #888780; text-transform: uppercase; letter-spacing: .07em; margin-top: 2px; }

/* ── SECCIONES GENERALES ── */
section { padding: 5rem 1.5rem; }
.section-inner { max-width: 1100px; margin: 0 auto; }
.section-eyebrow { font-size: 11px; text-transform: uppercase; letter-spacing: .1em; color: var(--gold-lt); margin-bottom: .75rem; }
.section-title { font-size: clamp(1.6rem, 3vw, 2.4rem); font-weight: 700; color: var(--text); margin-bottom: 1rem; line-height: 1.2; }
.section-sub { font-size: 16px; color: var(--text2); max-width: 560px; line-height: 1.7; }

/* ── CÓMO FUNCIONA ── */
.how-section { background: var(--bg2); }
.steps-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 1.5rem; margin-top: 3rem; }
.step-card {
  background: var(--bg); border: 1px solid var(--border);
  border-radius: var(--radius-lg); padding: 1.5rem;
  position: relative;
}
.step-num {
  width: 36px; height: 36px; border-radius: 50%;
  background: var(--dark2); color: var(--gold-lt);
  font-size: 14px; font-weight: 700;
  display: flex; align-items: center; justify-content: center;
  margin-bottom: 1rem; border: 1px solid rgba(212,160,23,0.3);
}
.step-card h3 { font-size: 15px; font-weight: 600; color: var(--text); margin-bottom: .5rem; }
.step-card p  { font-size: 13px; color: var(--text2); line-height: 1.6; }
.step-connector {
  display: none;
}
@media (min-width: 600px) {
  .step-connector { display: block; position: absolute; right: -1.75rem; top: 1.75rem; font-size: 18px; color: var(--gold-lt); z-index: 1; }
}

/* ── PRODUCTOS ── */
.products-section { background: var(--bg); }
.products-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 1.25rem; margin-top: 2.5rem; }
.product-card {
  background: var(--bg); border: 1px solid var(--border);
  border-radius: var(--radius-lg); overflow: hidden;
  transition: box-shadow .2s, transform .2s;
  cursor: pointer;
}
.product-card:hover { transform: translateY(-3px); box-shadow: 0 8px 24px rgba(0,0,0,0.08); }
.product-img {
  height: 160px; background: var(--bg2);
  display: flex; align-items: center; justify-content: center;
  position: relative;
}
.product-coin {
  border-radius: 50%;
  background: radial-gradient(circle at 33% 33%, #F5D68C, #B8860B 55%, #7A5800);
  border: 2px solid var(--gold-lt);
  display: flex; align-items: center; justify-content: center;
  font-weight: 700; color: #4A3800; text-align: center; line-height: 1.3;
}
.product-tag {
  position: absolute; top: 10px; right: 10px;
  font-size: 10px; padding: 3px 8px; border-radius: 20px; font-weight: 600;
}
.tag-cert { background: var(--green-bg); color: var(--green-text); border: 1px solid var(--green-border); }
.tag-new  { background: var(--blue-bg);  color: var(--blue-text);  border: 1px solid var(--blue-border); }
.tag-hot  { background: var(--amber-bg); color: var(--amber-text); border: 1px solid var(--amber-border); }

.product-info { padding: 1.1rem; }
.product-info h3 { font-size: 14px; font-weight: 600; color: var(--text); margin-bottom: 4px; }
.product-info p  { font-size: 12px; color: var(--text2); margin-bottom: .75rem; }
.product-footer { display: flex; align-items: center; justify-content: space-between; }
.product-price { font-size: 16px; font-weight: 700; color: var(--text); }
.product-price span { font-size: 11px; color: var(--text3); font-weight: 400; }
.btn-ver {
  font-size: 12px; color: var(--gold-lt); border: 1px solid rgba(212,160,23,0.4);
  background: transparent; border-radius: var(--radius); padding: 5px 12px; cursor: pointer;
  transition: all .15s;
}
.btn-ver:hover { background: var(--gold-lt); color: var(--dark); }

/* ── PROTOTIPO DEMO ── */
.demo-section { background: var(--dark); padding: 5rem 1.5rem; }
.demo-inner { max-width: 1100px; margin: 0 auto; display: grid; grid-template-columns: 1fr 1fr; gap: 4rem; align-items: center; }
@media (max-width: 750px) { .demo-inner { grid-template-columns: 1fr; } }
.demo-text .section-title { color: #F0EEE8; }
.demo-text .section-sub   { color: #888780; }
.demo-bullets { margin-top: 2rem; display: flex; flex-direction: column; gap: .75rem; }
.demo-bullet { display: flex; align-items: flex-start; gap: 10px; font-size: 14px; color: #B4B2A9; }
.bullet-icon { width: 20px; height: 20px; border-radius: 50%; background: rgba(212,160,23,0.15); border: 1px solid rgba(212,160,23,0.3); flex-shrink: 0; display: flex; align-items: center; justify-content: center; font-size: 10px; color: var(--gold-lt); margin-top: 2px; }
.demo-cta { margin-top: 2rem; }
.btn-demo {
  background: var(--gold-lt); color: var(--dark); font-weight: 700;
  padding: 12px 24px; border-radius: var(--radius); font-size: 14px;
  border: none; cursor: pointer; display: inline-block; transition: opacity .15s;
}
.btn-demo:hover { opacity: .85; }

/* Phone mockup */
.phone-frame {
  background: var(--dark2); border: 1.5px solid rgba(212,160,23,0.3);
  border-radius: 28px; padding: 16px; max-width: 280px; margin: 0 auto;
  box-shadow: 0 0 60px rgba(184,134,11,0.08);
}
.phone-notch { width: 70px; height: 6px; border-radius: 3px; background: var(--dark3); margin: 0 auto 14px; }
.phone-screen { background: var(--bg); border-radius: 16px; overflow: hidden; }
.phone-topbar { background: var(--dark2); padding: 10px 12px; display: flex; align-items: center; justify-content: space-between; }
.phone-topbar span { font-size: 10px; color: var(--gold-lt); font-weight: 600; }
.phone-dot { width: 6px; height: 6px; border-radius: 50%; background: #4CAF50; }
.phone-content { padding: 12px; }

/* mini cert card en phone */
.mini-cert-coin {
  width: 56px; height: 56px; border-radius: 50%; margin: 0 auto 10px;
  background: radial-gradient(circle at 33% 33%, #F5D68C, #B8860B 55%, #7A5800);
  border: 1.5px solid var(--gold-lt);
}
.mini-cert-title { font-size: 11px; font-weight: 600; color: var(--text); text-align: center; margin-bottom: 4px; }
.mini-cert-sub   { font-size: 10px; color: var(--text2); text-align: center; margin-bottom: 10px; }
.mini-cert-row { display: flex; justify-content: space-between; font-size: 10px; padding: 5px 0; border-bottom: 1px solid var(--border); }
.mini-cert-row:last-child { border-bottom: none; }
.mini-cert-row .k { color: var(--text3); }
.mini-cert-row .v { color: var(--text); font-weight: 500; }
.mini-tbk-btn {
  display: block; width: 100%; margin-top: 10px;
  background: var(--dark2); color: var(--gold-lt); border: 1px solid rgba(212,160,23,0.4);
  border-radius: 8px; padding: 7px; font-size: 10px; font-weight: 600; text-align: center;
  cursor: pointer;
}
.tbk-mini { display: inline-block; background: #E60012; color: #fff; font-size: 8px; font-weight: 700; padding: 1px 5px; border-radius: 2px; margin-right: 4px; }

/* ── DISEÑO THINKING SECCIÓN ── */
.dt-section { background: var(--bg2); }
.dt-grid { display: grid; grid-template-columns: repeat(5, 1fr); gap: 0; margin-top: 3rem; border: 1px solid var(--border); border-radius: var(--radius-lg); overflow: hidden; }
@media (max-width: 700px) { .dt-grid { grid-template-columns: 1fr; } }
.dt-step { padding: 1.5rem 1.25rem; border-right: 1px solid var(--border); }
.dt-step:last-child { border-right: none; }
@media (max-width: 700px) { .dt-step { border-right: none; border-bottom: 1px solid var(--border); } }
.dt-step:nth-child(1) { background: #0C447C11; }
.dt-step:nth-child(2) { background: #3B6D1111; }
.dt-step:nth-child(3) { background: #85000B11; }
.dt-step:nth-child(4) { background: #854F0B11; }
.dt-step:nth-child(5) { background: #534AB711; }
.dt-num { font-size: 28px; font-weight: 800; opacity: .2; color: var(--text); margin-bottom: .25rem; }
.dt-label { font-size: 11px; font-weight: 700; text-transform: uppercase; letter-spacing: .08em; color: var(--text3); margin-bottom: .5rem; }
.dt-title { font-size: 14px; font-weight: 600; color: var(--text); margin-bottom: .5rem; }
.dt-desc  { font-size: 12px; color: var(--text2); line-height: 1.6; }

/* ── PARA CASA MONEDA ── */
.benefits-section { background: var(--bg); }
.benefits-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 1.25rem; margin-top: 2.5rem; }
.benefit-card { background: var(--bg2); border: 1px solid var(--border); border-radius: var(--radius-lg); padding: 1.5rem; }
.benefit-icon { font-size: 24px; margin-bottom: 1rem; width: 44px; height: 44px; border-radius: 10px; background: var(--gold-pale); display: flex; align-items: center; justify-content: center; border: 1px solid rgba(212,160,23,0.2); }
.benefit-card h3 { font-size: 15px; font-weight: 600; color: var(--text); margin-bottom: .5rem; }
.benefit-card p  { font-size: 13px; color: var(--text2); line-height: 1.6; }
.benefit-num { font-size: 22px; font-weight: 800; color: var(--gold-lt); margin-top: .75rem; }
.benefit-num-lbl { font-size: 11px; color: var(--text3); }

/* ── CTA FINAL ── */
.cta-section {
  background: var(--dark); border-top: 1px solid rgba(212,160,23,0.15);
  padding: 5rem 1.5rem; text-align: center;
}
.cta-section h2 { font-size: clamp(1.6rem, 3vw, 2.4rem); font-weight: 700; color: #F0EEE8; margin-bottom: 1rem; }
.cta-section p  { font-size: 16px; color: #888780; max-width: 480px; margin: 0 auto 2rem; }
.cta-actions { display: flex; gap: 12px; justify-content: center; flex-wrap: wrap; }
.btn-cta-gold {
  background: var(--gold-lt); color: var(--dark); font-weight: 700;
  padding: 13px 28px; border-radius: var(--radius); font-size: 15px;
  border: none; cursor: pointer; text-decoration: none; display: inline-block; transition: opacity .15s;
}
.btn-cta-gold:hover { opacity: .85; }
.btn-cta-ghost {
  background: transparent; color: #B4B2A9; font-weight: 500;
  padding: 13px 28px; border-radius: var(--radius); font-size: 15px;
  border: 1px solid rgba(255,255,255,0.12); cursor: pointer; text-decoration: none; display: inline-block; transition: all .15s;
}
.btn-cta-ghost:hover { border-color: rgba(212,160,23,0.3); color: var(--gold-lt); }

/* ── FOOTER ── */
.site-footer { background: var(--dark2); border-top: 1px solid rgba(212,160,23,0.1); padding: 2.5rem 1.5rem; }
.footer-inner { max-width: 1100px; margin: 0 auto; display: flex; align-items: center; justify-content: space-between; gap: 1rem; flex-wrap: wrap; }
.footer-logo { font-size: 18px; font-weight: 700; color: var(--gold-lt); }
.footer-links { display: flex; gap: 1.5rem; flex-wrap: wrap; }
.footer-links a { font-size: 12px; color: #888780; transition: color .15s; }
.footer-links a:hover { color: var(--gold-lt); }
.footer-copy { font-size: 11px; color: #5F5E5A; margin-top: .5rem; }

/* ── MODAL PROTOTYPE ── */
.modal-overlay {
  display: none; position: fixed; inset: 0; z-index: 200;
  background: rgba(0,0,0,0.8); backdrop-filter: blur(4px);
  align-items: flex-start; justify-content: center; padding: 2rem 1rem; overflow-y: auto;
}
.modal-overlay.open { display: flex; }
.modal-box {
  background: var(--bg); border-radius: var(--radius-lg); width: 100%; max-width: 480px;
  max-height: 90vh; overflow-y: auto;
  border: 1px solid var(--border2); margin: auto;
}
.modal-header {
  background: var(--dark2); border-radius: var(--radius-lg) var(--radius-lg) 0 0;
  padding: 1rem 1.25rem; display: flex; align-items: center; justify-content: space-between;
  position: sticky; top: 0;
}
.modal-header h3 { font-size: 14px; font-weight: 600; color: var(--gold-lt); }
.modal-close { background: none; border: none; color: #888780; font-size: 20px; cursor: pointer; line-height: 1; }

/* ── PROTOTYPE SCREENS INSIDE MODAL ── */
.proto-screen { display: none; }
.proto-screen.active { display: block; }

.cert-head { background: var(--dark2); padding: .9rem 1.25rem; display: flex; align-items: center; justify-content: space-between; }
.cert-badge { display: flex; align-items: center; gap: 6px; font-size: 11px; color: var(--gold-lt); text-transform: uppercase; letter-spacing: .08em; }
.dot-live { width: 6px; height: 6px; border-radius: 50%; background: #4CAF50; animation: blink 1.5s infinite; }
.cert-body { background: var(--bg); padding: 1.25rem; }
.cert-coin-row { display: flex; gap: 1rem; align-items: flex-start; margin-bottom: 1.25rem; }
.cert-coin-vis {
  width: 68px; height: 68px; border-radius: 50%; flex-shrink: 0;
  background: radial-gradient(circle at 33% 33%, #F5D68C, #B8860B 55%, #7A5800);
  border: 2px solid var(--gold-lt);
  display: flex; align-items: center; justify-content: center;
  font-size: 9px; font-weight: 700; color: #4A3800; text-align: center; line-height: 1.3;
}
.cert-info h2 { font-size: 14px; font-weight: 600; color: var(--text); margin-bottom: 3px; }
.cert-info p { font-size: 12px; color: var(--text2); margin-bottom: 6px; }
.tag-ok { display: inline-flex; align-items: center; gap: 3px; font-size: 10px; padding: 2px 8px; border-radius: 20px; background: var(--green-bg); color: var(--green-text); border: 1px solid var(--green-border); }
.cert-divider { border: none; border-top: 1px solid var(--border); margin: .9rem 0; }
.cert-dgrid { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; margin-bottom: 1rem; }
.cert-dcell { background: var(--bg2); border-radius: var(--radius); padding: 8px 10px; border: 1px solid var(--border); }
.cert-dcell .l { font-size: 9px; color: var(--text3); text-transform: uppercase; letter-spacing: .06em; margin-bottom: 3px; }
.cert-dcell .v { font-size: 12px; font-weight: 500; color: var(--text); }
.owners-lbl { font-size: 9px; color: var(--text3); text-transform: uppercase; letter-spacing: .06em; margin-bottom: 7px; }
.ow-item { display: flex; align-items: center; gap: 8px; padding: 6px 0; border-bottom: 1px solid var(--border); font-size: 11px; }
.ow-item:last-child { border-bottom: none; }
.av { width: 24px; height: 24px; border-radius: 50%; flex-shrink: 0; display: flex; align-items: center; justify-content: center; font-size: 9px; font-weight: 600; }
.ow-name { flex: 1; color: var(--text); }
.ow-dt { color: var(--text3); font-size: 10px; }
.ow-p  { font-weight: 500; color: var(--text); font-size: 11px; font-family: monospace; }
.tbk-note-small { font-size: 11px; background: var(--blue-bg); border: 1px solid var(--blue-border); border-radius: var(--radius); color: var(--blue-text); padding: 7px 10px; margin-bottom: 1rem; margin-top: .5rem; display: flex; gap: 6px; }
.cert-footer-btns { display: flex; gap: 8px; padding: 1rem 1.25rem; background: var(--bg2); border-top: 1px solid var(--border); }
.btn-sm-sec { flex: 1; padding: 8px; border-radius: var(--radius); border: 1px solid var(--border2); background: var(--bg); font-size: 12px; cursor: pointer; color: var(--text); text-align: center; transition: background .15s; }
.btn-sm-sec:hover { background: var(--bg2); }
.btn-sm-gold { flex: 1; padding: 8px; border-radius: var(--radius); border: 1px solid rgba(212,160,23,0.5); background: var(--dark2); font-size: 12px; cursor: pointer; color: var(--gold-lt); font-weight: 600; text-align: center; transition: opacity .15s; }
.btn-sm-gold:hover { opacity: .82; }

/* Pay form inside modal */
.pay-body-inner { padding: 1.25rem; }
.form-lbl { font-size: 10px; text-transform: uppercase; letter-spacing: .06em; color: var(--text2); display: block; margin-bottom: 5px; }
.form-inp { width: 100%; padding: 9px 11px; border-radius: var(--radius); border: 1px solid var(--border2); background: var(--bg); color: var(--text); font-size: 13px; margin-bottom: 1rem; }
.form-inp:focus { outline: none; border-color: var(--blue-text); }
.method-tabs { display: flex; gap: 6px; margin-bottom: 1rem; }
.mtab { flex: 1; padding: 7px 4px; border-radius: var(--radius); border: 1px solid var(--border2); background: var(--bg2); font-size: 11px; cursor: pointer; color: var(--text2); text-align: center; transition: all .15s; }
.mtab.active { border-color: var(--blue-text); background: var(--blue-bg); color: var(--blue-text); font-weight: 600; }
.card-row { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; }
.pay-summary-inner { background: var(--bg2); border-radius: var(--radius); border: 1px solid var(--border); padding: .9rem 1rem; margin-bottom: 1rem; }
.ps-title-inner { font-size: 10px; text-transform: uppercase; letter-spacing: .07em; color: var(--text3); margin-bottom: 8px; }
.ps-row-inner { display: flex; justify-content: space-between; font-size: 11px; padding: 3px 0; }
.ps-row-inner.total { border-top: 1px solid var(--border); margin-top: 4px; padding-top: 6px; font-weight: 600; font-size: 13px; }
.ps-row-inner span:last-child { font-family: monospace; }
.tbk-brand-inner { display: flex; align-items: center; gap: 6px; font-size: 10px; color: var(--text3); margin-bottom: 1rem; }
.tbk-logo-inner { background: #E60012; color: #fff; font-size: 8px; font-weight: 700; padding: 2px 6px; border-radius: 3px; }
.confirm-btn-modal { width: 100%; padding: 11px; border-radius: var(--radius); background: var(--dark2); color: var(--gold-lt); border: 1px solid rgba(212,160,23,0.4); font-size: 13px; font-weight: 600; cursor: pointer; display: flex; align-items: center; justify-content: center; gap: 6px; transition: opacity .15s; }
.confirm-btn-modal:hover { opacity: .82; }

/* Spinner */
.modal-spinner { display: flex; flex-direction: column; align-items: center; padding: 3rem 1.25rem; text-align: center; }
.spinner-ring { width: 44px; height: 44px; border: 3px solid var(--border); border-top-color: var(--gold-lt); border-radius: 50%; animation: spin .8s linear infinite; margin-bottom: 1.25rem; }
@keyframes spin { to { transform: rotate(360deg); } }
.vsteps { list-style: none; max-width: 240px; margin: 1rem auto 0; text-align: left; }
.vsteps li { font-size: 12px; color: var(--text2); padding: 5px 0; display: flex; gap: 7px; border-bottom: 1px solid var(--border); transition: color .3s; }
.vsteps li:last-child { border-bottom: none; }
.vsteps li.done { color: var(--text); }

/* Success */
.modal-success { padding: 2.5rem 1.25rem; text-align: center; }
.ok-circle { width: 56px; height: 56px; border-radius: 50%; background: var(--green-bg); border: 1px solid var(--green-border); margin: 0 auto 1.25rem; display: flex; align-items: center; justify-content: center; font-size: 22px; }
.ok-folio-box { font-family: monospace; font-size: 10px; color: var(--text3); background: var(--bg2); padding: 7px 10px; border-radius: var(--radius); border: 1px solid var(--border); margin: .9rem auto; max-width: 280px; word-break: break-all; line-height: 1.7; }

/* ── RESPONSIVE GENERAL ── */
@media (max-width: 600px) {
  section { padding: 3.5rem 1rem; }
  .hero { padding: 3.5rem 1rem 3rem; }
  .hero-coins .coin-sm { display: none; }
}
</style>
</head>
<body>

<!-- ═══════════ HEADER ═══════════ -->
<header class="site-header">
  <div class="nav-inner">
    <div class="logo-wrap">
      <div class="logo-coin">MV<br>₡</div>
      <div class="logo-text">
        <strong>MonedaViva</strong>
        <span>Casa Moneda · Digital</span>
      </div>
    </div>
    <nav class="nav-links">
      <a href="#como-funciona">Cómo funciona</a>
      <a href="#productos">Colección</a>
      <a href="#design-thinking">Innovación</a>
      <a href="#beneficios">Beneficios</a>
      <a href="#demo" class="nav-cta">Ver prototipo</a>
    </nav>
    <button class="nav-mobile-btn" onclick="alert('Menú móvil — implementar con JS en producción')">☰</button>
  </div>
</header>

<!-- ═══════════ HERO ═══════════ -->
<section class="hero" id="inicio">
  <!-- QR decorativo -->
  <div class="qr-badge" aria-hidden="true">
    <div class="qr-grid-mini" id="qrDeco"></div>
    <p>Escanea tu moneda</p>
  </div>

  <div class="hero-eyebrow">
    <div class="hero-dot"></div>
    Innovación · Design Thinking · Casa Moneda de Chile
  </div>

  <h1>Cada moneda tiene historia.<br><em>Ahora también tiene futuro.</em></h1>
  <p>MonedaViva es la plataforma que convierte cada pieza de Casa Moneda en un activo digital verificable, transferible y con pagos vía Transbank.</p>

  <div class="hero-actions">
    <button class="btn-hero-primary" onclick="openModal()">Ver prototipo en vivo</button>
    <a href="#como-funciona" class="btn-hero-sec">Cómo funciona ↓</a>
  </div>

  <div class="hero-coins" aria-hidden="true">
    <div class="hero-coin coin-sm" style="font-size:9px">$100<br>1998</div>
    <div class="hero-coin coin-md" style="font-size:10px">$200<br>2010</div>
    <div class="hero-coin coin-lg" style="font-size:12px">Bicentenario<br>$500<br>Chile</div>
    <div class="hero-coin coin-md" style="font-size:10px">Oro<br>999,9</div>
    <div class="hero-coin coin-sm" style="font-size:9px">Medalla<br>Bronce</div>
  </div>
</section>

<!-- ═══════════ STATS ═══════════ -->
<div class="stats-bar">
  <div class="stats-inner">
    <div class="stat-item">
      <div class="stat-num">+280</div>
      <div class="stat-lbl">Años de historia</div>
    </div>
    <div class="stat-item">
      <div class="stat-num">50.000</div>
      <div class="stat-lbl">Unidades por edición</div>
    </div>
    <div class="stat-item">
      <div class="stat-num">2%</div>
      <div class="stat-lbl">Por cada reventa</div>
    </div>
    <div class="stat-item">
      <div class="stat-num">24 hrs</div>
      <div class="stat-lbl">Pago en tu cuenta</div>
    </div>
    <div class="stat-item">
      <div class="stat-num">Transbank</div>
      <div class="stat-lbl">Pago 100% seguro</div>
    </div>
  </div>
</div>

<!-- ═══════════ CÓMO FUNCIONA ═══════════ -->
<section class="how-section" id="como-funciona">
  <div class="section-inner">
    <p class="section-eyebrow">El proceso</p>
    <h2 class="section-title">De la tienda a tu mano en 4 pasos</h2>
    <p class="section-sub">Cada pieza de Casa Moneda sale con un QR único grabado. Lo que viene después es completamente nuevo.</p>
    <div class="steps-grid">
      <div class="step-card">
        <div class="step-num">1</div>
        <h3>Compra en tienda</h3>
        <p>Adquieres tu moneda, medalla u oro en <strong>tienda.casamoneda.cl</strong> como siempre. Sin cambios en el proceso actual.</p>
        <span class="step-connector">→</span>
      </div>
      <div class="step-card">
        <div class="step-num">2</div>
        <h3>QR + certificado</h3>
        <p>Al confirmar tu compra, el sistema genera un <strong>certificado digital único</strong> vinculado al número de serie de tu pieza.</p>
        <span class="step-connector">→</span>
      </div>
      <div class="step-card">
        <div class="step-num">3</div>
        <h3>Escanea y verifica</h3>
        <p>Cualquier persona puede escanear el QR y ver el historial de propietarios, la tirada y la autenticidad oficial de Casa Moneda.</p>
        <span class="step-connector">→</span>
      </div>
      <div class="step-card">
        <div class="step-num">4</div>
        <h3>Vende con Transbank</h3>
        <p>Cuando quieras vender, el cobro al comprador se procesa vía <strong>Webpay Plus / Transferencia / MACH</strong>. Recibes el pago en 24–48 hrs.</p>
      </div>
    </div>
  </div>
</section>

<!-- ═══════════ PRODUCTOS ═══════════ -->
<section class="products-section" id="productos">
  <div class="section-inner">
    <p class="section-eyebrow">Colección certificada</p>
    <h2 class="section-title">Piezas con certificado MonedaViva</h2>
    <p class="section-sub">Cada producto incluye su gemelo digital. Auténtico, trazable y transferible.</p>
    <div class="products-grid">

      <div class="product-card" onclick="openModal()">
        <div class="product-img">
          <div class="product-coin" style="width:90px;height:90px;font-size:11px">Chile<br>$200<br>2010</div>
          <span class="product-tag tag-cert">✓ Certificada</span>
        </div>
        <div class="product-info">
          <h3>Moneda Bicentenario 2010</h3>
          <p>Cobre-Níquel · Edición limitada 50.000 uds.</p>
          <div class="product-footer">
            <div class="product-price">$38.500 <span>CLP</span></div>
            <button class="btn-ver">Ver certificado</button>
          </div>
        </div>
      </div>

      <div class="product-card" onclick="openModal()">
        <div class="product-img">
          <div class="product-coin" style="width:90px;height:90px;font-size:10px">Bulnes<br>Bronce<br>1841</div>
          <span class="product-tag tag-new">Nuevo</span>
        </div>
        <div class="product-info">
          <h3>Medalla Bronce · Manuel Bulnes</h3>
          <p>Serie Presidencial · Pieza histórica coleccionable</p>
          <div class="product-footer">
            <div class="product-price">$33.990 <span>CLP</span></div>
            <button class="btn-ver">Ver certificado</button>
          </div>
        </div>
      </div>

      <div class="product-card" onclick="openModal()">
        <div class="product-img" style="background:linear-gradient(135deg,#FAF3E0,#EDD88A)">
          <div class="product-coin" style="width:90px;height:90px;font-size:10px;background:radial-gradient(circle at 35% 35%,#FFF5CC,#D4A017 50%,#8A6700);border-color:#FFD700">Oro<br>999,9<br>1 oz</div>
          <span class="product-tag tag-hot">🔥 Alta demanda</span>
        </div>
        <div class="product-info">
          <h3>Barra de Oro 1 oz · 999,9</h3>
          <p>Oro fino certificado · Instrumento de inversión</p>
          <div class="product-footer">
            <div class="product-price">$3.200.000 <span>CLP</span></div>
            <button class="btn-ver">Ver certificado</button>
          </div>
        </div>
      </div>

      <div class="product-card" onclick="openModal()">
        <div class="product-img">
          <div class="product-coin" style="width:90px;height:90px;font-size:10px">Neruda<br>Poesía<br>2026</div>
          <span class="product-tag tag-new">Nuevo</span>
        </div>
        <div class="product-info">
          <h3>Medalla · La Poesía de Chile</h3>
          <p>Edición especial 2026 · Coleccionable cultural</p>
          <div class="product-footer">
            <div class="product-price">$42.980 <span>CLP</span></div>
            <button class="btn-ver">Ver certificado</button>
          </div>
        </div>
      </div>

    </div>
  </div>
</section>

<!-- ═══════════ DEMO EN VIVO ═══════════ -->
<section class="demo-section" id="demo">
  <div class="demo-inner">
    <div class="demo-text">
      <p class="section-eyebrow" style="color:var(--gold-lt)">Prototipo en vivo</p>
      <h2 class="section-title">Así vive la experiencia el coleccionista</h2>
      <p class="section-sub">Escanea, verifica, vende. Todo desde el celular. Sin apps. Sin cuentas adicionales.</p>
      <div class="demo-bullets">
        <div class="demo-bullet"><div class="bullet-icon">✓</div>Certificado oficial de Casa Moneda</div>
        <div class="demo-bullet"><div class="bullet-icon">✓</div>Historial de propietarios transparente</div>
        <div class="demo-bullet"><div class="bullet-icon">✓</div>Pago vía Webpay / Transferencia / MACH</div>
        <div class="demo-bullet"><div class="bullet-icon">✓</div>Casa Moneda recibe 2% por cada reventa</div>
        <div class="demo-bullet"><div class="bullet-icon">✓</div>Dinero en tu cuenta en 24–48 hrs hábiles</div>
      </div>
      <div class="demo-cta">
        <button class="btn-demo" onclick="openModal()">Abrir prototipo interactivo →</button>
      </div>
    </div>
    <!-- Phone mockup -->
    <div>
      <div class="phone-frame" role="img" aria-label="Mockup del certificado MonedaViva en celular">
        <div class="phone-notch"></div>
        <div class="phone-screen">
          <div class="phone-topbar">
            <span>MonedaViva</span>
            <div class="phone-dot"></div>
          </div>
          <div class="phone-content">
            <div class="mini-cert-coin"></div>
            <div class="mini-cert-title">Moneda Bicentenario 2010</div>
            <div class="mini-cert-sub">$200 · Cobre-Níquel · CM-2010-00847</div>
            <div class="mini-cert-row"><span class="k">Estado</span><span class="v" style="color:var(--green-text)">✓ Auténtica</span></div>
            <div class="mini-cert-row"><span class="k">Propietario</span><span class="v">Tú (actual)</span></div>
            <div class="mini-cert-row"><span class="k">Valor mercado</span><span class="v">$38.500 CLP</span></div>
            <div class="mini-cert-row"><span class="k">N° certificado</span><span class="v">CERT-4721</span></div>
            <button class="mini-tbk-btn" onclick="openModal()">
              <span class="tbk-mini">Transbank</span> Vender mi moneda →
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ═══════════ DESIGN THINKING ═══════════ -->
<section class="dt-section" id="design-thinking">
  <div class="section-inner">
    <p class="section-eyebrow">Metodología</p>
    <h2 class="section-title">Cómo llegamos aquí: Design Thinking</h2>
    <p class="section-sub">MonedaViva no nació de una idea aislada. Nació de escuchar a los coleccionistas, definir el problema real y prototipar antes de construir.</p>
    <div class="dt-grid">
      <div class="dt-step">
        <div class="dt-num">01</div>
        <div class="dt-label">Empatizar</div>
        <div class="dt-title">¿Es original o copia?</div>
        <div class="dt-desc">El miedo más común del coleccionista. Sin forma oficial de verificar autenticidad en el mercado secundario.</div>
      </div>
      <div class="dt-step">
        <div class="dt-num">02</div>
        <div class="dt-label">Definir</div>
        <div class="dt-title">Falta de confianza y trazabilidad</div>
        <div class="dt-desc">Casa Moneda pierde el rastro de cada pieza al momento de la venta. El coleccionista no tiene prueba oficial.</div>
      </div>
      <div class="dt-step">
        <div class="dt-num">03</div>
        <div class="dt-label">Idear</div>
        <div class="dt-title">Certificado digital + mercado</div>
        <div class="dt-desc">Unir la credibilidad institucional de Casa Moneda con la trazabilidad digital y los pagos reales vía Transbank.</div>
      </div>
      <div class="dt-step">
        <div class="dt-num">04</div>
        <div class="dt-label">Prototipar</div>
        <div class="dt-title">Esta página + el flujo de pago</div>
        <div class="dt-desc">Prototipo navegable completo antes de invertir en desarrollo. Lo suficientemente real para testear con usuarios.</div>
      </div>
      <div class="dt-step">
        <div class="dt-num">05</div>
        <div class="dt-label">Testear</div>
        <div class="dt-title">Validar con coleccionistas reales</div>
        <div class="dt-desc">¿Pagarían más por la pieza con certificado? ¿La función de venta es útil? Iterar antes de construir.</div>
      </div>
    </div>
  </div>
</section>

<!-- ═══════════ BENEFICIOS PARA CASA MONEDA ═══════════ -->
<section class="benefits-section" id="beneficios">
  <div class="section-inner">
    <p class="section-eyebrow">Para Casa Moneda</p>
    <h2 class="section-title">Qué gana la institución</h2>
    <p class="section-sub">MonedaViva no reemplaza nada. Amplifica lo que Casa Moneda ya hace mejor que nadie.</p>
    <div class="benefits-grid">
      <div class="benefit-card">
        <div class="benefit-icon">💰</div>
        <h3>Ingresos por reventa</h3>
        <p>Hoy Casa Moneda vende una pieza una vez. Con MonedaViva, cada reventa genera un 2% automático vía Transbank.</p>
        <div class="benefit-num">+$8 MM</div>
        <div class="benefit-num-lbl">estimado anual en reventas</div>
      </div>
      <div class="benefit-card">
        <div class="benefit-icon">📈</div>
        <h3>Precio premium</h3>
        <p>El certificado digital transforma una moneda de $200 en un coleccionable premium con historia verificable y precio mayor.</p>
        <div class="benefit-num">+30%</div>
        <div class="benefit-num-lbl">valor percibido del producto</div>
      </div>
      <div class="benefit-card">
        <div class="benefit-icon">📊</div>
        <h3>Datos de mercado</h3>
        <p>Por primera vez, Casa Moneda sabría a qué precio se revenden sus piezas, qué ediciones tienen más demanda y quiénes coleccionan.</p>
        <div class="benefit-num">100%</div>
        <div class="benefit-num-lbl">trazabilidad post-venta</div>
      </div>
      <div class="benefit-card">
        <div class="benefit-icon">🔗</div>
        <h3>Encaje con transformación digital</h3>
        <p>Se integra sobre WooCommerce (que ya usan) y Transbank (plugin oficial disponible). No requiere reconstruir infraestructura.</p>
        <div class="benefit-num">~30 días</div>
        <div class="benefit-num-lbl">para lanzar un piloto</div>
      </div>
    </div>
  </div>
</section>

<!-- ═══════════ CTA FINAL ═══════════ -->
<section class="cta-section">
  <h2>¿Listo para presentar MonedaViva<br>a Casa Moneda?</h2>
  <p>El prototipo está listo. La metodología está documentada. El siguiente paso es una reunión con el equipo de venta digital.</p>
  <div class="cta-actions">
    <button class="btn-cta-gold" onclick="openModal()">Ver el prototipo completo</button>
    <a href="mailto:cmch-ventadigital@casamoneda.cl" class="btn-cta-ghost">Contactar venta digital ↗</a>
  </div>
</section>

<!-- ═══════════ FOOTER ═══════════ -->
<footer class="site-footer">
  <div class="footer-inner">
    <div>
      <div class="footer-logo">MonedaViva</div>
      <div class="footer-copy">Propuesta de innovación · Casa Moneda de Chile · Design Thinking 2024</div>
    </div>
    <div class="footer-links">
      <a href="#como-funciona">Cómo funciona</a>
      <a href="#productos">Colección</a>
      <a href="#design-thinking">Innovación</a>
      <a href="https://tienda.casamoneda.cl" target="_blank">tienda.casamoneda.cl ↗</a>
      <a href="mailto:cmch-ventadigital@casamoneda.cl">Contacto</a>
    </div>
  </div>
</footer>

<!-- ═══════════ MODAL PROTOTIPO ═══════════ -->
<div class="modal-overlay" id="modal" role="dialog" aria-modal="true" aria-label="Prototipo MonedaViva">
  <div class="modal-box">

    <!-- S1: Certificado -->
    <div class="proto-screen active" id="ps1">
      <div class="cert-head">
        <div class="cert-badge"><div class="dot-live"></div>Autenticidad verificada · Casa Moneda</div>
        <button class="modal-close" onclick="closeModal()" aria-label="Cerrar">✕</button>
      </div>
      <div class="cert-body">
        <div class="cert-coin-row">
          <div class="cert-coin-vis">Chile<br>$200<br>2010</div>
          <div class="cert-info">
            <h2>Moneda Bicentenario 2010</h2>
            <p>$200 · Cobre-Níquel · Edición limitada</p>
            <span class="tag-ok">✓ Auténtica</span>
          </div>
        </div>
        <hr class="cert-divider">
        <div class="cert-dgrid">
          <div class="cert-dcell"><div class="l">N° de serie</div><div class="v" style="font-family:monospace;font-size:11px">CM-2010-00847</div></div>
          <div class="cert-dcell"><div class="l">Acuñación</div><div class="v">14 Sep 2010</div></div>
          <div class="cert-dcell"><div class="l">Composición</div><div class="v">Cu 75% · Ni 25%</div></div>
          <div class="cert-dcell"><div class="l">Tirada</div><div class="v">50.000 uds.</div></div>
          <div class="cert-dcell"><div class="l">Valor mercado</div><div class="v">$38.500 CLP</div></div>
          <div class="cert-dcell"><div class="l">N° certificado</div><div class="v" style="font-family:monospace;font-size:11px">CERT-4721</div></div>
        </div>
        <div class="owners-lbl">Historial de propietarios</div>
        <div class="ow-item"><div class="av" style="background:#E6F1FB;color:#185FA5">CM</div><span class="ow-name">Casa Moneda de Chile <span style="font-size:10px;color:var(--text3)">(origen)</span></span><span class="ow-dt">Sep 2010</span></div>
        <div class="ow-item"><div class="av" style="background:#EEEDFE;color:#534AB7">RP</div><span class="ow-name">Roberto Pérez</span><span class="ow-dt">Mar 2018</span><span class="ow-p">$18.000</span></div>
        <div class="ow-item"><div class="av" style="background:#E1F5EE;color:#0F6E56">TÚ</div><span class="ow-name">Tú <span style="font-size:10px;color:var(--text3)">(propietario actual)</span></span><span class="ow-dt">Ene 2024</span><span class="ow-p">$25.000</span></div>
        <div class="tbk-note-small">ℹ️ <span>Al vender, el cobro al comprador se procesa vía <strong>Webpay Plus (Transbank)</strong>. Recibes el pago en 24–48 hrs hábiles.</span></div>
      </div>
      <div class="cert-footer-btns">
        <button class="btn-sm-sec" onclick="closeModal()">Cerrar</button>
        <button class="btn-sm-gold" onclick="showProto('ps2')">💳 Vender mi moneda</button>
      </div>
    </div>

    <!-- S2: Formulario de pago -->
    <div class="proto-screen" id="ps2">
      <div class="modal-header">
        <button class="modal-close" style="font-size:16px;margin-right:6px" onclick="showProto('ps1')" aria-label="Volver">←</button>
        <h3>Vender · Cobro al comprador</h3>
        <button class="modal-close" onclick="closeModal()" aria-label="Cerrar">✕</button>
      </div>
      <div class="pay-body-inner">
        <label class="form-lbl" for="sellPrice2">Precio de venta (CLP)</label>
        <input id="sellPrice2" class="form-inp" type="number" value="38500" oninput="updateSummary2()">

        <label class="form-lbl">Método de pago del comprador</label>
        <div class="method-tabs">
          <div class="mtab active" id="t-wp" onclick="setM('wp')">💳 Webpay</div>
          <div class="mtab" id="t-tf" onclick="setM('tf')">🏦 Transferencia</div>
          <div class="mtab" id="t-mc" onclick="setM('mc')">📱 MACH</div>
        </div>

        <div id="f-wp">
          <label class="form-lbl" for="cn">Número de tarjeta</label>
          <input id="cn" class="form-inp" type="text" placeholder="•••• •••• •••• ••••" maxlength="19" oninput="fmtCard(this)">
          <div class="card-row">
            <div><label class="form-lbl" for="ce">Vencimiento</label><input id="ce" class="form-inp" type="text" placeholder="MM/AA" maxlength="5" oninput="fmtExp(this)"></div>
            <div><label class="form-lbl" for="cv">CVV</label><input id="cv" class="form-inp" type="text" placeholder="•••" maxlength="3"></div>
          </div>
          <label class="form-lbl" for="cn2">Nombre en la tarjeta</label>
          <input id="cn2" class="form-inp" type="text" placeholder="NOMBRE APELLIDO">
        </div>

        <div id="f-tf" style="display:none">
          <label class="form-lbl" for="rut2">RUT del comprador</label>
          <input id="rut2" class="form-inp" type="text" placeholder="12.345.678-9">
          <label class="form-lbl" for="bk">Banco</label>
          <select id="bk" class="form-inp"><option>Banco de Chile</option><option>BancoEstado</option><option>Santander</option><option>BCI</option><option>Scotiabank</option><option>Itaú</option></select>
          <label class="form-lbl" for="ac">N° cuenta</label>
          <input id="ac" class="form-inp" type="text" placeholder="000000000">
        </div>

        <div id="f-mc" style="display:none">
          <label class="form-lbl" for="mp">Teléfono o alias MACH</label>
          <input id="mp" class="form-inp" type="text" placeholder="+56 9 1234 5678 o @usuario">
          <p style="font-size:11px;color:var(--text2);margin-top:-8px;margin-bottom:1rem">El comprador recibirá una notificación push en su app MACH.</p>
        </div>

        <div class="pay-summary-inner">
          <p class="ps-title-inner">Resumen de la transacción</p>
          <div class="ps-row-inner"><span>Precio de venta</span><span id="ps2-total">$38.500</span></div>
          <div class="ps-row-inner"><span style="color:var(--text3)">Comisión Transbank (1,99%)</span><span id="ps2-tbk" style="color:var(--text3)">- $766</span></div>
          <div class="ps-row-inner"><span style="color:var(--text3)">Cargo Casa Moneda (2%)</span><span id="ps2-cm" style="color:var(--text3)">- $770</span></div>
          <div class="ps-row-inner total"><span>Recibes en tu cuenta</span><span id="ps2-you">$36.964</span></div>
        </div>
        <div class="tbk-brand-inner"><div class="tbk-logo-inner">Transbank</div><span>Pago seguro · SSL 256-bit · PCI DSS</span></div>
        <button class="confirm-btn-modal" onclick="procesar2()">🔒 Confirmar y cobrar al comprador</button>
      </div>
    </div>

    <!-- S3: Procesando -->
    <div class="proto-screen" id="ps3">
      <div class="modal-header">
        <h3 style="color:var(--gold-lt)">Procesando pago</h3>
        <button class="modal-close" onclick="closeModal()" aria-label="Cerrar">✕</button>
      </div>
      <div class="modal-spinner">
        <div style="background:#E60012;color:#fff;font-size:13px;font-weight:700;padding:5px 14px;border-radius:4px;letter-spacing:.05em;display:inline-block;margin-bottom:1.25rem">Transbank</div>
        <div class="spinner-ring"></div>
        <p style="font-size:14px;font-weight:500;color:var(--text);margin-bottom:.4rem">Comunicando con Transbank...</p>
        <ul class="vsteps">
          <li id="p1"><span>⏳</span> Iniciando sesión segura</li>
          <li id="p2"><span>⏳</span> Autorizando con banco emisor</li>
          <li id="p3"><span>⏳</span> Generando orden de liquidación</li>
          <li id="p4"><span>⏳</span> Actualizando certificado</li>
        </ul>
      </div>
    </div>

    <!-- S4: Éxito -->
    <div class="proto-screen" id="ps4">
      <div class="modal-header">
        <h3 style="color:var(--green-text)">¡Venta completada!</h3>
        <button class="modal-close" onclick="closeModal()" aria-label="Cerrar">✕</button>
      </div>
      <div class="modal-success">
        <div class="ok-circle">✓</div>
        <h3 style="font-size:16px;font-weight:600;color:var(--text);margin-bottom:.4rem">Pago procesado con éxito</h3>
        <p style="font-size:13px;color:var(--text2)">Recibirás <strong id="ok-amt">$36.964</strong> en tu cuenta en 24–48 hrs hábiles.</p>
        <p style="font-size:12px;color:var(--text2);margin-top:.3rem">Casa Moneda recibió su comisión de <strong id="ok-cm">$770</strong> automáticamente.</p>
        <div class="ok-folio-box" id="ok-folio"></div>
        <p style="font-size:11px;color:var(--text3)">El certificado digital fue actualizado con el nuevo propietario.</p>
        <div style="display:flex;gap:8px;justify-content:center;margin-top:1.25rem;flex-wrap:wrap">
          <button class="btn-sm-sec" onclick="showProto('ps1')">Ver certificado</button>
          <button class="btn-sm-sec" onclick="closeModal()">Cerrar</button>
        </div>
      </div>
    </div>

  </div>
</div>

<script>
/* ── QR deco ── */
const QR=[1,1,1,0,1,0,1,1,0,0,1,0,1,1,0,0,1,1,0,1,1];
(function(){
  const g=document.getElementById('qrDeco');
  if(!g)return;
  for(let i=0;i<21;i++){const s=document.createElement('span');s.style.cssText='display:block;border-radius:1px;background:'+(QR[i%21]?'var(--gold-lt)':'transparent');g.appendChild(s);}
})();

/* ── Modal ── */
function openModal(){document.getElementById('modal').classList.add('open');document.body.style.overflow='hidden';showProto('ps1');}
function closeModal(){document.getElementById('modal').classList.remove('open');document.body.style.overflow='';}
document.getElementById('modal').addEventListener('click',function(e){if(e.target===this)closeModal();});
document.addEventListener('keydown',function(e){if(e.key==='Escape')closeModal();});

function showProto(id){
  document.querySelectorAll('.proto-screen').forEach(s=>s.classList.remove('active'));
  document.getElementById(id).classList.add('active');
}

/* ── Formato CLP ── */
function fmt(n){return '$'+Math.round(n).toLocaleString('es-CL');}

/* ── Resumen ── */
function updateSummary2(){
  const p=parseFloat(document.getElementById('sellPrice2').value)||0;
  const tbk=p*0.0199,cm=p*0.02,you=p-tbk-cm;
  document.getElementById('ps2-total').textContent=fmt(p);
  document.getElementById('ps2-tbk').textContent='- '+fmt(tbk);
  document.getElementById('ps2-cm').textContent='- '+fmt(cm);
  document.getElementById('ps2-you').textContent=fmt(you);
}

/* ── Método ── */
let curMethod='wp';
const mLabels={wp:'Webpay Plus',tf:'Transferencia bancaria',mc:'MACH / BancoEstado'};
function setM(m){
  curMethod=m;
  ['wp','tf','mc'].forEach(k=>{
    document.getElementById('t-'+k).classList.toggle('active',k===m);
    document.getElementById('f-'+k).style.display=k===m?'block':'none';
  });
}

/* ── Formateo ── */
function fmtCard(el){let v=el.value.replace(/\D/g,'').substring(0,16);el.value=v.replace(/(.{4})/g,'$1 ').trim();}
function fmtExp(el){let v=el.value.replace(/\D/g,'');if(v.length>=2)v=v.slice(0,2)+'/'+v.slice(2,4);el.value=v;}

/* ── Procesar pago ── */
function procesar2(){
  showProto('ps3');
  const steps=['p1','p2','p3','p4'];
  steps.forEach((id,i)=>{
    setTimeout(()=>{
      const li=document.getElementById(id);
      li.querySelector('span').textContent='✓';
      li.classList.add('done');
    },(i+1)*700);
  });
  setTimeout(()=>{
    const p=parseFloat(document.getElementById('sellPrice2').value)||38500;
    const cm=p*0.02, you=p-p*0.0199-cm;
    document.getElementById('ok-amt').textContent=fmt(you);
    document.getElementById('ok-cm').textContent=fmt(cm);
    const folio='TBK-'+new Date().getFullYear()+'-'+String(Math.floor(Math.random()*99999)).padStart(5,'0')+'-X';
    const auth=String(Math.floor(Math.random()*900000)+100000);
    document.getElementById('ok-folio').innerHTML='Folio: '+folio+'<br>Auth: '+auth+' · '+mLabels[curMethod];
    showProto('ps4');
  },3400);
}

/* ── Smooth scroll ── */
document.querySelectorAll('a[href^="#"]').forEach(a=>{
  a.addEventListener('click',function(e){
    const t=document.querySelector(this.getAttribute('href'));
    if(t){e.preventDefault();t.scrollIntoView({behavior:'smooth',block:'start'});}
  });
});
</script>
</body>
</html>
