# Travel Website Builder Skill

Use this skill when creating or extending a travel management website in Arabic/English. It covers all patterns used in the **AL JUDE Travel & Tourism** project.

## Project Structure

```
travel-management-system/
├── index.html                    # Main portal with destination cards
├── antalya.html                  # Destination pricing dashboard pages
├── aqaba.html
├── azerbaijan.html
├── georgia.html
├── hurghada.html
├── indonesia-bali.html
├── istanbul.html
├── malaysia.html
├── maldives.html
├── singapore.html
├── sri-lanka.html
├── thailand.html
├── trabzon.html
├── vietnam.html
├── sharm-el-sheikh.html
├── charter.html                  # Charter flights page
├── contact.html                  # Contact page
├── sw.js                         # Service Worker (PWA)
├── manifest.json                 # PWA manifest
├── icon.svg                      # App icon
├── destinations/                 # Mirror copies organized by region
│   ├── egypt/                    #   sharm-el-sheikh.html, hurghada.html
│   ├── turkey/                   #   istanbul.html, antalya.html, trabzon.html
│   ├── caucasus/                 #   azerbaijan.html, georgia.html
│   ├── asia/                     #   7 destination files
│   └── local/                    #   aqaba.html
├── services/
│   ├── charter.html
│   └── contact.html
├── original/                     # Legacy original copies (do not edit)
└── .opencode/skills/
    └── travel-website-builder.md  # This file
```

## Adding a New Destination

### 1. Create the destination HTML page

Create a file like `new-destination.html` at root level. The page follows this pattern:

```
├── HEAD: meta (charset, viewport, manifest, theme-color, apple tags), title
├── LINK: Google Fonts (Cairo for Arabic, DM Sans/Jost/Cormorant Garamond for English)
├── STYLE: CSS variables, layout, card styles, pricing boxes, print styles
├── BODY:
│   ├── <a href="index.html"> back button (fixed, bottom-left)
│   ├── .hdr header bar (gradient background, title + print/PDF buttons)
│   ├── .tabs month switcher (May / June tabs)
│   ├── .ctrl controls bar (nights, room type, ticket price, currency, exchange rates, profit)
│   ├── .sum summary bar (hotel count, period, nights, ticket)
│   ├── .sbar search bar
│   ├── .sf star filter buttons (All, 3, 3+, 4, 5 stars)
│   ├── .tours-box tour list for selected nights
│   ├── .grid#grid hotel cards (rendered by JS)
│   ├── #bookingOverlay modal (booking form)
│   └── SCRIPT: data, render functions, booking, print
```

### 2. Add card to index.html

Each destination gets a card in the appropriate section:

```html
<div class="card" data-name="اسم الوجهة Destination Name" data-region="region">
  <a href="filename.html" class="card-link"></a>
  <div class="card-bg region" style="background-image:url('UNSPLASH_URL?w=400&q=80&auto=format&fit=crop')"></div>
  <div class="card-overlay"></div>
  <div class="card-body">
    <div class="card-icon">EMOJI</div>
    <div class="card-name">الاسم العربي</div>
    <div class="card-name-en">English Name</div>
    <div class="card-meta">
      <span class="card-badge region">اسم المنطقة</span>
      <span class="card-badge type">نوع الخدمة</span>
    </div>
  </div>
</div>
```

### 3. Update index.html counters

Increment `section-count` for the region section. Update `hero-stat-num` for total destinations.

### 4. Add nav link in index.html

Add a new `<a>` tab in the navigation bar if this is a new region.

## Unsplash Photo Workflow

### Finding photos
Search Unsplash for the destination: `websearch("site:unsplash.com " + destination + " beautiful travel")`

### Getting the download URL
Use `Invoke-WebRequest` with redirect following disabled to get the direct image URL:

```powershell
$url = "https://unsplash.com/photos/PHOTO_ID/download?force=true"
$result = Invoke-WebRequest -Uri $url -MaximumRedirection 0 -ErrorAction SilentlyContinue
$loc = $result.Headers.Location
# Result: https://images.unsplash.com/photo-XXXXXXXXXXX?ixlib=rb-4.1.0&...
```

### Building the card image URL
Strip the `ixlib` params and add your own:
```
https://images.unsplash.com/photo-XXXXXXXXXXX?w=400&q=80&auto=format&fit=crop
```

### Domain notes
- Always use `images.unsplash.com` (NOT `d2xsxph8kpxj0f.images.unsplash.com`)
- Avoid duplicate query parameters (`.crop?w=400&q=80&auto=format&fit=crop` is wrong)

## Card Design System

### CSS Variables
```css
--gold: #c9a84c;
--gold2: #e8c97a;
--dark: #0a1628;
--dark2: #0d1a2e;
--card: #111e35;
--border: rgba(201,168,76,0.2);
--text: #e8e0d0;
--text2: #a0a8b8;
```

### Region Gradient Backgrounds (fallback when no image)
```css
.card-bg.egypt    { background: linear-gradient(135deg,#0f3b2e,#1a6b4a); }
.card-bg.turkey   { background: linear-gradient(135deg,#0f2b4a,#1a4f7a); }
.card-bg.caucasus { background: linear-gradient(135deg,#2d1b4e,#4a2d7a); }
.card-bg.asia     { background: linear-gradient(135deg,#3d2a0e,#6b4a15); }
.card-bg.local    { background: linear-gradient(135deg,#3d0e0e,#6b1a1a); }
.card-bg.services { background: linear-gradient(135deg,#1a1a2e,#2d2d4e); }
```

### Card Structure
- `.card`: `position:relative; border-radius:16px; overflow:hidden;` with hover `translateY(-4px)` + shadow
- `.card-bg`: `position:absolute; inset:0; background-size:cover;` with hover `scale(1.08)` zoom
- `.card-overlay`: `background:linear-gradient(180deg,rgba(10,22,40,.15) 0%,rgba(10,22,40,.85) 100%)`
- `.card-body`: `position:relative; z-index:1; padding:20px; min-height:150px;`

### Card Badge Colors
```css
.card-badge.egypt    { background: rgba(15,59,46,.6);   color: rgba(255,255,255,.85); }
.card-badge.turkey   { background: rgba(15,43,74,.6);   color: rgba(255,255,255,.85); }
.card-badge.caucasus { background: rgba(45,27,78,.6);   color: rgba(255,255,255,.85); }
.card-badge.asia     { background: rgba(61,42,14,.6);   color: rgba(255,255,255,.85); }
.card-badge.local    { background: rgba(61,14,14,.6);   color: rgba(255,255,255,.85); }
.card-badge.services { background: rgba(26,26,46,.6);   color: rgba(255,255,255,.85); }
.card-badge.type     { background: rgba(255,255,255,.08); color: rgba(255,255,255,.7); }
```

## Booking System

### Booking Modal (add before `</body>`)
```html
<div id="bookingOverlay" style="display:none;position:fixed;top:0;left:0;width:100%;height:100%;background:rgba(0,0,0,0.6);z-index:99999;justify-content:center;align-items:center;font-family:Almarai,sans-serif;direction:rtl;" onclick="if(event.target===this)closeBooking()">
  <div style="background:#fff;border-radius:12px;padding:30px 25px;max-width:450px;width:92%;max-height:92vh;overflow-y:auto;position:relative;box-shadow:0 10px 40px rgba(0,0,0,0.3);">
    <span onclick="closeBooking()" style="position:absolute;top:10px;left:18px;font-size:30px;cursor:pointer;color:#999;line-height:1;font-weight:bold;">&times;</span>
    <h3 style="color:#b8860b;margin:0 0 5px 0;font-size:20px;">📋 حجز جديد</h3>
    <p style="color:#666;font-size:13px;margin:0 0 20px 0;">الجود للسياحة والسفر</p>
    <form id="bookingForm" onsubmit="event.preventDefault();submitBooking();">
      <div style="margin-bottom:12px;">
        <label style="display:block;font-size:13px;color:#555;margin-bottom:3px;font-weight:bold;">الباقة</label>
        <input type="text" id="bkPkg" readonly style="width:100%;padding:10px 12px;border:1px solid #ddd;border-radius:6px;font-size:14px;background:#f5f5f5;box-sizing:border-box;outline:none;">
      </div>
      <div style="margin-bottom:12px;">
        <label style="display:block;font-size:13px;color:#555;margin-bottom:3px;font-weight:bold;">الفندق / الخدمة</label>
        <input type="text" id="bkHotel" readonly style="width:100%;padding:10px 12px;border:1px solid #ddd;border-radius:6px;font-size:14px;background:#f5f5f5;box-sizing:border-box;outline:none;">
      </div>
      <div style="margin-bottom:12px;">
        <label style="display:block;font-size:13px;color:#555;margin-bottom:3px;font-weight:bold;">تاريخ الوصول</label>
        <input type="date" id="bkCheckin" required style="width:100%;padding:10px 12px;border:1px solid #ddd;border-radius:6px;font-size:14px;box-sizing:border-box;outline:none;">
      </div>
      <div style="margin-bottom:12px;">
        <label style="display:block;font-size:13px;color:#555;margin-bottom:3px;font-weight:bold;">تاريخ المغادرة</label>
        <input type="date" id="bkCheckout" required style="width:100%;padding:10px 12px;border:1px solid #ddd;border-radius:6px;font-size:14px;box-sizing:border-box;outline:none;">
      </div>
      [Adults / Children / Infants inputs in flex row]
      <div style="margin-bottom:12px;">
        <label style="display:block;font-size:13px;color:#555;margin-bottom:3px;font-weight:bold;">رقم واتساب <span style="color:red;">*</span></label>
        <input type="tel" id="bkPhone" required placeholder="9627xxxxxxxx" style="width:100%;padding:10px 12px;border:1px solid #ddd;border-radius:6px;font-size:14px;box-sizing:border-box;outline:none;" dir="ltr">
      </div>
      <button type="submit" style="width:100%;padding:12px;background:#b8860b;color:#fff;border:none;border-radius:8px;font-size:16px;cursor:pointer;font-weight:bold;">إرسال الحجز</button>
    </form>
  </div>
</div>
```

### Booking JS Functions
```javascript
function openBooking(pkg, hotel) {
  document.getElementById('bkPkg').value = pkg;
  document.getElementById('bkHotel').value = hotel;
  // reset form fields
  document.getElementById('bookingOverlay').style.display = 'flex';
}
function closeBooking() {
  document.getElementById('bookingOverlay').style.display = 'none';
}
function submitBooking() {
  var pkg = document.getElementById('bkPkg').value;
  var hotel = document.getElementById('bkHotel').value;
  var ci = document.getElementById('bkCheckin').value;
  var co = document.getElementById('bkCheckout').value;
  var ad = document.getElementById('bkAdults').value;
  var ch = document.getElementById('bkChildren').value;
  var inf = document.getElementById('bkInfants').value;
  var ph = document.getElementById('bkPhone').value.trim();
  if (!ph) { alert('يرجى إدخال رقم واتساب'); return; }
  if (!ci || !co) { alert('يرجى اختيار تاريخ الوصول والمغادرة'); return; }
  var msg = '🔄 حجز جديد — الجود للسياحة والسفر%0A%0A📦 الباقة: ' + encodeURIComponent(pkg) +
    '%0A🏨 الفندق: ' + encodeURIComponent(hotel) +
    '%0A📅 الوصول: ' + ci + '%0A📅 المغادرة: ' + co +
    '%0A👨 البالغين: ' + ad + '%0A👦 الأطفال: ' + ch + '%0A🍼 الرضع: ' + inf +
    '%0A📱 واتساب: ' + encodeURIComponent(ph);
  window.open('https://wa.me/962777066005?text=' + msg, '_blank');
  closeBooking();
}
```

### Book Now Button (add inside hotel card actions)
```html
<button class="btn-bk" onclick="openBooking('Trabzon','Hotel Name')">Book Now</button>
```
Style: `background:#b8860b; color:white; border:none; border-radius:8px;`

## Print & PDF Generation

### Print Button per Card
Add to each hotel card dynamically via JS:

```javascript
// Inside render() after grid.innerHTML:
setTimeout(function() {
  var cards = document.querySelectorAll('.card');
  cards.forEach(function(c) {
    if (c.querySelector('.card-print-btn')) return;
    var btn = document.createElement('button');
    btn.className = 'card-print-btn';
    btn.textContent = String.fromCodePoint(0x1F5A8); // 🖨
    btn.style.cssText = 'position:absolute;top:8px;right:8px;z-index:999;width:36px;height:36px;border-radius:50%;border:2px solid rgba(255,255,255,.5);background:#c9a84c;color:#0a1628;font-size:16px;cursor:pointer;opacity:1;transition:opacity .2s;box-shadow:0 2px 8px rgba(0,0,0,.3);font-family:sans-serif;line-height:1;display:flex;align-items:center;justify-content:center;padding:0';
    btn.onclick = function() {
      var el = this.closest('.card');
      if (!el) return;
      var w = window.open('', '_blank');
      var title = document.title;
      w.document.write('<!DOCTYPE html><html dir="rtl"><head><meta charset="UTF-8"><title>' + title + '</title>');
      var styles = document.querySelectorAll('style, link[rel=stylesheet]');
      styles.forEach(function(s) {
        if (s.tagName === 'STYLE') w.document.write('<style>' + s.innerHTML + '</style>');
        else if (s.href) w.document.write('<link rel="stylesheet" href="' + s.href + '">');
      });
      w.document.write('<style>@page{margin:10mm 8mm}body{background:#fff!important;color:#000!important;...} ... </style></head><body>');
      w.document.write('<div class="print-brand"><div class="name">AL JUDE Travel | الجود للسياحة والسفر</div><div class="info">Amman, Jordan | Tel: +962 77 706 6800 | WhatsApp: +962 77 706 6005</div></div>');
      w.document.write(el.outerHTML);
      w.document.write('</body></html>');
      w.document.close();
      setTimeout(function() { w.print(); w.close(); }, 500);
    };
    c.style.position = 'relative';
    c.insertBefore(btn, c.firstChild);
  });
}, 300);
```

### CRITICAL: Avoid `w.document.write` unterminated string bug
When using `w.document.write('<style>...</style>')`, the `<style>` tag must be CLOSED properly. The string `w.document.write('<style>...</style>')` is correct.
**Wrong**: `w.document.write('<style>...')` without closing `</style>`) — this breaks the parser.

### Print/Eagle Eye Warning
If the page has a `setInterval` uprint-btn selector, ensure the `</script>` tag is NOT placed inside a JS string. Pattern to fix:
```javascript
// CRITICAL: Make sure </script> never appears inside a JavaScript string literal
// Wrong: w.document.write('<style>...</style>');
// The </style> is fine, but if you have w.document.write('...<script>...</script>...')
// the </script> inside a string will close the parent script tag prematurely.
// Fix: Escape it: w.document.write('...<\\/script>...')
```

To fix: replace `'</script>'` with `'<\\/script>'` anywhere it appears inside a JS string.

## Header Pattern (Destination Pages)
```html
<div class="hdr">
  <h1>Destination Title
    <div class="print-btn-group" style="display:flex;gap:6px;flex-wrap:wrap">
      <button class="print-btn" onclick="printPage()" style="padding:5px 12px;border:none;border-radius:6px;background:#c9a84c;color:#0a1628;font-family:inherit;font-size:11px;font-weight:700;cursor:pointer">🖨 Print</button>
      <button class="print-btn" onclick="printPage()" style="padding:5px 12px;border:none;border-radius:6px;background:#c9a84c;color:#0a1628;font-family:inherit;font-size:11px;font-weight:700;cursor:pointer">📄 PDF</button>
    </div>
  </h1>
  <p>AL JUDE Travel & Tourism — Venus DMC | V.501 May & V.503 June 2026</p>
</div>
```

## Pricing Dashboard Pattern

### Data Structure
```javascript
const D = {
  may: [
    { n: "Hotel Name", s: "3+", sp: "01.05–24.05",
      n3: { dbl: 100, sgl: 160, extra: 100 },
      n4: { dbl: 125, sgl: 205, extra: 125 },
      // ... n5, n6, n7
    },
    // ...
  ],
  jun: [ /* same pattern */ ]
};
```
- `n`: hotel name
- `s`: star rating (`"3"`, `"3+"`, `"4"`, `"5"`)
- `sp`: special period (null if no restriction)
- `n3..n7`: objects with `dbl`, `sgl`, `extra` prices in USD

### Controls Bar
Always include these controls:
- **Nights** (3-7): dropdown `<select id="ni">`
- **Room** (DBL, SGL, Extra Bed): dropdown `<select id="rm">`
- **Ticket Price**: number input `<input id="tp">`
- **Currency** (USD/JOD/EUR/SAR): dropdown `<select id="tc">`
- **Exchange Rates** (USD→JOD, EUR→JOD, SAR→JOD): 3 number inputs
- **Fixed Profit** (JOD): number input `<input id="fp">`
- **Profit %**: number input `<input id="pp">`
- **Show Prices** (JOD/USD/Both): dropdown `<select id="dc">`

### Pricing Calculation
```javascript
function calc(dmc) {
  const ru = parseFloat(document.getElementById('ru').value || 0.709);
  const tk = tUSD();
  const fp = parseFloat(document.getElementById('fp').value || 0);
  const pp = parseFloat(document.getElementById('pp').value || 0) / 100;
  const base = (dmc + tk) * ru;
  const fin = (base + fp) * (1 + pp);
  return { fin, finUSD: fin / ru, dmc, tk, fp, pp, ru };
}
```

### Currency Conversion to USD
```javascript
function tUSD() {
  const p = parseFloat(document.getElementById('tp').value || 0);
  const c = document.getElementById('tc').value;
  const ru = parseFloat(document.getElementById('ru').value || 0.709);
  const re = parseFloat(document.getElementById('re').value || 0.78);
  const rs = parseFloat(document.getElementById('rs').value || 0.189);
  if (c === 'USD') return p;
  if (c === 'JOD') return p / ru;
  if (c === 'EUR') return p * (re / ru);
  if (c === 'SAR') return p * (rs / ru);
  return p;
}
```

### Hotel Card Template
```javascript
return `<div class="card">
  <div class="ch">
    <div>
      <div class="ch-name">${h.n}</div>
      <div style="font-size:10px;opacity:.8">City Center — Destination</div>
      ${h.sp ? `<div class="sp">${h.sp}</div>` : ''}
    </div>
    <div class="ch-stars">${stars} Stars</div>
  </div>
  <div class="cb">
    <div class="prow">
      <div class="pbox ${rm==='dbl'?'hl':''}"><div class="pl">DBL</div><div class="pd">${pd.dbl!==null?'$'+pd.dbl:'N/A'}</div></div>
      <div class="pbox ${rm==='sgl'?'hl':''}"><div class="pl">SGL</div><div class="pd">${pd.sgl!==null?'$'+pd.sgl:'N/A'}</div></div>
      <div class="pbox ${rm==='extra'?'hl':''}"><div class="pl">Extra</div><div class="pd">${pd.extra!==null?'$'+pd.extra:'N/A'}</div></div>
    </div>
    [Final price, child info, tour badges]
    <div class="actions">
      <button class="btn-bd" onclick="toggleBreakdown">Breakdown</button>
      <button class="btn-bk" onclick="openBooking('Dest','${h.n}')">Book Now</button>
      <button class="btn-wa" onclick="window.open('https://wa.me/962777066005?text=${waMsg}','_blank')">WhatsApp</button>
    </div>
    <div class="bd" id="bd${i}">[breakdown HTML]</div>
  </div>
</div>`;
```

### WhatsApp Message Format
```javascript
const wa = !na ? encodeURIComponent(
  `Destination Package — AL JUDE Travel\n` +
  `Hotel: ${h.n}\n${stars} Stars | ${nights} Nights\n` +
  `Period: ${period}\nRoom: ${roomType}\n` +
  `DMC: $${dmc}/person\nTicket: ${ticket}\n` +
  `Final: ${finalPrice}/person\nTours: ${tours}\n` +
  `AL JUDE Travel +962 777 066 005`
) : '';
```

### Tours Data Array
```javascript
const T = {
  3: ["Tour1", "Tour2"],
  4: ["Tour1", "Tour2", "Tour3"],
  5: ["Tour1", "Tour2", "Tour3", "Tour4"],
  6: ["Tour1", "Tour2", "Tour3", "Tour4", "Tour5"],
  7: ["Tour1", "Tour2", "Tour3", "Tour4", "Tour5"]
};
```

### Tours & Excursions Section (after main grid)

Include a full tours table section with SIC (group) and Private pricing, transfers grid, and tour packages.

```html
<!-- TOURS & EXCURSIONS SECTION -->
<div style="background:#f0f4f8;border-top:2px solid rgba(26,107,60,0.3);padding:20px 0 40px;margin-top:20px;">
  [Profit controls bar]
  [Tours table with SIC/Private DMC $ / Your $ columns + WhatsApp button]
  [Transfers grid]
  [Tour packages (if applicable)]
</div>
```

### Tour Pricing Function
```javascript
function tourFinalPrice(dmc) {
  if (dmc === null || dmc === undefined) return null;
  const fp = parseFloat(document.getElementById('tourProfit').value) || 0;
  const pp = parseFloat(document.getElementById('tourProfitPct').value) || 0;
  return Math.round((dmc + fp) * (1 + pp / 100));
}
```

## Index Page Features

### Hero Section
```html
<div class="hero">
  <div class="hero-bg"></div> <!-- background-image with opacity .15 -->
  <div class="hero-badge">✈️ الجود للسياحة والسفر — عمان، الأردن</div>
  <h1>اكتشف جمال العالم مع <span class="hl">الجود للسياحة</span></h1>
  <p>وصف ...</p>
  <div class="hero-btns">
    <a href="#destinations" class="hero-btn hero-btn-primary">📦 تصفح الوجهات</a>
    <a href="contact.html" class="hero-btn hero-btn-secondary">💬 تواصل معنا</a>
  </div>
  <div class="hero-stats">
    <div class="hero-stat"><div class="hero-stat-num">15</div><div class="hero-stat-label">وجهة سياحية</div></div>
    [more stats]
  </div>
</div>
```

### Section Navigation
```html
<div class="nav" id="sectionNav">
  <a href="#sec-egypt" class="nav-link" data-target="sec-egypt">🇪🇬 مصر</a>
  [more region links]
</div>
```
With IntersectionObserver active link highlighting:
```javascript
const sections = document.querySelectorAll('.section[id]');
const navLinks = document.querySelectorAll('.nav-link');
const observer = new IntersectionObserver(entries => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      navLinks.forEach(l => l.classList.remove('active'));
      const active = document.querySelector(`.nav-link[data-target="${entry.target.id}"]`);
      if (active) active.classList.add('active');
    }
  });
}, { rootMargin: '-80px 0px -60% 0px' });
sections.forEach(s => observer.observe(s));
```

### Search/Filter
```javascript
function filterCards(val) {
  const q = val.trim().toLowerCase();
  document.querySelectorAll('.card').forEach(c => {
    const name = c.getAttribute('data-name') || '';
    c.style.display = (!q || name.toLowerCase().includes(q)) ? '' : 'none';
  });
  document.querySelectorAll('.section').forEach(s => {
    const visible = [...s.querySelectorAll('.card')].some(c => c.style.display !== 'none');
    s.style.display = visible ? '' : 'none';
  });
}
```

### System Bar
```html
<div class="sysbar">
  <span class="sysbar-label">النظام</span>
  <span class="sysbar-item"><span class="sysbar-dot green"></span>نشط</span>
  <span style="color:var(--text2);font-size:12px">نظام إدارة التسعير — لوحات تحكم للموظفين</span>
</div>
```

### Footer
```html
<div class="footer">
  <p>© 2026 <a href="#">الجود للسياحة والسفر</a> — AL JUDE Travel & Tourism. جميع الحقوق محفوظة.</p>
  <p style="margin-top:4px;font-size:12px">عمان — الأردن | هاتف: <a href="tel:+962777066800">077-706-6800</a> | واتساب: <a href="https://wa.me/962777066005">962777066005+</a></p>
</div>
```

## PWA Support

### Service Worker (`sw.js`)
```javascript
const CACHE = 'aljude-cache-v1';
const ASSETS = ['index.html', 'manifest.json', 'icon.svg'];
self.addEventListener('install', (e) => {
  e.waitUntil(caches.open(CACHE).then((c) => c.addAll(ASSETS)).then(() => self.skipWaiting()));
});
self.addEventListener('activate', (e) => { e.waitUntil(self.clients.claim()); });
self.addEventListener('fetch', (e) => {
  e.respondWith(caches.match(e.request).then((cached) => {
    const fetchPromise = fetch(e.request).then((res) => {
      if (res && res.ok && res.type === 'basic') {
        const clone = res.clone();
        caches.open(CACHE).then((c) => c.put(e.request, clone));
      }
      return res;
    }).catch(() => cached);
    return cached || fetchPromise;
  }));
});
```

### Registration (add before `</body>`)
```html
<script>
if ('serviceWorker' in navigator) { navigator.serviceWorker.register('sw.js').catch(function(){}); }
</script>
```

### Manifest (`manifest.json`)
```json
{
  "name": "الجود للسياحة والسفر — نظام إدارة التسعير | AL JUDE Travel",
  "short_name": "الجود للسياحة",
  "description": "نظام إدارة التسعير والسياحة والسفر — 15 وجهة حول العالم",
  "start_url": "index.html",
  "scope": "/",
  "display": "standalone",
  "orientation": "portrait-primary",
  "background_color": "#0a1628",
  "theme_color": "#0a1628",
  "lang": "ar",
  "dir": "rtl",
  "icons": [ { "src": "icon.svg", "sizes": "any", "type": "image/svg+xml", "purpose": "any maskable" } ],
  "categories": ["travel", "business"]
}
```

### Meta Tags in `<head>`
```html
<link rel="manifest" href="manifest.json">
<meta name="theme-color" content="#0a1628">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="الجود للسياحة">
<link rel="apple-touch-icon" href="icon.svg">
```

## Back Button Pattern
```html
<a href="index.html" style="position:fixed;bottom:20px;left:20px;z-index:2147483647;background:#c9a84c;color:#0a1628;width:36px;height:36px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:18px;font-weight:700;text-decoration:none;box-shadow:0 2px 8px rgba(0,0,0,.4);opacity:0.85;transition:opacity .2s" onmouseover="this.style.opacity=1" onmouseout="this.style.opacity=0.85">&#8592;</a>
```

## File Writing Rules (Arabic/UTF-8)

**ALWAYS** use explicit UTF-8 encoding when reading/writing files with Arabic content:
```powershell
# READ
$c = [System.IO.File]::ReadAllText("path\to\file.html", [System.Text.Encoding]::UTF8)

# WRITE
[System.IO.File]::WriteAllText("path\to\file.html", $c, [System.Text.Encoding]::UTF8)
```

**NEVER** use `Get-Content` / `Set-Content` without `-Encoding UTF8` — they corrupt Arabic characters on Windows.

## Destination Region Reference

| Region ID | Region Name | Examples | CSS Class |
|-----------|------------|----------|-----------|
| egypt | مصر | Sharm El Sheikh, Hurghada | `.card-bg.egypt` |
| turkey | تركيا | Istanbul, Antalya, Trabzon | `.card-bg.turkey` |
| caucasus | القوقاز | Azerbaijan, Georgia | `.card-bg.caucasus` |
| asia | آسيا | Maldives, Thailand, Vietnam, etc. | `.card-bg.asia` |
| local | الأردن | Aqaba | `.card-bg.local` |
| services | الخدمات | Charter, Contact | `.card-bg.services` |

## Responsive Breakpoints

```css
@media(max-width: 768px) { /* Tablet */ }
@media(max-width: 480px) { /* Mobile */ }
```

Key mobile adjustments:
- `grid-template-columns: 1fr` (single column)
- Smaller padding, font sizes
- `flex-direction: column` for stacked layouts
- `overflow-x: auto` + `min-width` for scrollable tables

## Common Fixes & Troubleshooting

### w.document.write unterminated string
**Symptom**: Page loads but cards don't render; console error about unterminated string literal.
**Fix**: Ensure `</style>` is properly closed within the string. Check for `</script>` inside JS strings and escape as `<\\/script>`.

### Broken image URLs
- Always verify with `Invoke-WebRequest` before writing
- Use `d2xsxph8kpxj0f.images.unsplash.com` is WRONG — use `images.unsplash.com`
- Check for doubled query params: `.crop?w=400&q=80&auto=format&fit=crop?w=400&q=80&auto=format&fit=crop`

### RTL issues
- `html dir="rtl"` for index page
- `.card-name-en` uses `direction:ltr; text-align:right`
- `lang="en"` for admin/pricing dashboards, `lang="ar"` for public pages

### Browser cache
Hard refresh (Ctrl+F5) or incognito window required after file changes due to aggressive caching.
