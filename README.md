# kami
krtf-solo-worker/
│
├── index.html
├── style.css
├── script.js
├── assets/
│   ├── logo.svg
│   ├── hero.svg
│   └── favicon.png
└── README.md
/* ===================================
   KRTF SOLO WORKER
   Premium Website
=================================== */

@import url('https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700;800&display=swap');

:root{

--primary:#6C63FF;
--secondary:#00D4FF;
--accent:#FF6B6B;

--background:#0F172A;
--card:#1E293B;
--card2:#243348;

--text:#ffffff;
--text2:#cbd5e1;

--shadow:0 20px 60px rgba(0,0,0,.35);

--radius:18px;

--transition:.35s ease;

}

body.light{

--background:#F5F7FB;
--card:#ffffff;
--card2:#EEF3FF;

--text:#111827;
--text2:#5b6475;

}

/* Reset */

*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:'Poppins',sans-serif;
scroll-behavior:smooth;
}

body{

background:var(--background);
color:var(--text);
transition:.4s;

overflow-x:hidden;

}

/* Animated Background */

body::before{

content:"";

position:fixed;

width:900px;
height:900px;

background:radial-gradient(circle,var(--primary),transparent 70%);

top:-350px;
left:-250px;

opacity:.25;

filter:blur(70px);

animation:moveOne 15s infinite alternate;

z-index:-2;

}

body::after{

content:"";

position:fixed;

width:800px;
height:800px;

background:radial-gradient(circle,var(--secondary),transparent 70%);

bottom:-350px;
right:-250px;

opacity:.2;

filter:blur(70px);

animation:moveTwo 18s infinite alternate;

z-index:-2;

}

@keyframes moveOne{

0%{

transform:translate(0,0);

}

100%{

transform:translate(120px,100px);

}

}

@keyframes moveTwo{

0%{

transform:translate(0,0);

}

100%{

transform:translate(-140px,-120px);

}

}

/* Scrollbar */

::-webkit-scrollbar{

width:9px;

}

::-webkit-scrollbar-track{

background:var(--background);

}

::-webkit-scrollbar-thumb{

background:linear-gradient(var(--primary),var(--secondary));

border-radius:30px;

}

/* Container */

.container{

width:90%;
max-width:1250px;
margin:auto;

}

/* Navbar */

header{

position:fixed;

top:0;
left:0;

width:100%;

z-index:999;

background:rgba(15,23,42,.65);

backdrop-filter:blur(18px);

border-bottom:1px solid rgba(255,255,255,.05);

}

nav{

display:flex;

justify-content:space-between;

align-items:center;

padding:20px 0;

}

.logo{

font-size:30px;

font-weight:700;

color:var(--text);

letter-spacing:1px;

}

.logo span{

color:var(--secondary);

}

nav ul{

display:flex;

gap:35px;

list-style:none;

}

nav a{

text-decoration:none;

color:var(--text2);

transition:.3s;

font-weight:500;

}

nav a:hover{

color:var(--secondary);

}

.menu-btn{

display:none;

cursor:pointer;

font-size:30px;

}

/* Theme Button */

.theme{

width:46px;

height:46px;

border-radius:50%;

background:var(--card);

display:flex;

justify-content:center;

align-items:center;

cursor:pointer;

box-shadow:var(--shadow);

transition:.3s;

}

.theme:hover{

transform:rotate(180deg);

}

/* Hero */

.hero{

min-height:100vh;

display:flex;

align-items:center;

padding-top:90px;

}

.hero-content{

display:grid;

grid-template-columns:1fr 1fr;

align-items:center;

gap:60px;

}

.hero-text h1{

font-size:68px;

line-height:1.1;

margin-bottom:25px;

}

.hero-text h1 span{

background:linear-gradient(90deg,var(--primary),var(--secondary));

-webkit-background-clip:text;

-webkit-text-fill-color:transparent;

}

.hero-text p{

font-size:18px;

color:var(--text2);

margin-bottom:35px;

line-height:1.8;

}

.buttons{

display:flex;

gap:20px;

flex-wrap:wrap;

}

.btn{

padding:16px 36px;

border-radius:50px;

text-decoration:none;

font-weight:600;

transition:.35s;

display:inline-block;

}

.btn-primary{

background:linear-gradient(45deg,var(--primary),var(--secondary));

color:white;

box-shadow:0 10px 40px rgba(0,212,255,.3);

}

.btn-primary:hover{

transform:translateY(-5px);

box-shadow:0 20px 45px rgba(0,212,255,.45);

}

.btn-outline{

border:2px solid var(--primary);

color:var(--text);

}

.btn-outline:hover{

background:var(--primary);

color:white;

}

/* Hero Card */

.hero-card{

background:rgba(255,255,255,.05);

border:1px solid rgba(255,255,255,.08);

backdrop-filter:blur(25px);

border-radius:25px;

padding:45px;

box-shadow:var(--shadow);

animation:float 4s ease-in-out infinite;

}

.hero-card h3{

font-size:28px;

margin-bottom:20px;

}

.hero-card ul{

list-style:none;

display:flex;

flex-direction:column;

gap:18px;

}

.hero-card li{

font-size:17px;

color:var(--text2);

}

.hero-card li::before{

content:"✔ ";

color:var(--secondary);

}

/* Glass */

.glass{

background:rgba(255,255,255,.05);

backdrop-filter:blur(18px);

border:1px solid rgba(255,255,255,.08);

border-radius:20px;

}

/* Floating */

@keyframes float{

0%{

transform:translateY(0);

}

50%{

transform:translateY(-15px);

}

100%{

transform:translateY(0);

}

}

/* Sections */

section{

padding:120px 0;

}

.section-title{

text-align:center;

font-size:48px;

margin-bottom:20px;

}

.section-title span{

color:var(--secondary);

}

.section-sub{

text-align:center;

color:var(--text2);

max-width:700px;

margin:auto auto 60px;

line-height:1.8;

}

/* Responsive */

@media(max-width:991px){

.hero-content{

grid-template-columns:1fr;

}

.hero-text{

text-align:center;

}

.buttons{

justify-content:center;

}

.hero-text h1{

font-size:48px;

}

nav ul{

display:none;

}

.menu-btn{

display:block;

}

}

@media(max-width:600px){

.hero-text h1{

font-size:38px;

}

.section-title{

font-size:34px;

}

.btn{

width:100%;

text-align:center;

}

}
