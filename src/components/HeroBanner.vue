<template>
  <section class="hero">
    <div class="hero-pin">
      <!-- Background layers -->
      <div class="hero-bg">
        <div class="hero-bg-grid"></div>
        <div class="hero-bg-glow hero-bg-glow--a"></div>
        <div class="hero-bg-glow hero-bg-glow--b"></div>
      </div>

      <!-- Vertical edge label -->
      <div class="hero-edge-label">
        <span>EST · 1973</span>
        <span class="hero-edge-bar"></span>
        <span>DUBAI · UAE</span>
      </div>

      <!-- Main grid -->
      <div class="hero-grid">
        <!-- LEFT: text -->
        <div class="hero-text">
          <div class="hero-eyebrow">
            <span class="hero-eyebrow-dot"></span>
            <span>AL FALAH MIDDLE EAST</span>
          </div>

          <div class="hero-stage-stack">
            <h1 class="hero-headline">
              <span class="hero-line">PRINT</span>
              <span class="hero-line"><em>YOUR VISION</em></span>
            </h1>
            <p class="hero-desc">Since 2020, turning ideas into things you can hold, wear and walk through. Al Falah is where Dubai's biggest brands come to be made real.</p>
          </div>

          <div class="hero-cta visible">
            <router-link to="/products" class="hero-btn hero-btn--primary">
              Explore Products
              <span class="hero-arrow">&rarr;</span>
            </router-link>
            <router-link to="/contact" class="hero-btn hero-btn--ghost">
              Get a Quote
            </router-link>
          </div>
        </div>

        <!-- RIGHT: printer scene -->
        <div class="hero-scene">
          <div class="hero-platform">
            <div class="hero-platform-glow"></div>
            <div class="hero-platform-ring"></div>
          </div>

          <div class="hero-printer">
            <img src="/hero/large-format-printer.png" alt="Large format printer" />
          </div>

          <!-- Product cards shown statically -->
          <div class="hero-products hero-products--visible">
            <div
              v-for="(p, i) in productCards"
              :key="'prod-' + i"
              class="hero-product"
              :class="`hero-product--${i + 1}`"
            >
              <img :src="p.src" :alt="p.label" />
              <div class="hero-product-tag">{{ p.label }}</div>
            </div>
          </div>

          <div class="hero-live-badge">
            <span class="hero-live-dot"></span>
            PRESS LIVE · PRINT
          </div>
        </div>
      </div>

      <!-- Scroll hint -->
      <div class="hero-scroll-hint">
        <span>SCROLL TO EXPLORE</span>
        <span class="hero-scroll-line"></span>
      </div>
    </div>
  </section>
</template>

<script setup>
const productCards = [
  { src: '/products/die-cut-business-cards.webp', label: 'Cards' },
  { src: '/products/magazine.webp',                 label: 'Brochures' },
  { src: '/products/rigid-box-packaging.webp',      label: 'Packaging' },
  { src: '/products/neon-signage.webp',             label: 'Signage' },
]
</script>

<style scoped>
.hero {
  position: relative;
  width: 100%;
  height: 100vh;
  background: #02060f;
  color: #fff;
  font-family: 'Poppins', -apple-system, sans-serif;
  isolation: isolate;
}

.hero-pin {
  position: relative;
  width: 100%;
  height: 100vh;
  min-height: 720px;
  overflow: hidden;
  background: radial-gradient(ellipse at 70% 30%, #0c1f3d 0%, #050d1c 60%, #02060f 100%);
  display: flex;
  flex-direction: column;
  padding: 130px 0 0;
}

/* ============ BACKGROUND ============ */
.hero-bg {
  position: absolute;
  inset: 0;
  z-index: 0;
  pointer-events: none;
}
.hero-bg-grid {
  position: absolute;
  inset: 0;
  background-image:
    linear-gradient(rgba(255, 255, 255, 0.04) 1px, transparent 1px),
    linear-gradient(90deg, rgba(255, 255, 255, 0.04) 1px, transparent 1px);
  background-size: 64px 64px;
  mask-image: radial-gradient(ellipse 80% 70% at 50% 50%, #000 30%, transparent 80%);
  -webkit-mask-image: radial-gradient(ellipse 80% 70% at 50% 50%, #000 30%, transparent 80%);
}
.hero-bg-glow {
  position: absolute;
  border-radius: 50%;
  filter: blur(90px);
  opacity: 0.6;
  mix-blend-mode: screen;
}
.hero-bg-glow--a {
  width: 720px; height: 720px;
  top: -180px; right: -150px;
  background: radial-gradient(circle, #4AABDE, transparent 60%);
}
.hero-bg-glow--b {
  width: 620px; height: 620px;
  bottom: -200px; left: -120px;
  background: radial-gradient(circle, #2E8BC0, transparent 60%);
  opacity: 0.4;
}

/* ============ EDGE LABEL ============ */
.hero-edge-label {
  position: absolute;
  left: 32px;
  top: 50%;
  transform: translateY(-50%) rotate(-90deg);
  transform-origin: left center;
  display: flex;
  align-items: center;
  gap: 18px;
  font-family: 'Oswald', sans-serif;
  font-size: 11px;
  letter-spacing: 0.32em;
  text-transform: uppercase;
  color: rgba(255, 255, 255, 0.55);
  z-index: 5;
  white-space: nowrap;
}
.hero-edge-bar {
  width: 60px;
  height: 1px;
  background: linear-gradient(90deg, rgba(74, 171, 222, 0.8), transparent);
}

/* ============ MAIN GRID ============ */
.hero-grid {
  position: relative;
  z-index: 2;
  flex: 1;
  display: grid;
  grid-template-columns: 1.05fr 1fr;
  align-items: center;
  gap: 40px;
  max-width: 1440px;
  width: 100%;
  margin: 0 auto;
  padding: 10px 90px 110px;
}

/* ============ TEXT (LEFT) ============ */
.hero-text {
  position: relative;
  min-width: 0;
}

.hero-eyebrow {
  display: inline-flex;
  align-items: center;
  gap: 12px;
  font-family: 'Oswald', sans-serif;
  font-size: 12px;
  font-weight: 600;
  letter-spacing: 0.32em;
  text-transform: uppercase;
  color: #4AABDE;
  padding: 9px 18px;
  border: 1px solid rgba(74, 171, 222, 0.35);
  border-radius: 100px;
  background: rgba(74, 171, 222, 0.08);
  backdrop-filter: blur(8px);
  margin-bottom: 28px;
}
.hero-eyebrow-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: #4AABDE;
  box-shadow: 0 0 12px #4AABDE;
}

.hero-stage-stack {
  position: relative;
  display: flex;
  flex-direction: column;
}

.hero-headline {
  font-family: 'Bebas Neue', 'Anton', sans-serif;
  font-size: clamp(58px, 8vw, 130px);
  font-weight: 400;
  line-height: 0.9;
  letter-spacing: 0.005em;
  margin: 0 0 26px;
  color: #ffffff;
}
.hero-headline .hero-line {
  display: block;
}
.hero-headline em {
  font-style: normal;
  font-weight: 400;
  background: linear-gradient(120deg, #4AABDE 0%, #00cdf2 50%, #4AABDE 100%);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
}

.hero-desc {
  font-size: 16px;
  line-height: 1.75;
  color: rgba(255, 255, 255, 0.7);
  max-width: 480px;
  margin: 0;
  font-weight: 300;
}

/* CTA */
.hero-cta {
  display: flex;
  flex-wrap: wrap;
  gap: 16px;
  margin-top: 30px;
  opacity: 0;
  pointer-events: none;
}
.hero-cta.visible {
  opacity: 1;
  pointer-events: auto;
}

.hero-btn {
  display: inline-flex;
  align-items: center;
  gap: 12px;
  padding: 17px 30px;
  border-radius: 100px;
  font-family: 'Oswald', sans-serif;
  font-size: 12px;
  font-weight: 600;
  letter-spacing: 0.22em;
  text-transform: uppercase;
  cursor: pointer;
}
.hero-btn--primary {
  background: linear-gradient(135deg, #4AABDE 0%, #2E8BC0 100%);
  color: #ffffff;
  border: 1px solid transparent;
  box-shadow: 0 14px 40px rgba(74, 171, 222, 0.35);
}
.hero-btn--ghost {
  background: transparent;
  color: #ffffff;
  border: 1px solid rgba(255, 255, 255, 0.3);
  backdrop-filter: blur(6px);
}

/* ============ SCENE (RIGHT) ============ */
.hero-scene {
  position: relative;
  height: 580px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.hero-platform {
  position: absolute;
  bottom: 40px;
  left: 50%;
  width: 480px;
  transform: translateX(-50%);
  pointer-events: none;
}
.hero-platform-glow {
  position: absolute;
  left: 0; right: 0; top: 0;
  height: 80px;
  background: radial-gradient(ellipse at center, rgba(74, 171, 222, 0.55), transparent 65%);
  filter: blur(36px);
  border-radius: 50%;
  opacity: 0.75;
}
.hero-platform-ring {
  position: absolute;
  left: 10%; right: 10%; top: 30px;
  height: 4px;
  background: linear-gradient(90deg, transparent, rgba(74, 171, 222, 0.5), transparent);
  border-radius: 50%;
}

.hero-printer {
  position: relative;
  width: 100%;
  max-width: 540px;
  z-index: 3;
}
.hero-printer img {
  display: block;
  width: 100%;
  height: auto;
  filter: drop-shadow(0 30px 60px rgba(74, 171, 222, 0.35))
          drop-shadow(0 12px 24px rgba(0, 0, 0, 0.5));
}

/* ============ PRODUCT CARDS ============ */
.hero-products {
  position: absolute;
  inset: 0;
  z-index: 5;
  pointer-events: none;
}
.hero-product {
  position: absolute;
  width: 130px;
  height: 130px;
  border-radius: 14px;
  overflow: hidden;
  background: #ffffff;
  border: 1px solid rgba(255, 255, 255, 0.18);
  box-shadow:
    0 22px 50px rgba(0, 0, 0, 0.55),
    0 0 0 1px rgba(74, 171, 222, 0.2);
  opacity: 0;
}
.hero-product img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}
.hero-product-tag {
  position: absolute;
  bottom: 8px;
  left: 8px;
  right: 8px;
  font-family: 'Oswald', sans-serif;
  font-size: 9px;
  font-weight: 600;
  letter-spacing: 0.18em;
  text-transform: uppercase;
  color: #ffffff;
  padding: 5px 10px;
  background: rgba(10, 18, 48, 0.85);
  border-radius: 6px;
  text-align: center;
  backdrop-filter: blur(6px);
}

.hero-products--visible .hero-product {
  opacity: 1;
}
.hero-products--visible .hero-product--1 {
  top: 4%; left: -2%; transform: rotate(-7deg);
}
.hero-products--visible .hero-product--2 {
  top: 0; right: -4%; transform: rotate(6deg); width: 110px; height: 110px;
}
.hero-products--visible .hero-product--3 {
  bottom: 14%; left: -6%; transform: rotate(5deg); width: 120px; height: 120px;
}
.hero-products--visible .hero-product--4 {
  bottom: 6%; right: -3%; transform: rotate(-8deg); width: 115px; height: 115px;
}

/* Live press badge */
.hero-live-badge {
  position: absolute;
  top: 22px;
  right: 12%;
  z-index: 6;
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 8px 14px;
  background: rgba(10, 18, 48, 0.85);
  border: 1px solid rgba(74, 171, 222, 0.3);
  border-radius: 100px;
  font-family: 'Oswald', sans-serif;
  font-size: 10px;
  font-weight: 600;
  letter-spacing: 0.22em;
  text-transform: uppercase;
  color: #ffffff;
  backdrop-filter: blur(8px);
  white-space: nowrap;
}
.hero-live-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: #34d399;
  box-shadow: 0 0 10px #34d399;
}

/* ============ SCROLL HINT ============ */
.hero-scroll-hint {
  position: absolute;
  top: 50%;
  right: 32px;
  transform: translateY(-50%) rotate(90deg);
  transform-origin: right center;
  z-index: 6;
  display: flex;
  align-items: center;
  gap: 16px;
  font-family: 'Oswald', sans-serif;
  font-size: 10px;
  letter-spacing: 0.35em;
  text-transform: uppercase;
  color: rgba(255, 255, 255, 0.55);
  white-space: nowrap;
}
.hero-scroll-line {
  width: 60px;
  height: 1px;
  background: linear-gradient(90deg, #4AABDE, transparent);
}

/* ============ RESPONSIVE ============ */
@media (max-width: 1100px) {
  .hero-pin { padding-top: 110px; }
  .hero-grid {
    grid-template-columns: 1fr;
    padding: 30px 60px 120px;
    gap: 30px;
  }
  .hero-edge-label,
  .hero-scroll-hint { display: none; }
  .hero-scene { height: 440px; }
  .hero-headline { font-size: clamp(54px, 11vw, 96px); }
  .hero-live-badge { right: 6%; }
}

@media (max-width: 720px) {
  .hero-pin { padding-top: 100px; }
  .hero-grid { padding: 30px 24px 110px; }
  .hero-headline { font-size: clamp(46px, 13vw, 72px); }
  .hero-desc { font-size: 14.5px; }
  .hero-cta { gap: 12px; }
  .hero-btn { padding: 14px 22px; font-size: 11px; }
  .hero-scene { height: 340px; }
  .hero-product { width: 80px !important; height: 80px !important; }
  .hero-live-badge { font-size: 9px; padding: 6px 10px; right: 4%; }
}

@media (max-width: 480px) {
  .hero-grid { padding: 24px 16px 100px; }
  .hero-headline { font-size: clamp(36px, 10vw, 56px); }
  .hero-desc { font-size: 13px; }
  .hero-btn { padding: 12px 18px; font-size: 10px; }
  .hero-scene { height: 280px; }
  .hero-live-badge { display: none; }
}
</style>
