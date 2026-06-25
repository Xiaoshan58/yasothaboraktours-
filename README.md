<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>YasothaborakTours – Discover the Soul of Angkor</title>
<meta name="description" content="Private guided tours through the ancient Khmer temples of Siem Reap. Expert local guides, tailored itineraries, and responsible travel." />
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;500;600;700;800&display=swap" rel="stylesheet" />
<script type="text/javascript" src="https://cdn.jsdelivr.net/npm/@emailjs/browser@3/dist/email.min.js"></script>
<script type="text/javascript">(function(){emailjs.init("03OA2BSSYh1YfdyeE");})();</script>

<style>
:root{--white:#FFFFFF;--cream:#FDF7EE;--text:#111111;--text-sub:#444444;--text-muted:#888888;--gold:#B07D2C;--gold-light:#D4A040;--gold-pale:#FBF0DA;--border:#E8E8E8;--border-dark:#D0D0D0;--radius-lg:32px;--radius-md:16px;--radius-sm:8px;--font:'Plus Jakarta Sans',sans-serif;--nav-h:72px;--wa-green:#25D366;--msg-blue:#0084FF}
*,*::before,*::after{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth}
body{background:var(--white);color:var(--text);font-family:var(--font);font-size:15px;line-height:1.6;overflow-x:hidden}
img{display:block;max-width:100%}
a{color:inherit;text-decoration:none}
button{cursor:pointer;font-family:var(--font)}

#navbar{position:fixed;top:0;left:0;right:0;z-index:9999;height:var(--nav-h);display:flex;align-items:center;justify-content:space-between;padding:0 60px;background:rgba(255,255,255,0);transition:background .35s,box-shadow .35s}
#navbar.scrolled{background:rgba(255,255,255,.96);backdrop-filter:blur(14px);box-shadow:0 1px 0 var(--border)}
.nav-logo{font-size:17px;font-weight:800;letter-spacing:-.02em;color:var(--text);z-index:10000}
.nav-logo em{color:var(--gold);font-style:normal}
.nav-links{display:flex;list-style:none;gap:40px}
.nav-links a{font-size:13px;font-weight:500;color:var(--text-sub);transition:color .2s}
.nav-links a:hover{color:var(--text)}
.nav-right{display:flex;align-items:center;gap:16px;z-index:10000}
.nav-book{background:var(--text);color:var(--white);font-size:13px;font-weight:600;padding:10px 22px;border:none;border-radius:100px;transition:background .2s}
.nav-book:hover{background:var(--gold)}
.hamburger{display:none;background:none;border:none;font-size:24px;color:var(--text);z-index:10000}

.mobile-menu{position:fixed;top:0;left:0;width:100%;height:100vh;background:var(--white);z-index:9998;display:flex;flex-direction:column;justify-content:center;align-items:center;gap:32px;transform:translateX(-100%);transition:transform .3s ease-in-out}
.mobile-menu.open{transform:translateX(0)}
.mobile-menu a{font-size:24px;font-weight:700;color:var(--text)}

#hero{position:relative;width:100%;height:100vh;min-height:620px;display:flex;align-items:stretch;overflow:hidden}
.hero-photo{position:absolute;inset:0;background:url('https://smarthistory.org/wp-content/uploads/2022/01/face-tower-bayon.jpg') center/cover no-repeat}
.hero-card{position:absolute;top:0;left:0;width:45%;min-width:260px;background:var(--white);border-bottom-right-radius:72px;padding:52px 48px 60px 60px;display:flex;flex-direction:column;justify-content:flex-end;min-height:32%}
.hero-eyebrow{font-size:13px;font-weight:500;color:var(--text-muted);margin-bottom:14px}
.hero-title{font-size:clamp(30px,4vw,50px);font-weight:800;line-height:1.1;letter-spacing:-.03em;margin-bottom:24px}
.hero-title span{color:var(--gold)}
.hero-sub{font-size:14px;color:var(--text-sub);line-height:1.65;max-width:280px;margin-bottom:36px}
.hero-cta{display:inline-flex;align-items:center;gap:8px;background:var(--text);color:var(--white);font-size:13px;font-weight:600;padding:13px 26px;border-radius:100px;border:none;width:fit-content;transition:background .2s}
.hero-cta:hover{background:var(--gold)}
.hero-dots{position:absolute;bottom:28px;left:50%;transform:translateX(-50%);z-index:3;display:flex;gap:8px}
.hero-dot{width:8px;height:8px;border-radius:50%;background:rgba(255,255,255,.4);border:1.5px solid rgba(255,255,255,.8);cursor:pointer}
.hero-dot.active{background:var(--white)}

.strip-outer{background:var(--white);overflow:hidden;padding:28px 0;position:relative}
.strip-outer::before,.strip-outer::after{content:'';position:absolute;top:0;bottom:0;width:100px;z-index:2;pointer-events:none}
.strip-outer::before{left:0;background:linear-gradient(to right,#fff,transparent)}
.strip-outer::after{right:0;background:linear-gradient(to left,#fff,transparent)}
.strip-track{display:flex;gap:14px;width:max-content;animation:strip-go 38s linear infinite}
@keyframes strip-go{from{transform:translateX(0)}to{transform:translateX(-50%)}}
.strip-item{width:320px;height:200px;border-radius:var(--radius-md);overflow:hidden;position:relative;flex-shrink:0}
.strip-item img{width:100%;height:100%;object-fit:cover}
.strip-label{position:absolute;bottom:11px;left:13px;font-size:11px;font-weight:600;letter-spacing:.07em;text-transform:uppercase;color:#fff;text-shadow:0 1px 5px rgba(0,0,0,.6)}

.section-wrap{padding:100px 60px}
.eyebrow{font-size:12px;font-weight:600;letter-spacing:.14em;text-transform:uppercase;color:var(--gold);margin-bottom:14px}
.sec-title{font-size:clamp(28px,3.5vw,46px);font-weight:800;letter-spacing:-.03em;line-height:1.1;margin-bottom:16px}
.sec-sub{font-size:15px;color:var(--text-sub);max-width:540px;line-height:1.7}

#values{background:var(--white)}
.values-head{text-align:center;max-width:680px;margin:0 auto 64px;position:relative}
.values-head::before{content:'';position:absolute;width:300px;height:300px;border-radius:50%;background:var(--gold-pale);left:-80px;top:-100px;z-index:0}
.values-head>*{position:relative;z-index:1}
.values-scroll,.carousel-outer{overflow:hidden;position:relative}
.values-track,.carousel-track{display:flex;gap:20px;transition:transform .5s ease}
.val-card{min-width:calc(33.333% - 14px);border-radius:var(--radius-md);overflow:hidden;background:var(--cream);border:1px solid var(--border);transition:box-shadow .25s,transform .25s}
.val-card:hover{box-shadow:0 8px 32px rgba(0,0,0,.1);transform:translateY(-4px)}
.val-card-img{width:100%;height:220px;object-fit:cover}
.val-card-body{padding:26px}
.val-card-title{font-size:19px;font-weight:700;margin-bottom:10px}
.val-card-bullets{list-style:none;padding:0}
.val-card-bullets li{font-size:13px;color:var(--text-sub);line-height:1.65;padding:4px 0 4px 16px;position:relative}
.val-card-bullets li::before{content:'—';position:absolute;left:0;color:var(--gold);font-size:11px}

#tours{background:var(--cream)}
.tours-head{text-align:center;margin-bottom:56px;position:relative}
.tours-head .sec-sub{margin:0 auto}
.tours-head::after{content:'';position:absolute;width:360px;height:360px;border-radius:50%;background:var(--gold-pale);right:-60px;top:-120px;z-index:0;pointer-events:none}
.tours-head>*{position:relative;z-index:1}
.tour-card{min-width:calc(33.333% - 14px);background:var(--white);border-radius:var(--radius-md);overflow:hidden;box-shadow:0 2px 12px rgba(0,0,0,.06);transition:box-shadow .25s,transform .25s;display:flex;flex-direction:column}
.tour-card:hover{box-shadow:0 8px 32px rgba(0,0,0,.12);transform:translateY(-4px)}
.tour-img{width:100%;height:230px;object-fit:cover}
.tour-body{padding:24px;flex:1;display:flex;flex-direction:column}
.tour-tag{font-size:11px;font-weight:600;letter-spacing:.12em;text-transform:uppercase;color:var(--gold);margin-bottom:8px}
.tour-name{font-size:18px;font-weight:700;margin-bottom:10px}
.tour-desc{font-size:13px;color:var(--text-sub);line-height:1.65;margin-bottom:12px;flex:1}
.tour-more-txt{font-size:12px;color:var(--text-sub);line-height:1.6;margin-top:8px;padding-top:8px;border-top:1px dashed var(--border);display:none}
.tour-action-row{display:flex;align-items:center;justify-content:space-between;gap:12px;margin-top:14px}
.tour-btn-see{font-size:12px;font-weight:600;color:var(--gold);background:none;border:none;cursor:pointer;padding:4px 0}
.tour-btn-book{font-size:12px;font-weight:700;background:var(--text);color:var(--white);border:none;border-radius:100px;padding:8px 18px;margin-left:auto;transition:background .2s}
.tour-btn-book:hover{background:var(--gold)}
.tour-price{font-size:18px;font-weight:700;margin-bottom:14px}
.tour-price span{font-size:12px;font-weight:500;color:var(--text-muted)}
.tour-meta{display:flex;gap:16px;font-size:12px;color:var(--text-muted);flex-wrap:wrap}
.carousel-nav{display:flex;align-items:center;justify-content:space-between;margin-top:40px}
.c-dots{display:flex;gap:8px}
.c-dot{width:8px;height:8px;border-radius:50%;background:var(--border-dark);cursor:pointer;transition:background .2s,transform .2s}
.c-dot.on{background:var(--text);transform:scale(1.3)}
.c-btns{display:flex;gap:10px}
.c-btn{width:44px;height:44px;border-radius:50%;border:1.5px solid var(--border-dark);background:transparent;font-size:18px;color:var(--text);display:flex;align-items:center;justify-content:center;transition:background .2s}
.c-btn:hover{background:var(--text);color:var(--white)}

/* CORPORATE COMPANY SECTION */
#corporate{background:var(--white);border-bottom:1px solid var(--border)}
.corp-container{display:flex;align-items:center;justify-content:space-between;gap:60px;flex-wrap:wrap}
.corp-info{flex:12;min-width:320px}
.corp-grid{flex:10;display:grid;grid-template-columns:repeat(2,1fr);gap:20px;min-width:300px}
.corp-box{background:var(--cream);border:1px solid var(--border);border-radius:var(--radius-md);padding:24px}
.corp-box-title{font-size:16px;font-weight:700;margin-bottom:8px;color:var(--text)}
.corp-box-desc{font-size:13px;color:var(--text-sub);line-height:1.5}

/* COOKING & AIRPORT */
#airport{background:var(--text);color:var(--white);padding:60px;text-align:center}
.airport-wrap{max-width:800px;margin:0 auto;display:flex;align-items:center;justify-content:space-between;gap:40px;flex-wrap:wrap}
.airport-info{text-align:left;flex:1;min-width:240px}
.airport-info h3{font-size:24px;font-weight:800;margin-bottom:8px}
.airport-info p{color:rgba(255,255,255,.7);margin-bottom:16px}
.airport-price{font-size:32px;font-weight:800;color:var(--gold-light)}
.airport-price span{font-size:16px;font-weight:500;color:rgba(255,255,255,.5)}
.airport-btn{background:var(--gold);color:var(--white);padding:14px 28px;border:none;border-radius:100px;font-weight:700;font-size:14px;transition:background .2s}
.airport-btn:hover{background:var(--gold-light)}

#cooking{background:var(--white)}
.cooking-wrap{display:flex;gap:60px;align-items:center;flex-wrap:wrap}
.cooking-img{flex:1;min-width:300px;border-radius:var(--radius-lg);overflow:hidden;box-shadow:0 20px 40px rgba(0,0,0,.1)}
.cooking-img img{width:100%;height:100%;object-fit:cover;aspect-ratio:4/3}
.cooking-info{flex:1;min-width:300px}
.cooking-price{font-size:24px;font-weight:800;color:var(--text);margin:20px 0 24px}
.cooking-price span{font-size:14px;font-weight:500;color:var(--text-muted)}

/* HOTELS */
#hotels{background:var(--cream)}
.hotels-head{text-align:center;margin-bottom:56px}
.hotels-head .sec-sub{margin:0 auto}
.hotels-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:24px}
.hotel-card{border-radius:var(--radius-md);overflow:hidden;background:var(--white);border:1px solid var(--border);transition:transform .2s,box-shadow .2s}
.hotel-card:hover{transform:translateY(-4px);box-shadow:0 12px 32px rgba(0,0,0,.08)}
.hotel-img{width:100%;height:220px;object-fit:cover}
.hotel-body{padding:24px}
.hotel-tag{font-size:11px;font-weight:600;letter-spacing:.12em;text-transform:uppercase;color:var(--gold);margin-bottom:8px}
.hotel-name{font-size:18px;font-weight:700;margin-bottom:8px}
.hotel-desc{font-size:13px;color:var(--text-sub);line-height:1.6;margin-bottom:20px}
.hotel-link{display:inline-flex;align-items:center;gap:6px;font-size:13px;font-weight:600;color:var(--gold);transition:color .2s;cursor:pointer}
.hotel-link:hover{color:var(--text)}

/* REVIEWS */
#reviews{background:var(--white);border-top:1px solid var(--border)}
.reviews-head{text-align:center;margin-bottom:56px}
.reviews-head .sec-sub{margin:0 auto}
.reviews-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:24px}
.review-card{background:var(--cream);border-radius:var(--radius-md);padding:28px;border:1px solid var(--border)}
.review-stars{color:#00AA6C;font-size:16px;margin-bottom:12px}
.review-text{font-size:14px;line-height:1.65;color:var(--text-sub);margin-bottom:18px;font-style:italic}
.review-author{display:flex;align-items:center;gap:12px}
.review-avatar{width:40px;height:40px;border-radius:50%;object-fit:cover}
.review-name{font-size:13px;font-weight:700}
.review-date{font-size:11px;color:var(--text-muted)}
.review-source{margin-left:auto;font-size:11px;font-weight:700;color:#00AA6C}

/* GUIDES */
#guides{background:var(--cream)}
.guides-head{margin-bottom:60px}
.guides-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:28px}
.guide-card{text-align:center;cursor:pointer;transition:transform .2s}
.guide-card:hover{transform:translateY(-5px)}
.guide-avatar{width:160px;height:160px;border-radius:50%;object-fit:cover;margin:0 auto 18px;border:3px solid var(--white);box-shadow:0 4px 16px rgba(0,0,0,.1)}
.guide-name{font-size:16px;font-weight:700;margin-bottom:4px}
.guide-role{font-size:13px;font-weight:500;color:var(--text-sub);margin-bottom:8px}
.guide-lang{font-size:12px;color:var(--text-muted);margin-bottom:12px}
.guide-see-more{font-size:13px;font-weight:600;color:var(--gold);display:inline-flex;align-items:center;gap:4px;transition:color .2s}
.guide-see-more:hover{color:var(--text)}

/* MODALS */
.modal-overlay{position:fixed;top:0;left:0;width:100vw;height:100vh;background:rgba(0,0,0,.5);z-index:9999;display:none;align-items:center;justify-content:center;backdrop-filter:blur(4px)}
.modal-overlay.active{display:flex}
.modal-content{background:var(--white);width:90%;max-width:800px;max-height:90vh;border-radius:var(--radius-lg);overflow-y:auto;position:relative;box-shadow:0 20px 60px rgba(0,0,0,.2)}
.modal-close{position:absolute;top:20px;right:20px;background:var(--white);border:1px solid var(--border);width:36px;height:36px;border-radius:50%;font-size:18px;display:flex;align-items:center;justify-content:center;z-index:10;box-shadow:0 2px 8px rgba(0,0,0,.1)}
.modal-body{padding:48px;display:grid;grid-template-columns:1fr 1.5fr;gap:40px}
.modal-profile-img{width:100%;aspect-ratio:1;object-fit:cover;border-radius:var(--radius-md)}
.modal-info h2{font-size:28px;margin-bottom:8px;letter-spacing:-0.02em}
.modal-info h3{font-size:16px;color:var(--gold);margin-bottom:16px;font-weight:600}
.modal-info p{font-size:14px;color:var(--text-sub);line-height:1.7;margin-bottom:24px}
.modal-album{display:grid;grid-template-columns:repeat(3,1fr);gap:10px;margin-bottom:24px}
.modal-album img{width:100%;height:80px;object-fit:cover;border-radius:var(--radius-sm)}
.modal-contact-btn{display:inline-flex;align-items:center;gap:8px;background:var(--text);color:var(--white);padding:12px 24px;border-radius:100px;font-weight:600;font-size:13px;border:none;transition:background .2s}
.modal-contact-btn:hover{background:var(--gold)}

/* Hotel Modal Content */
.hotel-modal-body{padding:48px}
.hotel-modal-body h2{font-size:28px;margin-bottom:24px;letter-spacing:-0.02em}
.hotel-modal-grid{display:flex;flex-direction:column;gap:32px}
.hotel-modal-item{display:flex;gap:24px;padding-bottom:32px;border-bottom:1px solid var(--border);align-items:flex-start}
.hotel-modal-item:last-child{border-bottom:none;padding-bottom:0}
.hotel-modal-item img{width:150px;height:110px;object-fit:cover;border-radius:var(--radius-sm);flex-shrink:0}
.hotel-modal-info{flex:1}
.hotel-modal-item h3{font-size:18px;font-weight:700;margin-bottom:6px}
.hotel-modal-item p{font-size:13px;color:var(--text-sub);line-height:1.6;margin-bottom:12px}

/* CONTACT & MAP */
#contact{background:var(--white)}
.contact-grid{display:grid;grid-template-columns:1fr 1.1fr;gap:80px;align-items:start;margin-top:56px}
.contact-info-title{font-size:20px;font-weight:700;line-height:1.35;margin-bottom:36px}
.c-item{display:flex;align-items:flex-start;gap:16px;margin-bottom:24px}
.c-icon{width:44px;height:44px;border-radius:50%;background:var(--white);border:1.5px solid var(--border);display:flex;align-items:center;justify-content:center;font-size:18px;flex-shrink:0}
.c-lbl{font-size:11px;font-weight:600;letter-spacing:.12em;text-transform:uppercase;color:var(--text-muted);margin-bottom:3px}
.c-val{font-size:14px;font-weight:500}
.map-container{margin-top:36px;border-radius:var(--radius-md);overflow:hidden;border:2px solid var(--cream)}
.form{display:flex;flex-direction:column;gap:14px}
.form-row{display:grid;grid-template-columns:1fr 1fr;gap:14px}
.fld{display:flex;flex-direction:column;gap:6px}
.fld label{font-size:11px;font-weight:600;letter-spacing:.1em;text-transform:uppercase;color:var(--text-muted)}
.fld input,.fld select,.fld textarea{background:var(--white);border:1.5px solid var(--border);border-radius:var(--radius-sm);padding:12px 14px;font-family:var(--font);font-size:14px;color:var(--text);outline:none;resize:none;position:relative}
.fld input:focus,.fld select:focus,.fld textarea:focus{border-color:var(--text)}
.form-btn{align-self:flex-start;background:var(--text);color:var(--white);border:none;border-radius:100px;padding:14px 30px;font-size:13px;font-weight:600;transition:background .2s}
.form-btn:hover{background:var(--gold)}

.fab-container{position:fixed;bottom:28px;right:28px;z-index:500;display:flex;flex-direction:column;gap:14px}
.fab{width:56px;height:56px;border-radius:50%;display:flex;align-items:center;justify-content:center;box-shadow:0 4px 12px rgba(0,0,0,.2);transition:transform .2s;border:none;cursor:pointer}
.fab:hover{transform:scale(1.1)}
.fab-wa{background:var(--wa-green);color:white}
.fab-msg{background:var(--msg-blue);color:white}

footer{background:var(--text);color:rgba(255,255,255,.85);padding:64px 60px 36px}
.foot-top{display:flex;justify-content:space-between;flex-wrap:wrap;gap:40px;margin-bottom:56px;padding-bottom:48px;border-bottom:1px solid rgba(255,255,255,.1)}
.foot-logo{font-size:17px;font-weight:800;color:var(--white);margin-bottom:14px}
.foot-logo em{color:var(--gold-light);font-style:normal}
.foot-brand p{font-size:13px;color:rgba(255,255,255,.5);max-width:240px}
.foot-col-ttl{font-size:11px;font-weight:600;letter-spacing:.14em;text-transform:uppercase;color:rgba(255,255,255,.4);margin-bottom:18px}
.foot-col ul{list-style:none}
.foot-col ul li{margin-bottom:10px}
.foot-col ul li a{font-size:13px;color:rgba(255,255,255,.65)}
.foot-col ul li a:hover{color:var(--gold-light)}
.foot-bottom{display:flex;justify-content:space-between;flex-wrap:wrap}
.foot-bottom p{font-size:12px;color:rgba(255,255,255,.35)}

.sr{opacity:0;transform:translateY(24px);transition:opacity .65s ease,transform .65s ease}
.sr.in{opacity:1;transform:translateY(0)}

@media(max-width:1024px){
.section-wrap{padding:80px 40px}#navbar{padding:0 40px}footer{padding:56px 40px 28px}.tour-card,.val-card{min-width:calc(50% - 10px)}.guides-grid{grid-template-columns:repeat(3,1fr)}.contact-grid{gap:48px}.reviews-grid,.hotels-grid{grid-template-columns:repeat(2,1fr)}.modal-body,.hotel-modal-body{grid-template-columns:1fr}.cooking-wrap{gap:40px}.corp-container{flex-direction:column;gap:36px}
}
@media(max-width:768px){
:root{--nav-h:60px}.section-wrap{padding:64px 24px}#navbar{padding:0 24px}footer{padding:48px 24px 24px}#airport{padding:40px 24px}
.hamburger{display:block}.nav-links,.nav-book{display:none}
.hero-card{width:100%;border-bottom-right-radius:48px;padding:70px 24px 30px;min-height:auto}.hero-title{font-size:26px;margin-bottom:14px}.hero-sub{font-size:13px;margin-bottom:24px}
.tour-card,.val-card{min-width:85vw}.guides-grid{grid-template-columns:repeat(2,1fr);gap:20px}.guide-avatar{width:100px;height:100px}
.contact-grid{grid-template-columns:1fr;gap:40px}.form-row{grid-template-columns:1fr}.reviews-grid,.hotels-grid{grid-template-columns:1fr}
.fld select{-webkit-appearance:menulist;appearance:menulist;padding:10px}
.fab-container{bottom:20px;right:20px}.fab{width:50px;height:50px}
.modal-body,.hotel-modal-body{padding:24px;gap:24px}.modal-album{grid-template-columns:repeat(2,1fr)}
.airport-wrap{flex-direction:column;text-align:center}.airport-info{text-align:center}
.cooking-wrap{flex-direction:column}.cooking-img{min-width:100%}.hotel-modal-item{flex-direction:column}.hotel-modal-item img{width:100%;height:160px}
}
</style>
</head>
<body>

<nav id="navbar">
  <a href="index.html" class="nav-logo">Yasothaborak<em>Tours</em></a>
  <ul class="nav-links">
    <li><a href="#values">About Us</a></li>
    <li><a href="#tours">Our Tours</a></li>
    <li><a href="#corporate">Corporate</a></li>
    <li><a href="#hotels">Hotels</a></li>
    <li><a href="#guides">Our Guides</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
  <div class="nav-right">
    <button class="nav-book" onclick="document.getElementById('contact').scrollIntoView({behavior:'smooth'})">Book a Tour</button>
    <button class="hamburger" id="menu-toggle">☰</button>
  </div>
</nav>

<div class="mobile-menu" id="mobile-menu">
  <a href="#values" class="mobile-link">About Us</a>
  <a href="#tours" class="mobile-link">Our Tours</a>
  <a href="#corporate" class="mobile-link">Corporate</a>
  <a href="#hotels" class="mobile-link">Hotels</a>
  <a href="#guides" class="mobile-link">Our Guides</a>
  <a href="#contact" class="mobile-link">Contact</a>
</div>

<section id="hero">
  <div class="hero-photo" id="hero-photo"></div>
  <div class="hero-card">
    <p class="hero-eyebrow">Our Mission</p>
    <h1 class="hero-title">Discover <span>Cambodia,</span><br>Experience Eternity</h1>
    <p class="hero-sub">Private guided tours through the ancient Khmer temples of Siem Reap — tailored to you, led by those who love every stone.</p>
    <button class="hero-cta" onclick="document.getElementById('tours').scrollIntoView({behavior:'smooth'})">Explore Our Tours ↓</button>
  </div>
  <div class="hero-dots">
    <div class="hero-dot active" data-slide="0"></div>
    <div class="hero-dot" data-slide="1"></div>
    <div class="hero-dot" data-slide="2"></div>
  </div>
</section>

<div class="strip-outer">
  <div class="strip-track">
    <div class="strip-item"><img src="https://i.pinimg.com/736x/41/d0/4b/41d04bb1f1383f13e1ef944eb00c1a88.jpg" alt="Ta Prohm"/><span class="strip-label">Ta Prohm</span></div>
    <div class="strip-item"><img src="https://i.pinimg.com/736x/3f/68/8c/3f688c74056ce93e8374ba3977cc0e9c.jpg" alt="Angkor Wat"/><span class="strip-label">Angkor Wat</span></div>
    <div class="strip-item"><img src="https://cdn.getyourguide.com/img/tour/5fe2cdbb18807.jpeg/146.jpg" alt="Bayon"/><span class="strip-label">Bayon Temple</span></div>
    <div class="strip-item"><img src="https://www.siemreapshuttle.com/wp-content/uploads/2022/07/Kompong-Phluk-Floating-Villages-tour.jpg" alt="Tonle Sap"/><span class="strip-label">Tonle Sap Lake</span></div>
    <div class="strip-item"><img src="https://www.totraveltoo.com/wp-content/uploads/2020/04/11.jpg" alt="Siem Reap"/><span class="strip-label">Siem Reap</span></div>
    <div class="strip-item"><img src="https://www.world-tourism.org/wp-content/uploads/2025/11/siem-reap-countryside-sunset-ride.jpg" alt="Landscape"/><span class="strip-label">Countryside</span></div>
    <div class="strip-item"><img src="https://livingnomads.com/wp-content/uploads/2018/09/03/Phnom-Bakheng-sunrise.jpg" alt="Sunset"/><span class="strip-label">Temple Sunset</span></div>
  </div>
</div>

<section id="values" class="section-wrap">
  <div class="values-head sr"><p class="eyebrow">Our Values</p><h2 class="sec-title">Why Travel With<br>YasothaborakTours</h2><p class="sec-sub">We call our commitments "KhmerStyles." They shape how we guide every journey.</p></div>
  <div class="values-scroll sr">
    <div class="values-track" id="val-track">
      <div class="val-card"><img class="val-card-img" src="https://stc-vendors.oss-ap-southeast-1.aliyuncs.com/uploads/20241230/e8f2a420b186dae23494cf56b5fea8aa.jpg" alt="Deep Knowledge"/><div class="val-card-body"><h3 class="val-card-title">Deep Local Knowledge</h3><ul class="val-card-bullets"><li>Guides who've studied Angkor's history for decades.</li><li>Stories that no plaque ever tells.</li><li>What it truly means to grow up in the shadow of these temples.</li></ul></div></div>
      <div class="val-card"><img class="val-card-img" src="https://spcdn.shortpixel.ai/spio/ret_img,q_cdnize,to_webp,s_webp/privateangkorwattour.com/wp-content/uploads/Rain-Guide-Siem-Reap.jpg" alt="Responsible Tourism"/><div class="val-card-body"><h3 class="val-card-title">Responsible Tourism</h3><ul class="val-card-bullets"><li>Small groups to protect fragile sites.</li><li>Support locally owned restaurants, craft workshops, and artisans.</li><li>A portion of every booking funds community projects.</li></ul></div></div>
      <div class="val-card"><img class="val-card-img" src="https://www.7continents1passport.com/wp-content/uploads/2017/03/IMG_5202.jpg" alt="Tailored"/><div class="val-card-body"><h3 class="val-card-title">Tailored Experiences</h3><ul class="val-card-bullets"><li>No two groups ever follow the same itinerary.</li><li>Photography focus, history immersion, or off-the-path discovery.</li><li>Flexible start times, pace, and depth.</li></ul></div></div>
      <div class="val-card"><img class="val-card-img" src="https://static.vecteezy.com/system/resources/previews/012/893/684/non_2x/angkor-wat-temple-free-photo.jpg" alt="Safety"/><div class="val-card-body"><h3 class="val-card-title">Safety & Comfort First</h3><ul class="val-card-bullets"><li>Fully licensed, government-certified guides.</li><li>Private air-conditioned transport for every tour.</li><li>Flexible rescheduling — we handle logistics.</li></ul></div></div>
      <div class="val-card"><img class="val-card-img" src="https://static.independent.co.uk/s3fs-public/thumbnails/image/2017/07/24/16/siem-reap-top-picture.jpg?width=1200&height=1200&fit=crop" alt="Family"/><div class="val-card-body"><h3 class="val-card-title">Family-Friendly Always</h3><ul class="val-card-bullets"><li>Pace calibrated for every member of your group.</li><li>From curious five-year-olds to grandparents.</li><li>Child-friendly stories, safe route choices.</li></ul></div></div>
      <div class="val-card"><img class="val-card-img" src="https://lucasworldtravel.com/wp-content/uploads/2020/06/Siem-Reap-Thumbnail.jpg" alt="Always Reachable"/><div class="val-card-body"><h3 class="val-card-title">Always Reachable</h3><ul class="val-card-bullets"><li>Response within the hour by phone or WhatsApp.</li><li>7 days a week, 6 AM–9 PM (ICT).</li><li>Support in English, French, Khmer, Chinese.</li></ul></div></div>
    </div>
  </div>
  <div class="carousel-nav sr"><div class="c-dots" id="val-dots"><div class="c-dot on" data-i="0"></div><div class="c-dot" data-i="1"></div></div><div class="c-btns"><button class="c-btn" id="vc-prev">←</button><button class="c-btn" id="vc-next">→</button></div></div>
</section>

<section id="tours" class="section-wrap">
  <div class="tours-head sr"><p class="eyebrow">Our Tours</p><h2 class="sec-title">Handcrafted Journeys<br>Through Ancient Khmer Wonders</h2><p class="sec-sub">Every tour is private, personal, and shaped around what moves you.</p></div>
  <div class="carousel-outer sr">
    <div class="carousel-track" id="tour-track">
      <div class="tour-card"><img class="tour-img" src="https://toursbyjeeps.com/wp-content/uploads/2021/07/Untitled-2-2.jpg" alt="Angkor Sunrise"/><div class="tour-body"><p class="tour-tag">Full Day · Signature</p><h3 class="tour-name">Angkor Wat Sunrise & Grand Circuit</h3><p class="tour-desc">Welcome the dawn reflected in the sacred moat.</p><div class="tour-price">$18 <span>/ person</span></div><div class="tour-meta"><span>🕐 10 hrs</span><span>👥 1–8 pax</span></div><div class="tour-more-txt" id="t-more-0">Itinerary includes dynamic early access to Angkor Wat central sanctuaries, an architectural traversal of Preah Khan, and deep narratives covering Suryavarman II's legacy. Built for photography lovers.</div><div class="tour-action-row"><button class="tour-btn-see" onclick="toggleTourDesc(0, this)">See more →</button><button class="tour-btn-book" onclick="bookTourSelection('Angkor Wat Sunrise ($18)')">Book Now</button></div></div></div>
      <div class="tour-card"><img class="tour-img" src="https://tse4.mm.bing.net/th/id/OIP.k3Kl1BtsYyp5guXNOuSdxAHaE7" alt="Ta Prohm"/><div class="tour-body"><p class="tour-tag">Half Day · Adventure</p><h3 class="tour-name">Ta Prohm & The Jungle Temples</h3><p class="tour-desc">Wander through roots and ruins at the Tomb Raider temple.</p><div class="tour-price">$18 <span>/ person</span></div><div class="tour-meta"><span>🕐 5 hrs</span><span>👥 1–6 pax</span></div><div class="tour-more-txt" id="t-more-1">Exploration routes explicitly optimized to dodge tourist bus schedules. Unveil Ta Prohm, Banteay Kdei, and the mysterious spillways of Srah Srang alongside a licensed field expert.</div><div class="tour-action-row"><button class="tour-btn-see" onclick="toggleTourDesc(1, this)">See more →</button><button class="tour-btn-book" onclick="bookTourSelection('Ta Prohm Jungle ($18)')">Book Now</button></div></div></div>
      <div class="tour-card"><img class="tour-img" src="https://www.siemreapshuttle.com/wp-content/uploads/2022/07/Kompong-Phluk-Floating-Villages-tour.jpg" alt="Floating Village"/><div class="tour-body"><p class="tour-tag">Half Day · Cultural</p><h3 class="tour-name">Tonle Sap Floating Village</h3><p class="tour-desc">Glide by boat across Southeast Asia's largest freshwater lake.</p><div class="tour-price">$18 <span>/ person</span></div><div class="tour-meta"><span>🕐 4 hrs</span><span>👥 2–12 pax</span></div><div class="tour-more-txt" id="t-more-2">A deeply respectful visit to Kompong Phluk. Board a private wooden boat to map stilted networks, flooded mangrove fields, and secure insight into traditional lacustrine commerce models.</div><div class="tour-action-row"><button class="tour-btn-see" onclick="toggleTourDesc(2, this)">See more →</button><button class="tour-btn-book" onclick="bookTourSelection('Tonle Sap Village ($18)')">Book Now</button></div></div></div>
      <div class="tour-card"><img class="tour-img" src="https://smarthistory.org/wp-content/uploads/2021/05/Prasat_Bayon_2014-scaled.jpg" alt="Angkor Thom"/><div class="tour-body"><p class="tour-tag">Full Day · Deep Dive</p><h3 class="tour-name">Angkor Thom & The Small Circuit</h3><p class="tour-desc">Discover the enigmatic smiling faces of Bayon.</p><div class="tour-price">$18 <span>/ person</span></div><div class="tour-meta"><span>🕐 8 hrs</span><span>👥 1–10 pax</span></div><div class="tour-more-txt" id="t-more-3">Explore the immense walled city of Angkor Thom, entering via the monumental South Gate. Visit the Terrace of the Elephants and unravel the complex Buddhist architecture of Bayon.</div><div class="tour-action-row"><button class="tour-btn-see" onclick="toggleTourDesc(3, this)">See more →</button><button class="tour-btn-book" onclick="bookTourSelection('Angkor Thom Circuit ($18)')">Book Now</button></div></div></div>
      <div class="tour-card"><img class="tour-img" src="https://www.world-tourism.org/wp-content/uploads/2025/11/siem-reap-countryside-sunset-ride.jpg" alt="Countryside"/><div class="tour-body"><p class="tour-tag">Full Day · Active</p><h3 class="tour-name">Countryside Cycling & Village Life</h3><p class="tour-desc">Pedal through rice paddies and share a home-cooked lunch.</p><div class="tour-price">$18 <span>/ person</span></div><div class="tour-meta"><span>🕐 7 hrs</span><span>👥 2–8 pax</span></div><div class="tour-more-txt" id="t-more-4">Escape the tourist routes entirely. Cycle along clean red-clay trails, connect directly with handicraft weavers, and enjoy an immersive, home-cooked lunch inside a traditional village household.</div><div class="tour-action-row"><button class="tour-btn-see" onclick="toggleTourDesc(4, this)">See more →</button><button class="tour-btn-book" onclick="bookTourSelection('Countryside Cycling ($18)')">Book Now</button></div></div></div>
      <div class="tour-card"><img class="tour-img" src="https://tse3.mm.bing.net/th/id/OIP.uYVft9uihjBcqfKUzH953gHaEm" alt="Sunset"/><div class="tour-body"><p class="tour-tag">Evening · Romantic</p><h3 class="tour-name">Sunset at Pre Rup Temple</h3><p class="tour-desc">Climb the terraced pyramid as the sun turns laterite blood-red.</p><div class="tour-price">$18 <span>/ person</span></div><div class="tour-meta"><span>🕐 3 hrs</span><span>👥 2–6 pax</span></div><div class="tour-more-txt" id="t-more-5">An incredible late afternoon architectural tour of Pre Rup's stone towers. Watch from ancient heights as the golden hour highlights the vast surrounding Cambodian forest and fields.</div><div class="tour-action-row"><button class="tour-btn-see" onclick="toggleTourDesc(5, this)">See more →</button><button class="tour-btn-book" onclick="bookTourSelection('Sunset Pre Rup ($18)')">Book Now</button></div></div></div>
    </div>
  </div>
  <div class="carousel-nav sr"><div class="c-dots" id="tour-dots"><div class="c-dot on" data-i="0"></div><div class="c-dot" data-i="1"></div></div><div class="c-btns"><button class="c-btn" id="tc-prev">←</button><button class="c-btn" id="tc-next">→</button></div></div>
</section>

<!-- CORPORATE COMPANY SECTION -->
<section id="corporate" class="section-wrap">
  <div class="corp-container sr">
    <div class="corp-info">
      <p class="eyebrow">Alphabiz Partners</p>
      <h2 class="sec-title">Corporate Travel & Investment Advisory</h2>
      <p class="sec-sub">Beyond curated leisure, we facilitate executive field missions, corporate incentive programs, and local investment briefings across Cambodia's rapid-growth structural landscapes.</p>
    </div>
    <div class="corp-grid">
      <div class="corp-box">
        <h4 class="corp-box-title">M&A Site Visits</h4>
        <p class="corp-box-desc">Private, high-security regional transit and logistical coordination for corporate due diligence deployments.</p>
      </div>
      <div class="corp-box">
        <h4 class="corp-box-title">Executive Retreats</h4>
        <p class="corp-box-desc">Custom luxury events matching 5-star colonial retreats with profound, off-the-grid team integrations.</p>
      </div>
    </div>
  </div>
</section>

<!-- COOKING CLASS -->
<section id="cooking" class="section-wrap">
  <div class="cooking-wrap sr">
    <div class="cooking-img"><img src="https://images.unsplash.com/photo-1556910103-1c02745aae4d?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80" alt="Khmer Cooking Class"/></div>
    <div class="cooking-info">
      <p class="eyebrow">Experience</p>
      <h2 class="sec-title">From Market<br>to Table</h2>
      <p class="sec-sub">Join our expert chef on a trip to the local market to select fresh ingredients, then learn to cook authentic Khmer dishes like Fish Amok and Green Mango Salad in a traditional village setting.</p>
      <div class="cooking-price">$50 <span>/ person</span></div>
      <button class="hero-cta" onclick="document.getElementById('contact').scrollIntoView({behavior:'smooth'})">Book Class →</button>
    </div>
  </div>
</section>

<!-- AIRPORT TRANSFER -->
<div id="airport" class="sr">
  <div class="airport-wrap">
    <div class="airport-info">
      <h3>Stress-Free Arrival & Departure ✈️</h3>
      <p>Start and end your holiday perfectly. Private, air-conditioned comfort straight to your hotel.</p>
      <div class="airport-price">$30 <span>/ car</span></div>
    </div>
    <button class="airport-btn" onclick="document.getElementById('contact').scrollIntoView({behavior:'smooth'})">Book Transfer</button>
  </div>
</div>

<!-- HOTELS -->
<section id="hotels" class="section-wrap">
  <div class="hotels-head sr"><p class="eyebrow">Where to Stay</p><h2 class="sec-title">Hotel Recommendations</h2><p class="sec-sub">Hand-picked accommodations with direct visuals for every budget tier in Siem Reap.</p></div>
  <div class="hotels-grid">
    <div class="hotel-card sr"><img class="hotel-img" src="https://images.unsplash.com/photo-1555834881-31c8b4e29420?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80" alt="Budget Hotel"/><div class="hotel-body"><p class="hotel-tag">Budget Friendly</p><h3 class="hotel-name">Budget Stays</h3><p class="hotel-desc">Social vibes, rooftop pools, and premium backpacker communities. Perfect for vibrant solo travelers.</p><a onclick="openHotelModal('budget')" class="hotel-link">See all 10 recommendations →</a></div></div>
    <div class="hotel-card sr"><img class="hotel-img" src="https://images.unsplash.com/photo-1596178065887-1198b6148b2b?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80" alt="Mid Range Hotel"/><div class="hotel-body"><p class="hotel-tag">Mid-Range Comfort</p><h3 class="hotel-name">Boutique & Mid-Range</h3><p class="hotel-desc">Stylish, boutique properties offering serene courtyard spaces and top-rated customer service standards.</p><a onclick="openHotelModal('mid')" class="hotel-link">See all 10 recommendations →</a></div></div>
    <div class="hotel-card sr"><img class="hotel-img" src="https://images.unsplash.com/photo-1542314831-068cd1dbfeeb?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80" alt="Luxury Hotel"/><div class="hotel-body"><p class="hotel-tag">Luxury Retreat</p><h3 class="hotel-name">5-Star Luxury</h3><p class="hotel-desc">Lush tropical gardens, colonial architecture, world-class historic spas, and iconic legacy services.</p><a onclick="openHotelModal('luxury')" class="hotel-link">See all 10 recommendations →</a></div></div>
  </div>
</section>

<!-- REVIEWS -->
<section id="reviews" class="section-wrap">
  <div class="reviews-head sr"><p class="eyebrow">Traveller Reviews</p><h2 class="sec-title">What Our Guests Say</h2></div>
  <div class="reviews-grid">
    <div class="review-card sr"><div class="review-stars">★★★★★</div><p class="review-text">"An absolutely incredible experience! Yasothaborak's knowledge is unmatched."</p><div class="review-author"><img class="review-avatar" src="https://api.dicebear.com/7.x/avataaars/svg?seed=Sarah" alt="Sarah"/><div><p class="review-name">Sarah M.</p><p class="review-date">Oct 2023</p></div><span class="review-source">TripAdvisor</span></div></div>
    <div class="review-card sr"><div class="review-stars">★★★★★</div><p class="review-text">"The highlight of our trip. The guide was so respectful of the local community."</p><div class="review-author"><img class="review-avatar" src="https://api.dicebear.com/7.x/avataaars/svg?seed=Marc" alt="Marc"/><div><p class="review-name">Marc D.</p><p class="review-date">Sep 2023</p></div><span class="review-source">TripAdvisor</span></div></div>
    <div class="review-card sr"><div class="review-stars">★★★★★</div><p class="review-text">"Traveling with two kids can be hard, but the guide adjusted perfectly."</p><div class="review-author"><img class="review-avatar" src="https://api.dicebear.com/7.x/avataaars/svg?seed=Emily" alt="Emily"/><div><p class="review-name">Emily W.</p><p class="review-date">Aug 2023</p></div><span class="review-source">TripAdvisor</span></div></div>
  </div>
</section>

<!-- GUIDES -->
<section id="guides" class="section-wrap">
  <div class="guides-head sr"><p class="eyebrow">Our Guides</p><h2 class="sec-title">Meet the Experts</h2><p class="sec-sub">Licensed professionals with a profound personal connection to Siem Reap's heritage.</p></div>
  <div class="guides-grid">
    <div class="guide-card sr" onclick="openGuideModal('yasothaborak')"><img class="guide-avatar" src="https://www.areacambodia.com/wp-content/uploads/2023/09/English-Tour-Guide-Tour-Guides-in-Siem-Reap.jpeg" alt="Yasothaborak"/><p class="guide-name">Yasothaborak Chum</p><p class="guide-role">Founder & Head Guide</p><p class="guide-lang">English · Français · ខ្មែរ</p><span class="guide-see-more">See more →</span></div>
    <div class="guide-card sr" onclick="openGuideModal('sophea')"><img class="guide-avatar" src="https://authenticangkortours.com/wp-content/uploads/2026/06/Gallery-2.jpg" alt="Sophea"/><p class="guide-name">Sophea Rath</p><p class="guide-role">Temple Historian</p><p class="guide-lang">English · Deutsch · ខ្មែរ</p><span class="guide-see-more">See more →</span></div>
    <div class="guide-card sr" onclick="openGuideModal('dara')"><img class="guide-avatar" src="https://dynamic-media-cdn.tripadvisor.com/media/photo-o/25/28/d4/b6/angkor-wat.jpg?w=800&h=600&s=1" alt="Dara"/><p class="guide-name">Dara Sok</p><p class="guide-role">Countryside & Nature</p><p class="guide-lang">English · 中文 · ខ្មែរ</p><span class="guide-see-more">See more →</span></div>
    <div class="guide-card sr" onclick="openGuideModal('maly')"><img class="guide-avatar" src="https://dynamic-media-cdn.tripadvisor.com/media/photo-o/23/ae/d1/af/caption.jpg?w=800&h=800&s=1" alt="Maly"/><p class="guide-name">Maly Pen</p><p class="guide-role">Cultural & Culinary</p><p class="guide-lang">English · Español · ខ្មែរ</p><span class="guide-see-more">See more →</span></div>
  </div>
</section>

<!-- CONTACT -->
<section id="contact" class="section-wrap">
  <div class="sr"><p class="eyebrow">Get In Touch</p><h2 class="sec-title">Plan Your Journey</h2></div>
  <div class="contact-grid">
    <div class="sr">
      <p class="contact-info-title">We're based in Siem Reap and ready to design the perfect Cambodian adventure for you.</p>
      <div class="c-item"><div class="c-icon">📞</div><div><p class="c-lbl">Phone / WhatsApp</p><p class="c-val">(+855) 16 980097</p></div></div>
      <div class="c-item"><div class="c-icon">✉️</div><div><p class="c-lbl">Email</p><p class="c-val">sedtharin@gmail.com</p></div></div>
      <div class="c-item"><div class="c-icon">📍</div><div><p class="c-lbl">Location</p><p class="c-val">Siem Reap, Kingdom of Cambodia</p></div></div>
      <div class="map-container"><iframe src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d31109.508600865227!2d103.8417126978125!3d13.3671528307445!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x3110167e21c6a3bf%3A0x56e8eae5c7e22f92!2sSiem%20Reap%2C%20Cambodia!5e0!3m2!1sen!2sus!4v1690218497246!5m2!1sen!2sus" width="100%" height="250" style="border:0; display:block;" allowfullscreen="" loading="lazy"></iframe></div>
    </div>
    <div class="sr">
      <form class="form" id="bookingForm" onsubmit="submitForm(event)">
        <div class="form-row"><div class="fld"><label for="fn">First Name</label><input id="fn" name="first_name" type="text" placeholder="First name" required/></div><div class="fld"><label for="ln">Last Name</label><input id="ln" name="last_name" type="text" placeholder="Last name"/></div></div>
        <div class="fld"><label for="em">Email</label><input id="em" name="user_email" type="email" placeholder="your@email.com" required/></div>
        <div class="form-row"><div class="fld"><label for="tr">Interested Tour / Service</label><select id="tr" name="tour"><option value="">Select a service</option><option>Angkor Wat Sunrise ($18)</option><option>Ta Prohm Jungle ($18)</option><option>Tonle Sap Village ($18)</option><option>Angkor Thom Circuit ($18)</option><option>Countryside Cycling ($18)</option><option>Sunset Pre Rup ($18)</option><option>Khmer Cooking Class ($50)</option><option>Airport Pick-up / Drop-off ($30/car)</option><option>Custom / Multi-Day</option></select></div><div class="fld"><label for="dt">Preferred Date</label><input id="dt" name="date" type="date"/></div></div>
        <div class="fld"><label for="msg">Message</label><textarea id="msg" name="message" rows="4" placeholder="Group size, flight details, interests…"></textarea></div>
        <button class="form-btn" type="submit" id="submit-btn">Send Enquiry →</button>
      </form>
    </div>
  </div>
</section>

<footer>
  <div class="foot-top">
    <div class="foot-brand"><p class="foot-logo">Yasothaborak<em>Tours</em></p><p>Licensed tour operator in Siem Reap, Cambodia.</p></div>
    <div class="foot-col"><p class="foot-col-ttl">Services</p><ul><li><a href="#tours">Temple Tours</a></li><li><a href="#cooking">Cooking Class</a></li><li><a href="#airport">Airport Transfer</a></li></ul></div>
    <div class="foot-col"><p class="foot-col-ttl">Company</p><ul><li><a href="#values">About Us</a></li><li><a href="#guides">Our Guides</a></li><li><a href="#contact">Contact</a></li></ul></div>
    <div class="foot-col"><p class="foot-col-ttl">Contact</p><ul><li><a href="tel:+85516980097">(+855) 16 980097</a></li><li><a href="mailto:sedtharin@gmail.com">sedtharin@gmail.com</a></li></ul></div>
  </div>
  <div class="foot-bottom"><p>© 2026 YasothaborakTours · All rights reserved.</p></div>
</footer>

<div class="fab-container">
  <a href="https://wa.me/85516980097" class="fab fab-wa" target="_blank" title="Chat on WhatsApp"><svg width="24" height="24" viewBox="0 0 24 24" fill="white"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 00-5.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/></svg></a>
  <a href="http://m.me/YasothaborakTours" class="fab fab-msg" target="_blank" title="Chat on Messenger"><svg width="24" height="24" viewBox="0 0 24 24" fill="white"><path d="M.001 11.639C.001 4.949 5.241 0 12.001 0S24 4.95 24 11.639c0 6.689-5.24 11.639-12 11.639-1.21 0-2.38-.16-3.47-.46a.96.96 0 00-.64.05l-2.39 1.05a.96.96 0 01-1.35-.85l-.07-2.14a.97.97 0 00-.32-.68A11.39 11.389 0 01.002 11.64zm8.32-2.19l-3.52 5.6c-.35.53.32 1.139.82.75l3.79-2.87c.26-.2.6-.2.87 0l2.8 2.1c.84.63 2.04.4 2.6-.48l3.52-5.6c.35-.53-.32-1.13-.82-.75l-3.79 2.87c-.25.2-.6.2-.86 0l-2.8-2.1a1.8 1.8 0 00-2.61.48z"/></svg></a>
</div>

<div id="guide-modal" class="modal-overlay">
  <div class="modal-content">
    <button class="modal-close" onclick="closeGuideModal()">✕</button>
    <div id="modal-body" class="modal-body"></div>
  </div>
</div>

<div id="hotel-modal" class="modal-overlay">
  <div class="modal-content" style="max-width:700px">
    <button class="modal-close" onclick="closeHotelModal()">✕</button>
    <div id="hotel-modal-body" class="hotel-modal-body"></div>
  </div>
</div>

<script>
const navbar=document.getElementById('navbar');window.addEventListener('scroll',()=>{navbar.classList.toggle('scrolled',window.scrollY>60)},{passive:true});
const menuToggle=document.getElementById('menu-toggle');const mobileMenu=document.getElementById('mobile-menu');const mobileLinks=document.querySelectorAll('.mobile-link');
menuToggle.addEventListener('click',()=>{const isOpen=mobileMenu.classList.toggle('open');menuToggle.innerHTML=isOpen?'✕':'☰'});
mobileLinks.forEach(link=>{link.addEventListener('click',()=>{mobileMenu.classList.remove('open');menuToggle.innerHTML='☰'})});

const heroSlides=['https://mysiemreaptours.com/wp-content/uploads/2023/06/From-Temples-to-Rice-Fields-A-Photographic-Journey-Through-Siem-Reap.jpg','https://mysiemreaptours.com/wp-content/uploads/2023/11/Exclusive-Siem-Reap-Experiences.jpg','https://smarthistory.org/wp-content/uploads/2022/01/face-tower-bayon.jpg'];
let heroIdx=0;const heroPhoto=document.getElementById('hero-photo');const heroDots=document.querySelectorAll('.hero-dot');
function setHeroSlide(i){heroIdx=(i+heroSlides.length)%heroSlides.length;heroPhoto.style.backgroundImage=`url('${heroSlides[heroIdx]}')`;heroDots.forEach((d,j)=>d.classList.toggle('active',j===heroIdx))}
heroDots.forEach((d,i)=>d.addEventListener('click',()=>setHeroSlide(i)));setInterval(()=>setHeroSlide(heroIdx+1),4500);

function makeCarousel(trackId,dotsId,prevId,nextId){const track=document.getElementById(trackId);if(!track)return;const dots=document.querySelectorAll(`#${dotsId} .c-dot`);const cards=track.children;let cur=0,vis=3;function calcVis(){vis=window.innerWidth<768?1:window.innerWidth<1024?2:3}calcVis();window.addEventListener('resize',()=>{calcVis();slide(cur)});function slide(i){const max=cards.length-vis;cur=Math.max(0,Math.min(i,max));if(max<=0) return;const cardW=cards[0].offsetWidth+20;track.style.transform=`translateX(-${cur*cardW}px)`;const dotIdx=Math.min(Math.floor(cur/Math.max(1,vis-1)),dots.length-1);dots.forEach((d,j)=>d.classList.toggle('on',j===dotIdx))}document.getElementById(prevId).addEventListener('click',()=>slide(cur-1));document.getElementById(nextId).addEventListener('click',()=>slide(cur+1));dots.forEach((d,i)=>d.addEventListener('click',()=>slide(i*Math.max(1,vis-1))))}
makeCarousel('tour-track','tour-dots','tc-prev','tc-next');makeCarousel('val-track','val-dots','vc-prev','vc-next');

function toggleTourDesc(id, btn) {const element = document.getElementById(`t-more-${id}`);if(element.style.display==='block'){element.style.display='none';btn.textContent='See more →'}else{element.style.display='block';btn.textContent='Hide details ↑'}}
function bookTourSelection(tourName) {const selector = document.getElementById('tr');selector.value = tourName;document.getElementById('contact').scrollIntoView({behavior:'smooth'})}

const srEls=document.querySelectorAll('.sr');const io=new IntersectionObserver(entries=>{entries.forEach(e=>{if(e.isIntersecting){e.target.classList.add('in');io.unobserve(e.target)}})},{threshold:0.1});srEls.forEach(el=>io.observe(el));

const btn=document.getElementById('submit-btn');function submitForm(e){e.preventDefault();btn.textContent='Sending...';btn.disabled=true;emailjs.sendForm('service_8gs1s8i','template_0jfwd2q',e.target).then(()=>{btn.textContent='✓ Enquiry Sent!';btn.style.background='#2d6a4f';setTimeout(()=>{btn.textContent='Send Enquiry →';btn.style.background='';btn.disabled=false;e.target.reset()},4000)},(err)=>{btn.textContent='✗ Failed';btn.style.background='#d9534f';setTimeout(()=>{btn.textContent='Send Enquiry →';btn.style.background='';btn.disabled=false},4000)})}

const guidesData={yasothaborak:{name:'Yasothaborak Chum',role:'Founder & Head Guide',lang:'English · Français · ខ្មែរ',img:'https://www.areacambodia.com/wp-content/uploads/2023/09/English-Tour-Guide-Tour-Guides-in-Siem-Reap.jpeg',bio:'Born and raised in Siem Reap, Yasothaborak has over 15 years of experience guiding visitors. His deep passion for Khmer history brings the temples to life, ensuring every tour is an unforgettable journey.',album:['https://i.pinimg.com/736x/41/d0/4b/41d04bb1f1383f13e1ef944eb00c1a88.jpg','https://i.pinimg.com/736x/3f/68/8c/3f688c74056ce93e8374ba3977cc0e9c.jpg','https://cdn.getyourguide.com/img/tour/5fe2cdbb18807.jpeg/146.jpg'],phone:'85516980097'},sophea:{name:'Sophea Rath',role:'Temple Historian',lang:'English · Deutsch · ខ្មែរ',img:'https://authenticangkortours.com/wp-content/uploads/2026/06/Gallery-2.jpg',bio:'With a degree in Southeast Asian History, Sophea provides unparalleled depth to the narrative of the Angkor Empire. His academic insight transforms stone ruins into vivid stories.',album:['https://smarthistory.org/wp-content/uploads/2021/05/Prasat_Bayon_2014-scaled.jpg','https://i.pinimg.com/736x/41/d0/4b/41d04bb1f1383f13e1ef944eb00c1a88.jpg','https://www.world-tourism.org/wp-content/uploads/2025/11/siem-reap-countryside-sunset-ride.jpg'],phone:'85516980097'},dara:{name:'Dara Sok',role:'Countryside & Nature',lang:'English · 中文 · ខ្មែរ',img:'https://dynamic-media-cdn.tripadvisor.com/media/photo-o/25/28/d4/b6/angkor-wat.jpg?w=800&h=600&s=1',bio:'Dara specializes in eco-tourism and off-the-beaten-path adventures. His cycling tours reveal the hidden beauty of Siem Reap’s countryside and authentic local life.',album:['https://www.world-tourism.org/wp-content/uploads/2025/11/siem-reap-countryside-sunset-ride.jpg','https://www.siemreapshuttle.com/wp-content/uploads/2022/07/Kompong-Phluk-Floating-Villages-tour.jpg','https://livingnomads.com/wp-content/uploads/2018/09/03/Phnom-Bakheng-sunrise.jpg'],phone:'85516980097'},maly:{name:'Maly Pen',role:'Cultural & Culinary',lang:'English · Español · ខ្មែរ',img:'https://dynamic-media-cdn.tripadvisor.com/media/photo-o/23/ae/d1/af/caption.jpg?w=800&h=800&s=1',bio:'Maly connects travellers with the living culture of Cambodia. From local markets to traditional Apsara dance, she ensures an immersive and heartwarming experience.',album:['https://www.totraveltoo.com/wp-content/uploads/2020/04/11.jpg','https://www.siemreapshuttle.com/wp-content/uploads/2022/07/Kompong-Phluk-Floating-Villages-tour.jpg','https://i.pinimg.com/736x/3f/68/8c/3f688c74056ce93e8374ba3977cc0e9c.jpg'],phone:'85516980097'}};

function openGuideModal(id){const g=guidesData[id];if(!g)return;const modal=document.getElementById('guide-modal');const body=document.getElementById('modal-body');
body.innerHTML=`<div class="modal-profile"><img class="modal-profile-img" src="${g.img}" alt="${g.name}"/></div><div class="modal-info"><h2>${g.name}</h2><h3>${g.role}</h3><p style="margin-bottom:8px;font-size:13px;font-weight:600;color:var(--text-muted)">${g.lang}</p><p>${g.bio}</p><h4 style="margin-bottom:10px;font-size:14px;font-weight:700;">Photo Album</h4><div class="modal-album">${g.album.map(img=>`<img src="${img}" alt="Album"/>`).join('')}</div><a href="https://wa.me/${g.phone}" target="_blank" class="modal-contact-btn">💬 Chat on WhatsApp</a></div>`;
modal.classList.add('active');document.body.style.overflow='hidden'}
function closeGuideModal(){document.getElementById('guide-modal').classList.remove('active');document.body.style.overflow=''}
document.getElementById('guide-modal').addEventListener('click',function(e){if(e.target===this)closeGuideModal()});

const hotelsData={
  budget:{
    title:'Budget Friendly Stays (10 Recommended)',
    hotels:[
      {name:'Mad Monkey Hostel',img:'https://images.unsplash.com/photo-1555834881-31c8b4e29420?ixlib=rb-4.0.3&auto=format&fit=crop&w=400&q=80',desc:'Vibrant atmosphere, rooftop social zones, and top back-packer group connections.'},
      {name:'Onederz Siem Reap',img:'https://images.unsplash.com/photo-1620332372374-f118c558c74b?ixlib=rb-4.0.3&auto=format&fit=crop&w=400&q=80',desc:'Clean design with dynamic co-working spaces and dual structural swimming pools.'},
      {name:'Lub d Siem Reap',img:'https://images.unsplash.com/photo-1566073771259-6a8506099945?ixlib=rb-4.0.3&auto=format&fit=crop&w=400&q=80',desc:'Chic interior matching a premium arcade zone. Perfect structural build for social travelers.'},
      {name:'The Siem Reap Chilled Backpacker',img:'https://images.unsplash.com/photo-1520250497591-112f2f40a3f4?ixlib=rb-4.0.3&auto=format&fit=crop&w=400&q=80',desc:'Affordable private units coupled with active 24/7 dining support services.'},
      {name:'Bunk 182 Hotel',img:'https://images.unsplash.com/photo-1549294413-26f195afcbce?ixlib=rb-4.0.3&auto=format&fit=crop&w=400&q=80',desc:'Minimalist pod constructs designed specifically for smart, independent solo travelers.'},
      {name:'White Rabbit Guesthouse',img:'https://images.unsplash.com/photo-1571896349842-33c89424de2d?ixlib=rb-4.0.3&auto=format&fit=crop&w=400&q=80',desc:'Themed alternative layouts offering customized town tours and shared group lounges.'},
      {name:'Pool Party Hostel',img:'https://images.unsplash.com/photo-1584132967334-10e028bd69f7?ixlib=rb-4.0.3&auto=format&fit=crop&w=400&q=80',desc:'Tropical garden setups alongside nightly cocktail dynamic sessions and large pool areas.'},
      {name:'Funky Flashback Hotel',img:'https://images.unsplash.com/photo-1618773928121-c32242e63f39?ixlib=rb-4.0.3&auto=format&fit=crop&w=400&q=80',desc:'High energy social infrastructure presenting extended local performance stages.'},
      {name:'Siem Reap Pub Hostel',img:'https://images.unsplash.com/photo-1598928506311-c55ded91a20c?ixlib=rb-4.0.3&auto=format&fit=crop&w=400&q=80',desc:'Located directly adjacent to urban food hubs. Excellent basic rooms and amenities.'},
      {name:'Velkommen Guesthouse',img:'https://images.unsplash.com/photo-1606046604972-77cc76aee944?ixlib=rb-4.0.3&auto=format&fit=crop&w=400&q=80',desc:'Quiet budget refuge sitting gracefully alongside river pathways.'}
    ]
  },
  mid:{
    title:'Boutique & Mid-Range Comfort (10 Recommended)',
    hotels:[
      {name:'Viroth\'s Hotel',img:'https://images.unsplash.com/photo-1596178065887-1198b6148b2b?ixlib=rb-4.0.3&auto=format&fit=crop&w=400&q=80',desc:'Highly praised 1950s modernist design layout mixed with elegant green gardens.'},
      {name:'Templation Hotel',img:'https://images.unsplash.com/photo-1507525428034-b723cf961d3e?ixlib=rb-4.0.3&auto=format&fit=crop&w=400&q=80',desc:'Eco-chic private villa constructs sitting on paths directly adjacent to Angkor.'},
      {name:'Jaya House River Park',img:'https://images.unsplash.com/photo-1540555700478-4be289fbecef?ixlib=rb-4.0.3&auto=format&fit=crop&w=400&q=80',desc:'Plastic-free property championing extreme personalization and peaceful water scenery.'},
      {name:'Shinta Mani Angkor',img:'https://images.unsplash.com/photo-1437719417032-8595fd9e9dc6?ixlib=rb-4.0.3&auto=format&fit=crop&w=400&q=80',desc:'Bensley-designed luxury pathways presenting a gorgeous central courtyard space.'},
      {name:'Treeline Urban Resort',img:'https://images.unsplash.com/photo-1476514525535-07fb3b4ae5f1?ixlib=rb-4.0.3&auto=format&fit=crop&w=400&q=80',desc:'Art-centric layout highlighting open-air spatial designs over riverbanks.'},
      {name:'Golden Temple Boutique',img:'https://images.unsplash.com/photo-1506929562872-bb421503ef21?ixlib=rb-4.0.3&auto=format&fit=crop&w=400&q=80',desc:'Classical Khmer masonry themes fused seamlessly with contemporary comfort assets.'},
      {name:'Metta Residence & Spa',img:'https://images.unsplash.com/photo-1519046904884-53103b34b206?ixlib=rb-4.0.3&auto=format&fit=crop&w=400&q=80',desc:'Serene suburban compound featuring premium integrated health treatment choices.'},
      {name:'Angkor Village Hotel',img:'https://images.unsplash.com/photo-1520250497591-112f2f40a3f4?ixlib=rb-4.0.3&auto=format&fit=crop&w=400&q=80',desc:'Traditional wooden architectures tracing naturally styled lotus pond environments.'},
      {name:'Baby Elephant Boutique Hotel',img:'https://images.unsplash.com/photo-1571003123894-1f0594d2b5d9?ixlib=rb-4.0.3&auto=format&fit=crop&w=400&q=80',desc:'Peaceful wellness retreat presenting delicious organic dining options.'},
      {name:'Rambutan Resort',img:'https://images.unsplash.com/photo-1561501900-3701fa6a0864?ixlib=rb-4.0.3&auto=format&fit=crop&w=400&q=80',desc:'Private splash villas offering safe, community-oriented social environments.'}
    ]
  },
  luxury:{
    title:'5-Star Luxury Retreats (10 Recommended)',
    hotels:[
      {name:'Belmond La Résidence d\'Angkor',img:'https://images.unsplash.com/photo-1542314831-068cd1dbfeeb?ixlib=rb-4.0.3&auto=format&fit=crop&w=400&q=80',desc:'Timeless colonial legacy setups utilizing premium local timber construction.'},
      {name:'Raffles Grand Hotel d\'Angkor',img:'https://images.unsplash.com/photo-1578683010236-d716f9a3f461?ixlib=rb-4.0.3&auto=format&fit=crop&w=400&q=80',desc:'Historic European architectural grandeur featuring the city’s largest historic pool area.'},
      {name:'Park Hyatt Siem Reap',img:'https://images.unsplash.com/photo-1582719508461-905c673771fd?ixlib=rb-4.0.3&auto=format&fit=crop&w=400&q=80',desc:'Ultra-luxury central oasis property displaying award-winning visual fine art.'},
      {name:'Amansara',img:'https://images.unsplash.com/photo-1544161515-4ab6ce6db874?ixlib=rb-4.0.3&auto=format&fit=crop&w=400&q=80',desc:'Former royal guest lodge offering curated ultra-exclusive, private experiences.'},
      {name:'Zannier Hotels Phum Baitang',img:'https://images.unsplash.com/photo-1583037189850-1921ae7c6c22?ixlib=rb-4.0.3&auto=format&fit=crop&w=400&q=80',desc:'Luxury high-end stilted villas surrounded by real emerald green rice paddies.'},
      {name:'Sofitel Angkor Phokeethra Resort',img:'https://images.unsplash.com/photo-1521783593447-5702b9bfd2a4?ixlib=rb-4.0.3&auto=format&fit=crop&w=400&q=80',desc:'World-class master golf courses pairing effortlessly with French lifestyle elegance.'},
      {name:'Anantara Angkor Resort',img:'https://images.unsplash.com/photo-1564507592333-c60657eea523?ixlib=rb-4.0.3&auto=format&fit=crop&w=400&q=80',desc:'An all-suite sanctuary presenting premium personal butler assignments.'},
      {name:'The FCC Angkor by Avani',img:'https://images.unsplash.com/photo-1445019980597-93fa8acb246c?ixlib=rb-4.0.3&auto=format&fit=crop&w=400&q=80',desc:'Renowned historic foreign correspondence clubhouse layout overlooking dense jungle trails.'},
      {name:'Sokkhak Boutique Resort',img:'https://images.unsplash.com/photo-1512917774080-9991f1c4c750?ixlib=rb-4.0.3&auto=format&fit=crop&w=400&q=80',desc:'Ultra-private exclusive luxury quarters balancing classical art with high walls.'},
      {name:'Angkor Palace Resort & Spa',img:'https://images.unsplash.com/photo-1502672260266-1c1ef2d93688?ixlib=rb-4.0.3&auto=format&fit=crop&w=400&q=80',desc:'Expansive palace compound designed symmetrically around traditional imperial lines.'}
    ]
  }
};

function openHotelModal(cat){const data=hotelsData[cat];if(!data)return;const modal=document.getElementById('hotel-modal');const body=document.getElementById('hotel-modal-body');let html=`<h2>${data.title}</h2><div class="hotel-modal-grid">`;data.hotels.forEach(h=>{html+=`<div class="hotel-modal-item"><img src="${h.img}" alt="${h.name}"/><div class="hotel-modal-info"><h3>${h.name}</h3><p>${h.desc}</p><a href="https://www.booking.com" target="_blank" class="hotel-link">View on Booking.com →</a></div></div>`});html+='</div>';body.innerHTML=html;modal.classList.add('active');document.body.style.overflow='hidden'}
function closeHotelModal(){document.getElementById('hotel-modal').classList.remove('active');document.body.style.overflow=''}
document.getElementById('hotel-modal').addEventListener('click',function(e){if(e.target===this)closeHotelModal()});
</script>
</body>
</html>
