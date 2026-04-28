# ChainWide 官網重新設計 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 為程寬有限公司建立現代化響應式單頁官網，純 HTML/CSS/JS 零依賴，內容 100% 來自原網站 chainwide.com.tw。

**Architecture:** 兩個檔案 — `index.html`（HTML 結構 + inline `<script>`）和 `style.css`（所有樣式）。七個垂直捲動區塊，錨點導覽。Adidas 風格：白底 + 電光藍 `#0066ff` + 深色 `#111111`。

**Tech Stack:** HTML5, CSS3 (Custom Properties · Grid · Flexbox · clamp), Vanilla JS, Google Fonts (Inter + Noto Sans TC)

---

## 檔案結構

| 檔案 | 職責 |
|------|------|
| `index.html` | 所有 HTML + inline `<script>`（scroll、hamburger） |
| `style.css` | CSS 變數、reset、所有區塊樣式、RWD media queries |

---

### Task 1: 專案骨架

**Files:**
- Create: `index.html`
- Create: `style.css`

- [ ] **Step 1: 建立 index.html**

```html
<!DOCTYPE html>
<html lang="zh-TW">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="程寬有限公司 ChainWide — 從布到成衣的一條龍服務。運動服、功能性針織布料製造商，出口美國及歐洲。">
  <title>ChainWide 程寬有限公司 — 運動服製造專家</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;900&family=Noto+Sans+TC:wght@400;500;700;900&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="style.css">
</head>
<body>

  <!-- sections added in Tasks 2–7 -->

  <script>
    // JS added in Task 8
  </script>
</body>
</html>
```

- [ ] **Step 2: 建立 style.css**

```css
/* ============================================================
   Variables & Reset
   ============================================================ */
:root {
  --bg:           #ffffff;
  --text:         #111111;
  --accent:       #0066ff;
  --accent-dark:  #0052cc;
  --secondary-bg: #f5f5f5;
  --dark:         #111111;
  --dark-2:       #1c1c1c;
  --border:       #e5e5e5;
  --muted:        #666666;
  --font:         'Noto Sans TC', 'Inter', sans-serif;
  --font-en:      'Inter', sans-serif;
  --max-width:    1200px;
  --ease:         all 0.3s ease;
  --radius:       8px;
}

*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
html { scroll-behavior: smooth; }
body {
  font-family: var(--font);
  background: var(--bg);
  color: var(--text);
  line-height: 1.7;
  -webkit-font-smoothing: antialiased;
}
img   { max-width: 100%; display: block; }
a     { color: inherit; text-decoration: none; }
ul    { list-style: none; }

.container {
  max-width: var(--max-width);
  margin: 0 auto;
  padding: 0 2rem;
}

/* Shared typography helpers */
.tag {
  font-family: var(--font-en);
  font-size: 0.7rem;
  font-weight: 700;
  letter-spacing: 0.14em;
  text-transform: uppercase;
  color: var(--accent);
  margin-bottom: 0.5rem;
}
.h2 {
  font-size: clamp(2rem, 4vw, 3rem);
  font-weight: 900;
  line-height: 1.1;
  margin-bottom: 1rem;
}

/* Accessibility */
a:focus-visible, button:focus-visible {
  outline: 2px solid var(--accent);
  outline-offset: 3px;
  border-radius: 2px;
}
```

- [ ] **Step 3: 開啟 index.html 確認**

在瀏覽器開啟 `index.html`。預期：空白頁面、DevTools Console 無錯誤、Network 面板可見 Google Fonts 載入。

- [ ] **Step 4: git init + commit**

```bash
cd /Users/yuki/Desktop/claude_showcase/old_web
git init
git add index.html style.css docs/
git commit -m "feat: project scaffold with CSS variables and reset"
```

---

### Task 2: Navbar

**Files:**
- Modify: `index.html` — 在 `<!-- sections added -->` 注釋位置加入 navbar HTML
- Modify: `style.css` — 末尾 append navbar CSS

- [ ] **Step 1: 在 index.html `<body>` 最上方加入 navbar**

將 `<!-- sections added in Tasks 2–7 -->` 替換為：

```html
  <!-- ===== NAVBAR ===== -->
  <nav class="navbar" id="navbar">
    <div class="container nav-inner">
      <a href="#hero" class="nav-logo">
        <span class="logo-en">ChainWide</span>
        <span class="logo-zh">程寬有限公司</span>
      </a>
      <ul class="nav-links" id="navLinks">
        <li><a href="#about"    class="nav-link">關於我們</a></li>
        <li><a href="#products" class="nav-link">商品</a></li>
        <li><a href="#services" class="nav-link">服務流程</a></li>
        <li><a href="#contact"  class="nav-link">聯絡我們</a></li>
      </ul>
      <button class="hamburger" id="hamburger" aria-label="開啟選單">
        <span></span><span></span><span></span>
      </button>
    </div>
  </nav>

  <!-- Hero placeholder — will be replaced in Task 3 -->
  <div id="hero" style="height:100vh;background:#111;display:flex;align-items:center;justify-content:center;color:#fff;font-size:2rem;padding-top:80px;">Hero</div>
```

- [ ] **Step 2: Append navbar CSS to style.css**

```css
/* ============================================================
   Navbar
   ============================================================ */
.navbar {
  position: fixed; top: 0; left: 0; right: 0;
  z-index: 1000;
  padding: 1.5rem 0;
  transition: var(--ease);
}
.navbar.scrolled {
  background: var(--dark);
  padding: 0.875rem 0;
  box-shadow: 0 2px 24px rgba(0,0,0,0.4);
}
.nav-inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
}
.nav-logo {
  display: flex;
  flex-direction: column;
  gap: 0.05rem;
}
.logo-en {
  font-family: var(--font-en);
  font-size: 1.3rem;
  font-weight: 900;
  color: #fff;
  letter-spacing: -0.03em;
  line-height: 1;
}
.logo-zh {
  font-size: 0.65rem;
  color: rgba(255,255,255,0.5);
  letter-spacing: 0.08em;
}
.nav-links {
  display: flex;
  gap: 2.5rem;
  align-items: center;
}
.nav-link {
  font-size: 0.875rem;
  font-weight: 500;
  color: rgba(255,255,255,0.8);
  position: relative;
  transition: color 0.2s;
}
.nav-link::after {
  content: '';
  position: absolute;
  bottom: -4px; left: 0;
  width: 0; height: 2px;
  background: var(--accent);
  transition: width 0.25s ease;
}
.nav-link:hover            { color: #fff; }
.nav-link:hover::after     { width: 100%; }
.hamburger {
  display: none;
  flex-direction: column;
  gap: 5px;
  background: none;
  border: none;
  cursor: pointer;
  padding: 4px;
}
.hamburger span {
  display: block;
  width: 22px; height: 2px;
  background: #fff;
  transition: var(--ease);
}

/* Mobile */
@media (max-width: 768px) {
  .hamburger { display: flex; }
  .nav-links {
    display: none;
    position: fixed; top: 0; left: 0; right: 0; bottom: 0;
    background: var(--dark);
    flex-direction: column;
    align-items: center; justify-content: center;
    gap: 3rem;
    z-index: -1;
  }
  .nav-links.open   { display: flex; }
  .nav-link         { font-size: 1.5rem; }
  .hamburger.open span:nth-child(1) { transform: translateY(7px) rotate(45deg); }
  .hamburger.open span:nth-child(2) { opacity: 0; }
  .hamburger.open span:nth-child(3) { transform: translateY(-7px) rotate(-45deg); }
}
```

- [ ] **Step 3: 確認 navbar**

開啟 `index.html`。預期：頂部白色 logo + 四個導覽連結，透明浮在深色 placeholder 上。捲動 > 80px → navbar 背景加深。行動版 < 768px → 顯示漢堡圖示。

- [ ] **Step 4: Commit**

```bash
git add index.html style.css
git commit -m "feat: fixed navbar with scroll-aware dark bg and mobile hamburger structure"
```

---

### Task 3: Hero Section

**Files:**
- Modify: `index.html` — 替換 Hero placeholder
- Modify: `style.css` — append hero CSS

- [ ] **Step 1: 替換 Hero placeholder**

將 `<!-- Hero placeholder ... -->` 那一行 `<div>` 替換為：

```html
  <!-- ===== HERO ===== -->
  <section class="hero" id="hero">
    <div class="hero-pattern"></div>
    <div class="container hero-content">
      <div class="hero-text">
        <p class="hero-label">成立於 2010 年 · 桃園楊梅</p>
        <h1 class="hero-title">
          從布到成衣<br>
          <span class="hero-accent">一條龍服務</span>
        </h1>
        <p class="hero-sub">
          ChainWide 程寬有限公司 · 運動服製造專家<br>
          功能性針織布料 · 客製化團服 · 出口美歐市場
        </p>
        <div class="hero-btns">
          <a href="#products" class="btn btn-primary">查看商品</a>
          <a href="#contact"  class="btn btn-outline">聯絡我們</a>
        </div>
      </div>
      <div class="hero-tags" aria-hidden="true">
        <span class="htag">布疋</span>
        <span class="htag htag--accent">運動服裝</span>
        <span class="htag">短袖</span>
        <span class="htag">帽T</span>
        <span class="htag htag--accent">一條龍服務</span>
        <span class="htag">防風外套</span>
        <span class="htag">背心</span>
        <span class="htag">長褲</span>
      </div>
    </div>
    <div class="hero-scroll" aria-hidden="true">
      <span>往下捲動</span>
      <div class="scroll-line"></div>
    </div>
  </section>
```

- [ ] **Step 2: Append hero CSS to style.css**

```css
/* ============================================================
   Hero
   ============================================================ */
.hero {
  min-height: 100vh;
  background: var(--dark);
  position: relative;
  display: flex;
  align-items: center;
  overflow: hidden;
}
.hero-pattern {
  position: absolute; inset: 0;
  background-image:
    repeating-linear-gradient(
      45deg,
      transparent, transparent 40px,
      rgba(255,255,255,0.018) 40px, rgba(255,255,255,0.018) 41px
    ),
    repeating-linear-gradient(
      -45deg,
      transparent, transparent 80px,
      rgba(0,102,255,0.04) 80px, rgba(0,102,255,0.04) 81px
    );
  pointer-events: none;
}
.hero-content {
  display: grid;
  grid-template-columns: 1fr auto;
  gap: 4rem;
  align-items: center;
  padding-top: 7rem;
  padding-bottom: 5rem;
  position: relative;
  z-index: 1;
}
.hero-label {
  font-family: var(--font-en);
  font-size: 0.75rem;
  font-weight: 600;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  color: var(--accent);
  margin-bottom: 1.25rem;
}
.hero-title {
  font-size: clamp(2.8rem, 6vw, 5rem);
  font-weight: 900;
  color: #fff;
  line-height: 1.05;
  letter-spacing: -0.02em;
  margin-bottom: 1.5rem;
}
.hero-accent { color: var(--accent); }
.hero-sub {
  font-size: 1rem;
  color: rgba(255,255,255,0.55);
  line-height: 1.8;
  margin-bottom: 2.5rem;
  max-width: 480px;
}
.hero-btns { display: flex; gap: 1rem; flex-wrap: wrap; }

/* Shared button styles */
.btn {
  display: inline-block;
  padding: 0.875rem 2rem;
  font-size: 0.875rem;
  font-weight: 700;
  border-radius: var(--radius);
  transition: var(--ease);
  cursor: pointer;
  border: 2px solid transparent;
  letter-spacing: 0.02em;
}
.btn-primary { background: var(--accent); color: #fff; }
.btn-primary:hover { background: var(--accent-dark); transform: translateY(-2px); box-shadow: 0 6px 20px rgba(0,102,255,0.35); }
.btn-outline  { border-color: rgba(255,255,255,0.35); color: #fff; }
.btn-outline:hover  { border-color: #fff; background: rgba(255,255,255,0.08); transform: translateY(-2px); }

/* Floating tags */
.hero-tags {
  display: flex;
  flex-direction: column;
  gap: 0.6rem;
  flex-shrink: 0;
}
.htag {
  background: rgba(255,255,255,0.06);
  border: 1px solid rgba(255,255,255,0.1);
  color: rgba(255,255,255,0.65);
  padding: 0.4rem 1.1rem;
  border-radius: 100px;
  font-size: 0.8rem;
  text-align: center;
  transition: var(--ease);
}
.htag:hover         { background: rgba(0,102,255,0.15); border-color: var(--accent); color: #fff; }
.htag--accent       { background: rgba(0,102,255,0.14); border-color: rgba(0,102,255,0.35); color: var(--accent); }

/* Scroll hint */
.hero-scroll {
  position: absolute;
  bottom: 2rem; left: 50%;
  transform: translateX(-50%);
  display: flex; flex-direction: column; align-items: center; gap: 0.4rem;
  color: rgba(255,255,255,0.3);
  font-size: 0.65rem;
  letter-spacing: 0.12em;
  text-transform: uppercase;
}
.scroll-line {
  width: 1px; height: 36px;
  background: linear-gradient(to bottom, rgba(255,255,255,0.3), transparent);
  animation: scrollPulse 2s ease-in-out infinite;
}
@keyframes scrollPulse {
  0%, 100% { opacity: 0.3; }
  50%       { opacity: 1; }
}

/* Hero mobile */
@media (max-width: 768px) {
  .hero-content  { grid-template-columns: 1fr; gap: 2.5rem; padding-top: 8rem; }
  .hero-tags     { flex-direction: row; flex-wrap: wrap; }
  .htag          { font-size: 0.75rem; padding: 0.3rem 0.85rem; }
}
```

- [ ] **Step 3: 確認 Hero**

開啟 `index.html`。預期：全螢幕深色背景＋對角線幾何紋路、大標題「從布到成衣 一條龍服務」（一條龍為藍色）、兩個 CTA 按鈕、右側浮動標籤、底部捲動提示。

- [ ] **Step 4: Commit**

```bash
git add index.html style.css
git commit -m "feat: hero section with geometric pattern, CTA buttons and floating tags"
```

---

### Task 4: About / Stats Section

**Files:**
- Modify: `index.html` — hero 之後加入 about HTML
- Modify: `style.css` — append about CSS

- [ ] **Step 1: 在 hero section 之後加入 about HTML**

```html
  <!-- ===== ABOUT ===== -->
  <section class="about" id="about">
    <div class="container">

      <!-- Stats bar -->
      <div class="stats-bar">
        <div class="stat">
          <div class="stat-num">2010</div>
          <div class="stat-lbl">成立年份</div>
        </div>
        <div class="stat-sep"></div>
        <div class="stat">
          <div class="stat-num">美 + 歐</div>
          <div class="stat-lbl">主要出口市場</div>
        </div>
        <div class="stat-sep"></div>
        <div class="stat">
          <div class="stat-num">10+</div>
          <div class="stat-lbl">商品品項</div>
        </div>
      </div>

      <!-- Body -->
      <div class="about-body">
        <div class="about-text">
          <p class="tag">關於我們</p>
          <h2 class="h2">給您最完美的<br>製衣體驗</h2>
          <p class="about-desc">程寬有限公司成立於 2010 年 6 月，初期以功能性針織布料出口為主。秉持精湛的布料研發能力與嚴格的品管制度，提供從布料到成衣的完整一條龍服務。</p>
          <p class="about-desc">專長於運動服、休閒服、帽T、外套及客製化團服製造，產品外銷美國及歐洲，同時服務台灣國內企業採購需求。</p>
          <div class="about-meta">
            <div class="meta-row">
              <span class="meta-key">統一編號</span>
              <span class="meta-val">25139207</span>
            </div>
            <div class="meta-row">
              <span class="meta-key">營業時間</span>
              <span class="meta-val">週一至週五 08:30 – 17:30</span>
            </div>
            <div class="meta-row">
              <span class="meta-key">聯絡人</span>
              <span class="meta-val">吳惠珍 小姐</span>
            </div>
          </div>
        </div>
        <div class="about-highlights">
          <div class="hl">
            <div class="hl-icon">🏭</div>
            <div>
              <strong>一條龍製造</strong>
              <p>從布料研發到成衣完工，全程品質管控</p>
            </div>
          </div>
          <div class="hl">
            <div class="hl-icon">🌏</div>
            <div>
              <strong>國際出口</strong>
              <p>主要外銷美國及歐洲，品質達國際標準</p>
            </div>
          </div>
          <div class="hl">
            <div class="hl-icon">⚡</div>
            <div>
              <strong>功能性布料</strong>
              <p>吸濕排汗、透氣、保暖等多功能材質</p>
            </div>
          </div>
        </div>
      </div>

    </div>
  </section>
```

- [ ] **Step 2: Append about CSS to style.css**

```css
/* ============================================================
   About
   ============================================================ */
.about { padding: 6rem 2rem; background: var(--secondary-bg); scroll-margin-top: 70px; }

.stats-bar {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 4rem;
  background: var(--bg);
  border-radius: var(--radius);
  padding: 2.5rem 3rem;
  margin-bottom: 5rem;
  box-shadow: 0 2px 16px rgba(0,0,0,0.06);
}
.stat        { text-align: center; }
.stat-num    {
  font-family: var(--font-en);
  font-size: clamp(2rem, 4vw, 2.75rem);
  font-weight: 900;
  color: var(--accent);
  line-height: 1;
  letter-spacing: -0.02em;
  margin-bottom: 0.3rem;
}
.stat-lbl  { font-size: 0.8rem; color: var(--muted); font-weight: 500; }
.stat-sep  { width: 1px; height: 48px; background: var(--border); }

.about-body { display: grid; grid-template-columns: 1fr 1fr; gap: 5rem; align-items: start; }
.about-desc { color: var(--muted); font-size: 0.95rem; line-height: 1.8; margin-bottom: 1rem; }
.about-meta {
  display: flex; flex-direction: column; gap: 0.5rem;
  margin-top: 1.5rem; padding-top: 1.5rem;
  border-top: 1px solid var(--border);
}
.meta-row { display: flex; gap: 1.25rem; font-size: 0.85rem; }
.meta-key { color: var(--muted); min-width: 72px; }
.meta-val { font-weight: 600; }

.about-highlights { display: flex; flex-direction: column; gap: 2rem; padding-top: 3.5rem; }
.hl             { display: flex; gap: 1.25rem; align-items: flex-start; }
.hl-icon        { font-size: 1.75rem; flex-shrink: 0; }
.hl strong      { display: block; font-weight: 700; margin-bottom: 0.2rem; }
.hl p           { font-size: 0.875rem; color: var(--muted); line-height: 1.6; }

@media (max-width: 768px) {
  .stats-bar  { flex-direction: column; gap: 1.75rem; padding: 2rem; }
  .stat-sep   { width: 48px; height: 1px; }
  .about-body { grid-template-columns: 1fr; gap: 2.5rem; }
  .about-highlights { padding-top: 0; }
}
```

- [ ] **Step 3: 確認 About**

捲動至 About。預期：淺灰底、白色 stats bar 含三欄大數字（2010 / 美+歐 / 10+），下方兩欄：左側公司描述＋meta 資訊，右側三個 highlight 卡片。

- [ ] **Step 4: Commit**

```bash
git add index.html style.css
git commit -m "feat: about section with stats bar and company highlights"
```

---

### Task 5: Products Section

**Files:**
- Modify: `index.html` — about 之後加入 products HTML
- Modify: `style.css` — append products CSS

- [ ] **Step 1: 在 about section 之後加入 products HTML**

```html
  <!-- ===== PRODUCTS ===== -->
  <section class="products" id="products">
    <div class="container">
      <div class="sec-head">
        <p class="tag">商品分類</p>
        <h2 class="h2">10 大商品品項</h2>
        <p class="sec-desc">所有商品均提供客製化服務，定價請電洽詢問</p>
      </div>
      <div class="prod-grid">

        <div class="prod-card">
          <div class="prod-icon">🧵</div>
          <div class="prod-name">布疋</div>
          <div class="prod-en">Fabrics</div>
          <div class="prod-detail">刷毛布・運動布料・針織布</div>
        </div>

        <div class="prod-card">
          <div class="prod-icon">👕</div>
          <div class="prod-name">短袖</div>
          <div class="prod-en">Short Sleeve</div>
          <div class="prod-detail">圓T恤・POLO衫・吸濕透氣</div>
        </div>

        <div class="prod-card">
          <div class="prod-icon">🦺</div>
          <div class="prod-name">背心</div>
          <div class="prod-en">Vest</div>
          <div class="prod-detail">羽絨背心・一般背心</div>
        </div>

        <div class="prod-card">
          <div class="prod-icon">👔</div>
          <div class="prod-name">七分袖</div>
          <div class="prod-en">¾ Sleeve</div>
          <div class="prod-detail">圓T恤・吸濕透氣</div>
        </div>

        <div class="prod-card">
          <div class="prod-icon">🧣</div>
          <div class="prod-name">高領衫</div>
          <div class="prod-en">Turtleneck</div>
          <div class="prod-detail">保暖舒服款</div>
        </div>

        <div class="prod-card">
          <div class="prod-icon">🧢</div>
          <div class="prod-name">帽T</div>
          <div class="prod-en">Hoodie</div>
          <div class="prod-detail">連帽大學T・多款式</div>
        </div>

        <div class="prod-card">
          <div class="prod-icon">🌬️</div>
          <div class="prod-name">防風外套</div>
          <div class="prod-en">Windbreaker</div>
          <div class="prod-detail">造形外套・防風款</div>
        </div>

        <div class="prod-card">
          <div class="prod-icon">🧥</div>
          <div class="prod-name">薄外套</div>
          <div class="prod-en">Light Jacket</div>
          <div class="prod-detail">適合春夏季節</div>
        </div>

        <div class="prod-card prod-card--featured">
          <div class="prod-icon">🏃</div>
          <div class="prod-name">運動服裝（整套）</div>
          <div class="prod-en">Sports Set</div>
          <div class="prod-detail">背心＋長褲套裝・透氣舒服</div>
        </div>

        <div class="prod-card">
          <div class="prod-icon">👖</div>
          <div class="prod-name">長褲</div>
          <div class="prod-en">Pants</div>
          <div class="prod-detail">運動長褲・適合各類運動</div>
        </div>

      </div>
      <p class="prod-note">
        所有商品定價請<a href="#contact" class="link-blue">電洽詢問</a>
        &nbsp;·&nbsp; 統一編號 25139207
      </p>
    </div>
  </section>
```

- [ ] **Step 2: Append products CSS to style.css**

```css
/* ============================================================
   Products
   ============================================================ */
.products { padding: 6rem 2rem; background: var(--bg); scroll-margin-top: 70px; }

.sec-head       { text-align: center; margin-bottom: 3.5rem; }
.sec-desc       { color: var(--muted); font-size: 0.95rem; max-width: 420px; margin: 0.5rem auto 0; }

.prod-grid {
  display: grid;
  grid-template-columns: repeat(5, 1fr);
  gap: 1.25rem;
  margin-bottom: 2rem;
}
.prod-card {
  background: var(--secondary-bg);
  border: 1.5px solid var(--border);
  border-radius: var(--radius);
  padding: 1.75rem 1.25rem;
  text-align: center;
  transition: var(--ease);
  position: relative;
  overflow: hidden;
}
.prod-card::after {
  content: '';
  position: absolute;
  bottom: 0; left: 0; right: 0;
  height: 3px;
  background: var(--accent);
  transform: scaleX(0);
  transform-origin: left;
  transition: transform 0.3s ease;
}
.prod-card:hover {
  border-color: var(--accent);
  transform: translateY(-4px);
  box-shadow: 0 8px 24px rgba(0,102,255,0.12);
}
.prod-card:hover::after       { transform: scaleX(1); }
.prod-card--featured {
  background: rgba(0,102,255,0.04);
  border-color: rgba(0,102,255,0.25);
}
.prod-icon   { font-size: 2rem; margin-bottom: 0.75rem; }
.prod-name   { font-size: 0.95rem; font-weight: 700; margin-bottom: 0.2rem; }
.prod-en     {
  font-family: var(--font-en);
  font-size: 0.65rem; font-weight: 700;
  letter-spacing: 0.06em; text-transform: uppercase;
  color: var(--accent); margin-bottom: 0.5rem;
}
.prod-detail { font-size: 0.75rem; color: var(--muted); line-height: 1.5; }
.prod-note   { text-align: center; font-size: 0.85rem; color: var(--muted); }
.link-blue   { color: var(--accent); font-weight: 600; }
.link-blue:hover { text-decoration: underline; }

@media (max-width: 900px) { .prod-grid { grid-template-columns: repeat(3, 1fr); } }
@media (max-width: 600px) { .prod-grid { grid-template-columns: repeat(2, 1fr); } }
```

- [ ] **Step 3: 確認 Products**

捲動至 Products。預期：白色背景、5×2 Grid 共 10 張卡片，各有 emoji icon + 中文名 + 英文標籤 + 描述文字。Hover：卡片上移＋藍色邊框＋底部藍條從左滑出。

- [ ] **Step 4: Commit**

```bash
git add index.html style.css
git commit -m "feat: products section with 10-card grid and hover animations"
```

---

### Task 6: Services Timeline Section

**Files:**
- Modify: `index.html` — products 之後加入 services HTML
- Modify: `style.css` — append services CSS

- [ ] **Step 1: 在 products section 之後加入 services HTML**

```html
  <!-- ===== SERVICES ===== -->
  <section class="services" id="services">
    <div class="container">
      <div class="sec-head">
        <p class="tag">服務流程</p>
        <h2 class="h2" style="color:#fff">一條龍服務 · 三步驟完成</h2>
      </div>
      <div class="timeline">
        <div class="tl-track" aria-hidden="true"></div>

        <div class="tl-step">
          <div class="tl-num">01</div>
          <div class="tl-icon">🧪</div>
          <h3 class="tl-title">布料研發</h3>
          <p class="tl-desc">功能性針織布、刷毛布、運動布料。精湛的布料研發能力，提供多種材質選擇。</p>
          <ul class="tl-list">
            <li>吸濕排汗布料</li>
            <li>刷毛保暖布料</li>
            <li>針織運動布料</li>
          </ul>
        </div>

        <div class="tl-step">
          <div class="tl-num">02</div>
          <div class="tl-icon">⚙️</div>
          <h3 class="tl-title">製衣生產</h3>
          <p class="tl-desc">嚴格品質管控，專業製衣工廠。客製化團服、運動服、休閒服全系列製作。</p>
          <ul class="tl-list">
            <li>客製化版型設計</li>
            <li>嚴格品管流程</li>
            <li>團體制服・企業服</li>
          </ul>
        </div>

        <div class="tl-step">
          <div class="tl-num">03</div>
          <div class="tl-icon">📦</div>
          <h3 class="tl-title">成品交付</h3>
          <p class="tl-desc">全台自取服務，同時提供美國、歐洲出口。彈性交期配合客戶需求。</p>
          <ul class="tl-list">
            <li>全台自取配合</li>
            <li>出口美國・歐洲</li>
            <li>彈性交期安排</li>
          </ul>
        </div>

      </div>
    </div>
  </section>
```

- [ ] **Step 2: Append services CSS to style.css**

```css
/* ============================================================
   Services
   ============================================================ */
.services { padding: 6rem 2rem; background: var(--dark); scroll-margin-top: 70px; }
.services .sec-head { margin-bottom: 4rem; }
.services .tag { color: var(--accent); }

.timeline {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 2rem;
  position: relative;
}
.tl-track {
  position: absolute;
  top: 56px; left: calc(100% / 6); right: calc(100% / 6);
  height: 0;
  border-top: 2px dashed rgba(0,102,255,0.35);
  z-index: 0;
}
.tl-step {
  background: var(--dark-2);
  border: 1px solid rgba(255,255,255,0.07);
  border-radius: var(--radius);
  padding: 2.5rem 1.75rem;
  position: relative;
  z-index: 1;
  transition: var(--ease);
}
.tl-step:hover {
  border-color: rgba(0,102,255,0.4);
  box-shadow: 0 8px 32px rgba(0,102,255,0.1);
  transform: translateY(-4px);
}
.tl-num {
  font-family: var(--font-en);
  font-size: 0.68rem; font-weight: 700; letter-spacing: 0.15em;
  color: var(--accent); margin-bottom: 1rem;
}
.tl-icon  { font-size: 2rem; margin-bottom: 1rem; }
.tl-title { font-size: 1.15rem; font-weight: 700; color: #fff; margin-bottom: 0.75rem; }
.tl-desc  { font-size: 0.875rem; color: rgba(255,255,255,0.5); line-height: 1.7; margin-bottom: 1.25rem; }
.tl-list  { display: flex; flex-direction: column; gap: 0.4rem; }
.tl-list li {
  font-size: 0.8rem;
  color: rgba(255,255,255,0.4);
  padding-left: 1.1rem;
  position: relative;
}
.tl-list li::before { content: '—'; position: absolute; left: 0; color: var(--accent); }

@media (max-width: 768px) {
  .timeline      { grid-template-columns: 1fr; }
  .tl-track      { display: none; }
}
```

- [ ] **Step 3: 確認 Services**

捲動至 Services。預期：深色背景、三欄卡片（01布料研發・02製衣生產・03成品交付），卡片間有虛線藍色連接軌道（行動版隱藏）。Hover：卡片上移＋藍色邊框。

- [ ] **Step 4: Commit**

```bash
git add index.html style.css
git commit -m "feat: services timeline with 3-step flow on dark background"
```

---

### Task 7: Contact Section + Footer

**Files:**
- Modify: `index.html` — services 之後加入 contact + footer HTML
- Modify: `style.css` — append contact + footer CSS

- [ ] **Step 1: 在 services section 之後加入 contact + footer HTML**

```html
  <!-- ===== CONTACT ===== -->
  <section class="contact" id="contact">
    <div class="container">
      <div class="sec-head">
        <p class="tag">聯絡我們</p>
        <h2 class="h2">歡迎洽詢合作</h2>
      </div>
      <div class="contact-grid">

        <div class="contact-info">
          <div class="ci">
            <span class="ci-icon">📍</span>
            <div>
              <div class="ci-label">地址</div>
              <div class="ci-val">桃園市楊梅區民族路五段 285 巷 17 號</div>
            </div>
          </div>
          <div class="ci">
            <span class="ci-icon">📞</span>
            <div>
              <div class="ci-label">電話</div>
              <div class="ci-val"><a href="tel:034903626">03-490-3626</a></div>
            </div>
          </div>
          <div class="ci">
            <span class="ci-icon">📱</span>
            <div>
              <div class="ci-label">手機</div>
              <div class="ci-val"><a href="tel:0933162733">0933-162-733</a></div>
            </div>
          </div>
          <div class="ci">
            <span class="ci-icon">📠</span>
            <div>
              <div class="ci-label">傳真</div>
              <div class="ci-val">03-490-9226</div>
            </div>
          </div>
          <div class="ci">
            <span class="ci-icon">✉️</span>
            <div>
              <div class="ci-label">Email</div>
              <div class="ci-val">
                <a href="mailto:chainwide1@gmail.com">chainwide1@gmail.com</a><br>
                <a href="mailto:chainwide@gmail.com">chainwide@gmail.com</a>
              </div>
            </div>
          </div>
          <div class="ci">
            <span class="ci-icon">🕐</span>
            <div>
              <div class="ci-label">營業時間</div>
              <div class="ci-val">週一至週五 08:30 – 17:30</div>
            </div>
          </div>
          <div class="ci">
            <span class="ci-icon">👤</span>
            <div>
              <div class="ci-label">聯絡人</div>
              <div class="ci-val">吳惠珍 小姐</div>
            </div>
          </div>
        </div>

        <div class="contact-map">
          <!-- Google Maps embed for 桃園市楊梅區民族路五段285巷17號 -->
          <iframe
            title="ChainWide 程寬有限公司 地圖"
            src="https://maps.google.com/maps?q=桃園市楊梅區民族路五段285巷17號&output=embed&z=16"
            width="100%" height="100%"
            style="border:0;"
            allowfullscreen=""
            loading="lazy"
            referrerpolicy="no-referrer-when-downgrade">
          </iframe>
        </div>

      </div>
    </div>
  </section>

  <!-- ===== FOOTER ===== -->
  <footer class="footer">
    <div class="container footer-inner">
      <div class="footer-brand">
        <span class="logo-en" style="font-family:var(--font-en);font-size:1.4rem;font-weight:900;color:#fff;letter-spacing:-0.03em;">ChainWide</span>
        <span style="font-size:0.65rem;color:rgba(255,255,255,0.4);letter-spacing:0.08em;margin-top:0.15rem;">程寬有限公司</span>
        <p class="footer-copy">統一編號：25139207<br>桃園市楊梅區民族路五段 285 巷 17 號</p>
      </div>
      <div class="footer-col">
        <strong class="footer-col-title">快速連結</strong>
        <ul>
          <li><a href="#about">關於我們</a></li>
          <li><a href="#products">商品分類</a></li>
          <li><a href="#services">服務流程</a></li>
          <li><a href="#contact">聯絡我們</a></li>
        </ul>
      </div>
      <div class="footer-col">
        <strong class="footer-col-title">聯絡資訊</strong>
        <ul>
          <li><a href="tel:034903626">03-490-3626</a></li>
          <li><a href="tel:0933162733">0933-162-733</a></li>
          <li><a href="mailto:chainwide1@gmail.com">chainwide1@gmail.com</a></li>
        </ul>
      </div>
    </div>
    <div class="footer-bottom">
      <div class="container">
        © 2024 ChainWide 程寬有限公司 · All rights reserved.
      </div>
    </div>
  </footer>
```

- [ ] **Step 2: Append contact + footer CSS to style.css**

```css
/* ============================================================
   Contact
   ============================================================ */
.contact { padding: 6rem 2rem; background: var(--secondary-bg); scroll-margin-top: 70px; }

.contact-grid {
  display: grid;
  grid-template-columns: 2fr 3fr;
  gap: 3rem;
  align-items: start;
}
.contact-info { display: flex; flex-direction: column; gap: 1.5rem; }
.ci           { display: flex; gap: 1.25rem; align-items: flex-start; }
.ci-icon      { font-size: 1.2rem; flex-shrink: 0; width: 26px; text-align: center; margin-top: 2px; }
.ci-label     {
  font-family: var(--font-en);
  font-size: 0.65rem; font-weight: 700;
  letter-spacing: 0.1em; text-transform: uppercase;
  color: var(--muted); margin-bottom: 0.15rem;
}
.ci-val       { font-size: 0.9rem; font-weight: 500; line-height: 1.65; }
.ci-val a     { transition: color 0.2s; }
.ci-val a:hover { color: var(--accent); }

.contact-map {
  height: 440px;
  border-radius: var(--radius);
  overflow: hidden;
  box-shadow: 0 4px 24px rgba(0,0,0,0.1);
  border: 1px solid var(--border);
}
.contact-map iframe { width: 100%; height: 100%; display: block; }

@media (max-width: 768px) {
  .contact-grid { grid-template-columns: 1fr; }
  .contact-map  { height: 280px; }
}

/* ============================================================
   Footer
   ============================================================ */
.footer { background: var(--dark); padding: 4rem 2rem 0; }
.footer-inner {
  display: grid;
  grid-template-columns: 2fr 1fr 1fr;
  gap: 3rem;
  padding-bottom: 3rem;
}
.footer-brand { display: flex; flex-direction: column; }
.footer-copy  { font-size: 0.78rem; color: rgba(255,255,255,0.3); margin-top: 0.75rem; line-height: 1.8; }
.footer-col-title {
  display: block;
  font-family: var(--font-en);
  font-size: 0.68rem; font-weight: 700;
  letter-spacing: 0.12em; text-transform: uppercase;
  color: rgba(255,255,255,0.9); margin-bottom: 1rem;
}
.footer-col ul { display: flex; flex-direction: column; gap: 0.6rem; }
.footer-col a  {
  font-size: 0.875rem;
  color: rgba(255,255,255,0.45);
  transition: color 0.2s;
}
.footer-col a:hover { color: var(--accent); }
.footer-bottom {
  border-top: 1px solid rgba(255,255,255,0.07);
  padding: 1.25rem 0;
  font-size: 0.75rem;
  color: rgba(255,255,255,0.25);
  text-align: center;
}
.footer-bottom .container { padding: 0; }

@media (max-width: 768px) {
  .footer-inner { grid-template-columns: 1fr; gap: 2rem; }
}
```

- [ ] **Step 3: 確認 Contact + Footer**

捲動至 Contact。預期：淺灰背景，左欄 7 個聯絡資訊條目（icon + label + 值），右欄 Google Maps iframe（440px 高）。Footer：深色背景，三欄（品牌・快速連結・聯絡），最底部版權列。

- [ ] **Step 4: Commit**

```bash
git add index.html style.css
git commit -m "feat: contact section with maps embed and footer"
```

---

### Task 8: JavaScript — Navbar scroll + Hamburger

**Files:**
- Modify: `index.html` — 替換 `<script>` 標籤內容

- [ ] **Step 1: 替換 index.html 底部 `<script>` 內容**

找到 `<script>` 標籤（`// JS added in Task 8` 那行）並替換整個 script 內容為：

```js
    (function () {
      const navbar    = document.getElementById('navbar');
      const hamburger = document.getElementById('hamburger');
      const navLinks  = document.getElementById('navLinks');

      // Navbar darkens after 80px scroll
      window.addEventListener('scroll', function () {
        if (window.scrollY > 80) {
          navbar.classList.add('scrolled');
        } else {
          navbar.classList.remove('scrolled');
        }
      }, { passive: true });

      // Hamburger toggle
      hamburger.addEventListener('click', function () {
        const isOpen = hamburger.classList.toggle('open');
        navLinks.classList.toggle('open', isOpen);
        hamburger.setAttribute('aria-label', isOpen ? '關閉選單' : '開啟選單');
        document.body.style.overflow = isOpen ? 'hidden' : '';
      });

      // Close menu when nav link clicked
      navLinks.querySelectorAll('.nav-link').forEach(function (link) {
        link.addEventListener('click', function () {
          hamburger.classList.remove('open');
          navLinks.classList.remove('open');
          hamburger.setAttribute('aria-label', '開啟選單');
          document.body.style.overflow = '';
        });
      });
    })();
```

- [ ] **Step 2: 確認 JS 行為**

開啟 `index.html` 並測試：

| 操作 | 預期結果 |
|------|---------|
| 頁面載入時捲動 > 80px | Navbar 背景變深色（`#111`） |
| 捲回頂部 | Navbar 背景消失（透明） |
| 視窗縮小 < 768px | 顯示漢堡圖示 |
| 點擊漢堡圖示 | 全螢幕選單展開，圖示變 × |
| 點擊選單中任一連結 | 選單收合，捲動至對應區塊 |

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: navbar scroll darkening and hamburger menu toggle with body scroll lock"
```

---

### Task 9: 最終檢查與 polish

**Files:**
- Modify: `style.css` — 補充 scroll-margin-top 與微調

- [ ] **Step 1: 確認各區塊 scroll-margin-top**

確認 `style.css` 中 `#about`, `#products`, `#services`, `#contact` 都有 `scroll-margin-top: 70px`（已在 Task 4–7 中各自加入）。若任一區塊缺少，append：

```css
/* Ensure anchor scroll offset covers fixed navbar */
#about, #products, #services, #contact { scroll-margin-top: 70px; }
```

- [ ] **Step 2: 全頁視覺走查**

在瀏覽器開啟 `index.html` 並依序確認：

| 區塊 | 檢查點 |
|------|--------|
| Navbar | 頂部透明→捲動後深色，行動版漢堡選單運作正常 |
| Hero | 全螢幕深色＋幾何紋路，大標題藍色 accent，兩個 CTA 按鈕，右側標籤，底部捲動提示 |
| About | 淺灰底，stats bar（2010／美+歐／10+），兩欄描述＋highlights |
| Products | 白底，5×2 Grid，10 張卡片，hover 動畫正常 |
| Services | 深色底，三欄卡片＋虛線連接，hover 上移 |
| Contact | 淺灰底，7 條聯絡資訊，地圖 iframe |
| Footer | 深色底，三欄，版權列 |

行動版（視窗縮小至 375px）：
- Navbar：漢堡選單可用
- Products：2 欄 Grid
- Contact：單欄，地圖縮小至 280px

- [ ] **Step 3: Final commit**

```bash
git add index.html style.css
git commit -m "feat: complete ChainWide redesign - modern one-page website

Full-width sports-brand aesthetic (Adidas style):
- White bg + electric blue #0066ff + dark #111111
- 7 sections: Navbar, Hero, About, Products, Services, Contact, Footer
- Mobile responsive at 768px breakpoint
- Pure HTML/CSS/JS, zero dependencies"
```

---

## Self-Review

### Spec Coverage Check

| 規格需求 | 實作 Task |
|---------|----------|
| Navbar — logo 左、導覽右、捲動後固定加深 | Task 2 + Task 8 |
| Hero — 全寬大標語、幾何紋路、CTA、標籤 | Task 3 |
| About — 三欄數字（2010、美歐、10+）+ 公司簡介 | Task 4 |
| Products — 10 卡片 Grid、hover 藍色底線 | Task 5 |
| Services — 三步驟 Timeline | Task 6 |
| Contact — 聯絡資訊 + 地圖 | Task 7 |
| Footer — 公司名、版權、快速連結 | Task 7 |
| 響應式 768px 漢堡選單 | Task 2 CSS + Task 8 JS |
| Google Fonts Inter + Noto Sans TC | Task 1 |
| 電光藍 #0066ff 主色 | Task 1 CSS vars |

所有規格需求均有對應 Task，無缺漏。

### Variable Consistency

- `--accent` (`#0066ff`) 使用於：Navbar underline, Hero title, stats bar numbers, product card hover, services track, contact links
- `--dark` (`#111111`) 使用於：Navbar scrolled, Hero bg, Services bg, Footer bg
- `--max-width` (`1200px`) 統一用於 `.container`

### No Placeholders

無 TBD / TODO / "similar to above" 等佔位符，所有 step 均含完整 HTML/CSS/JS 程式碼。
