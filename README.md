<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>FITRI SAYIDAH | Fashion Fitsay</title>

<!-- Google Fonts -->
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700;900&family=Montserrat:wght@400;500;600&display=swap" rel="stylesheet">

<style>
:root{
    --primary:#1a1a1a;
    --secondary:#cfa86a;
    --accent:#f6e8c3;
    --light:#faf7f2;
    --text:#333;
}

/* RESET */
*{margin:0;padding:0;box-sizing:border-box;font-family:'Montserrat', sans-serif;}
body{background:var(--light);color:var(--text);line-height:1.8;scroll-behavior:smooth;}

/* HEADER */
header{
    background:rgba(26,26,26,0.95);
    position:sticky; top:0; z-index:100;
    box-shadow:0 6px 20px rgba(0,0,0,.15);
}
nav{
    max-width:1200px; margin:auto;
    padding:18px 25px;
    display:flex; justify-content:space-between; align-items:center;
}
.brand{display:flex;align-items:center;gap:12px;}
.logo-fs{
    width:55px;height:55px;
    border-radius:50%;
    background:var(--secondary);
    color:var(--primary);
    display:flex;align-items:center;justify-content:center;
    font-weight:900;font-size:1.4rem;
    box-shadow:0 6px 15px rgba(0,0,0,.25);
    transition:0.3s;
}
.logo-fs:hover{transform:rotate(10deg);}
.brand-name{
    color:#fff; font-size:1.5rem; font-weight:900;
    letter-spacing:1.2px; font-family:'Playfair Display', serif;
}
nav ul{list-style:none;display:flex;}
nav ul li{margin-left:35px;}
nav ul li a{
    color:#fff; text-decoration:none; font-weight:500; font-size:1rem;
    position:relative; padding:5px 0; transition:0.3s;
}
nav ul li a::after{
    content:""; position:absolute; bottom:0; left:0; width:0; height:2px;
    background:var(--secondary); transition:0.3s;
}
nav ul li a:hover::after{width:100%;}
nav ul li a:hover{color:var(--accent);}

/* HERO */
.hero{
    height:95vh;
    background:linear-gradient(to bottom, rgba(26,26,26,0.25), rgba(26,26,26,0.45)),
    url('https://images.pexels.com/photos/1036623/pexels-photo-1036623.jpeg');
    background-size:cover;
    background-position:center;
    display:flex; align-items:center; justify-content:center; text-align:center;
    color:#fff; padding:20px; position:relative; overflow:hidden;
}
.hero div{animation:fadeInUp 1.2s ease;}
.hero h1{
    font-size:4rem; font-weight:900; letter-spacing:2px; margin-bottom:20px;
    line-height:1.2; font-family:'Playfair Display', serif;
    text-shadow:0 6px 20px rgba(0,0,0,0.5);
}
.hero p{
    font-size:1.3rem; margin-bottom:35px; opacity:0.95; letter-spacing:0.5px;
}
.hero a{
    padding:16px 50px; background:linear-gradient(135deg, #cfa86a, #f6e8c3);
    color:var(--primary); text-decoration:none; font-weight:700; border-radius:35px;
    transition:all 0.4s ease; box-shadow:0 10px 30px rgba(0,0,0,0.3); font-size:1.05rem;
}
.hero a:hover{
    transform:translateY(-4px) scale(1.05);
    box-shadow:0 14px 40px rgba(0,0,0,0.4);
}

/* ANIMASI HERO */
@keyframes fadeInUp{
    0%{opacity:0; transform:translateY(30px);}
    100%{opacity:1; transform:translateY(0);}
}

/* SECTIONS */
section{max-width:1200px;margin:auto;padding:100px 20px;}
section:nth-of-type(even){background:#fdf8f2;} /* Alternating bg for esthetics */
.section-title{text-align:center;margin-bottom:60px;}
.section-title h2{
    font-size:2.8rem; color:var(--primary); display:inline-block;
    font-weight:700; font-style:italic; font-family:'Playfair Display', serif;
    position:relative;
}
.section-title h2::after{
    content:''; width:90px; height:4px; background:var(--secondary);
    display:block; margin:12px auto 0; border-radius:2px;
}

/* GRID CARDS */
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(300px,1fr));gap:40px;}
.card{
    position:relative; border-radius:20px; overflow:hidden;
    box-shadow:0 15px 40px rgba(0,0,0,.08); transition:0.5s;
    cursor:pointer; display:flex; flex-direction:column; justify-content:flex-end;
    background:#fff;
}
.card:hover{transform: translateY(-10px) scale(1.05); box-shadow:0 35px 90px rgba(0,0,0,.28);}
.card-overlay{
    position:absolute; top:0; left:0; width:100%; height:100%;
    background:linear-gradient(to bottom, rgba(26,26,26,0.1), rgba(26,26,26,0.4));
    transition:0.5s; z-index:1;
}
.card:hover .card-overlay{background:linear-gradient(to bottom, rgba(26,26,26,0.3), rgba(26,26,26,0.6));}
.card-content{
    position:relative; z-index:2; background:rgba(255,255,255,0.95);
    padding:28px; border-radius:15px; margin:20px; transition:0.3s;
    text-align:center;
}
.card-content h3{
    font-size:1.8rem; font-weight:700; font-style:italic; color:var(--primary); margin-bottom:12px;
}
.card-content p{font-size:1.05rem; color:#333; line-height:1.7;}

/* CONTACT */
.contact{background:var(--light);}
form{max-width:600px;margin:auto; padding:20px; background:#fff; border-radius:20px; box-shadow:0 15px 40px rgba(0,0,0,.08);}
form input, form textarea{
    width:100%; padding:18px; margin-bottom:18px; border-radius:15px; border:1px solid #ddd;
    font-size:1.05rem; font-family:'Montserrat', sans-serif; transition:0.3s;
}
form input:focus, form textarea:focus{border-color:var(--secondary); outline:none; box-shadow:0 2px 15px rgba(0,0,0,.1);}
form button{
    width:100%; padding:18px; border:none; border-radius:35px; background:linear-gradient(135deg, #cfa86a, #f6e8c3);
    color:var(--primary); font-weight:700; cursor:pointer; transition:0.4s; font-size:1.1rem;
    box-shadow:0 6px 25px rgba(0,0,0,.25);
}
form button:hover{transform:translateY(-2px) scale(1.05); box-shadow:0 8px 30px rgba(0,0,0,.3);}

/* FOOTER */
footer{background:var(--primary); color:#ccc; text-align:center; padding:40px; font-size:1rem; letter-spacing:0.5px;}

/* RESPONSIVE */
@media(max-width:768px){
    .hero h1{font-size:2.6rem;} 
    .hero p{font-size:1.15rem;}
    .card-content{margin:15px;}
}
</style>
</head>
<body>

<header>
<nav>
<div class="brand">
    <div class="logo-fs">FS</div>
    <div class="brand-name">FITRI SAYIDAH</div>
</div>
<ul>
    <li><a href="#about">Tentang</a></li>
    <li><a href="#services">Koleksi</a></li>
    <li><a href="#portfolio">Galeri</a></li>
    <li><a href="#contact">Kontak</a></li>
</ul>
</nav>
</header>

<div class="hero">
<div>
<h1>FITSAY FASHION ELEGANT & MODERN</h1>
<p>Tampil anggun, nyaman, dan percaya diri bersama FITSAY</p>
<a href="#services">Lihat Koleksi</a>
</div>
</div>

<section id="about">
<div class="section-title"><h2>Tentang FITSAY</h2></div>
<p style="text-align:center; max-width:800px; margin:auto; font-size:1.15rem; font-style:italic; line-height:1.9;">
FITSAY adalah brand fashion lokal yang didirikan oleh Fitri Sayidah, menghadirkan desain fashion elegan, modern, dan berkualitas tinggi. Setiap produk dirancang untuk kenyamanan sekaligus mempercantik penampilan perempuan muslimah di berbagai kesempatan, menjadikan setiap momen lebih anggun dan percaya diri.
</p>
</section>

<section id="services">
<div class="section-title"><h2>Koleksi Kami</h2></div>
<div class="grid">
<div class="card" style="background-image:url('https://images.pexels.com/photos/1002644/pexels-photo-1002644.jpeg'); background-size:cover; background-position:center;">
<div class="card-overlay"></div>
<div class="card-content">
<h3>Hijab Daily</h3>
<p>Nyaman dan stylish untuk aktivitas sehari-hari bersama fashion FITSAY.</p>
</div>
</div>

<div class="card" style="background-image:url('https://images.pexels.com/photos/2905965/pexels-photo-2905965.jpeg'); background-size:cover; background-position:center;">
<div class="card-overlay"></div>
<div class="card-content">
<h3>Hijab Premium</h3>
<p>Bahan eksklusif dan desain elegan untuk penampilan premium.</p>
</div>
</div>

<div class="card" style="background-image:url('https://images.pexels.com/photos/3769742/pexels-photo-3769742.jpeg'); background-size:cover; background-position:center;">
<div class="card-overlay"></div>
<div class="card-content">
<h3>Hijab Formal</h3>
<p>Cocok untuk acara resmi dan momen spesial, tampil anggun dan percaya diri.</p>
</div>
</div>
</div>
</section>

<section id="portfolio">
<div class="section-title"><h2>Galeri</h2></div>
<div class="grid">
<div class="card" style="background-image:url('https://images.pexels.com/photos/994523/pexels-photo-994523.jpeg'); background-size:cover; background-position:center;">
<div class="card-overlay"></div>
<div class="card-content">Koleksi Signature</div>
</div>
<div class="card" style="background-image:url('https://images.pexels.com/photos/2983464/pexels-photo-2983464.jpeg'); background-size:cover; background-position:center;">
<div class="card-overlay"></div>
<div class="card-content">Koleksi Special Edition</div>
</div>
<div class="card" style="background-image:url('https://images.pexels.com/photos/2529148/pexels-photo-2529148.jpeg'); background-size:cover; background-position:center;">
<div class="card-overlay"></div>
<div class="card-content">Koleksi Terbaru</div>
</div>
</div>
</section>

<section class="contact" id="contact">
  <div class="section-title"><h2>Hubungi Kami</h2></div>

  <form id="contactForm">
    <input type="text" id="name" placeholder="Nama Lengkap" required>
    <input type="email" id="email" placeholder="Email" required>
    <input type="text" id="phone" placeholder="Nomor HP" required>
    <textarea id="message" rows="5" placeholder="Pesan" required></textarea>
    <button type="submit">Kirim Pesan</button>
  </form>

  <p style="text-align:center; margin-top:15px;">
    <a href="https://wa.me/qr/J6GIGWQFZRQAE1" target="_blank" style="color:var(--secondary); font-weight:700; font-style:italic;">
      Atau hubungi langsung lewat WhatsApp
    </a>
  </p>
</section>

<script>
const emailTo = "fitrisayidah1@gmail.com";

document.getElementById("contactForm").addEventListener("submit", function(e){
    e.preventDefault();
    const name = document.getElementById("name").value.trim();
    const email = document.getElementById("email").value.trim();
    const phone = document.getElementById("phone").value.trim();
    const message = document.getElementById("message").value.trim();
    const emailSubject = `Pesan dari ${name}`;
    const emailBody = `Nama: ${name}\nEmail: ${email}\nNo HP: ${phone}\nPesan:\n${message}`;
    window.location.href = `mailto:${emailTo}?subject=${encodeURIComponent(emailSubject)}&body=${encodeURIComponent(emailBody)}`;
    this.reset();
    alert("Pesan berhasil dikirim! Anda juga bisa menghubungi langsung lewat WhatsApp.");
});
</script>

<footer>
&copy; 2026 FITRI SAYIDAH | Fashion Fitsay. All rights reserved.
</footer>

</body>
</html>
