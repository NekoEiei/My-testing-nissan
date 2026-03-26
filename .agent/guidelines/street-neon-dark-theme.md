# 🎨 Street Neon Dark — Design Guideline

> **Version:** 1.0 | **Theme:** Modern Street / Urban Cyber  
> ทุก agent ที่สร้างหน้าเว็บสำหรับโปรเจคนี้ **ต้องปฏิบัติตาม guideline นี้เสมอ** เพื่อความสอดคล้องของ Theme

---

## 1. Core Philosophy

สไตล์เว็บนี้คือ **"Urban Cyber Street"** — ผสมความเท่ของ streetwear วัฒนธรรม underground, แสงนีออน และ cyberpunk aesthetic  
- **Mood:** มืด, ลึกลับ, พลังงานสูง, edgy, premium underground
- **Feel:** เหมือนอยู่ในย่าน Shibuya ตอนกลางคืน หรือ art gallery ของ street artist ระดับโลก
- **NOT:** ไม่ใช่ corporate/clean/minimal แบบ Apple — ต้องมี attitude และ personality

---

## 2. Color System (Design Tokens)

### Primary Palette
```css
:root {
  /* === BACKGROUNDS === */
  --color-bg-base:        #0a0a0f;   /* ดำลึก — base ทั้งหมด */
  --color-bg-surface:     #111118;   /* Surface cards, panels */
  --color-bg-elevated:    #1a1a25;   /* Elevated elements, dropdowns */
  --color-bg-overlay:     #12121c;   /* Modal, sidebar overlays */

  /* === NEON ACCENT — PINK-PURPLE === */
  --color-neon-pink:      #ff2d78;   /* Hot pink นีออนหลัก */
  --color-neon-magenta:   #e91e8c;   /* Magenta สำหรับ hover */
  --color-neon-purple:    #bf2fff;   /* Purple นีออน secondary */
  --color-neon-violet:    #7928ca;   /* Deep violet สำหรับ gradient */
  --color-neon-lavender:  #d446ff;   /* Lavender accent อ่อน */

  /* === GLOW VERSIONS (ใช้ใน box-shadow / text-shadow) === */
  --glow-pink:            0 0 12px #ff2d78, 0 0 30px rgba(255,45,120,0.4);
  --glow-purple:          0 0 12px #bf2fff, 0 0 30px rgba(191,47,255,0.4);
  --glow-pink-soft:       0 0 20px rgba(255,45,120,0.25);
  --glow-purple-soft:     0 0 20px rgba(191,47,255,0.25);

  /* === GRADIENT PRESETS === */
  --gradient-neon:        linear-gradient(135deg, #ff2d78 0%, #bf2fff 100%);
  --gradient-neon-h:      linear-gradient(90deg,  #ff2d78 0%, #bf2fff 100%);
  --gradient-dark-neon:   linear-gradient(135deg, #1a1a25 0%, #0d0d1a 100%);
  --gradient-glow-bg:     radial-gradient(ellipse at 50% 0%, rgba(191,47,255,0.15) 0%, transparent 60%);
  --gradient-scanline:    repeating-linear-gradient(
                            0deg,
                            transparent,
                            transparent 2px,
                            rgba(255,255,255,0.015) 2px,
                            rgba(255,255,255,0.015) 4px
                          );

  /* === TEXT === */
  --color-text-primary:   #f0f0ff;   /* ขาวอมม่วงเล็กน้อย */
  --color-text-secondary: #8888aa;   /* Mid-tone สำหรับ subtitles */
  --color-text-muted:     #44445a;   /* Placeholder, disabled */
  --color-text-neon:      #ff2d78;   /* Text ที่ต้องการนีออน */

  /* === BORDERS === */
  --color-border-default: rgba(255, 45, 120, 0.2);
  --color-border-bright:  rgba(255, 45, 120, 0.6);
  --color-border-purple:  rgba(191, 47, 255, 0.3);
  --color-border-subtle:  rgba(255, 255, 255, 0.06);

  /* === UTILITY === */
  --color-success:        #00ff87;
  --color-warning:        #ffaa00;
  --color-danger:         #ff3333;
  --color-info:           #00c8ff;
}
```

### ❌ สีที่ห้ามใช้ใน Theme นี้
- ห้ามใช้ background สีขาว หรือสว่าง
- ห้ามใช้สีน้ำเงิน corporate (#0066CC, #1976D2)
- ห้ามใช้ gradient ที่มี green เป็นหลัก
- ห้ามใช้สีเทาล้วน ๆ โดยไม่มี undertone ม่วง/ชมพู

---

## 3. Typography

### Font Stack
```css
/* ใน <head> ของทุกหน้า ให้ load font เหล่านี้ */
@import url('https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@300;400;500;600;700&family=Barlow+Condensed:ital,wght@0,400;0,600;0,700;0,800;0,900;1,700&family=JetBrains+Mono:wght@400;500;700&display=swap');

:root {
  /* Heading — Bold, condensed, street energy */
  --font-heading:   'Barlow Condensed', 'Space Grotesk', sans-serif;

  /* Body — Clean, modern, readable */
  --font-body:      'Space Grotesk', system-ui, sans-serif;

  /* Mono — สำหรับ code, badge, label เทคนิค */
  --font-mono:      'JetBrains Mono', 'Courier New', monospace;
}
```

### Type Scale
```css
:root {
  --text-xs:    0.75rem;    /* 12px — labels, captions */
  --text-sm:    0.875rem;   /* 14px — body small */
  --text-base:  1rem;       /* 16px — body default */
  --text-lg:    1.125rem;   /* 18px */
  --text-xl:    1.25rem;    /* 20px */
  --text-2xl:   1.5rem;     /* 24px */
  --text-3xl:   1.875rem;   /* 30px */
  --text-4xl:   2.25rem;    /* 36px */
  --text-5xl:   3rem;       /* 48px — section hero */
  --text-6xl:   3.75rem;    /* 60px */
  --text-7xl:   4.5rem;     /* 72px — hero title */
  --text-8xl:   6rem;       /* 96px — display */
}
```

### Typography Rules
- **H1 / Hero Title:** `font-family: var(--font-heading); font-weight: 900; text-transform: uppercase; letter-spacing: -0.02em;`
- **H2 / Section Title:** `font-weight: 800; text-transform: uppercase; letter-spacing: 0.05em;`
- **Body:** `font-family: var(--font-body); font-weight: 400; line-height: 1.7;`
- **Neon Text Effect:** ใช้ `text-shadow: var(--glow-pink)` บน text ที่ต้องการเน้น
- **Mono Labels:** ใช้ตัวพิมพ์ใหญ่ + letter-spacing กว้างเสมอ

---

## 4. Spacing & Layout

```css
:root {
  /* === SPACING SCALE === */
  --space-1:   0.25rem;   /* 4px */
  --space-2:   0.5rem;    /* 8px */
  --space-3:   0.75rem;   /* 12px */
  --space-4:   1rem;      /* 16px */
  --space-5:   1.25rem;   /* 20px */
  --space-6:   1.5rem;    /* 24px */
  --space-8:   2rem;      /* 32px */
  --space-10:  2.5rem;    /* 40px */
  --space-12:  3rem;      /* 48px */
  --space-16:  4rem;      /* 64px */
  --space-20:  5rem;      /* 80px */
  --space-24:  6rem;      /* 96px */
  --space-32:  8rem;      /* 128px */

  /* === LAYOUT === */
  --container-max:   1200px;
  --container-wide:  1440px;
  --section-padding: var(--space-20) var(--space-6);

  /* === BORDER RADIUS === */
  --radius-sm:   4px;
  --radius-md:   8px;
  --radius-lg:   12px;
  --radius-xl:   16px;
  --radius-2xl:  24px;
  --radius-pill: 9999px;
}
```

---

## 5. Component Patterns

### 5.1 Card

```css
.card {
  background: var(--color-bg-surface);
  border: 1px solid var(--color-border-default);
  border-radius: var(--radius-lg);
  padding: var(--space-6);
  position: relative;
  overflow: hidden;
  transition: border-color 0.3s ease, box-shadow 0.3s ease, transform 0.3s ease;
}

/* Corner accent line — signature street element */
.card::before {
  content: '';
  position: absolute;
  top: 0; left: 0;
  width: 40px; height: 2px;
  background: var(--gradient-neon);
}

.card:hover {
  border-color: var(--color-border-bright);
  box-shadow: var(--glow-pink-soft);
  transform: translateY(-2px);
}
```

### 5.2 Button

```css
/* Primary Button */
.btn-primary {
  background: var(--gradient-neon);
  color: #fff;
  font-family: var(--font-heading);
  font-weight: 700;
  font-size: var(--text-sm);
  text-transform: uppercase;
  letter-spacing: 0.1em;
  padding: var(--space-3) var(--space-8);
  border: none;
  border-radius: var(--radius-md);
  cursor: pointer;
  position: relative;
  overflow: hidden;
  transition: box-shadow 0.3s ease, transform 0.2s ease;
}
.btn-primary:hover {
  box-shadow: var(--glow-pink);
  transform: translateY(-1px);
}
.btn-primary:active { transform: translateY(0); }

/* Ghost / Outline Button */
.btn-ghost {
  background: transparent;
  color: var(--color-neon-pink);
  border: 1px solid var(--color-border-bright);
  font-family: var(--font-heading);
  font-weight: 700;
  font-size: var(--text-sm);
  text-transform: uppercase;
  letter-spacing: 0.1em;
  padding: var(--space-3) var(--space-8);
  border-radius: var(--radius-md);
  cursor: pointer;
  transition: background 0.3s ease, box-shadow 0.3s ease;
}
.btn-ghost:hover {
  background: rgba(255, 45, 120, 0.1);
  box-shadow: var(--glow-pink-soft);
}
```

### 5.3 Tag / Badge

```css
.badge {
  display: inline-flex;
  align-items: center;
  gap: var(--space-1);
  background: rgba(255, 45, 120, 0.12);
  color: var(--color-neon-pink);
  border: 1px solid rgba(255, 45, 120, 0.3);
  font-family: var(--font-mono);
  font-size: var(--text-xs);
  font-weight: 500;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  padding: 2px var(--space-3);
  border-radius: var(--radius-pill);
}
```

### 5.4 Section Label

```css
/* Label เล็กๆ เหนือ section heading — สไตล์ street */
.section-label {
  font-family: var(--font-mono);
  font-size: var(--text-xs);
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.2em;
  color: var(--color-neon-pink);
  display: flex;
  align-items: center;
  gap: var(--space-2);
}
.section-label::before {
  content: '';
  display: block;
  width: 20px;
  height: 2px;
  background: var(--gradient-neon);
}
```

### 5.5 Divider / Line

```css
.neon-divider {
  border: none;
  height: 1px;
  background: linear-gradient(90deg, transparent, var(--color-neon-pink), var(--color-neon-purple), transparent);
  opacity: 0.5;
  margin: var(--space-12) 0;
}
```

### 5.6 Input Field

```css
.input {
  background: var(--color-bg-elevated);
  border: 1px solid var(--color-border-subtle);
  border-radius: var(--radius-md);
  color: var(--color-text-primary);
  font-family: var(--font-body);
  font-size: var(--text-base);
  padding: var(--space-3) var(--space-4);
  width: 100%;
  transition: border-color 0.3s ease, box-shadow 0.3s ease;
  outline: none;
}
.input::placeholder { color: var(--color-text-muted); }
.input:focus {
  border-color: var(--color-neon-pink);
  box-shadow: 0 0 0 3px rgba(255, 45, 120, 0.15);
}
```

---

## 6. Texture & Effects

### 6.1 Scanline Overlay (signature street/cyber effect)
```css
/* ใส่บน section hero หรือ card สำคัญ */
.scanline-overlay::after {
  content: '';
  position: absolute;
  inset: 0;
  background: var(--gradient-scanline);
  pointer-events: none;
  z-index: 1;
}
```

### 6.2 Grain Texture
```css
/* Subtle noise texture ทำให้ดูไม่ flat */
.grain-texture::before {
  content: '';
  position: fixed;
  inset: 0;
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)' opacity='0.04'/%3E%3C/svg%3E");
  pointer-events: none;
  z-index: 9999;
  opacity: 0.7;
}
```

### 6.3 Glowing Background Blobs
```css
/* Ambient neon glow ด้านหลัง — จำเป็นมาก */
.ambient-glow {
  position: absolute;
  border-radius: 50%;
  filter: blur(80px);
  pointer-events: none;
  z-index: 0;
}
.ambient-glow--pink {
  width: 400px; height: 400px;
  background: rgba(255, 45, 120, 0.12);
}
.ambient-glow--purple {
  width: 500px; height: 500px;
  background: rgba(191, 47, 255, 0.1);
}
```

### 6.4 Neon Border Glow Animation
```css
@keyframes neon-pulse {
  0%, 100% { box-shadow: var(--glow-pink-soft); }
  50%       { box-shadow: var(--glow-pink); }
}
.neon-pulse { animation: neon-pulse 3s ease-in-out infinite; }
```

---

## 7. Animation & Motion

### Rules
- **Easing Default:** `cubic-bezier(0.16, 1, 0.3, 1)` — fast out, smooth settle
- **Duration Short:** `150–200ms` — micro interactions
- **Duration Medium:** `300–400ms` — transitions, reveals
- **Duration Long:** `600–800ms` — page enter, hero animations
- ห้ามใช้ `linear` easing กับ UI transitions
- ห้าม disable animation โดยไม่มีเหตุผล — motion คือ identity ของ theme นี้

### Standard Transitions
```css
:root {
  --ease-out:   cubic-bezier(0.16, 1, 0.3, 1);
  --ease-in:    cubic-bezier(0.7, 0, 0.84, 0);
  --ease-inout: cubic-bezier(0.87, 0, 0.13, 1);
  --ease-spring: cubic-bezier(0.34, 1.56, 0.64, 1);
}

/* Fade-up entrance */
@keyframes fade-up {
  from { opacity: 0; transform: translateY(24px); }
  to   { opacity: 1; transform: translateY(0); }
}

/* Glitch effect — ใช้กับ headline ที่ต้องการ dramatic */
@keyframes glitch {
  0%   { clip-path: inset(20% 0 60% 0); transform: translate(-4px); }
  20%  { clip-path: inset(70% 0 10% 0); transform: translate(4px); }
  40%  { clip-path: inset(40% 0 40% 0); transform: translate(-2px); }
  60%  { clip-path: inset(10% 0 80% 0); transform: translate(2px); }
  80%  { clip-path: inset(50% 0 20% 0); transform: translate(-4px); }
  100% { clip-path: inset(0% 0 0% 0);  transform: translate(0); }
}

/* Shimmer — loading state */
@keyframes shimmer {
  0%   { background-position: -200% 0; }
  100% { background-position:  200% 0; }
}
.skeleton {
  background: linear-gradient(90deg,
    var(--color-bg-elevated) 25%,
    rgba(255,45,120,0.08) 50%,
    var(--color-bg-elevated) 75%
  );
  background-size: 200% 100%;
  animation: shimmer 1.8s ease-in-out infinite;
}
```

---

## 8. Navigation Bar

### Pattern
```html
<!-- Structure ที่ควรทำตาม -->
<nav class="navbar">
  <div class="navbar__logo">
    <!-- Logo หรือ Brand Name ใช้ font Barlow Condensed Weight 800 -->
  </div>
  <div class="navbar__links">
    <!-- Uppercase, mono font, small, letter-spacing กว้าง -->
  </div>
  <div class="navbar__actions">
    <!-- btn-ghost หรือ btn-primary -->
  </div>
</nav>
```

```css
.navbar {
  position: sticky; top: 0; z-index: 100;
  display: flex; align-items: center; justify-content: space-between;
  padding: var(--space-4) var(--space-8);
  background: rgba(10, 10, 15, 0.85);
  backdrop-filter: blur(20px) saturate(180%);
  border-bottom: 1px solid var(--color-border-subtle);
}
```

---

## 9. Hero Section

### Pattern
```css
.hero {
  min-height: 100vh;
  display: flex; align-items: center;
  position: relative;
  overflow: hidden;
  background: var(--color-bg-base);
}

/* ต้องมี ambient glow ด้านหลังเสมอ */
.hero::before {
  content: '';
  position: absolute;
  top: -20%; left: 30%;
  width: 600px; height: 600px;
  background: radial-gradient(circle, rgba(191,47,255,0.15) 0%, transparent 65%);
  pointer-events: none;
}

/* Hero title style */
.hero__title {
  font-family: var(--font-heading);
  font-weight: 900;
  font-size: clamp(var(--text-5xl), 8vw, var(--text-8xl));
  text-transform: uppercase;
  line-height: 0.95;
  letter-spacing: -0.02em;
  color: var(--color-text-primary);
}

/* Highlighted word ใน hero */
.hero__title .highlight {
  background: var(--gradient-neon);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}
```

---

## 10. Do's & Don'ts

| ✅ DO | ❌ DON'T |
|-------|---------|
| ใช้ background มืด (#0a0a0f ถึง #1a1a25) | ใช้ background ขาวหรือ light grey |
| ใช้สีชมพู-ม่วงนีออนเป็น accent หลัก | ใช้สีฟ้า/เขียวเป็น accent หลัก |
| Text transform uppercase กับ heading | Heading ตัวเล็กทั้งหมด |
| Glow / box-shadow บน interactive elements | Flat design ไม่มี depth |
| Font: Barlow Condensed + Space Grotesk | Font serif หรือ Comic Sans |
| Gradient text บน hero title | Hero title สีขาวล้วนทุกครั้ง |
| Blur backdrop บน overlay/navbar | Solid background บน overlay |
| Animation fade-up บน section reveal | Page ที่ไม่มี motion เลย |
| Scanline texture บน hero banner | Texture ที่ดูไม่ cyber/street |
| Corner accent lines บน card | ไม่มี visual personality ใน card |
| Radius เล็ก (4–12px) | Radius ใหญ่มาก (>24px) บน hero |
| Uppercase + mono font บน label/badge | Label ตัวเล็ก ไม่ mono |

---

## 11. Responsive Breakpoints

```css
/* Mobile First */
:root {
  --bp-sm:  640px;
  --bp-md:  768px;
  --bp-lg:  1024px;
  --bp-xl:  1280px;
  --bp-2xl: 1536px;
}

/* Usage */
@media (min-width: 640px)  { /* sm */ }
@media (min-width: 768px)  { /* md */ }
@media (min-width: 1024px) { /* lg */ }
@media (min-width: 1280px) { /* xl */ }
```

- Mobile: Stack ทุก column, แสดง menu เป็น hamburger
- Tablet: 2 columns layout ได้
- Desktop: Full layout ตาม design

---

## 12. Icon & Visual Language

- **ไอคอน:** ใช้ [Lucide Icons](https://lucide.dev) หรือ SVG custom — stroke-based เท่านั้น ห้าม filled icons
- **ขนาด:** 16px (sm), 20px (default), 24px (lg)
- **สีไอคอน:** `currentColor` เสมอ — ให้ inherit จาก text color
- **Stroke width:** 1.5–2px เท่านั้น

---

## 13. CSS Custom Property Quick Reference

```css
/* Copy-paste ส่วนนี้ขึ้นต้นทุก stylesheet */
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

html {
  font-family: var(--font-body);
  background: var(--color-bg-base);
  color: var(--color-text-primary);
  -webkit-font-smoothing: antialiased;
  scroll-behavior: smooth;
}

::selection {
  background: rgba(255, 45, 120, 0.35);
  color: #fff;
}

::-webkit-scrollbar { width: 6px; }
::-webkit-scrollbar-track { background: var(--color-bg-base); }
::-webkit-scrollbar-thumb {
  background: var(--color-neon-violet);
  border-radius: var(--radius-pill);
}
::-webkit-scrollbar-thumb:hover { background: var(--color-neon-pink); }
```

---

*Guideline นี้ใช้สำหรับทุก Agent และ Developer ที่ทำงานบนโปรเจคนี้ห้ามละเมิดโดยไม่มีเหตุผล*
