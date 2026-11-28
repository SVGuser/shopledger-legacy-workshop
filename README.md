diff --git a/C:\Users\Lenovo\Documents\Codex\2026-11-28\i-x20\docs\architecture.svg b/C:\Users\Lenovo\Documents\Codex\2026-11-28\i-x20\docs\architecture.svg
new file mode 100644
--- /dev/null
+++ b/C:\Users\Lenovo\Documents\Codex\2026-11-28\i-x20\docs\architecture.svg
@@ -0,0 +1,124 @@
+<svg xmlns="http://www.w3.org/2000/svg" width="1600" height="1040" viewBox="0 0 1600 1040" role="img" aria-labelledby="title desc">
+  <title id="title">ShopLedger application architecture</title>
+  <desc id="desc">Architecture map of the ShopLedger browser UI, Express routers, libraries, configuration, JSON store, and order placement flow.</desc>
+  <defs>
+    <marker id="arrow" markerWidth="9" markerHeight="9" refX="8" refY="4.5" orient="auto"><path d="M0,0 L9,4.5 L0,9 Z" fill="#64748b"/></marker>
+    <marker id="arrowBlue" markerWidth="9" markerHeight="9" refX="8" refY="4.5" orient="auto"><path d="M0,0 L9,4.5 L0,9 Z" fill="#2563eb"/></marker>
+    <style>
+      text{font-family:Inter,Segoe UI,Arial,sans-serif;fill:#0f172a} .title{font-size:30px;font-weight:750}.sub{font-size:14px;fill:#475569}.section{font-size:15px;font-weight:700;letter-spacing:.08em;fill:#475569}.head{font-size:18px;font-weight:700}.body{font-size:14px;fill:#334155}.small{font-size:12px;fill:#475569}.tiny{font-size:11px;fill:#475569}.box{fill:#fff;stroke:#cbd5e1;stroke-width:1.5}.blue{fill:#eff6ff;stroke:#93c5fd}.green{fill:#f0fdf4;stroke:#86efac}.amber{fill:#fffbeb;stroke:#fcd34d}.purple{fill:#faf5ff;stroke:#d8b4fe}.dark{fill:#0f172a;stroke:#0f172a}.darktext{fill:#f8fafc}.line{fill:none;stroke:#64748b;stroke-width:2;marker-end:url(#arrow)}.flow{fill:none;stroke:#2563eb;stroke-width:3;marker-end:url(#arrowBlue)}.dash{stroke-dasharray:6 5}
+    </style>
+  </defs>
+  <rect width="1600" height="1040" fill="#f8fafc"/>
+  <text x="56" y="58" class="title">ShopLedger | Application Architecture</text>
+  <text x="56" y="84" class="sub">Browser POS → Express API → order, pricing, inventory, and Khata logic → JSON file store</text>
+
+  <!-- Main architecture regions -->
+  <rect x="48" y="112" width="290" height="525" rx="16" fill="#f1f5f9" stroke="#cbd5e1"/>
+  <text x="70" y="145" class="section">BROWSER UI</text>
+  <rect x="72" y="170" width="242" height="430" rx="12" class="box blue"/>
+  <text x="94" y="204" class="head">public/</text>
+  <text x="94" y="232" class="body">index.html</text>
+  <text x="94" y="255" class="body">js/app.js</text>
+  <text x="94" y="278" class="body">css/style.css</text>
+  <line x1="94" y1="298" x2="292" y2="298" stroke="#bfdbfe"/>
+  <text x="94" y="326" class="body">New Order (POS)</text>
+  <text x="94" y="350" class="body">Order History</text>
+  <text x="94" y="374" class="body">Customer Khata</text>
+  <text x="94" y="398" class="body">Inventory &amp; GST Audit</text>
+  <text x="94" y="434" class="small">XHR JSON requests to /api</text>
+  <text x="94" y="458" class="small">Invoice links open printable HTML</text>
+  <text x="94" y="494" class="small">POS sends items, customer,</text>
+  <text x="94" y="513" class="small">paymentMode, status, coupon</text>
+  <rect x="94" y="545" width="194" height="32" rx="7" fill="#dbeafe"/>
+  <text x="111" y="566" class="small" font-weight="700">Order placement starts here</text>
+
+  <rect x="380" y="112" width="420" height="525" rx="16" fill="#f1f5f9" stroke="#cbd5e1"/>
+  <text x="402" y="145" class="section">EXPRESS APP · server.js</text>
+  <rect x="410" y="170" width="360" height="90" rx="12" class="box dark"/>
+  <text x="434" y="205" class="head darktext">Express app</text>
+  <text x="434" y="230" class="small darktext">body-parser.json · express.static(public/)</text>
+  <rect x="410" y="292" width="360" height="284" rx="12" class="box"/>
+  <text x="434" y="324" class="head">Mounted routers · /api</text>
+  <rect x="434" y="344" width="312" height="42" rx="8" class="box blue"/>
+  <text x="450" y="371" class="body">routes/products.js</text>
+  <rect x="434" y="396" width="312" height="42" rx="8" class="box blue"/>
+  <text x="450" y="423" class="body" font-weight="700">routes/orders.js</text>
+  <rect x="434" y="448" width="312" height="42" rx="8" class="box blue"/>
+  <text x="450" y="475" class="body">routes/customers.js</text>
+  <rect x="434" y="500" width="312" height="42" rx="8" class="box blue"/>
+  <text x="450" y="527" class="body">routes/reports.js</text>
+  <text x="434" y="600" class="small">GET /orders/:id/invoice → lib/invoice.js</text>
+
+  <rect x="842" y="112" width="430" height="525" rx="16" fill="#f1f5f9" stroke="#cbd5e1"/>
+  <text x="864" y="145" class="section">BUSINESS LOGIC · lib/</text>
+  <rect x="866" y="170" width="184" height="82" rx="10" class="box green"/>
+  <text x="882" y="199" class="head">orders.js</text><text x="882" y="223" class="small">add · cancel · list</text>
+  <rect x="1064" y="170" width="184" height="82" rx="10" class="box green"/>
+  <text x="1080" y="199" class="head">inventory.js</text><text x="1080" y="223" class="small">check · reserve · release</text>
+  <rect x="866" y="270" width="184" height="82" rx="10" class="box green"/>
+  <text x="882" y="299" class="head">pricing.js</text><text x="882" y="323" class="small">subtotal · GST · totals</text>
+  <rect x="1064" y="270" width="184" height="82" rx="10" class="box green"/>
+  <text x="1080" y="299" class="head">coupons.js</text><text x="1080" y="323" class="small">normalize · validate</text>
+  <rect x="866" y="370" width="184" height="82" rx="10" class="box green"/>
+  <text x="882" y="399" class="head">tax.js</text><text x="882" y="423" class="small">HSN slabs · CGST/SGST</text>
+  <rect x="1064" y="370" width="184" height="82" rx="10" class="box green"/>
+  <text x="1080" y="399" class="head">ledger.js</text><text x="1080" y="423" class="small">Khata · settlements</text>
+  <rect x="866" y="470" width="184" height="62" rx="10" class="box green"/>
+  <text x="882" y="497" class="head">reports.js</text><text x="882" y="519" class="small">dashboard · reconciliation</text>
+  <rect x="1064" y="470" width="184" height="62" rx="10" class="box green"/>
+  <text x="1080" y="497" class="head">invoice.js</text><text x="1080" y="519" class="small">compute · render HTML</text>
+  <rect x="866" y="548" width="184" height="62" rx="10" class="box green"/>
+  <text x="882" y="575" class="head">store.js</text><text x="882" y="597" class="small">read · write · audit</text>
+  <rect x="1064" y="548" width="184" height="62" rx="10" class="box green"/>
+  <text x="1080" y="575" class="head">dates.js</text><text x="1080" y="597" class="small">today · date keys</text>
+
+  <rect x="1312" y="112" width="240" height="525" rx="16" fill="#f1f5f9" stroke="#cbd5e1"/>
+  <text x="1334" y="145" class="section">CONFIG &amp; DATA</text>
+  <rect x="1336" y="184" width="192" height="132" rx="12" class="box amber"/>
+  <text x="1354" y="217" class="head">config.js</text>
+  <text x="1354" y="244" class="small">port · shop details</text>
+  <text x="1354" y="265" class="small">GST / HSN slabs</text>
+  <text x="1354" y="286" class="small">inventory defaults · coupons</text>
+  <rect x="1336" y="390" width="192" height="142" rx="12" class="box purple"/>
+  <text x="1354" y="423" class="head">data/db.json</text>
+  <text x="1354" y="450" class="small">products · orders</text>
+  <text x="1354" y="471" class="small">customers · settlements</text>
+  <text x="1354" y="492" class="small">auditLog · ID counters</text>
+  <text x="1336" y="570" class="small">Local JSON persistence</text>
+  <text x="1336" y="591" class="small">via lib/store.js</text>
+
+  <!-- High level connections -->
+  <path d="M314 360 H410" class="line"/>
+  <text x="332" y="348" class="tiny">HTTP</text>
+  <path d="M770 418 H820 V211 H866" class="line"/>
+  <path d="M770 418 H824 V311 H866" class="line"/>
+  <path d="M770 418 H828 V410 H1064" class="line"/>
+  <path d="M770 521 H822 V500 H866" class="line"/>
+  <path d="M1050 580 H1290 V460 H1336" class="line"/>
+  <path d="M1336 250 H1290 V580 H1050" class="line dash"/>
+  <text x="1277" y="350" class="tiny" transform="rotate(-90 1277 350)">configuration read by modules</text>
+
+  <!-- Order lifecycle strip -->
+  <rect x="48" y="672" width="1504" height="316" rx="18" fill="#fff" stroke="#bfdbfe" stroke-width="2"/>
+  <text x="76" y="710" class="section" fill="#1d4ed8">PLACE AN ORDER · REQUEST AND PERSISTENCE FLOW</text>
+  <g>
+    <rect x="76" y="744" width="226" height="94" rx="12" class="box blue"/>
+    <text x="96" y="777" class="head">1 · POS form</text><text x="96" y="804" class="small">Items, qty, customer,</text><text x="96" y="822" class="small">mode, status, coupon</text>
+    <rect x="344" y="744" width="226" height="94" rx="12" class="box blue"/>
+    <text x="364" y="777" class="head">2 · POST /api/orders</text><text x="364" y="804" class="small">routes/orders.js</text><text x="364" y="822" class="small">resolve catalog values</text>
+    <rect x="612" y="744" width="226" height="94" rx="12" class="box green"/>
+    <text x="632" y="777" class="head">3 · Validate</text><text x="632" y="804" class="small">inventory.check · coupon</text><text x="632" y="822" class="small">pricing/tax computes total</text>
+    <rect x="880" y="744" width="226" height="94" rx="12" class="box green"/>
+    <text x="900" y="777" class="head">4 · Khata (if selected)</text><text x="900" y="804" class="small">ledger checks limit</text><text x="900" y="822" class="small">and records debit</text>
+    <rect x="1148" y="744" width="226" height="94" rx="12" class="box green"/>
+    <text x="1168" y="777" class="head">5 · Commit in memory</text><text x="1168" y="804" class="small">inventory.reserve · orders.add</text><text x="1168" y="822" class="small">append audit event</text>
+    <rect x="1416" y="744" width="108" height="94" rx="12" class="box purple"/>
+    <text x="1432" y="777" class="head">6 · Save</text><text x="1432" y="804" class="small">store.write</text><text x="1432" y="822" class="small">db.json</text>
+    <path d="M302 791 H344" class="flow"/><path d="M570 791 H612" class="flow"/><path d="M838 791 H880" class="flow"/><path d="M1106 791 H1148" class="flow"/><path d="M1374 791 H1416" class="flow"/>
+  </g>
+  <path d="M1470 839 V878 H190 V839" class="flow"/>
+  <rect x="420" y="856" width="768" height="74" rx="12" fill="#eff6ff" stroke="#93c5fd"/>
+  <text x="444" y="885" class="head">201 Created → browser receives order</text>
+  <text x="444" y="909" class="small">UI clears cart and refreshes products, dashboard, and customers; invoice opens at /orders/:id/invoice</text>
+  <text x="76" y="967" class="tiny">Named components and paths reflect the inspected ShopLedger repository structure.</text>
+</svg>
