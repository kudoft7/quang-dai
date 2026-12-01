<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>MAISON MARGUERITE — Exclusive Fashion &amp; Bespoke Atelier</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,500;0,600;0,700;1,500;1,700&family=Noto+Sans+TC:wght@400;500;700&family=Noto+Serif+TC:wght@500;700&family=Plus+Jakarta+Sans:wght@300;400;500;600;700&display=swap" rel="stylesheet">
  <script id="baked-photos-json" type="application/json">{}</script>
  <style>
    :root {
      --bg: #F5F0E6;
      --bg-warm: #EDE5D7;
      --surface: #FFFDF9;
      --ink: #12100E;
      --muted: #6A635A;
      --border: rgba(180, 152, 102, 0.28);
      --border-strong: rgba(180, 152, 102, 0.55);
      --crimson: #9E1B24;
      --blush: #F0C7CE;
      --gold: #C6A15B;
      --gold-light: #E4C98B;
      --serif: 'Cormorant Garamond', 'Noto Serif TC', Georgia, serif;
      --sans: 'Plus Jakarta Sans', 'Noto Sans TC', -apple-system, BlinkMacSystemFont, sans-serif;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }
    html { scroll-behavior: smooth; }
    ::selection { background: var(--gold); color: #111; }

    body {
      background-color: var(--bg);
      background-image:
        radial-gradient(circle at 12% 10%, rgba(240, 199, 206, 0.34) 0%, transparent 42%),
        radial-gradient(circle at 88% 18%, rgba(198, 161, 91, 0.22) 0%, transparent 45%),
        radial-gradient(circle at 50% 65%, rgba(255, 255, 255, 0.6) 0%, transparent 55%),
        linear-gradient(180deg, #F8F4EC 0%, #EFE8DA 55%, #F6F1E7 100%);
      color: var(--ink);
      font-family: var(--sans);
      line-height: 1.6;
      overflow-x: hidden;
      position: relative;
    }

    body::before {
      content: "";
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 9999;
      opacity: 0.032;
      background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.85' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E");
    }

    .luxury-guides {
      position: fixed;
      inset: 0;
      max-width: 1360px;
      margin: 0 auto;
      pointer-events: none;
      z-index: 0;
      border-left: 1px solid rgba(198, 161, 91, 0.12);
      border-right: 1px solid rgba(198, 161, 91, 0.12);
    }

    .luxury-guides::after {
      content: "";
      position: absolute;
      left: 50%;
      top: 0;
      bottom: 0;
      width: 1px;
      background: rgba(198, 161, 91, 0.08);
    }

    .serif { font-family: var(--serif); }
    .uppercase { text-transform: uppercase; letter-spacing: 0.16em; }

    /* Top Photo Loader Bar */
    .photo-manager-bar {
      position: relative;
      z-index: 101;
      background: linear-gradient(90deg, #0E0C0A 0%, #1C1713 50%, #0E0C0A 100%);
      color: #F5F0E6;
      padding: 0.65rem 2rem;
      font-size: 0.78rem;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 0.75rem;
      border-bottom: 1px solid rgba(198, 161, 91, 0.35);
    }

    .photo-manager-actions { display: flex; align-items: center; gap: 0.6rem; flex-wrap: wrap; }

    .btn-mini {
      background: linear-gradient(135deg, var(--gold-light), var(--gold));
      color: #111;
      border: none;
      padding: 0.42rem 0.9rem;
      font-size: 0.72rem;
      font-weight: 700;
      letter-spacing: 0.06em;
      text-transform: uppercase;
      cursor: pointer;
    }

    .btn-mini.export { background: linear-gradient(135deg, #4ADE80, #22C55E); color: #07190E; }
    .btn-mini.ghost { background: transparent; color: #D6CFC3; border: 1px solid rgba(255,255,255,0.22); }

    /* Drag & Drop Overlay */
    .drop-overlay {
      position: fixed;
      inset: 0;
      background: rgba(12, 10, 8, 0.9);
      backdrop-filter: blur(8px);
      z-index: 3000;
      display: none;
      align-items: center;
      justify-content: center;
      padding: 2rem;
    }
    .drop-overlay.active { display: flex; }
    .drop-box { border: 1.5px dashed var(--gold); background: rgba(26, 22, 18, 0.85); padding: 4rem 3rem; text-align: center; color: #fff; max-width: 560px; width: 100%; }
    .drop-box h2 { font-family: var(--serif); font-size: 2.3rem; color: var(--gold-light); margin-bottom: 0.5rem; }

    /* Header & Switchers */
    header {
      position: sticky;
      top: 0;
      z-index: 100;
      background: rgba(246, 241, 232, 0.88);
      backdrop-filter: blur(16px);
      border-bottom: 1px solid var(--border);
    }

    .nav-container {
      max-width: 1360px;
      margin: 0 auto;
      padding: 0.9rem 2rem;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 1rem;
      flex-wrap: wrap;
    }

    .brand { text-decoration: none; color: var(--ink); }
    .brand-title { font-family: var(--serif); font-size: 1.55rem; font-weight: 700; letter-spacing: 0.14em; }
    .brand-sub { font-size: 0.6rem; letter-spacing: 0.24em; color: var(--gold); font-weight: 600; display: block; margin-top: -4px; }

    nav { display: flex; gap: 1.8rem; align-items: center; }
    nav a {
      text-decoration: none;
      color: var(--ink);
      font-size: 0.78rem;
      font-weight: 500;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      position: relative;
      white-space: nowrap;
    }
    nav a::after { content: ''; position: absolute; bottom: -4px; left: 0; width: 0; height: 1px; background: var(--gold); transition: width 0.25s; }
    nav a:hover::after { width: 100%; }

    .nav-controls {
      display: flex;
      align-items: center;
      gap: 0.75rem;
      flex-wrap: wrap;
    }

    .pill-switch {
      display: inline-flex;
      border: 1px solid var(--border-strong);
      background: rgba(255, 253, 249, 0.7);
      padding: 2px;
    }

    .pill-switch button {
      background: transparent;
      border: none;
      padding: 0.32rem 0.55rem;
      font-size: 0.7rem;
      font-weight: 600;
      letter-spacing: 0.05em;
      cursor: pointer;
      color: var(--muted);
      transition: all 0.2s;
    }

    .pill-switch button.active {
      background: var(--ink);
      color: var(--gold-light);
    }

    .btn-cart {
      background: var(--ink);
      color: #fff;
      border: 1px solid var(--ink);
      padding: 0.55rem 1.15rem;
      font-size: 0.75rem;
      font-weight: 600;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      cursor: pointer;
      display: flex;
      align-items: center;
      gap: 0.5rem;
    }

    .btn-cart:hover { background: var(--crimson); border-color: var(--crimson); }

    .cart-badge {
      background: var(--gold-light);
      color: var(--ink);
      border-radius: 50%;
      width: 20px;
      height: 20px;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      font-size: 0.7rem;
      font-weight: 700;
    }

    /* Hero */
    .hero-wrap {
      position: relative;
      z-index: 1;
      overflow: hidden;
      background:
        radial-gradient(ellipse 65% 55% at 75% 45%, rgba(198, 161, 91, 0.24) 0%, transparent 70%),
        radial-gradient(ellipse 50% 50% at 20% 25%, rgba(240, 199, 206, 0.35) 0%, transparent 70%);
    }

    .hero-watermark {
      position: absolute;
      top: 50%;
      left: -2%;
      transform: translateY(-50%);
      font-family: var(--serif);
      font-size: clamp(8rem, 18vw, 17rem);
      font-style: italic;
      font-weight: 700;
      color: rgba(198, 161, 91, 0.08);
      pointer-events: none;
      white-space: nowrap;
      user-select: none;
      z-index: 0;
    }

    .hero {
      position: relative;
      z-index: 1;
      max-width: 1360px;
      margin: 0 auto;
      padding: 4.2rem 2rem 5.2rem;
      display: grid;
      grid-template-columns: 1.05fr 0.95fr;
      gap: 3.5rem;
      align-items: center;
    }

    .hero-eyebrow {
      display: inline-flex;
      font-size: 0.73rem;
      font-weight: 600;
      letter-spacing: 0.2em;
      text-transform: uppercase;
      color: var(--crimson);
      padding: 0.35rem 0.9rem;
      border: 1px solid rgba(158, 27, 36, 0.25);
      background: rgba(255, 253, 249, 0.65);
      margin-bottom: 1.4rem;
    }

    .hero h1 { font-family: var(--serif); font-size: clamp(2.7rem, 5vw, 4.7rem); line-height: 1.06; font-weight: 600; margin-bottom: 1.5rem; }
    .hero h1 em { font-style: italic; color: var(--crimson); }
    .hero p { font-size: 1.02rem; color: var(--muted); max-width: 530px; margin-bottom: 2.2rem; }
    .hero-ctas { display: flex; flex-wrap: wrap; gap: 1rem; }

    .btn-primary {
      background: linear-gradient(135deg, #1A1715, #0B0A09);
      color: #fff;
      padding: 1rem 2.1rem;
      text-decoration: none;
      font-size: 0.8rem;
      font-weight: 600;
      letter-spacing: 0.14em;
      text-transform: uppercase;
      border: 1px solid var(--ink);
      cursor: pointer;
      box-shadow: 0 10px 24px rgba(18, 16, 14, 0.14);
      transition: all 0.25s;
    }

    .btn-primary:hover { background: linear-gradient(135deg, var(--crimson), #7A1219); border-color: var(--crimson); transform: translateY(-2px); }

    .btn-outline {
      background: rgba(255, 253, 249, 0.6);
      color: var(--ink);
      padding: 1rem 2.1rem;
      text-decoration: none;
      font-size: 0.8rem;
      font-weight: 600;
      letter-spacing: 0.14em;
      text-transform: uppercase;
      border: 1px solid var(--border-strong);
      cursor: pointer;
    }
    .btn-outline:hover { background: var(--ink); color: #fff; border-color: var(--ink); }

    .hero-visual { display: grid; grid-template-columns: 1fr 1fr; gap: 1.4rem; }

    .editorial-photo-card {
      position: relative;
      aspect-ratio: 3/4;
      overflow: hidden;
      padding: 10px;
      background: var(--surface);
      border: 1px solid var(--border-strong);
      box-shadow: 0 24px 50px rgba(32, 24, 14, 0.14);
      cursor: pointer;
    }

    .editorial-photo-inner { position: relative; width: 100%; height: 100%; overflow: hidden; background: #EAE5DC; }
    .editorial-photo-card.offset { transform: translateY(2rem); }
    .editorial-photo-card img { width: 100%; height: 100%; object-fit: cover; object-position: center top; display: block; transition: transform 0.6s ease; }
    .editorial-photo-card:hover img { transform: scale(1.04); }

    .editorial-photo-card .tag {
      position: absolute;
      top: 0.85rem;
      left: 0.85rem;
      background: rgba(255, 253, 249, 0.94);
      color: var(--ink);
      font-size: 0.66rem;
      font-weight: 700;
      letter-spacing: 0.14em;
      padding: 0.3rem 0.7rem;
      text-transform: uppercase;
      border-left: 2px solid var(--gold);
      z-index: 2;
    }

    .editorial-card-info {
      position: absolute;
      bottom: 0.85rem;
      left: 0.85rem;
      right: 0.85rem;
      background: rgba(15, 13, 11, 0.84);
      backdrop-filter: blur(8px);
      color: #fff;
      padding: 0.85rem 1rem;
      border-left: 3px solid var(--gold);
      z-index: 2;
    }

    .editorial-card-info h3 { font-family: var(--serif); font-size: 1.2rem; }
    .editorial-card-info span { font-size: 0.74rem; color: var(--gold-light); }

    .photo-slot-empty {
      position: absolute;
      inset: 0;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      padding: 1.5rem;
      background: linear-gradient(145deg, #F7F2E9 0%, #E9DFCE 100%);
      color: var(--ink);
      cursor: pointer;
    }
    .photo-slot-empty strong { font-family: var(--serif); font-size: 1.45rem; margin-bottom: 0.35rem; }
    .photo-slot-empty span { font-size: 0.8rem; color: var(--muted); margin-bottom: 0.9rem; }
    .photo-slot-empty .slot-btn { background: var(--ink); color: var(--gold-light); padding: 0.45rem 0.95rem; font-size: 0.72rem; text-transform: uppercase; letter-spacing: 0.1em; }

    /* Marquee */
    .marquee-bar {
      position: relative;
      z-index: 1;
      background: linear-gradient(90deg, #110F0D, #1E1914, #110F0D);
      color: var(--gold-light);
      padding: 0.9rem 0;
      overflow: hidden;
      white-space: nowrap;
      border-top: 1px solid rgba(198, 161, 91, 0.4);
      border-bottom: 1px solid rgba(198, 161, 91, 0.4);
    }
    .marquee-track { display: inline-block; animation: marquee 28s linear infinite; font-size: 0.76rem; letter-spacing: 0.24em; text-transform: uppercase; }
    @keyframes marquee { 0% { transform: translateX(0); } 100% { transform: translateX(-50%); } }

    /* Quilted Matelassé Collection Band */
    .collection-band {
      position: relative;
      z-index: 1;
      background-color: #FBF8F2;
      background-image:
        linear-gradient(135deg, rgba(198, 161, 91, 0.065) 25%, transparent 25%),
        linear-gradient(225deg, rgba(198, 161, 91, 0.065) 25%, transparent 25%),
        linear-gradient(45deg, rgba(198, 161, 91, 0.045) 25%, transparent 25%),
        linear-gradient(315deg, rgba(198, 161, 91, 0.045) 25%, #FBF8F2 25%);
      background-position: 28px 0, 28px 0, 0 0, 0 0;
      background-size: 56px 56px;
      border-bottom: 1px solid var(--border);
    }

    section.inner-section { max-width: 1360px; margin: 0 auto; padding: 5.5rem 2rem; position: relative; z-index: 1; }

    .section-header {
      display: flex;
      justify-content: space-between;
      align-items: flex-end;
      flex-wrap: wrap;
      gap: 1.5rem;
      margin-bottom: 2.5rem;
      border-bottom: 1px solid var(--border);
      padding-bottom: 1.5rem;
    }

    .section-header h2 { font-family: var(--serif); font-size: clamp(2.1rem, 3.6vw, 3.1rem); font-weight: 600; line-height: 1.1; }
    .section-header p { color: var(--muted); max-width: 500px; font-size: 0.95rem; }

    .rate-banner {
      display: inline-flex;
      align-items: center;
      gap: 0.75rem;
      padding: 0.45rem 1rem;
      margin-bottom: 1.8rem;
      background: rgba(255, 253, 249, 0.85);
      border: 1px solid var(--border);
      font-size: 0.78rem;
      color: var(--muted);
    }

    .filters { display: flex; flex-wrap: wrap; gap: 0.75rem; margin-bottom: 2.5rem; }
    .filter-btn {
      background: rgba(255, 253, 249, 0.85);
      border: 1px solid var(--border);
      padding: 0.58rem 1.25rem;
      font-size: 0.76rem;
      font-weight: 600;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      cursor: pointer;
      color: var(--muted);
    }
    .filter-btn.active, .filter-btn:hover { background: var(--ink); color: var(--gold-light); border-color: var(--ink); }

    .product-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(290px, 1fr)); gap: 2.2rem; }

    .product-card {
      background: var(--surface);
      border: 1px solid var(--border);
      padding: 10px;
      display: flex;
      flex-direction: column;
      box-shadow: 0 12px 30px rgba(32, 24, 14, 0.05);
      transition: transform 0.35s ease, box-shadow 0.35s ease, border-color 0.35s ease;
    }
    .product-card:hover { transform: translateY(-7px); border-color: var(--gold); box-shadow: 0 24px 48px rgba(32, 24, 14, 0.12); }

    .product-photo-wrap { position: relative; aspect-ratio: 3/4; overflow: hidden; background: #EAE6DF; border: 1px solid rgba(0,0,0,0.06); cursor: pointer; }
    .product-photo-wrap img { width: 100%; height: 100%; object-fit: cover; object-position: center top; display: block; transition: transform 0.55s ease; }
    .product-card:hover .product-photo-wrap img { transform: scale(1.04); }

    .edition-pill {
      position: absolute;
      top: 0.85rem;
      left: 0.85rem;
      background: rgba(15, 13, 11, 0.86);
      color: var(--gold-light);
      font-size: 0.64rem;
      font-weight: 700;
      letter-spacing: 0.12em;
      padding: 0.32rem 0.7rem;
      text-transform: uppercase;
      border: 1px solid rgba(198, 161, 91, 0.45);
      z-index: 2;
    }
    .edition-pill.one-of-one { background: var(--crimson); color: #fff; border-color: rgba(255,255,255,0.3); }

    .card-photo-tools { position: absolute; bottom: 0.8rem; right: 0.8rem; display: flex; gap: 0.4rem; z-index: 3; }
    .swap-photo-btn { background: rgba(255, 253, 249, 0.94); color: var(--ink); border: 1px solid rgba(180, 152, 102, 0.5); padding: 0.35rem 0.65rem; font-size: 0.7rem; font-weight: 600; cursor: pointer; }
    .swap-photo-btn.selected-swap { background: var(--gold); border-color: var(--ink); }

    .product-body { padding: 1.25rem 0.65rem 0.65rem; display: flex; flex-direction: column; flex: 1; }
    .product-category { font-size: 0.68rem; text-transform: uppercase; letter-spacing: 0.14em; color: var(--gold); font-weight: 700; margin-bottom: 0.3rem; }
    .product-title { font-family: var(--serif); font-size: 1.38rem; font-weight: 700; line-height: 1.24; margin-bottom: 0.5rem; }
    .product-desc { font-size: 0.85rem; color: var(--muted); margin-bottom: 1.2rem; flex: 1; }

    .product-footer { display: flex; align-items: center; justify-content: space-between; padding-top: 0.95rem; border-top: 1px solid var(--border); gap: 0.5rem; }
    .product-price { font-weight: 700; font-size: 1rem; }
    .product-subprice { display: block; font-size: 0.7rem; color: var(--muted); font-weight: 400; }

    .btn-add { background: var(--ink); color: #fff; border: none; padding: 0.55rem 1rem; font-size: 0.72rem; font-weight: 600; letter-spacing: 0.1em; text-transform: uppercase; cursor: pointer; white-space: nowrap; }
    .btn-add:hover { background: var(--crimson); }

    /* Atelier Velvet Noir */
    .atelier-section {
      position: relative;
      z-index: 1;
      background-color: #0D0B0A;
      background-image:
        radial-gradient(circle at 22% 45%, rgba(198, 161, 91, 0.16) 0%, transparent 48%),
        radial-gradient(circle at 82% 20%, rgba(158, 27, 36, 0.18) 0%, transparent 45%),
        linear-gradient(160deg, #14110F 0%, #090807 100%);
      color: #FAF6EE;
      padding: 6rem 2rem;
      border-top: 1px solid rgba(198, 161, 91, 0.35);
      border-bottom: 1px solid rgba(198, 161, 91, 0.35);
    }

    .atelier-inner { max-width: 1360px; margin: 0 auto; display: grid; grid-template-columns: 0.95fr 1.2fr; gap: 4rem; align-items: center; }

    .atelier-preview {
      background: linear-gradient(145deg, #1C1814, #12100E);
      border: 1px solid rgba(198, 161, 91, 0.35);
      padding: 1.75rem;
      position: relative;
      box-shadow: 0 30px 70px rgba(0, 0, 0, 0.6);
    }

    .atelier-preview::before, .atelier-preview::after { content: ""; position: absolute; width: 24px; height: 24px; border-color: var(--gold); border-style: solid; pointer-events: none; }
    .atelier-preview::before { top: -6px; left: -6px; border-width: 2px 0 0 2px; }
    .atelier-preview::after { bottom: -6px; right: -6px; border-width: 0 2px 2px 0; }

    .atelier-photo-frame { aspect-ratio: 3/4; max-height: 500px; width: 100%; margin: 0 auto 1.25rem; position: relative; overflow: hidden; background: #181512; border: 1px solid rgba(255,255,255,0.08); }
    .atelier-photo-frame img { width: 100%; height: 100%; object-fit: cover; object-position: center top; display: block; }
    .atelier-tint-overlay { position: absolute; inset: 0; mix-blend-mode: soft-light; opacity: 0.35; pointer-events: none; }

    .monogram-badge { position: absolute; bottom: 1rem; right: 1rem; background: rgba(14, 12, 10, 0.88); border: 1px solid var(--gold); color: var(--gold-light); padding: 0.4rem 0.9rem; font-family: var(--serif); font-style: italic; font-size: 1rem; }
    .detail-stamp { position: absolute; top: 1rem; left: 1rem; background: rgba(14, 12, 10, 0.84); color: #fff; padding: 0.35rem 0.8rem; font-size: 0.72rem; letter-spacing: 0.08em; text-transform: uppercase; border-left: 3px solid var(--gold); }

    .atelier-controls h2 { font-family: var(--serif); font-size: clamp(2.1rem, 3.6vw, 3.2rem); margin-bottom: 0.75rem; }
    .atelier-controls > p { color: #BFB7AA; margin-bottom: 2rem; }
    .control-group { margin-bottom: 1.5rem; }
    .control-label { display: block; font-size: 0.74rem; text-transform: uppercase; letter-spacing: 0.16em; color: var(--gold-light); margin-bottom: 0.7rem; font-weight: 600; }

    .option-pills { display: flex; flex-wrap: wrap; gap: 0.6rem; }
    .opt-btn { background: rgba(255,255,255,0.04); color: #E2DFD9; border: 1px solid rgba(198,161,91,0.28); padding: 0.55rem 1rem; font-size: 0.82rem; cursor: pointer; }
    .opt-btn.active { background: var(--gold-light); color: #111; border-color: var(--gold-light); font-weight: 700; }

    .color-swatches { display: flex; gap: 0.85rem; flex-wrap: wrap; }
    .swatch { width: 38px; height: 38px; border-radius: 50%; border: 2px solid transparent; cursor: pointer; }
    .swatch.active { transform: scale(1.14); border-color: #fff; box-shadow: 0 0 0 2px var(--gold); }

    .atelier-inputs { display: grid; grid-template-columns: 1fr 1fr; gap: 1rem; margin-bottom: 1.8rem; }
    .atelier-inputs input, .atelier-inputs select { width: 100%; background: rgba(255,255,255,0.05); border: 1px solid rgba(198,161,91,0.32); color: #fff; padding: 0.75rem 1rem; font-size: 0.88rem; }
    .atelier-inputs select option { background: #1A1714; color: #fff; }

    .atelier-summary { display: flex; justify-content: space-between; align-items: center; padding-top: 1.5rem; border-top: 1px solid rgba(198,161,91,0.25); flex-wrap: wrap; gap: 1rem; }

    /* Lookbook Band */
    .lookbook-band {
      position: relative;
      z-index: 1;
      background:
        radial-gradient(circle at 80% 30%, rgba(198, 161, 91, 0.16) 0%, transparent 50%),
        linear-gradient(180deg, #EFE7D9 0%, #F7F2E8 100%);
    }

    .lookbook-grid { display: grid; grid-template-columns: repeat(5, 1fr); gap: 1.15rem; }
    .lookbook-photo { position: relative; aspect-ratio: 3/4; overflow: hidden; padding: 7px; background: var(--surface); border: 1px solid var(--border); box-shadow: 0 10px 25px rgba(32, 24, 14, 0.08); cursor: pointer; }
    .lookbook-photo.featured { grid-column: span 2; grid-row: span 2; aspect-ratio: auto; }
    .lookbook-photo img { width: 100%; height: 100%; object-fit: cover; object-position: center top; transition: transform 0.5s ease; }
    .lookbook-photo:hover img { transform: scale(1.04); }
    .lookbook-caption { position: absolute; inset: auto 7px 7px 7px; padding: 0.9rem; background: linear-gradient(transparent, rgba(12, 10, 8, 0.88)); color: #fff; font-size: 0.76rem; z-index: 2; }

    /* Modals & Cart */
    .modal-backdrop, .drawer-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(10, 8, 6, 0.75);
      backdrop-filter: blur(4px);
      z-index: 1200;
      display: none;
      align-items: center;
      justify-content: center;
      padding: 1.5rem;
    }
    .drawer-backdrop { justify-content: flex-end; padding: 0; }
    .modal-backdrop.open, .drawer-backdrop.open { display: flex; }

    .quick-modal { background: var(--surface); max-width: 880px; width: 100%; display: grid; grid-template-columns: 1fr 1fr; overflow: hidden; position: relative; max-height: 90vh; border: 1px solid var(--gold); }
    .quick-modal-img { background: #111; max-height: 90vh; position: relative; }
    .quick-modal-img img { width: 100%; height: 100%; object-fit: cover; object-position: center top; display: block; }
    .quick-modal-body { padding: 2.4rem; display: flex; flex-direction: column; justify-content: center; overflow-y: auto; }

    .cart-drawer { width: 100%; max-width: 440px; background: var(--bg); height: 100%; display: flex; flex-direction: column; padding: 2rem; border-left: 1px solid var(--gold); }
    .drawer-header { display: flex; justify-content: space-between; align-items: center; border-bottom: 1px solid var(--border); padding-bottom: 1rem; margin-bottom: 1.5rem; }
    .drawer-header h3 { font-family: var(--serif); font-size: 1.7rem; }
    .close-btn { background: none; border: none; font-size: 1.7rem; cursor: pointer; color: var(--ink); line-height: 1; }
    .cart-items { flex: 1; overflow-y: auto; display: flex; flex-direction: column; gap: 1rem; }

    .cart-item { background: var(--surface); border: 1px solid var(--border); padding: 0.85rem; display: flex; justify-content: space-between; gap: 0.9rem; align-items: center; }
    .cart-item img { width: 58px; height: 74px; object-fit: cover; object-position: center top; border: 1px solid var(--border); }
    .cart-item-info { flex: 1; }
    .cart-item-info h4 { font-family: var(--serif); font-size: 1.08rem; }
    .cart-item-info small { color: var(--muted); display: block; font-size: 0.76rem; }
    .qty-controls { display: flex; align-items: center; gap: 0.5rem; margin-top: 0.4rem; }
    .qty-controls button { width: 24px; height: 24px; border: 1px solid var(--border); background: #fff; cursor: pointer; }
    .drawer-footer { border-top: 1px solid var(--border); padding-top: 1.25rem; margin-top: 1rem; }
    .promo-row { display: flex; gap: 0.5rem; margin-bottom: 1rem; }
    .promo-row input { flex: 1; padding: 0.6rem 0.8rem; border: 1px solid var(--border); font-size: 0.82rem; background: #fff; }
    .total-row { display: flex; justify-content: space-between; font-weight: 700; font-size: 1.1rem; margin-bottom: 1rem; }

    footer {
      position: relative;
      z-index: 1;
      background: radial-gradient(circle at 50% 0%, #1C1712 0%, #090807 70%);
      color: #EAE6DF;
      padding: 4.5rem 2rem 2rem;
      border-top: 1px solid rgba(198, 161, 91, 0.35);
    }

    .footer-grid { max-width: 1360px; margin: 0 auto; display: grid; grid-template-columns: 1.5fr 1fr 1fr 1.2fr; gap: 3rem; margin-bottom: 3rem; }
    .footer-grid h4 { font-family: var(--serif); font-size: 1.35rem; margin-bottom: 1rem; color: var(--gold-light); }
    .footer-grid p, .footer-grid li { font-size: 0.88rem; color: #A8A095; list-style: none; margin-bottom: 0.5rem; }
    .footer-bottom { max-width: 1360px; margin: 0 auto; padding-top: 1.5rem; border-top: 1px solid rgba(198,161,91,0.18); display: flex; justify-content: space-between; font-size: 0.78rem; color: #7C756B; flex-wrap: wrap; gap: 1rem; }

    .toast {
      position: fixed;
      bottom: 2rem;
      left: 50%;
      transform: translateX(-50%) translateY(100px);
      background: var(--ink);
      color: #fff;
      padding: 0.9rem 1.8rem;
      font-size: 0.85rem;
      z-index: 2500;
      border-left: 4px solid var(--gold);
      transition: transform 0.35s ease;
    }
    .toast.show { transform: translateX(-50%) translateY(0); }

    @media (max-width: 1080px) {
      nav { display: none; }
    }
    @media (max-width: 980px) {
      .hero, .atelier-inner, .quick-modal { grid-template-columns: 1fr; }
      .lookbook-grid { grid-template-columns: repeat(2, 1fr); }
      .lookbook-photo.featured { grid-column: span 2; grid-row: span 1; aspect-ratio: 3/4; }
      .footer-grid { grid-template-columns: 1fr 1fr; }
      .luxury-guides { display: none; }
    }
    @media (max-width: 580px) {
      .lookbook-grid, .footer-grid, .atelier-inputs { grid-template-columns: 1fr; }
      .lookbook-photo.featured { grid-column: span 1; }
    }
  </style>
</head>
<body>

  <div class="luxury-guides"></div>

  <!-- Drag & Drop Overlay -->
  <div class="drop-overlay" id="drop-overlay">
    <div class="drop-box">
      <h2 data-i18n="dropTitle">Thả 10 Ảnh Của Bạn Vào Đây</h2>
      <p data-i18n="dropDesc">Hệ thống sẽ gắn tự động 10 ảnh vào đúng 10 vị trí đã thiết kế sẵn.</p>
    </div>
  </div>

  <!-- Photo Loader & Exporter Bar -->
  <div class="photo-manager-bar" id="manager-bar">
    <span id="photo-status-text"></span>
    <div class="photo-manager-actions">
      <input type="file" id="bulk-photo-input" accept="image/*" multiple style="display:none;" onchange="handleBulkUpload(this.files)">
      <input type="file" id="single-photo-input" accept="image/*" style="display:none;" onchange="handleSingleUpload(this.files)">
      <button class="btn-mini" onclick="document.getElementById('bulk-photo-input').click()" data-i18n="btnSelect10">1. Chọn 10 Ảnh</button>
      <button class="btn-mini export" onclick="exportStandaloneHTML()" data-i18n="btnExport">2. Xuất File Web Đã Ghép Sẵn (.html)</button>
      <button class="btn-mini ghost" onclick="resetPhotos()" data-i18n="btnReset">Xóa Ảnh</button>
    </div>
  </div>

  <!-- Header -->
  <header>
    <div class="nav-container">
      <a href="#" class="brand">
        <span class="brand-title">MAISON MARGUERITE</span>
        <span class="brand-sub" data-i18n="brandSub">ATELIER THIẾT KẾ &amp; ĐỘC BẢN 1-OF-1</span>
      </a>

      <nav>
        <a href="#collections" data-i18n="navCol">Bộ Sưu Tập</a>
        <a href="#atelier" data-i18n="navAtelier">Thiết Kế Riêng</a>
        <a href="#lookbook" data-i18n="navLook">Lookbook</a>
        <a href="#contact" data-i18n="navVip">Lịch Hẹn VIP</a>
      </nav>

      <div class="nav-controls">
        <!-- Language Switcher (VI / ZH-TW / EN) -->
        <div class="pill-switch" title="Language / 語言 / Ngôn ngữ">
          <button class="lang-btn active" data-lang="vi" onclick="setLanguage('vi')">VI</button>
          <button class="lang-btn" data-lang="zh-TW" onclick="setLanguage('zh-TW')">繁中</button>
          <button class="lang-btn" data-lang="en" onclick="setLanguage('en')">EN</button>
        </div>

        <!-- Currency Switcher (VND / TWD / USD) -->
        <div class="pill-switch" title="Currency / 幣別 / Tiền tệ">
          <button class="curr-btn active" data-curr="VND" onclick="setCurrency('VND')">₫ VND</button>
          <button class="curr-btn" data-curr="TWD" onclick="setCurrency('TWD')">NT$ TWD</button>
          <button class="curr-btn" data-curr="USD" onclick="setCurrency('USD')">$ USD</button>
        </div>

        <button class="btn-cart" onclick="toggleCart()">
          <span data-i18n="btnBag">Túi Hàng</span> <span class="cart-badge" id="cart-count">0</span>
        </button>
      </div>
    </div>
  </header>

  <!-- Hero -->
  <div class="hero-wrap">
    <div class="hero-watermark">Marguerite</div>
    <section class="hero">
      <div>
        <span class="hero-eyebrow" data-i18n="heroEyebrow">★ Limited Couture • Haute Atelier 2026</span>
        <h1 id="hero-h1">Nghệ Thuật <em>Độc Bản</em> — Phá Vỡ Mọi Khuôn Mẫu</h1>
        <p data-i18n="heroDesc">
          Bộ sưu tập thời trang độc quyền kết hợp giữa Tweed ngọc trai, áo lông đỏ bìa Vogue, hoa hồng 3D thủ công, áo da ngọc lam và vest hai hàng khuy cổ điển — mỗi thiết kế chỉ tồn tại giới hạn hoặc 1-of-1.
        </p>
        <div class="hero-ctas">
          <a href="#collections" class="btn-primary" data-i18n="ctaCol">Xem 10 Thiết Kế</a>
          <a href="#atelier" class="btn-outline" data-i18n="ctaAtelier">Tự Thiết Kế Mẫu Riêng</a>
        </div>
      </div>

      <div class="hero-visual">
        <div class="editorial-photo-card offset" onclick="userPhotos[1] ? openQuickView(1) : triggerSingleSwap(1)">
          <div class="editorial-photo-inner">
            <span class="tag" data-i18n="heroTag1">Ảnh 01 / Pearl Tweed</span>
            <div id="hero-media-1" style="width:100%; height:100%;"></div>
            <div class="editorial-card-info">
              <h3 data-i18n="heroCard1Title">Tweed Hồng Ngọc Trai</h3>
              <span data-i18n="heroCard1Sub">Kính Tròng Vàng &amp; Ghim Hoa Cúc</span>
            </div>
          </div>
        </div>

        <div class="editorial-photo-card" onclick="userPhotos[2] ? openQuickView(2) : triggerSingleSwap(2)">
          <div class="editorial-photo-inner">
            <span class="tag" data-i18n="heroTag2">Ảnh 02 / Vogue Edition</span>
            <div id="hero-media-2" style="width:100%; height:100%;"></div>
            <div class="editorial-card-info">
              <h3 data-i18n="heroCard2Title">Lông Đỏ Avant-Garde</h3>
              <span data-i18n="heroCard2Sub">Phiên Bản Độc Bản 1-of-1</span>
            </div>
          </div>
        </div>
      </div>
    </section>
  </div>

  <!-- Marquee -->
  <div class="marquee-bar">
    <div class="marquee-track" id="marquee-track"></div>
  </div>

  <!-- 10 Products -->
  <div class="collection-band" id="collections">
    <section class="inner-section">
      <div class="section-header">
        <div>
          <span class="uppercase" style="font-size:0.75rem; color:var(--crimson); font-weight:700;" data-i18n="colEyebrow">Exclusive Drops</span>
          <h2 data-i18n="colTitle">10 Thiết Kế Độc Quyền</h2>
        </div>
        <p data-i18n="colDesc">Mỗi ô được ghép chuẩn theo 10 ảnh của bạn. Bạn có thể chuyển đổi linh hoạt giữa tiền Việt (VND), Đài tệ (TWD) và Đô la Mỹ (USD).</p>
      </div>

      <div class="rate-banner" id="rate-banner"></div>

      <div class="filters">
        <button class="filter-btn active" data-filter="all" data-i18n="filterAll">Tất Cả (10)</button>
        <button class="filter-btn" data-filter="couture" data-i18n="filterCouture">Haute Couture</button>
        <button class="filter-btn" data-filter="tailoring" data-i18n="filterSuit">May Đo / Suit</button>
        <button class="filter-btn" data-filter="street" data-i18n="filterStreet">Street Luxe</button>
        <button class="filter-btn" data-filter="knitwear" data-i18n="filterKnit">Len &amp; Tweed</button>
      </div>

      <div class="product-grid" id="product-grid"></div>
    </section>
  </div>

  <!-- Bespoke Studio -->
  <section class="atelier-section" id="atelier">
    <div class="atelier-inner">
      <div class="atelier-preview">
        <div class="atelier-photo-frame">
          <div id="atelier-media-holder" style="width:100%; height:100%;"></div>
          <div class="atelier-tint-overlay" id="atelier-tint"></div>
          <div class="detail-stamp" id="detail-stamp"></div>
          <div class="monogram-badge" id="monogram-preview">G.D — Edition 1/1</div>
        </div>
        <div style="display:flex; justify-content:space-between; align-items:center;">
          <div>
            <small class="uppercase" style="color:var(--gold-light); font-size:0.7rem;" data-i18n="studioPreviewLbl">Mẫu Đang Cấu Hình</small>
            <h4 class="serif" id="custom-summary-title" style="font-size:1.4rem; color:#fff;"></h4>
          </div>
          <span style="background:var(--gold); color:#111; padding:0.3rem 0.7rem; font-size:0.7rem; font-weight:700;" data-i18n="badge1of1">ĐỘC BẢN 1/1</span>
        </div>
      </div>

      <div class="atelier-controls">
        <span class="uppercase" style="font-size:0.75rem; color:var(--gold-light); font-weight:700;" data-i18n="studioEyebrow">Bespoke Design Studio</span>
        <h2 data-i18n="studioTitle">Đặt May Riêng Theo Bộ Ảnh Của Bạn</h2>
        <p data-i18n="studioDesc">Chọn mẫu gốc từ bộ ảnh bên cạnh, tùy biến tông màu, chi tiết đính kết thủ công và thêu tên riêng để tạo ra tác phẩm duy nhất.</p>

        <div class="control-group">
          <span class="control-label" data-i18n="step1">1. Chọn Mẫu Gốc Trong 10 Ảnh</span>
          <div class="option-pills" id="silhouette-options"></div>
        </div>

        <div class="control-group">
          <span class="control-label" data-i18n="step2">2. Chọn Tông Màu Vải Chủ Đạo</span>
          <div class="color-swatches" id="color-options"></div>
        </div>

        <div class="control-group">
          <span class="control-label" data-i18n="step3">3. Chi Tiết Đính Kết Thủ Công</span>
          <div class="option-pills" id="detail-options"></div>
        </div>

        <div class="atelier-inputs">
          <div>
            <span class="control-label" data-i18n="step4">4. Thêu Tên / Ký Hiệu Riêng</span>
            <input type="text" id="custom-monogram" maxlength="14" placeholder="VD: G.D 88" oninput="updateCustomPreview()">
          </div>
          <div>
            <span class="control-label" data-i18n="step5">5. Kích Cỡ / Đo Riêng</span>
            <select id="custom-size"></select>
          </div>
        </div>

        <div class="atelier-summary">
          <div>
            <small style="color:#BFB7AA; display:block;" data-i18n="estPriceLbl">Chi phí chế tác độc bản dự kiến</small>
            <strong class="serif" id="custom-price" style="font-size:2rem; color:var(--gold-light);"></strong>
          </div>
          <button class="btn-primary" style="background:linear-gradient(135deg, var(--gold-light), var(--gold)); color:#111; border-color:var(--gold);" onclick="addCustomDesignToCart()" data-i18n="btnOrderBespoke">
            Đặt Chế Tác Độc Bản
          </button>
        </div>
      </div>
    </div>
  </section>

  <!-- Magazine Bento Lookbook -->
  <div class="lookbook-band" id="lookbook">
    <section class="inner-section">
      <div class="section-header">
        <div>
          <span class="uppercase" style="font-size:0.75rem; color:var(--crimson); font-weight:700;" data-i18n="lbEyebrow">Editorial Archive</span>
          <h2 data-i18n="lbTitle">Tạp Chí Lookbook 10 Diện Mạo</h2>
        </div>
        <p data-i18n="lbDesc">Bố cục tạp chí tôn vinh những bức ảnh nổi bật nhất (Vogue, ELLE, sân khấu &amp; street style).</p>
      </div>
      <div class="lookbook-grid" id="lookbook-grid"></div>
    </section>
  </div>

  <!-- Footer -->
  <footer id="contact">
    <div class="footer-grid">
      <div>
        <h4 style="letter-spacing:0.12em;">MAISON MARGUERITE</h4>
        <p data-i18n="footerBio">Ngôi nhà thiết kế thời trang độc quyền, tôn vinh cái tôi nghệ sĩ và nghệ thuật may đo thủ công không giới hạn.</p>
      </div>
      <div>
        <h4 data-i18n="footerShowroom">Showroom &amp; Atelier</h4>
        <ul>
          <li data-i18n="addr1">Taipei • Xinyi Breeze Couture Salon</li>
          <li data-i18n="addr2">TP. Hồ Chí Minh • 88 Đồng Khởi, Q.1</li>
          <li data-i18n="addr3">Global Private Shipping (VND / TWD / USD)</li>
        </ul>
      </div>
      <div>
        <h4 data-i18n="footerSvc">Dịch Vụ Đặc Quyền</h4>
        <ul>
          <li data-i18n="svc1">May đo 1-of-1 theo số đo</li>
          <li data-i18n="svc2">Chứng thư sở hữu độc bản</li>
          <li data-i18n="svc3">Bảo dưỡng Tweed &amp; Da trọn đời</li>
          <li><span data-i18n="svc4">Mã ưu đãi thành viên:</span> <strong style="color:var(--gold-light)">VIPDAISY</strong></li>
        </ul>
      </div>
      <div>
        <h4 data-i18n="footerVip">Đặt Lịch Tư Vấn Riêng</h4>
        <form onsubmit="event.preventDefault(); showToast(t('toastVip')); this.reset();" style="display:flex; gap:0.5rem;">
          <input type="email" id="vip-email" required placeholder="Email..." style="flex:1; padding:0.65rem; background:#1B1714; border:1px solid rgba(198,161,91,0.3); color:#fff;">
          <button type="submit" style="padding:0.65rem 1rem; background:var(--gold); color:#111; border:none; font-weight:700; cursor:pointer;" data-i18n="btnSend">Gửi</button>
        </form>
      </div>
    </div>
    <div class="footer-bottom">
      <span>© 2026 MAISON MARGUERITE ATELIER. All Rights Reserved.</span>
      <span data-i18n="footerTag">Trilingual Edition (VI / 繁中 / EN) • Multi-Currency (VND / TWD / USD)</span>
    </div>
  </footer>

  <!-- Quick View Modal -->
  <div class="modal-backdrop" id="quick-modal-backdrop" onclick="if(event.target===this) closeQuickView()">
    <div class="quick-modal">
      <div class="quick-modal-img" id="qv-media-holder"></div>
      <div class="quick-modal-body">
        <button class="close-btn" style="position:absolute; top:1rem; right:1.2rem;" onclick="closeQuickView()">&times;</button>
        <span class="uppercase" id="qv-cat" style="font-size:0.72rem; color:var(--crimson); font-weight:700;"></span>
        <h2 class="serif" id="qv-title" style="font-size:2rem; margin:0.4rem 0;"></h2>
        <p id="qv-edition" style="font-size:0.8rem; font-weight:600; color:var(--gold); margin-bottom:1rem;"></p>
        <p id="qv-desc" style="color:var(--muted); font-size:0.95rem; margin-bottom:1.5rem;"></p>
        <div style="margin-bottom:1.5rem;">
          <strong id="qv-price" class="serif" style="font-size:1.8rem;"></strong>
          <small id="qv-alt-prices" style="display:block; color:var(--muted); font-size:0.8rem; margin-top:0.25rem;"></small>
        </div>
        <button class="btn-primary" id="qv-add-btn" data-i18n="btnAddBagModal">Thêm Thiết Kế Này Vào Túi</button>
      </div>
    </div>
  </div>

  <!-- Cart Drawer -->
  <div class="drawer-backdrop" id="cart-backdrop" onclick="if(event.target===this) toggleCart()">
    <div class="cart-drawer">
      <div class="drawer-header">
        <h3 data-i18n="cartTitle">Túi Hàng Độc Quyền</h3>
        <button class="close-btn" onclick="toggleCart()">&times;</button>
      </div>
      <div class="cart-items" id="cart-items"></div>
      <div class="drawer-footer">
        <div class="promo-row">
          <input type="text" id="promo-input" placeholder="VIPDAISY (-10%)">
          <button class="btn-outline" style="padding:0.5rem 1rem;" onclick="applyPromo()" data-i18n="btnApply">Áp Dụng</button>
        </div>
        <div class="total-row">
          <span data-i18n="cartTotalLbl">Tổng Thanh Toán</span>
          <span id="cart-total">0 ₫</span>
        </div>
        <button class="btn-primary" style="width:100%;" onclick="checkout()" data-i18n="btnCheckout">Xác Nhận Đặt Hàng Độc Quyền</button>
      </div>
    </div>
  </div>

  <div class="toast" id="toast"></div>

  <script>
    // Exchange Rates anchored to 1 VND base:
    // 1 USD ≈ 25,870 VND | 1 TWD ≈ 788 VND
    const CURRENCIES = {
      VND: { rate: 1, symbol: "₫", label: "VND" },
      TWD: { rate: 1 / 788, symbol: "NT$", label: "TWD" },
      USD: { rate: 1 / 25870, symbol: "$", label: "USD" }
    };

    let currentLang = "vi";
    let currentCurr = "VND";

    const I18N = {
      vi: {
        dropTitle: "Thả 10 Ảnh Của Bạn Vào Đây",
        dropDesc: "Hệ thống sẽ gắn tự động 10 ảnh vào đúng 10 vị trí đã thiết kế sẵn.",
        btnSelect10: "1. Chọn 10 Ảnh",
        btnExport: "2. Xuất File Web Đã Ghép Sẵn (.html)",
        btnReset: "Xóa Ảnh",
        brandSub: "ATELIER THIẾT KẾ & ĐỘC BẢN 1-OF-1",
        navCol: "Bộ Sưu Tập",
        navAtelier: "Thiết Kế Riêng",
        navLook: "Lookbook",
        navVip: "Lịch Hẹn VIP",
        btnBag: "Túi Hàng",
        heroEyebrow: "★ Limited Couture • Haute Atelier 2026",
        heroH1: "Nghệ Thuật <em>Độc Bản</em> — Phá Vỡ Mọi Khuôn Mẫu",
        heroDesc: "Bộ sưu tập thời trang độc quyền kết hợp giữa Tweed ngọc trai, áo lông đỏ bìa Vogue, hoa hồng 3D thủ công, áo da ngọc lam và vest hai hàng khuy cổ điển — mỗi thiết kế chỉ tồn tại giới hạn hoặc 1-of-1.",
        ctaCol: "Xem 10 Thiết Kế",
        ctaAtelier: "Tự Thiết Kế Mẫu Riêng",
        heroTag1: "Ảnh 01 / Pearl Tweed",
        heroCard1Title: "Tweed Hồng Ngọc Trai",
        heroCard1Sub: "Kính Tròng Vàng & Ghim Hoa Cúc",
        heroTag2: "Ảnh 02 / Vogue Edition",
        heroCard2Title: "Lông Đỏ Avant-Garde",
        heroCard2Sub: "Phiên Bản Độc Bản 1-of-1",
        marquee: "✦ BỘ SƯU TẬP 10 THIẾT KẾ ĐỘC QUYỀN ✦ QUY ĐỔI LINH HOẠT VND / TWD / USD ✦ HỖ TRỢ TIẾNG VIỆT • 繁體中文 • ENGLISH ✦ CHẾ TÁC BESPOKE 1-OF-1 ✦ ",
        colEyebrow: "Exclusive Drops",
        colTitle: "10 Thiết Kế Độc Quyền",
        colDesc: "Mỗi ô được ghép chuẩn theo 10 ảnh của bạn. Bạn có thể quy đổi giá trực tiếp sang Tiền Việt (VND), Đài tệ (TWD) hoặc Đô la Mỹ (USD).",
        rateNote: "Tỷ giá tham chiếu trực tiếp: <strong>1 USD ≈ 25.870 ₫</strong> &nbsp;•&nbsp; <strong>1 TWD (Đài tệ) ≈ 788 ₫</strong>",
        filterAll: "Tất Cả (10)",
        filterCouture: "Haute Couture",
        filterSuit: "May Đo / Suit",
        filterStreet: "Street Luxe",
        filterKnit: "Len & Tweed",
        btnAdd: "Thêm Vào Túi",
        btnAddBagModal: "Thêm Thiết Kế Này Vào Túi",
        btnSwap: "⇄ Đổi chỗ",
        btnSwapping: "Đang chọn...",
        btnChangeImg: "📷 Thay",
        photoLabel: "Ảnh",
        selectPhoto: "+ Chọn Ảnh",
        studioPreviewLbl: "Mẫu Đang Cấu Hình",
        badge1of1: "ĐỘC BẢN 1/1",
        studioEyebrow: "Bespoke Design Studio",
        studioTitle: "Đặt May Riêng Theo Bộ Ảnh Của Bạn",
        studioDesc: "Chọn mẫu gốc từ bộ ảnh bên cạnh, tùy biến tông màu, chi tiết đính kết thủ công và thêu tên riêng để tạo ra tác phẩm duy nhất.",
        step1: "1. Chọn Mẫu Gốc Trong 10 Ảnh",
        step2: "2. Chọn Tông Màu Vải Chủ Đạo",
        step3: "3. Chi Tiết Đính Kết Thủ Công",
        step4: "4. Thêu Tên / Ký Hiệu Riêng",
        step5: "5. Kích Cỡ / Đo Riêng",
        monogramPlaceholder: "VD: G.D 88",
        estPriceLbl: "Chi phí chế tác độc bản dự kiến",
        btnOrderBespoke: "Đặt Chế Tác Độc Bản",
        lbEyebrow: "Editorial Archive",
        lbTitle: "Tạp Chí Lookbook 10 Diện Mạo",
        lbDesc: "Bố cục tạp chí tôn vinh những bức ảnh nổi bật nhất (Vogue, ELLE, sân khấu & street style).",
        footerBio: "Ngôi nhà thiết kế thời trang độc quyền, tôn vinh cái tôi nghệ sĩ và nghệ thuật may đo thủ công không giới hạn.",
        footerShowroom: "Showroom & Atelier",
        addr1: "Đài Bắc • Xinyi Breeze Couture Salon",
        addr2: "TP. Hồ Chí Minh • 88 Đồng Khởi, Q.1",
        addr3: "Giao hàng toàn cầu (VND / TWD / USD)",
        footerSvc: "Dịch Vụ Đặc Quyền",
        svc1: "May đo 1-of-1 theo số đo",
        svc2: "Chứng thư sở hữu độc bản",
        svc3: "Bảo dưỡng Tweed & Da trọn đời",
        svc4: "Mã ưu đãi thành viên:",
        footerVip: "Đặt Lịch Tư Vấn Riêng",
        emailPlaceholder: "Email của bạn...",
        btnSend: "Gửi",
        footerTag: "Đa ngôn ngữ (VI / 繁中 / EN) • Đa tiền tệ (VND / TWD / USD)",
        cartTitle: "Túi Hàng Độc Quyền",
        cartEmpty: "Túi hàng độc quyền của bạn đang trống.",
        promoPlaceholder: "Nhập mã VIPDAISY (-10%)",
        btnApply: "Áp Dụng",
        cartTotalLbl: "Tổng Thanh Toán",
        btnCheckout: "Xác Nhận Đặt Hàng Độc Quyền",
        statusReady: "📷 <strong>Sẵn sàng ghép 10 ảnh của bạn:</strong> Kéo thả cả 10 ảnh vào web hoặc bấm <strong>\"1. Chọn 10 Ảnh\"</strong>.",
        statusPartial: "📷 <strong>Đã nạp {n}/10 ảnh.</strong> Kéo thả thêm hoặc bấm \"1. Chọn 10 Ảnh\".",
        statusFull: "✅ <strong>Đã ghép đủ 10/10 ảnh!</strong> Bấm nút xanh <strong>\"2. Xuất File Web\"</strong> để lưu vĩnh viễn.",
        toastAdded: "Đã thêm \"{name}\" vào túi hàng!",
        toastOneOnly: "Sản phẩm này là Độc Bản 1-of-1, chỉ có 1 chiếc duy nhất!",
        toastBespoke: "Đã thêm thiết kế độc bản vào túi hàng!",
        toastPromoOk: "Áp dụng thành công mã VIPDAISY — Giảm 10%!",
        toastPromoBad: "Mã ưu đãi không hợp lệ. Thử mã: VIPDAISY",
        toastCheckoutOk: "Đặt hàng thành công! Chuyên viên Atelier sẽ liên hệ xác nhận.",
        toastEmptyCart: "Vui lòng chọn ít nhất một thiết kế!",
        toastVip: "Đã đăng ký nhận thư mời Private Viewing!",
        sizes: ["Đo Riêng Tại Atelier (Bespoke)", "Size S (Oversized Fit)", "Size M (Tailored Fit)", "Size L (Relaxed Fit)"]
      },
      "zh-TW": {
        dropTitle: "將您的 10 張照片拖曳至此",
        dropDesc: "系統將自動把 10 張照片精準匹配至專屬設計版位。",
        btnSelect10: "1. 選擇 10 張照片",
        btnExport: "2. 匯出內嵌照片網頁 (.html)",
        btnReset: "清除照片",
        brandSub: "高級訂製工坊 • 唯一孤品 1-OF-1",
        navCol: "獨家系列",
        navAtelier: "私人訂製",
        navLook: "時尚造型誌",
        navVip: "VIP 預約",
        btnBag: "購物袋",
        heroEyebrow: "★ 限量高訂 • 2026 巴黎與台北工坊",
        heroH1: "<em>獨一無二</em>的藝術 — 打破所有框架",
        heroDesc: "結合珍珠斜紋軟呢、Vogue 封面紅毛呢大衣、手工 3D 立體玫瑰、電光藍綠色皮衣與經典雙排扣西裝 — 每件作品皆為限量或 1-of-1 孤品。",
        ctaCol: "探索 10 款設計",
        ctaAtelier: "打造專屬訂製款",
        heroTag1: "造型 01 / 珍珠軟呢",
        heroCard1Title: "粉紅珍珠斜紋軟呢",
        heroCard1Sub: "琥珀黃墨鏡 & 缺瓣雛菊別針",
        heroTag2: "造型 02 / VOGUE 封面",
        heroCard2Title: "熾紅前衛毛呢大衣",
        heroCard2Sub: "全球唯一孤品 1-of-1",
        marquee: "✦ 10 款限量高訂設計 ✦ 支援 新台幣 TWD / 美元 USD / 越南盾 VND 即時換算 ✦ 三語專屬服務 (繁體中文 • TIẾNG VIỆT • ENGLISH) ✦ BESPOKE 1-OF-1 ✦ ",
        colEyebrow: "Exclusive Drops",
        colTitle: "10 款獨家限量設計",
        colDesc: "每個版位均與您的 10 張造型照片一一對應。可於右上方隨時切換新台幣 (TWD)、美元 (USD) 與越南盾 (VND)。",
        rateNote: "即時參考匯率：<strong>1 USD ≈ 25,870 VND</strong> &nbsp;•&nbsp; <strong>1 TWD (新台幣) ≈ 788 VND</strong>",
        filterAll: "全部系列 (10)",
        filterCouture: "高級訂製 Couture",
        filterSuit: "量身剪裁 / 西裝",
        filterStreet: "奢華街頭 Street Luxe",
        filterKnit: "針織 & 軟呢",
        btnAdd: "加入購物袋",
        btnAddBagModal: "將此設計加入購物袋",
        btnSwap: "⇄ 交換位置",
        btnSwapping: "選擇目標...",
        btnChangeImg: "📷 更換",
        photoLabel: "造型",
        selectPhoto: "+ 選擇照片",
        studioPreviewLbl: "目前訂製預覽",
        badge1of1: "孤品 1/1",
        studioEyebrow: "Bespoke Design Studio",
        studioTitle: "依據您的造型照量身訂製",
        studioDesc: "從右側選擇版型原型，自由搭配布料色調、手工鑲嵌工藝與專屬刺繡縮寫，打造僅屬於您的孤品。",
        step1: "1. 選擇原型版型",
        step2: "2. 選擇主色調",
        step3: "3. 手工訂製細節",
        step4: "4. 專屬刺繡 / 徽章文字",
        step5: "5. 尺碼 / 量身訂製",
        monogramPlaceholder: "例：G.D 88",
        estPriceLbl: "預計獨家訂製費用",
        btnOrderBespoke: "預訂專屬孤品",
        lbEyebrow: "Editorial Archive",
        lbTitle: "10 大造型時尚誌",
        lbDesc: "雜誌級排版致敬 Vogue、ELLE 封面及舞台街拍造型。",
        footerBio: "致力於無性別高級訂製美學的獨立設計工坊，頌揚藝術家靈魂與極致手工藝。",
        footerShowroom: "展示沙龍 & 工坊",
        addr1: "台北 • 信義微風私人高訂沙龍",
        addr2: "胡志明市 • 第一郡同起街 88 號",
        addr3: "全球免運配送 (TWD / USD / VND)",
        footerSvc: "尊榮服務",
        svc1: "1-of-1 專屬量身打版",
        svc2: "附贈唯一孤品收藏證書",
        svc3: "軟呢與頂級皮革終身養護",
        svc4: "貴賓專屬折扣碼：",
        footerVip: "預約私人鑑賞",
        emailPlaceholder: "請輸入您的 Email...",
        btnSend: "送出",
        footerTag: "三語介面 (繁中 / VI / EN) • 多幣別換算 (TWD / USD / VND)",
        cartTitle: "獨家購物袋",
        cartEmpty: "您的購物袋目前是空的。",
        promoPlaceholder: "輸入 VIPDAISY (享9折)",
        btnApply: "套用",
        cartTotalLbl: "應付總金額",
        btnCheckout: "確認訂購獨家作品",
        statusReady: "📷 <strong>準備匯入您的 10 張照片：</strong> 直接拖曳 10 張照片至此或點擊 <strong>「1. 選擇 10 張照片」</strong>。",
        statusPartial: "📷 <strong>已匯入 {n}/10 張照片。</strong> 請繼續拖曳或點擊選擇。",
        statusFull: "✅ <strong>已完整匯入 10/10 張照片！</strong> 點擊綠色按鈕 <strong>「2. 匯出內嵌照片網頁」</strong> 即可永久保存。",
        toastAdded: "已將「{name}」加入購物袋！",
        toastOneOnly: "此作品為 1-of-1 全球唯一孤品，限購一件！",
        toastBespoke: "已將您的專屬訂製設計加入購物袋！",
        toastPromoOk: "成功套用優惠碼 VIPDAISY — 享 9 折優惠！",
        toastPromoBad: "優惠碼無效，請嘗試輸入：VIPDAISY",
        toastCheckoutOk: "訂單已確認！工坊專員將於 30 分鐘內聯繫您確認量身細節。",
        toastEmptyCart: "請至少選擇一件設計作品！",
        toastVip: "已成功登記私人鑑賞會邀請函！",
        sizes: ["Atelier 專人量身訂製 (Bespoke)", "Size S (寬鬆落肩版型)", "Size M (修身剪裁版型)", "Size L (舒適隨性版型)"]
      },
      en: {
        dropTitle: "Drop Your 10 Photos Here",
        dropDesc: "We will automatically map your 10 photos into all 10 curated lookbook & shop slots.",
        btnSelect10: "1. Select 10 Photos",
        btnExport: "2. Export Embedded HTML (.html)",
        btnReset: "Clear Photos",
        brandSub: "BESPOKE ATELIER & 1-OF-1 COUTURE",
        navCol: "Collections",
        navAtelier: "Bespoke Studio",
        navLook: "Lookbook",
        navVip: "VIP Salon",
        btnBag: "Bag",
        heroEyebrow: "★ Limited Couture • Haute Atelier 2026",
        heroH1: "The Art of <em>Singularity</em> — Beyond Boundaries",
        heroDesc: "An exclusive fashion house uniting pearl-trimmed tweed, Vogue crimson faux fur, hand-rolled 3D roses, electric teal leather, and double-breasted tailoring — strictly limited or 1-of-1.",
        ctaCol: "Explore 10 Pieces",
        ctaAtelier: "Design Your 1-of-1",
        heroTag1: "Look 01 / Pearl Tweed",
        heroCard1Title: "Blush Pearl Tweed",
        heroCard1Sub: "Amber Lenses & Daisy Brooch",
        heroTag2: "Look 02 / Vogue Edition",
        heroCard2Title: "Crimson Avant-Garde",
        heroCard2Sub: "Unique 1-of-1 Edition",
        marquee: "✦ 10 EXCLUSIVE COUTURE EDITIONS ✦ LIVE VND / TWD / USD CONVERSION ✦ TRILINGUAL EXPERIENCE (EN • 繁中 • VI) ✦ BESPOKE 1-OF-1 ATELIER ✦ ",
        colEyebrow: "Exclusive Drops",
        colTitle: "10 Exclusive Designs",
        colDesc: "Each card maps 1-to-1 to your 10 photos. Switch seamlessly between VND, New Taiwan Dollars (TWD), and US Dollars (USD).",
        rateNote: "Live Reference Rates: <strong>1 USD ≈ 25,870 VND</strong> &nbsp;•&nbsp; <strong>1 TWD ≈ 788 VND</strong>",
        filterAll: "All Pieces (10)",
        filterCouture: "Haute Couture",
        filterSuit: "Tailoring / Suit",
        filterStreet: "Street Luxe",
        filterKnit: "Knit & Tweed",
        btnAdd: "Add to Bag",
        btnAddBagModal: "Add This Piece to Bag",
        btnSwap: "⇄ Swap",
        btnSwapping: "Picking...",
        btnChangeImg: "📷 Replace",
        photoLabel: "Look",
        selectPhoto: "+ Pick Photo",
        studioPreviewLbl: "Active Configuration",
        badge1of1: "1-OF-1 EDITION",
        studioEyebrow: "Bespoke Design Studio",
        studioTitle: "Bespoke Tailoring From Your Looks",
        studioDesc: "Select a real silhouette reference, customize color tones, hand-crafted embellishments, and personal monogramming to commission a singular piece.",
        step1: "1. Choose Base Silhouette",
        step2: "2. Select Signature Palette",
        step3: "3. Handcrafted Embellishments",
        step4: "4. Custom Monogram",
        step5: "5. Sizing / Bespoke Fitting",
        monogramPlaceholder: "e.g. G.D 88",
        estPriceLbl: "Estimated Bespoke Commission",
        btnOrderBespoke: "Commission 1-of-1 Piece",
        lbEyebrow: "Editorial Archive",
        lbTitle: "10-Look Editorial Magazine",
        lbDesc: "Curated magazine layout spotlighting Vogue, ELLE, stage couture, and street-luxe silhouettes.",
        footerBio: "An independent luxury atelier celebrating genderless artistic identity and uncompromising handcraftsmanship.",
        footerShowroom: "Showrooms & Atelier",
        addr1: "Taipei • Xinyi Breeze Private Salon",
        addr2: "Ho Chi Minh City • 88 Dong Khoi, Dist. 1",
        addr3: "Worldwide Insured Shipping (VND / TWD / USD)",
        footerSvc: "Private Services",
        svc1: "1-of-1 Bespoke Pattern Drafting",
        svc2: "Signed Authenticity Certificate",
        svc3: "Lifetime Tweed & Leather Care",
        svc4: "Member Privilege Code:",
        footerVip: "Private Viewing RSVP",
        emailPlaceholder: "Your email address...",
        btnSend: "Send",
        footerTag: "Trilingual (EN / 繁中 / VI) • Multi-Currency (USD / TWD / VND)",
        cartTitle: "Exclusive Bag",
        cartEmpty: "Your exclusive bag is currently empty.",
        promoPlaceholder: "Code: VIPDAISY (-10%)",
        btnApply: "Apply",
        cartTotalLbl: "Total Amount",
        btnCheckout: "Confirm Exclusive Order",
        statusReady: "📷 <strong>Ready for your 10 photos:</strong> Drag & drop all 10 images here or click <strong>\"1. Select 10 Photos\"</strong>.",
        statusPartial: "📷 <strong>Loaded {n}/10 photos.</strong> Drop remaining images or click Select.",
        statusFull: "✅ <strong>All 10/10 photos matched!</strong> Click <strong>\"2. Export Embedded HTML\"</strong> to save permanently.",
        toastAdded: "Added \"{name}\" to your bag!",
        toastOneOnly: "This is a 1-of-1 singular edition — only one piece exists!",
        toastBespoke: "Added your bespoke 1-of-1 creation to the bag!",
        toastPromoOk: "VIPDAISY applied — 10% privilege discount!",
        toastPromoBad: "Invalid code. Try: VIPDAISY",
        toastCheckoutOk: "Order confirmed! Our Atelier specialist will contact you shortly.",
        toastEmptyCart: "Please select at least one piece first!",
        toastVip: "Private Viewing invitation request received!",
        sizes: ["Atelier Bespoke Fitting", "Size S (Oversized Fit)", "Size M (Tailored Fit)", "Size L (Relaxed Fit)"]
      }
    };

    const products = [
      {
        id: 1, category: "knitwear", oneOfOne: false, priceVND: 26500000,
        vi: { title: "Áo Khoác Tweed Hồng Ngọc Trai", cat: "Tweed & Couture", ed: "Giới Hạn 05 Chiếc", desc: "Dệt từ sợi tweed hồng phấn pha ánh kim, viền chuỗi ngọc trai thủ công, cổ áo họa tiết hoa cổ điển kèm ghim hoa cúc.", hint: "Ảnh 1: Tweed hồng ngọc trai & kính vàng" },
        "zh-TW": { title: "粉紅珍珠斜紋軟呢外套", cat: "軟呢 & 高訂", ed: "全球限量 05 件", desc: "粉紅金屬光澤斜紋軟呢織造，手工綴以珍珠滾邊與復古花卉領片，搭配缺瓣雛菊胸針。", hint: "照片 1：粉紅珍珠軟呢外套" },
        en: { title: "Blush Pearl Tweed Jacket", cat: "Tweed & Couture", ed: "Limited 05 Pieces", desc: "Woven blush metallic tweed with hand-strung pearl trim, vintage floral collar, and signature daisy brooch.", hint: "Photo 1: Blush pearl tweed & amber glasses" }
      },
      {
        id: 2, category: "couture", oneOfOne: true, priceVND: 42000000,
        vi: { title: "Áo Khoác Lông Đỏ Vogue", cat: "Haute Couture", ed: "Độc Bản 1-of-1", desc: "Thiết kế vai phồng quá khổ từ lông siêu mịn nhuộm đỏ thẫm rực rỡ, mang đậm tinh thần bìa tạp chí Vogue.", hint: "Ảnh 2: Bìa VOGUE áo lông đỏ & BMX" },
        "zh-TW": { title: "Vogue 熾紅前衛毛呢大衣", cat: "高級訂製 Couture", ed: "唯一孤品 1-of-1", desc: "誇張廓形落肩設計，選用濃郁熾紅頂級仿皮草製作，展現 Vogue 封面級戲劇張力。", hint: "照片 2：Vogue 封面紅大衣" },
        en: { title: "Vogue Crimson Faux-Fur Coat", cat: "Haute Couture", ed: "1-of-1 Singular", desc: "Oversized sculptural silhouette crafted in vivid crimson plush fur inspired by the iconic Vogue editorial.", hint: "Photo 2: Vogue red fur coat & BMX" }
      },
      {
        id: 3, category: "tailoring", oneOfOne: false, priceVND: 19800000,
        vi: { title: "Blazer Hoa Nhí Cổ Satin", cat: "May Đo / Suit", ed: "Giới Hạn 10 Chiếc", desc: "Phom dáng may đo sắc sảo trên nền gấm đen điểm hoa trắng, ve cổ satin bóng và quần âu ống loe cổ điển.", hint: "Ảnh 3: Blazer đen hoa nhí & quần loe" },
        "zh-TW": { title: "黑色碎花絲緞領西裝", cat: "量身剪裁 / 西裝", ed: "限量 10 套", desc: "俐落剪裁黑色提花布料點綴白色微花，搭配亮面絲緞劍領與復古微喇叭西裝褲。", hint: "照片 3：黑底白花西裝套裝" },
        en: { title: "Floral Jacquard Satin Blazer", cat: "Tailoring / Suit", ed: "Limited 10 Pieces", desc: "Sharp black floral jacquard tailoring finished with glossy satin lapels and retro flared trousers.", hint: "Photo 3: Black floral blazer & flares" }
      },
      {
        id: 4, category: "street", oneOfOne: false, priceVND: 16900000,
        vi: { title: "Set Denim Chần Bông & Túi Đôi", cat: "Street Luxe", ed: "Giới Hạn 08 Bộ", desc: "Áo khoác denim chàm đậm đứng phom kết hợp quần ống suông và bộ phụ kiện túi chần bông móc xích vàng.", hint: "Ảnh 4: Set Denim chàm & túi xích" },
        "zh-TW": { title: "深靛藍丹寧套裝 & 菱格鏈包", cat: "奢華街頭", ed: "限量 08 套", desc: "挺括深靛藍原色丹寧夾克搭配直筒牛仔褲與雙層金屬鏈條菱格手提包造型。", hint: "照片 4：深藍丹寧 & 菱格包" },
        en: { title: "Indigo Denim Set & Quilted Chain", cat: "Street Luxe", ed: "Limited 08 Sets", desc: "Structured raw-indigo denim jacket paired with straight jeans and twin quilted chain bags.", hint: "Photo 4: Indigo denim & quilted bags" }
      },
      {
        id: 5, category: "street", oneOfOne: true, priceVND: 31500000,
        vi: { title: "Áo Da Ngọc Lam 'Übermensch'", cat: "Street Luxe", ed: "Độc Bản 1-of-1", desc: "Da bê non xử lý màu ngọc lam rực rỡ, dáng lửng phóng khoáng kèm túi hộp góc cạnh và xích quần bạc.", hint: "Ảnh 5: Áo da ngọc lam Übermensch" },
        "zh-TW": { title: "電光藍綠 'Übermensch' 皮衣", cat: "奢華街頭", ed: "唯一孤品 1-of-1", desc: "頂級小牛皮染製電光藍綠色調，率性短版剪裁搭配結構感口袋與銀色褲鏈。", hint: "照片 5：藍綠皮衣 & 白毛帽" },
        en: { title: "Teal Leather 'Übermensch' Jacket", cat: "Street Luxe", ed: "1-of-1 Singular", desc: "Supple calfskin dyed electric teal in a cropped boxy silhouette with silver wallet chain.", hint: "Photo 5: Teal leather & white hat" }
      },
      {
        id: 6, category: "knitwear", oneOfOne: false, priceVND: 12400000,
        vi: { title: "Cardigan Hồng Pastel & Khăn Lụa", cat: "Len & Tweed", ed: "Giới Hạn 12 Chiếc", desc: "Chất len cashmere mềm mại dệt gân nổi, cài sẵn ghim hoa cúc khuyết cánh, phối thắt lưng khăn lụa hoa văn rực rỡ.", hint: "Ảnh 6: Cardigan hồng & khăn lụa" },
        "zh-TW": { title: "柔粉喀什米爾開襟衫 & 絲巾", cat: "針織 & 軟呢", ed: "限量 12 件", desc: "細膩柔粉羅紋喀什米爾羊毛，綴以經典雛菊胸針並搭配印花真絲腰帶造型。", hint: "照片 6：粉紅開襟衫 & 絲巾" },
        en: { title: "Pastel Pink Knit & Silk Sash", cat: "Knit & Tweed", ed: "Limited 12 Pieces", desc: "Ribbed cashmere cardigan styled with signature daisy pin and vibrant printed silk belt sash.", hint: "Photo 6: Pink cardigan & silk sash" }
      },
      {
        id: 7, category: "couture", oneOfOne: true, priceVND: 55000000,
        vi: { title: "Áo Khoác Hoa Hồng 3D Sân Khấu", cat: "Haute Couture", ed: "Độc Bản 1-of-1", desc: "Hơn 180 bông hoa hồng lụa organza được cuộn và khâu tay 100% phủ kín thân áo, tạo hiệu ứng điêu khắc sống động.", hint: "Ảnh 7: Áo hoa hồng đỏ 3D sân khấu" },
        "zh-TW": { title: "舞台 3D 手工立體紅玫瑰外套", cat: "高級訂製 Couture", ed: "唯一孤品 1-of-1", desc: "超過 180 朵烏干紗真絲玫瑰純手工捲製縫合，滿版綻放立體雕塑感視覺饗宴。", hint: "照片 7：舞台 3D 玫瑰外套" },
        en: { title: "3D Hand-Rolled Rose Couture Jacket", cat: "Haute Couture", ed: "1-of-1 Singular", desc: "Over 180 hand-crafted silk organza crimson roses stitched across the entire sculptural silhouette.", hint: "Photo 7: Stage 3D red rose jacket" }
      },
      {
        id: 8, category: "knitwear", oneOfOne: false, priceVND: 11200000,
        vi: { title: "Áo Len Vàng Cổ Ren Đính Hoa", cat: "Len & Tweed", ed: "Giới Hạn 15 Chiếc", desc: "Len dệt kim màu vàng hoàng yến nổi bật, phối cổ và cổ tay áo ren trắng thêu hoa thủ công cùng huy hiệu tròn vàng.", hint: "Ảnh 8: Bìa ELLE áo len vàng cổ ren" },
        "zh-TW": { title: "ELLE 封面金絲雀黃蕾絲領毛衣", cat: "針織 & 軟呢", ed: "限量 15 件", desc: "亮眼金絲雀黃針織搭配手工刺繡白蕾絲尖領與袖口，點綴復古金色圓形徽章。", hint: "照片 8：ELLE 黃色蕾絲領毛衣" },
        en: { title: "Canary Knit & Lace Collar (ELLE)", cat: "Knit & Tweed", ed: "Limited 15 Pieces", desc: "Vibrant canary-yellow knitwear layered over embroidered white lace collar and cuffs with gold crest.", hint: "Photo 8: ELLE yellow lace-collar knit" }
      },
      {
        id: 9, category: "tailoring", oneOfOne: false, priceVND: 28900000,
        vi: { title: "Vest Hai Hàng Khuy Navy Hoàng Gia", cat: "May Đo / Suit", ed: "Giới Hạn 06 Bộ", desc: "Suit hai hàng khuy phom rộng sang trọng, cà vạt lụa chấm bi cổ điển và điểm nhấn ghim hoa cúc trên ve áo.", hint: "Ảnh 9: Suit Navy hai hàng khuy & mũ cói" },
        "zh-TW": { title: "皇家海軍藍雙排扣西裝", cat: "量身剪裁 / 西裝", ed: "限量 06 套", desc: "寬鬆貴族感雙排扣剪裁，搭配波卡圓點真絲領帶、雛菊胸針與草編平頂禮帽。", hint: "照片 9：海軍藍雙排扣西裝" },
        en: { title: "Royal Navy Double-Breasted Suit", cat: "Tailoring / Suit", ed: "Limited 06 Sets", desc: "Relaxed double-breasted navy tailoring styled with polka-dot silk tie, daisy pin, and straw boater.", hint: "Photo 9: Navy suit & boater hat" }
      },
      {
        id: 10, category: "street", oneOfOne: false, priceVND: 14500000,
        vi: { title: "Áo Len Đỏ Caro & Khăn Bandana", cat: "Street Luxe", ed: "Giới Hạn 10 Bộ", desc: "Áo len kẻ caro đỏ-kem mang hơi thở cổ điển kết hợp khăn lụa trùm đầu họa tiết hoa và túi da vẽ tay.", hint: "Ảnh 10: Len đỏ caro & khăn mũ POWER" },
        "zh-TW": { title: "復古紅格紋針織 & 印花頭巾組", cat: "奢華街頭", ed: "限量 10 套", desc: "紅米格紋針織背心開襟衫搭配花卉絲巾包覆 'POWER' 棒球帽與手繪塗鴉菱格包。", hint: "照片 10：紅格紋針織 & 頭巾帽" },
        en: { title: "Crimson Plaid Knit & Bandana Cap", cat: "Street Luxe", ed: "Limited 10 Sets", desc: "Vintage red-ivory plaid knitwear layered with floral silk headscarf over cap and painted quilted bag.", hint: "Photo 10: Red plaid knit & headscarf" }
      }
    ];

    const silhouettes = [
      { pid: 1, priceVND: 18500000, vi: "Ảnh 1: Tweed Hồng", "zh-TW": "照片 1：粉紅軟呢", en: "Look 1: Blush Tweed", fullVi: "Áo Khoác Tweed Ngọc Trai", fullZh: "珍珠斜紋軟呢外套", fullEn: "Pearl Tweed Jacket" },
      { pid: 9, priceVND: 24000000, vi: "Ảnh 9: Suit Navy", "zh-TW": "照片 9：海軍藍西裝", en: "Look 9: Navy Suit", fullVi: "Vest Hai Hàng Khuy Navy", fullZh: "海軍藍雙排扣西裝", fullEn: "Navy Double-Breasted Suit" },
      { pid: 5, priceVND: 21000000, vi: "Ảnh 5: Da Ngọc Lam", "zh-TW": "照片 5：藍綠皮衣", en: "Look 5: Teal Leather", fullVi: "Áo Da Ngọc Lam Übermensch", fullZh: "電光藍綠皮衣", fullEn: "Teal Leather Jacket" },
      { pid: 7, priceVND: 29500000, vi: "Ảnh 7: Hoa Hồng 3D", "zh-TW": "照片 7：立體玫瑰", en: "Look 7: 3D Rose", fullVi: "Áo Khoác Hoa Hồng 3D", fullZh: "3D 手工玫瑰外套", fullEn: "3D Rose Couture Jacket" }
    ];

    const swatches = [
      { hex: "#F3C6CF", vi: "Hồng Phấn Pastel", "zh-TW": "柔霧粉紅", en: "Pastel Blush" },
      { hex: "#B91C24", vi: "Đỏ Hoa Hồng Crimson", "zh-TW": "熾熱玫瑰紅", en: "Crimson Rose" },
      { hex: "#00A896", vi: "Ngọc Lam Điện Tử", "zh-TW": "電光藍綠", en: "Electric Teal" },
      { hex: "#1A2436", vi: "Xanh Navy Hoàng Gia", "zh-TW": "皇家海軍藍", en: "Royal Navy" },
      { hex: "#E8C547", vi: "Vàng Hoàng Yến", "zh-TW": "金絲雀黃", en: "Canary Gold" },
      { hex: "#181818", vi: "Đen Tuyền Satin", "zh-TW": "極致曜石黑", en: "Obsidian Satin" }
    ];

    const details = [
      { extraVND: 2500000, vi: "Viền Ngọc Trai & Hoa Cúc", "zh-TW": "珍珠滾邊 & 雛菊別針", en: "Pearl Trim & Daisy Pin" },
      { extraVND: 4800000, vi: "Đính Hoa Hồng 3D Thủ Công", "zh-TW": "手工 3D 立體紅玫瑰", en: "3D Hand-Rolled Roses" },
      { extraVND: 1800000, vi: "Cổ Áo Ren Trắng Cổ Điển", "zh-TW": "復古刺繡白蕾絲領", en: "Vintage Lace Collar" },
      { extraVND: 1500000, vi: "Phối Khăn Lụa Bandana", "zh-TW": "奢華印花真絲頭巾", en: "Printed Silk Bandana" }
    ];

    let userPhotos = {};
    let cart = [];
    let discountRate = 0;
    let activeSwapTargetId = null;
    let reorderSourceId = null;

    const customState = { silIdx: 0, colorIdx: 0, detailIdx: 0 };

    function t(key) {
      return I18N[currentLang][key] || I18N.vi[key] || key;
    }

    function formatMoney(vndAmount, curr = currentCurr) {
      const c = CURRENCIES[curr];
      const converted = vndAmount * c.rate;
      if (curr === "VND") return Math.round(converted).toLocaleString("vi-VN") + " ₫";
      if (curr === "TWD") return "NT$ " + Math.round(converted).toLocaleString("en-US");
      return "$" + Math.round(converted).toLocaleString("en-US") + " USD";
    }

    function formatShortExtra(vndAmount) {
      if (currentCurr === "VND") return "+" + (vndAmount / 1000000).toFixed(1).replace(".0", "") + "tr";
      return "+" + formatMoney(vndAmount);
    }

    function setLanguage(lang) {
      currentLang = lang;
      document.documentElement.lang = lang;
      document.querySelectorAll(".lang-btn").forEach(b => b.classList.toggle("active", b.dataset.lang === lang));
      translateStaticDOM();
      renderAtelierOptions();
      renderAllPhotos();
      renderCart();
    }

    function setCurrency(curr) {
      currentCurr = curr;
      document.querySelectorAll(".curr-btn").forEach(b => b.classList.toggle("active", b.dataset.curr === curr));
      renderAtelierOptions();
      renderAllPhotos();
      renderCart();
      const qvBackdrop = document.getElementById("quick-modal-backdrop");
      if (qvBackdrop.classList.contains("open") && qvBackdrop.dataset.pid) {
        openQuickView(parseInt(qvBackdrop.dataset.pid));
      }
    }

    function translateStaticDOM() {
      document.querySelectorAll("[data-i18n]").forEach(el => {
        const key = el.getAttribute("data-i18n");
        if (I18N[currentLang][key] !== undefined) el.innerHTML = I18N[currentLang][key];
      });
      document.getElementById("hero-h1").innerHTML = t("heroH1");
      document.getElementById("marquee-track").textContent = t("marquee") + t("marquee");
      document.getElementById("rate-banner").innerHTML = t("rateNote");
      document.getElementById("custom-monogram").placeholder = t("monogramPlaceholder");
      document.getElementById("vip-email").placeholder = t("emailPlaceholder");
      document.getElementById("promo-input").placeholder = t("promoPlaceholder");

      const sizeSel = document.getElementById("custom-size");
      const prevIdx = sizeSel.selectedIndex >= 0 ? sizeSel.selectedIndex : 0;
      sizeSel.innerHTML = t("sizes").map(s => `<option value="${s}">${s}</option>`).join("");
      sizeSel.selectedIndex = prevIdx;

      updateStatusBar();
    }

    function renderAtelierOptions() {
      document.getElementById("silhouette-options").innerHTML = silhouettes.map((s, i) => `
        <button class="opt-btn ${customState.silIdx === i ? 'active' : ''}" onclick="customState.silIdx=${i}; renderAtelierOptions(); updateCustomPreview();">
          ${s[currentLang]}
        </button>
      `).join("");

      document.getElementById("color-options").innerHTML = swatches.map((c, i) => `
        <button class="swatch ${customState.colorIdx === i ? 'active' : ''}" style="background:${c.hex};" title="${c[currentLang]}" onclick="customState.colorIdx=${i}; renderAtelierOptions(); updateCustomPreview();"></button>
      `).join("");

      document.getElementById("detail-options").innerHTML = details.map((d, i) => `
        <button class="opt-btn ${customState.detailIdx === i ? 'active' : ''}" onclick="customState.detailIdx=${i}; renderAtelierOptions(); updateCustomPreview();">
          ${d[currentLang]} (${formatShortExtra(d.extraVND)})
        </button>
      `).join("");
    }

    function updateCustomPreview() {
      const sil = silhouettes[customState.silIdx];
      const col = swatches[customState.colorIdx];
      const det = details[customState.detailIdx];
      const totalVND = sil.priceVND + det.extraVND;
      const silName = currentLang === "vi" ? sil.fullVi : (currentLang === "zh-TW" ? sil.fullZh : sil.fullEn);

      const mono = document.getElementById("custom-monogram").value.trim() || "G.D — Edition 1/1";
      document.getElementById("monogram-preview").textContent = mono;
      document.getElementById("detail-stamp").textContent = det[currentLang];
      document.getElementById("custom-summary-title").textContent = `${silName} • ${col[currentLang]}`;
      document.getElementById("custom-price").textContent = formatMoney(totalVND);
      document.getElementById("atelier-media-holder").innerHTML = renderMediaHTML(sil.pid, silName);
      document.getElementById("atelier-tint").style.backgroundColor = col.hex;
    }

    function initPhotoSources() {
      try {
        const baked = JSON.parse(document.getElementById("baked-photos-json").textContent || "{}");
        if (Object.keys(baked).length > 0) {
          userPhotos = baked;
          translateStaticDOM();
          renderAtelierOptions();
          renderAllPhotos();
          return;
        }
      } catch (e) {}

      try {
        const saved = JSON.parse(localStorage.getItem("maison_user_10_photos_v2") || "{}");
        if (Object.keys(saved).length > 0) userPhotos = saved;
      } catch (e) {}

      products.forEach(p => {
        if (!userPhotos[p.id]) {
          probeLocalImage(p.id, [`images/${p.id}.jpg`, `images/${p.id}.png`, `images/${p.id}.webp`, `${p.id}.jpg`]);
        }
      });

      translateStaticDOM();
      renderAtelierOptions();
      renderAllPhotos();
    }

    function probeLocalImage(id, candidates) {
      if (!candidates.length) return;
      const src = candidates[0];
      const probe = new Image();
      probe.onload = () => {
        if (!userPhotos[id]) {
          userPhotos[id] = src;
          updateStatusBar();
          renderAllPhotos();
        }
      };
      probe.onerror = () => probeLocalImage(id, candidates.slice(1));
      probe.src = src;
    }

    function savePhotosLocal() {
      try { localStorage.setItem("maison_user_10_photos_v2", JSON.stringify(userPhotos)); } catch (e) {}
    }

    function updateStatusBar() {
      const count = Object.keys(userPhotos).length;
      const statusEl = document.getElementById("photo-status-text");
      if (count === 10) statusEl.innerHTML = t("statusFull");
      else if (count > 0) statusEl.innerHTML = t("statusPartial").replace("{n}", count);
      else statusEl.innerHTML = t("statusReady");
    }

    function renderMediaHTML(id, altText) {
      const src = userPhotos[id];
      const prod = products.find(p => p.id === id);
      if (src) return `<img src="${src}" alt="${altText}">`;
      return `
        <div class="photo-slot-empty">
          <strong>${t("photoLabel").toUpperCase()} ${id}</strong>
          <span>${prod ? prod[currentLang].hint : altText}</span>
          <span class="slot-btn">${t("selectPhoto")} ${id}</span>
        </div>
      `;
    }

    function renderAllPhotos() {
      document.getElementById("hero-media-1").innerHTML = renderMediaHTML(1, products[0][currentLang].title);
      document.getElementById("hero-media-2").innerHTML = renderMediaHTML(2, products[1][currentLang].title);
      renderProducts(document.querySelector(".filter-btn.active")?.dataset.filter || "all");
      renderLookbook();
      updateCustomPreview();
    }

    function renderProducts(filter = "all") {
      const grid = document.getElementById("product-grid");
      const filtered = filter === "all" ? products : products.filter(p => p.category === filter);

      grid.innerHTML = filtered.map(p => {
        const pd = p[currentLang];
        const altCurr = currentCurr === "VND"
          ? `${formatMoney(p.priceVND, "TWD")} | ${formatMoney(p.priceVND, "USD")}`
          : `${formatMoney(p.priceVND, "VND")}`;

        return `
          <div class="product-card">
            <div class="product-photo-wrap" onclick="${userPhotos[p.id] ? `openQuickView(${p.id})` : `triggerSingleSwap(${p.id})`}">
              <span class="edition-pill ${p.oneOfOne ? 'one-of-one' : ''}">${pd.ed}</span>
              ${renderMediaHTML(p.id, pd.title)}
              ${userPhotos[p.id] ? `
                <div class="card-photo-tools">
                  <button class="swap-photo-btn ${reorderSourceId === p.id ? 'selected-swap' : ''}" onclick="event.stopPropagation(); swapSlotOrder(${p.id})">
                    ${reorderSourceId === p.id ? t("btnSwapping") : t("btnSwap")}
                  </button>
                  <button class="swap-photo-btn" onclick="event.stopPropagation(); triggerSingleSwap(${p.id})">${t("btnChangeImg")}</button>
                </div>
              ` : ''}
            </div>
            <div class="product-body">
              <span class="product-category">${t("photoLabel")} ${p.id} • ${pd.cat}</span>
              <h3 class="product-title">${pd.title}</h3>
              <p class="product-desc">${pd.desc}</p>
              <div class="product-footer">
                <div>
                  <span class="product-price">${formatMoney(p.priceVND)}</span>
                  <span class="product-subprice">${altCurr}</span>
                </div>
                <button class="btn-add" onclick="addToCart(${p.id})">${t("btnAdd")}</button>
              </div>
            </div>
          </div>
        `;
      }).join("");
    }

    function renderLookbook() {
      const lb = document.getElementById("lookbook-grid");
      lb.innerHTML = products.map((p, i) => `
        <div class="lookbook-photo ${p.id === 2 ? 'featured' : ''}" onclick="${userPhotos[p.id] ? `openQuickView(${p.id})` : `triggerSingleSwap(${p.id})`}">
          ${renderMediaHTML(p.id, p[currentLang].title)}
          <div class="lookbook-caption">
            <strong>Look ${String(i + 1).padStart(2, '0')}</strong><br>
            <span>${p[currentLang].title}</span>
          </div>
        </div>
      `).join("");
    }

    function swapSlotOrder(id) {
      if (reorderSourceId === null) {
        reorderSourceId = id;
        renderProducts(document.querySelector(".filter-btn.active")?.dataset.filter || "all");
      } else if (reorderSourceId === id) {
        reorderSourceId = null;
        renderProducts(document.querySelector(".filter-btn.active")?.dataset.filter || "all");
      } else {
        const temp = userPhotos[reorderSourceId];
        userPhotos[reorderSourceId] = userPhotos[id];
        userPhotos[id] = temp;
        if (!userPhotos[reorderSourceId]) delete userPhotos[reorderSourceId];
        if (!userPhotos[id]) delete userPhotos[id];
        reorderSourceId = null;
        savePhotosLocal();
        renderAllPhotos();
      }
    }

    function readFileCompressed(file, cb) {
      const reader = new FileReader();
      reader.onload = e => {
        const img = new Image();
        img.onload = () => {
          const canvas = document.createElement("canvas");
          const maxW = 900;
          const scale = Math.min(1, maxW / img.width);
          canvas.width = img.width * scale;
          canvas.height = img.height * scale;
          canvas.getContext("2d").drawImage(img, 0, 0, canvas.width, canvas.height);
          cb(canvas.toDataURL("image/jpeg", 0.85));
        };
        img.src = e.target.result;
      };
      reader.readAsDataURL(file);
    }

    function handleBulkUpload(fileList) {
      const files = Array.from(fileList)
        .filter(f => f.type.startsWith("image/"))
        .sort((a, b) => a.name.localeCompare(b.name, undefined, { numeric: true, sensitivity: 'base' }))
        .slice(0, 10);
      if (!files.length) return;
      let loaded = 0;
      files.forEach((file, idx) => {
        readFileCompressed(file, dataUrl => {
          userPhotos[idx + 1] = dataUrl;
          loaded++;
          if (loaded === files.length) {
            savePhotosLocal();
            updateStatusBar();
            renderAllPhotos();
          }
        });
      });
    }

    function triggerSingleSwap(id) {
      activeSwapTargetId = id;
      document.getElementById("single-photo-input").click();
    }

    function handleSingleUpload(files) {
      if (!files.length || !activeSwapTargetId) return;
      readFileCompressed(files[0], dataUrl => {
        userPhotos[activeSwapTargetId] = dataUrl;
        savePhotosLocal();
        updateStatusBar();
        renderAllPhotos();
      });
    }

    function resetPhotos() {
      userPhotos = {};
      reorderSourceId = null;
      localStorage.removeItem("maison_user_10_photos_v2");
      document.getElementById("baked-photos-json").textContent = "{}";
      updateStatusBar();
      renderAllPhotos();
    }

    function exportStandaloneHTML() {
      const count = Object.keys(userPhotos).length;
      if (count === 0) { showToast(t("toastEmptyCart")); return; }
      const clone = document.documentElement.cloneNode(true);
      clone.querySelector("#baked-photos-json").textContent = JSON.stringify(userPhotos);
      const mgr = clone.querySelector("#manager-bar");
      if (mgr) mgr.remove();
      clone.querySelector("#product-grid").innerHTML = "";
      clone.querySelector("#lookbook-grid").innerHTML = "";
      clone.querySelector("#cart-items").innerHTML = "";
      const blob = new Blob(["<!DOCTYPE html>\n" + clone.outerHTML], { type: "text/html;charset=utf-8" });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = "maison-marguerite-trilingual.html";
      a.click();
      URL.revokeObjectURL(url);
    }

    let dragCounter = 0;
    window.addEventListener("dragenter", e => { e.preventDefault(); dragCounter++; document.getElementById("drop-overlay").classList.add("active"); });
    window.addEventListener("dragleave", e => { dragCounter--; if (dragCounter <= 0) { dragCounter = 0; document.getElementById("drop-overlay").classList.remove("active"); } });
    window.addEventListener("dragover", e => e.preventDefault());
    window.addEventListener("drop", e => {
      e.preventDefault();
      dragCounter = 0;
      document.getElementById("drop-overlay").classList.remove("active");
      if (e.dataTransfer?.files?.length) handleBulkUpload(e.dataTransfer.files);
    });

    document.querySelectorAll(".filter-btn").forEach(btn => {
      btn.addEventListener("click", () => {
        document.querySelectorAll(".filter-btn").forEach(b => b.classList.remove("active"));
        btn.classList.add("active");
        renderProducts(btn.dataset.filter);
      });
    });

    function addCustomDesignToCart() {
      const sil = silhouettes[customState.silIdx];
      const col = swatches[customState.colorIdx];
      const det = details[customState.detailIdx];
      const mono = document.getElementById("custom-monogram").value.trim() || "No Monogram";
      const size = document.getElementById("custom-size").value;
      const totalVND = sil.priceVND + det.extraVND;

      cart.push({
        id: "custom-" + Date.now(),
        isCustom: true,
        silIdx: customState.silIdx,
        colorIdx: customState.colorIdx,
        detailIdx: customState.detailIdx,
        mono,
        size,
        priceVND: totalVND,
        img: userPhotos[sil.pid] || "",
        qty: 1
      });
      renderCart();
      showToast(t("toastBespoke"));
      toggleCart(true);
    }

    function openQuickView(id) {
      const p = products.find(x => x.id === id);
      const pd = p[currentLang];
      const modal = document.getElementById("quick-modal-backdrop");
      modal.dataset.pid = id;
      document.getElementById("qv-media-holder").innerHTML = renderMediaHTML(p.id, pd.title);
      document.getElementById("qv-cat").textContent = `${t("photoLabel")} ${p.id} • ${pd.cat}`;
      document.getElementById("qv-title").textContent = pd.title;
      document.getElementById("qv-edition").textContent = pd.ed;
      document.getElementById("qv-desc").textContent = pd.desc;
      document.getElementById("qv-price").textContent = formatMoney(p.priceVND);
      document.getElementById("qv-alt-prices").textContent = `${formatMoney(p.priceVND, "VND")}  •  ${formatMoney(p.priceVND, "TWD")}  •  ${formatMoney(p.priceVND, "USD")}`;
      document.getElementById("qv-add-btn").onclick = () => { addToCart(p.id); closeQuickView(); };
      modal.classList.add("open");
    }

    function closeQuickView() { document.getElementById("quick-modal-backdrop").classList.remove("open"); }

    function addToCart(id) {
      const prod = products.find(p => p.id === id);
      const existing = cart.find(c => c.id === id);
      if (existing) {
        if (prod.oneOfOne) { showToast(t("toastOneOnly")); return; }
        existing.qty += 1;
      } else {
        cart.push({ id: prod.id, isCustom: false, priceVND: prod.priceVND, img: userPhotos[prod.id] || "", qty: 1 });
      }
      renderCart();
      showToast(t("toastAdded").replace("{name}", prod[currentLang].title));
    }

    function updateQty(index, delta) {
      cart[index].qty += delta;
      if (cart[index].qty <= 0) cart.splice(index, 1);
      renderCart();
    }

    function renderCart() {
      const container = document.getElementById("cart-items");
      const countEl = document.getElementById("cart-count");
      const totalEl = document.getElementById("cart-total");

      countEl.textContent = cart.reduce((sum, item) => sum + item.qty, 0);

      if (cart.length === 0) {
        container.innerHTML = `<p style="color:var(--muted); text-align:center; margin-top:3rem;">${t("cartEmpty")}</p>`;
        totalEl.textContent = formatMoney(0);
        return;
      }

      container.innerHTML = cart.map((item, idx) => {
        let title, meta;
        if (item.isCustom) {
          const sil = silhouettes[item.silIdx];
          const col = swatches[item.colorIdx];
          const det = details[item.detailIdx];
          const silName = currentLang === "vi" ? sil.fullVi : (currentLang === "zh-TW" ? sil.fullZh : sil.fullEn);
          title = `[1/1] ${silName} (${col[currentLang]})`;
          meta = `${det[currentLang]} • ${item.size} • ${item.mono}`;
        } else {
          const p = products.find(x => x.id === item.id);
          title = p[currentLang].title;
          meta = p[currentLang].ed;
        }

        return `
          <div class="cart-item">
            ${item.img ? `<img src="${item.img}" alt="${title}">` : ''}
            <div class="cart-item-info">
              <h4>${title}</h4>
              <small>${meta}</small>
              <strong style="font-size:0.9rem;">${formatMoney(item.priceVND)}</strong>
              <div class="qty-controls">
                <button onclick="updateQty(${idx}, -1)">-</button>
                <span style="font-size:0.85rem;">${item.qty}</span>
                <button onclick="updateQty(${idx}, 1)">+</button>
              </div>
            </div>
            <button onclick="updateQty(${idx}, -99)" style="background:none; border:none; color:#999; cursor:pointer; font-size:1.2rem;">&times;</button>
          </div>
        `;
      }).join("");

      const subtotalVND = cart.reduce((sum, item) => sum + item.priceVND * item.qty, 0);
      totalEl.textContent = formatMoney(subtotalVND * (1 - discountRate));
    }

    function applyPromo() {
      const code = document.getElementById("promo-input").value.trim().toUpperCase();
      if (code === "VIPDAISY") {
        discountRate = 0.10;
        renderCart();
        showToast(t("toastPromoOk"));
      } else {
        showToast(t("toastPromoBad"));
      }
    }

    function checkout() {
      if (cart.length === 0) { showToast(t("toastEmptyCart")); return; }
      cart = [];
      discountRate = 0;
      renderCart();
      toggleCart(false);
      showToast(t("toastCheckoutOk"));
    }

    function toggleCart(forceOpen) {
      const backdrop = document.getElementById("cart-backdrop");
      if (typeof forceOpen === "boolean") backdrop.classList.toggle("open", forceOpen);
      else backdrop.classList.toggle("open");
    }

    function showToast(msg) {
      const toast = document.getElementById("toast");
      toast.textContent = msg;
      toast.classList.add("show");
      setTimeout(() => toast.classList.remove("show"), 3200);
    }

    initPhotoSources();
    renderCart();
  </script>
</body>
</html>
