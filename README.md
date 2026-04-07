<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Simran Foods & Chemical</title>

<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:sans-serif;}
body{background:#f5f5f5;color:#333}

/* NAV */
nav{
display:flex;justify-content:space-between;
padding:15px 20px;background:#fff;
position:sticky;top:0;
}
nav h2{color:#2e7d32}
nav ul{display:flex;gap:15px;list-style:none}

/* HERO */
.hero{
height:90vh;
background:url('https://picsum.photos/1200/800?blur=3');
background-size:cover;
display:flex;align-items:center;justify-content:center;
}
.hero-box{
background:rgba(255,255,255,0.9);
padding:40px;border-radius:15px;text-align:center;
}
.btn{
padding:10px 15px;border:none;border-radius:20px;
margin:5px;cursor:pointer;
}
.green{background:#2e7d32;color:#fff}
.light{background:#ddd}

/* SECTION */
section{padding:50px 20px;text-align:center}

/* CARDS */
.cards{display:flex;gap:20px;flex-wrap:wrap;justify-content:center}
.card{
background:#fff;padding:20px;border-radius:10px;width:250px;
box-shadow:0 5px 10px rgba(0,0,0,0.1)
}

/* PRODUCTS */
.products{display:flex;gap:20px;flex-wrap:wrap;justify-content:center}
.products img{
width:250px;height:180px;border-radius:10px;
object-fit:cover;
}

/* CONTACT FORM */
form{
max-width:400px;margin:auto;
display:flex;flex-direction:column;gap:10px;
}
input,textarea{
padding:10px;border:1px solid #ccc;border-radius:5px;
}
button.submit{
background:#2e7d32;color:#fff;padding:10px;border:none;
}

/* FOOTER */
footer{
background:#2e7d32;color:#fff;
text-align:center;padding:15px;
}

/* FLOAT BUTTON */
.float{
position:fixed;bottom:20px;right:20px;
background:#25d366;color:#fff;
padding:15px;border-radius:50%;cursor:pointer;
}

</style>
</head>

<body>

<!-- NAV -->
<nav>
<h2>Simran Foods</h2>
<ul>
<li>Home</li>
<li>Products</li>
<li>Contact</li>
</ul>
</nav>

<!-- HERO -->
<div class="hero">
<div class="hero-box">
<h1>Simran Foods & Chemical</h1>
<p>Purity in Food • Precision in Chemicals</p>

<button class="btn green" onclick="callNow()">Call</button>
<button class="btn light" onclick="openWhatsApp()">WhatsApp</button>
<button class="btn green" onclick="openLocation()">Location</button>
</div>
</div>

<!-- ABOUT -->
<section>
<h2>About Us</h2>
<p>We provide high-quality food products and industrial chemicals with guaranteed safety and performance.</p>
</section>

<!-- PRODUCTS -->
<section>
<h2>Our Products</h2>
<div class="products">
<img src="https://picsum.photos/300?1">
<img src="https://picsum.photos/300?2">
<img src="https://picsum.photos/300?3">
</div>
</section>

<!-- WHY US -->
<section>
<h2>Why Choose Us</h2>
<div class="cards">
<div class="card">High Quality Products</div>
<div class="card">Trusted Service</div>
<div class="card">Affordable Price</div>
</div>
</section>

<!-- CONTACT -->
<section>
<h2>Contact Us</h2>

<form onsubmit="sendForm(event)">
<input type="text" placeholder="Your Name" required>
<input type="tel" placeholder="Mobile Number" required>
<textarea placeholder="Your Message"></textarea>
<button class="submit">Send Enquiry</button>
</form>

<p>📞 7225012974</p>
<p>✉ simranfoodschemical@gmail.com</p>

</section>

<!-- FOOTER -->
<footer>
© 2026 Simran Foods & Chemical
</footer>

<!-- FLOAT -->
<div class="float" onclick="openWhatsApp()">💬</div>

<script>
// CALL
function callNow(){
window.location.href="tel:7225012974";
}

// WHATSAPP
function openWhatsApp(){
window.open("https://wa.me/917225012974","_blank");
}

// LOCATION
function openLocation(){
window.open("https://www.google.com/maps?q=Pune","_blank");
}

// FORM
function sendForm(e){
e.preventDefault();
alert("Enquiry sent! We will contact you soon.");
}
</script>

</body>
</html>
