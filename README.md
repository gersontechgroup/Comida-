<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Negocio Premium</title>

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial, sans-serif;
}

body{
background:#f4f4f4;
color:#333;
}

/* HEADER */
header{
background:#111;
color:white;
padding:20px 50px;
display:flex;
justify-content:space-between;
align-items:center;
position:fixed;
width:100%;
top:0;
z-index:1000;
}

.logo{
font-size:22px;
font-weight:bold;
color:#00c853;
}

nav a{
color:white;
text-decoration:none;
margin-left:20px;
font-size:14px;
}

/* HERO */
.hero{
height:100vh;
background:linear-gradient(rgba(0,0,0,0.6),rgba(0,0,0,0.6)),
url("https://picsum.photos/1600/900?business");
background-size:cover;
background-position:center;
display:flex;
justify-content:center;
align-items:center;
flex-direction:column;
text-align:center;
color:white;
padding:20px;
}

.hero h1{
font-size:50px;
margin-bottom:20px;
}

.hero p{
font-size:18px;
margin-bottom:25px;
max-width:600px;
}

.btn{
padding:12px 30px;
background:#00c853;
color:white;
border:none;
border-radius:30px;
cursor:pointer;
font-size:16px;
}

/* SERVICES */
.section{
padding:80px 50px;
text-align:center;
}

.section h2{
margin-bottom:40px;
font-size:32px;
}

.grid{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
gap:30px;
}

.card{
background:white;
padding:30px;
border-radius:15px;
box-shadow:0 5px 15px rgba(0,0,0,0.1);
transition:0.3s;
}

.card:hover{
transform:translateY(-10px);
}

/* CONTACT */
.contact{
background:#111;
color:white;
padding:60px 20px;
text-align:center;
}

input, textarea{
width:100%;
max-width:500px;
padding:12px;
margin:10px 0;
border:none;
border-radius:10px;
}

footer{
background:#000;
color:#777;
text-align:center;
padding:20px;
font-size:14px;
}
</style>
</head>

<body>

<header>
<div class="logo">TuNegocio</div>
<nav>
<a href="#">Inicio</a>
<a href="#">Servicios</a>
<a href="#">Contacto</a>
</nav>
</header>

<section class="hero">
<h1>Impulsa Tu Negocio Hoy</h1>
<p>Ofrecemos servicios profesionales de alta calidad para ayudarte a crecer y destacar frente a tu competencia.</p>
<button class="btn">Contáctanos</button>
</section>

<section class="section">
<h2>Nuestros Servicios</h2>
<div class="grid">
<div class="card">
<h3>Servicio 1</h3>
<p>Descripción breve del servicio que ofrece el negocio.</p>
</div>
<div class="card">
<h3>Servicio 2</h3>
<p>Descripción breve del servicio que ofrece el negocio.</p>
</div>
<div class="card">
<h3>Servicio 3</h3>
<p>Descripción breve del servicio que ofrece el negocio.</p>
</div>
</div>
</section>

<section class="contact">
<h2>Contáctanos</h2>
<input type="text" placeholder="Nombre">
<input type="email" placeholder="Correo">
<textarea rows="4" placeholder="Mensaje"></textarea>
<br>
<button class="btn">Enviar Mensaje</button>
</section>

<footer>
© 2026 TuNegocio - Todos los derechos reservados
</footer>

</body>
</html>
