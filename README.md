# widebetta
TEMPAT JUAL IKAN CUPANG TERBAIK SEINDONESIA

<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#071b35">
<meta name="description" content="WIDE BETTA — marketplace ikan cupang pilihan.">
<title>WIDE BETTA — Betta Fish Marketplace</title>
<style>
:root{--navy:#071b35;--navy2:#0d2b50;--blue:#1769aa;--cyan:#55c7df;--ink:#14243a;--muted:#68788d;--paper:#f4f7fb;--white:#fff;--line:#e5ebf2;--gold:#f4bd55;--shadow:0 18px 50px rgba(8,29,55,.12)}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{margin:0;font-family:Inter,system-ui,-apple-system,Segoe UI,Roboto,Arial,sans-serif;color:var(--ink);background:var(--paper)}
button,input,select{font:inherit}
button{cursor:pointer}
.wrap{width:min(1160px,92%);margin:auto}
.topbar{background:#041326;color:#c9d7e8;font-size:12px;padding:9px 0}
.topbar .wrap{display:flex;justify-content:space-between;gap:12px;flex-wrap:wrap}
header{background:var(--navy);color:white;position:sticky;top:0;z-index:20;box-shadow:0 8px 25px #06182c33}
.nav{height:76px;display:flex;align-items:center;justify-content:space-between;gap:24px}
.brand{display:flex;align-items:center;gap:11px;text-decoration:none;color:white;font-weight:900;letter-spacing:1.5px;font-size:20px}
.brand-mark{width:39px;height:39px;border-radius:13px;background:linear-gradient(145deg,var(--cyan),#1769aa);display:grid;place-items:center;font-size:22px}
.navlinks{display:flex;gap:27px}
.navlinks a{color:#dce8f5;text-decoration:none;font-size:14px;font-weight:600}
.navlinks a:hover{color:var(--cyan)}
.nav-actions{display:flex;align-items:center;gap:10px}
.cart-btn,.menu-btn{border:1px solid #ffffff35;background:#ffffff12;color:white;border-radius:12px;padding:11px 15px;font-weight:700}
.cart-count{background:var(--cyan);color:#06203a;border-radius:20px;padding:2px 7px;margin-left:5px;font-size:12px}
.menu-btn{display:none}
.hero{background:radial-gradient(circle at 80% 30%,#1c5b83 0,transparent 36%),linear-gradient(120deg,#06172d,#0c3156 65%,#0a2949);color:white;overflow:hidden}
.hero-inner{min-height:500px;display:grid;grid-template-columns:1.05fr .95fr;align-items:center;gap:30px;padding:65px 0}
.eyebrow{display:inline-flex;align-items:center;gap:8px;color:#8ee7f3;background:#ffffff12;border:1px solid #ffffff24;border-radius:30px;padding:8px 13px;font-size:12px;font-weight:800;letter-spacing:1.2px;text-transform:uppercase}
h1{font-size:clamp(39px,5vw,64px);line-height:1.04;letter-spacing:-2px;margin:22px 0 18px}
.hero p{color:#c7d8e9;max-width:520px;line-height:1.8;font-size:16px}
.hero-buttons{display:flex;gap:12px;flex-wrap:wrap;margin-top:28px}
.btn{border:0;border-radius:12px;padding:13px 19px;font-weight:800;text-decoration:none;display:inline-flex;align-items:center;justify-content:center;gap:8px;transition:.2s}
.btn:hover{transform:translateY(-2px)}
.btn-primary{background:var(--cyan);color:#06203a}
.btn-outline{border:1px solid #ffffff65;color:white;background:#ffffff0d}
.hero-visual{position:relative;min-height:330px;display:grid;place-items:center}
.fish-orbit{width:min(390px,90%);aspect-ratio:1;border-radius:50%;border:1px solid #9ceafa55;background:radial-gradient(circle,#55c7df22 0 40%,#ffffff08 41% 60%,transparent 61%);display:grid;place-items:center;position:relative}
.fish-orbit:before,.fish-orbit:after{content:"";position:absolute;border:1px solid #8fe5f355;border-radius:50%;inset:22px;transform:rotate(-28deg) scaleY(.55)}
.fish-orbit:after{inset:52px;transform:rotate(30deg) scaleY(.55)}
.fish-emoji{font-size:clamp(115px,18vw,190px);filter:drop-shadow(0 22px 18px #0008);transform:rotate(-12deg);z-index:1}
.float-tag{position:absolute;background:white;color:var(--navy);padding:11px 15px;border-radius:13px;box-shadow:var(--shadow);font-size:12px;font-weight:800}
.tag-one{top:14%;right:0}
.tag-two{bottom:13%;left:0}
.features{display:grid;grid-template-columns:repeat(3,1fr);gap:14px;margin-top:-30px;position:relative;z-index:2}
.feature{background:white;border:1px solid var(--line);border-radius:16px;padding:20px;box-shadow:var(--shadow);display:flex;gap:13px;align-items:center}
.feature-icon{width:43px;height:43px;border-radius:13px;background:#e8f7fb;display:grid;place-items:center;font-size:21px}
.feature strong{display:block;font-size:14px}
.feature small{color:var(--muted);font-size:12px}
section{padding:76px 0}
.section-head{display:flex;justify-content:space-between;align-items:end;gap:20px;margin-bottom:26px}
.kicker{color:var(--blue);font-size:11px;font-weight:900;letter-spacing:1.5px;text-transform:uppercase}
.section-head h2{font-size:clamp(27px,3vw,38px);margin:8px 0 0;letter-spacing:-1px}
.section-head p{color:var(--muted);margin:8px 0 0;line-height:1.6}
.tools{display:flex;gap:10px;flex-wrap:wrap;margin-bottom:22px}
.search{flex:1;min-width:210px;position:relative}
.search input{width:100%;padding:13px 15px 13px 42px;border:1px solid var(--line);border-radius:12px;background:white;outline:none}
.search span{position:absolute;left:15px;top:11px;color:var(--muted);font-size:18px}
.tools select{padding:12px 14px;border:1px solid var(--line);border-radius:12px;background:white;color:var(--ink);min-width:160px}
.product-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:18px}
.product{background:white;border:1px solid var(--line);border-radius:18px;overflow:hidden;transition:.25s;display:flex;flex-direction:column}
.product:hover{transform:translateY(-5px);box-shadow:var(--shadow)}
.product-art{height:210px;background:#071522;display:grid;place-items:center;position:relative;overflow:hidden}
.product-art img{width:100%;height:100%;object-fit:cover;display:block}
.product-art .label{position:absolute;top:12px;left:12px;background:#fff;color:var(--navy);border-radius:20px;padding:5px 9px;font-size:10px;font-weight:900;z-index:2}
.product-info{padding:16px;display:flex;flex-direction:column;flex:1}
.product-info h3{font-size:15px;margin:0 0 6px}
.product-info p{color:var(--muted);font-size:12px;margin:0 0 13px}
.price{font-size:18px;font-weight:900;color:var(--navy);margin-top:auto}
.product-actions{display:flex;gap:8px;margin-top:13px}
.product-actions button{flex:1;border:0;border-radius:10px;padding:10px 8px;font-size:12px;font-weight:800}
.detail-btn{background:#edf3f8;color:var(--navy)}
.add-btn{background:var(--navy);color:white}
.about{background:#eaf1f7}
.about-grid{display:grid;grid-template-columns:1fr 1fr;gap:50px;align-items:center}
.about-art{min-height:300px;border-radius:24px;background:linear-gradient(145deg,#092344,#1769aa);display:grid;place-items:center;color:white;font-size:130px;position:relative;overflow:hidden}
.about-art:after{content:"WIDE BETTA";position:absolute;bottom:22px;right:25px;font-size:12px;letter-spacing:4px;color:#ffffff99;font-weight:900}
.about-copy h2{font-size:36px;line-height:1.15;margin:10px 0 16px}
.about-copy p{color:#5f7186;line-height:1.8}
.about-points{display:grid;grid-template-columns:1fr 1fr;gap:12px;margin-top:22px}
.about-points div{background:white;border-radius:12px;padding:13px;font-size:13px;font-weight:800}
.contact{background:var(--navy);color:white}
.contact-grid{display:grid;grid-template-columns:1fr 1fr;gap:35px;align-items:center}
.contact p{color:#c1d1e2;line-height:1.8}
.contact-card{background:#ffffff12;border:1px solid #ffffff22;padding:24px;border-radius:18px}
.contact-card div{margin:12px 0;color:#e0eaf5;font-size:14px;line-height:1.6}
.contact-card a{color:#8ee7f3;text-decoration:none}
footer{background:#041326;color:#9eb1c8;padding:22px 0;font-size:12px}
.footer-inner{display:flex;justify-content:space-between;gap:15px;flex-wrap:wrap}
.overlay{position:fixed;inset:0;background:#03122599;z-index:40;opacity:0;visibility:hidden;transition:.2s}
.overlay.show{opacity:1;visibility:visible}
.drawer{position:fixed;right:0;top:0;height:100%;width:min(430px,100%);background:white;z-index:41;transform:translateX(105%);transition:.25s;display:flex;flex-direction:column;box-shadow:-15px 0 45px #00152b22}
.drawer.show{transform:translateX(0)}
.drawer-head{padding:22px;border-bottom:1px solid var(--line);display:flex;justify-content:space-between;align-items:center}
.drawer-head h3{margin:0}
.close{border:0;background:#edf2f7;border-radius:9px;width:35px;height:35px;font-size:20px}
.cart-items{padding:18px;overflow:auto;flex:1}
.empty{text-align:center;color:var(--muted);padding:55px 15px}
.cart-row{display:grid;grid-template-columns:55px 1fr auto;gap:12px;padding:13px 0;border-bottom:1px solid var(--line);align-items:center}
.mini-fish{width:55px;height:55px;border-radius:12px;background:#e4f4f8;display:grid;place-items:center;font-size:30px}
.cart-row strong{font-size:13px}
.cart-row small{display:block;color:var(--muted);margin-top:4px}
.qty{display:flex;align-items:center;gap:7px;margin-top:8px}
.qty button{border:0;background:#edf2f7;border-radius:6px;width:23px;height:23px}
.remove{border:0;background:none;color:#c34d4d;font-size:12px}
.cart-foot{border-top:1px solid var(--line);padding:20px}
.total{display:flex;justify-content:space-between;font-weight:900;font-size:18px;margin-bottom:15px}
.checkout{width:100%;background:#1caa68;color:white;border:0;border-radius:12px;padding:14px;font-weight:900}
.checkout:disabled{opacity:.45;cursor:not-allowed}
.modal{position:fixed;inset:0;z-index:50;background:#031225aa;display:none;place-items:center;padding:18px}
.modal.show{display:grid}
.modal-box{background:white;border-radius:20px;padding:24px;width:min(450px,100%);max-height:90vh;overflow:auto}
.modal-head{display:flex;justify-content:space-between;align-items:center}
.modal-head h3{margin:0}
.modal-box label{display:block;font-size:13px;font-weight:800;margin:16px 0 7px}
.modal-box select,.modal-box input{width:100%;padding:12px;border:1px solid var(--line);border-radius:10px;background:white}
.modal-box .btn{width:100%;background:var(--navy);color:white;margin-top:18px}
@media(max-width:900px){.product-grid{grid-template-columns:repeat(2,1fr)}}
@media(max-width:650px){
.nav{height:66px}
.navlinks{display:none;position:absolute;top:66px;left:0;right:0;background:var(--navy);padding:18px 4%;flex-direction:column;gap:18px}
.navlinks.open{display:flex}
.menu-btn{display:block}
.cart-btn{padding:10px}
.hero-inner{grid-template-columns:1fr;padding:55px 0 65px}
.hero-visual{min-height:250px}
.fish-orbit{width:260px}
.fish-emoji{font-size:125px}
.features{grid-template-columns:1fr;margin-top:-20px}
.feature{padding:14px}
.section-head{align-items:start;flex-direction:column}
.product-grid{gap:11px}
.product-art{height:140px}
.product-info{padding:12px}
.product-info h3{font-size:13px}
.product-info p{font-size:11px}
.price{font-size:16px}
.product-actions{flex-direction:column}
.about-grid,.contact-grid{grid-template-columns:1fr;gap:25px}
.about-art{min-height:220px;font-size:100px}
.about-copy h2{font-size:29px}
.about-points{grid-template-columns:1fr 1fr}
section{padding:58px 0}
}
</style>
</head>
<body>
<div class="topbar"><div class="wrap"><span>🐟 Marketplace ikan cupang pilihan</span><span>Pesan mudah • Konsultasi via WhatsApp</span></div></div>

<header>
<div class="wrap nav">
<a class="brand" href="#home"><span class="brand-mark">🐠</span> WIDE BETTA</a>
<nav class="navlinks" id="navlinks">
<a href="#home">Beranda</a><a href="#katalog">Katalog</a><a href="#tentang">Tentang Kami</a><a href="#kontak">Kontak</a>
</nav>
<div class="nav-actions">
<button class="cart-btn" onclick="openCart()">🛒 Keranjang <span class="cart-count" id="cartCount">0</span></button>
<button class="menu-btn" onclick="document.getElementById('navlinks').classList.toggle('open')">☰</button>
</div>
</div>
</header>

<main>
<section class="hero" id="home">
<div class="wrap hero-inner">
<div>
<span class="eyebrow">✦ WIDE BETTA • BETTA FISH STORE</span>
<h1>Keindahan Kecil,<br><span style="color:#69d8e9">Pesona Besar.</span></h1>
<p>Temukan ikan cupang pilihan dengan warna dan karakter yang memikat. Pilih ikan favoritmu, masukkan ke keranjang, lalu lanjutkan pemesanan langsung melalui WhatsApp.</p>
<div class="hero-buttons">
<a class="btn btn-primary" href="#katalog">Jelajahi Katalog <span>→</span></a>
<a class="btn btn-outline" href="#tentang">Tentang Wide Betta</a>
</div>
</div>
<div class="hero-visual"><div class="fish-orbit"><div class="fish-emoji">🐠</div><div class="float-tag tag-one">✨ Pilihan Menarik</div><div class="float-tag tag-two">WIDE BETTA STORE</div></div></div>
</div>
</section>

<div class="wrap features">
<div class="feature"><div class="feature-icon">🐟</div><div><strong>Koleksi Pilihan</strong><small>Beragam warna dan jenis</small></div></div>
<div class="feature"><div class="feature-icon">💬</div><div><strong>Pemesanan Mudah</strong><small>Langsung melalui WhatsApp</small></div></div>
<div class="feature"><div class="feature-icon">🤝</div><div><strong>Pelayanan Ramah</strong><small>Siap membantu pilihanmu</small></div></div>
</div>

<section id="katalog">
<div class="wrap">
<div class="section-head"><div><span class="kicker">Koleksi kami</span><h2>Temukan Cupang Favoritmu</h2><p>Pilih koleksi yang sesuai dengan selera dan karakter yang kamu cari.</p></div></div>
<div class="tools">
<div class="search"><span>⌕</span><input id="searchInput" type="search" placeholder="Cari nama ikan cupang..." oninput="renderProducts()"></div>
<select id="sortSelect" onchange="renderProducts()">
<option value="default">Urutkan: Default</option><option value="low">Harga terendah</option><option value="high">Harga tertinggi</option><option value="az">Nama A–Z</option>
</select>
</div>
<div class="product-grid" id="productGrid"></div>
</div>
</section>

<section class="about" id="tentang">
<div class="wrap about-grid">
<div class="about-art">🐠</div>
<div class="about-copy">
<span class="kicker">Tentang wide betta</span>
<h2>Lebih dari sekadar ikan hias.</h2>
<p>WIDE BETTA hadir sebagai marketplace khusus ikan cupang yang memudahkan pecinta ikan hias menemukan koleksi favorit. Kami ingin menghadirkan pengalaman belanja yang praktis, informatif, dan nyaman bagi setiap pelanggan.</p>
<p>Jelajahi katalog, tentukan pilihan, dan hubungi kami untuk informasi lebih lanjut mengenai ketersediaan ikan.</p>
<div class="about-points"><div>✓ Pilihan koleksi beragam</div><div>✓ Informasi harga jelas</div><div>✓ Pemesanan praktis</div><div>✓ Komunikasi langsung</div></div>
</div>
</div>
</section>

<section class="contact" id="kontak">
<div class="wrap contact-grid">
<div><span class="eyebrow">HUBUNGI KAMI</span><h2 style="font-size:36px;margin:17px 0 10px">Siap menemukan cupang pilihanmu?</h2><p>Untuk pertanyaan, konfirmasi stok, atau pemesanan, silakan hubungi WIDE BETTA melalui WhatsApp.</p><a class="btn btn-primary" href="https://wa.me/6281318566356" target="_blank" rel="noopener">Chat WhatsApp ↗</a></div>
<div class="contact-card">
<h3 style="margin-top:0">Informasi Toko</h3>
<div>📍 <strong>Alamat</strong><br>Chatra Residence Kalisuren Blok B1, Jl. Raya Kalisuren No.60, Kalisuren, Kec. Tajur Halang, Kab. Bogor 16320</div>
<div>📱 <strong>WhatsApp</strong><br><a href="https://wa.me/6281318566356" target="_blank" rel="noopener">0813-1856-6356</a></div>
<div>🐠 <strong>Nama Toko</strong><br>WIDE BETTA</div>
</div>
</div>
</section>
</main>

<footer><div class="wrap footer-inner"><span>© <span id="year"></span> WIDE BETTA. All rights reserved.</span><span>Marketplace ikan cupang pilihan.</span></div></footer>

<div class="overlay" id="overlay" onclick="closeCart()"></div>
<aside class="drawer" id="drawer" aria-label="Keranjang belanja">
<div class="drawer-head"><h3>Keranjang Belanja</h3><button class="close" onclick="closeCart()" aria-label="Tutup">×</button></div>
<div class="cart-items" id="cartItems"></div>
<div class="cart-foot"><div class="total"><span>Total</span><span id="cartTotal">Rp0</span></div><button class="checkout" id="checkoutBtn" onclick="checkout()" disabled>Pesan via WhatsApp</button></div>
</aside>

<div class="modal" id="detailModal">
<div class="modal-box">
<div class="modal-head"><h3 id="modalTitle">Detail ikan</h3><button class="close" onclick="closeModal()">×</button></div>
<p style="color:#68788d;font-size:13px;line-height:1.6">Pilih jenis ekor dan jumlah ikan sebelum menambahkannya ke keranjang.</p>
<label for="tailSelect">Jenis ekor</label>
<select id="tailSelect"><option>Halfmoon</option><option>Plakat</option><option>Crown Tail</option><option>Veil Tail</option><option>Double Tail</option></select>
<label for="qtySelect">Jumlah</label><input id="qtySelect" type="number" min="1" max="10" value="1">
<button class="btn" onclick="addFromModal()">Tambah ke Keranjang</button>
</div>
</div>

<script>
const WHATSAPP_NUMBER = "6281318566356";

const products = [
{id:1,name:"Black Samurai",price:50000,desc:"Warna gelap dengan karakter tegas.",image:"https://commons.wikimedia.org/wiki/Special:FilePath/N01-311_CT_Super_Black_Orchid.jpg?width=900",tag:"Koleksi"},
{id:2,name:"Red Dragon Snow",price:65000,desc:"Perpaduan warna putih dan merah yang menawan.",image:"https://commons.wikimedia.org/wiki/Special:FilePath/Red_and_White_Betta.jpg?width=900",tag:"Favorit"},
{id:3,name:"Pink Armageddon",price:75000,desc:"Warna pink yang unik dan menarik.",image:"https://commons.wikimedia.org/wiki/Special:FilePath/N01-296_OHM_The_Armageddon_Meteor.jpg?width=900",tag:"Koleksi"},
{id:4,name:"Blue Rim",price:55000,desc:"Nuansa biru dengan tampilan elegan.",image:"https://commons.wikimedia.org/wiki/Special:FilePath/Betta_Blue_Rim.jpg?width=900",tag:"Koleksi"},
{id:5,name:"Multicolor",price:60000,desc:"Kombinasi warna yang beragam.",image:"https://commons.wikimedia.org/wiki/Special:FilePath/Colorful_betta.jpg?width=900",tag:"Koleksi"},
{id:6,name:"Red Koi Galaxy",price:80000,desc:"Motif koi dengan pesona warna cerah.",image:"https://commons.wikimedia.org/wiki/Special:FilePath/Nemo-Galaxy-HMPK.jpg?width=900",tag:"Favorit"},
{id:7,name:"FCCP",price:90000,desc:"Koleksi cupang dengan kombinasi warna khas.",image:"https://commons.wikimedia.org/wiki/Special:FilePath/Betta_PKHM_Marble_Tricolor3.jpg?width=900",tag:"Premium"},
{id:8,name:"Yellow Base",price:100000,desc:"Warna dasar kuning yang mencolok.",image:"https://commons.wikimedia.org/wiki/Special:FilePath/Super_Yellow_PKHM_from_WorldBettas.jpg?width=900",tag:"Premium"}
];

let cart = [];
let selectedProduct = null;

const rupiah = n => new Intl.NumberFormat("id-ID",{style:"currency",currency:"IDR",maximumFractionDigits:0}).format(n);

function renderProducts(){
const q=document.getElementById("searchInput").value.toLowerCase();
const sort=document.getElementById("sortSelect").value;
let list=products.filter(p=>p.name.toLowerCase().includes(q));
if(sort==="low")list.sort((a,b)=>a.price-b.price);
if(sort==="high")list.sort((a,b)=>b.price-a.price);
if(sort==="az")list.sort((a,b)=>a.name.localeCompare(b.name));

document.getElementById("productGrid").innerHTML=list.length?list.map(p=>`
<article class="product">
<div class="product-art">
<img src="${p.image}" alt="Ikan cupang ${p.name}" loading="lazy" onerror="this.onerror=null;this.src='https://commons.wikimedia.org/wiki/Special:FilePath/Betta_splendens02.JPG?width=900'">
<span class="label">${p.tag}</span>
</div>
<div class="product-info">
<h3>${p.name}</h3><p>${p.desc}</p>
<div class="price">${rupiah(p.price)}</div>
<div class="product-actions">
<button class="detail-btn" onclick="openModal(${p.id})">Pilih Detail</button>
<button class="add-btn" onclick="quickAdd(${p.id})">+ Keranjang</button>
</div>
</div>
</article>`).join(""):`<p style="color:#68788d">Produk tidak ditemukan. Coba kata kunci lain.</p>`;
}

function openModal(id){
selectedProduct=products.find(p=>p.id===id);
document.getElementById("modalTitle").textContent=selectedProduct.name;
document.getElementById("qtySelect").value=1;
document.getElementById("detailModal").classList.add("show");
}

function closeModal(){document.getElementById("detailModal").classList.remove("show")}

function addFromModal(){
const qty=Math.max(1,Math.min(10,parseInt(document.getElementById("qtySelect").value)||1));
const tail=document.getElementById("tailSelect").value;
addToCart(selectedProduct,tail,qty);
closeModal();
openCart();
}

function quickAdd(id){
const p=products.find(x=>x.id===id);
addToCart(p,"Belum dipilih",1);
openCart();
}

function addToCart(p,tail,qty){
const key=p.id+"-"+tail;
const found=cart.find(x=>x.key===key);
if(found)found.qty+=qty;
else cart.push({key,id:p.id,name:p.name,price:p.price,tail,qty});
renderCart();
}

function changeQty(key,delta){
const item=cart.find(x=>x.key===key);
if(!item)return;
item.qty+=delta;
if(item.qty<=0)cart=cart.filter(x=>x.key!==key);
renderCart();
}

function removeItem(key){cart=cart.filter(x=>x.key!==key);renderCart()}

function renderCart(){
const count=cart.reduce((s,x)=>s+x.qty,0);
const total=cart.reduce((s,x)=>s+x.price*x.qty,0);
document.getElementById("cartCount").textContent=count;
document.getElementById("cartTotal").textContent=rupiah(total);
document.getElementById("checkoutBtn").disabled=!cart.length;
document.getElementById("cartItems").innerHTML=cart.length?cart.map(x=>`
<div class="cart-row">
<div class="mini-fish">🐠</div>
<div><strong>${x.name}</strong><small>${x.tail} • ${rupiah(x.price)}</small>
<div class="qty"><button onclick="changeQty('${x.key}',-1)">−</button><b>${x.qty}</b><button onclick="changeQty('${x.key}',1)">+</button></div>
</div>
<button class="remove" onclick="removeItem('${x.key}')">Hapus</button>
</div>`).join(""):`<div class="empty"><div style="font-size:42px">🛒</div><h3>Keranjang masih kosong</h3><p>Yuk, pilih ikan cupang favoritmu.</p></div>`;
}

function openCart(){
document.getElementById("drawer").classList.add("show");
document.getElementById("overlay").classList.add("show");
}

function closeCart(){
document.getElementById("drawer").classList.remove("show");
document.getElementById("overlay").classList.remove("show");
}

function checkout(){
if(!cart.length)return;
const total=cart.reduce((s,x)=>s+x.price*x.qty,0);
const lines=cart.map((x,i)=>`${i+1}. ${x.name} | Ekor: ${x.tail} | Jumlah: ${x.qty} | ${rupiah(x.price*x.qty)}`);
const msg=`Halo WIDE BETTA, saya ingin memesan:%0A%0A${encodeURIComponent(lines.join("\n"))}%0A%0ATotal: ${encodeURIComponent(rupiah(total))}%0A%0AMohon konfirmasi ketersediaan stok dan proses selanjutnya. Terima kasih.`;
window.open(`https://wa.me/${WHATSAPP_NUMBER}?text=${msg}`,"_blank","noopener");
}

document.getElementById("year").textContent=new Date().getFullYear();
document.getElementById("detailModal").addEventListener("click",e=>{if(e.target.id==="detailModal")closeModal()});
renderProducts();
renderCart();
</script>
</body>
</html>
