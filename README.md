<!DOCTYPE html>

<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Diario Escolar - Escuela Gobernador Galíndez</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}

body{
    font-family: Arial, sans-serif;
    background:#f5f7fa;
    color:#333;
}

header{
    background:linear-gradient(135deg,#003366,#0055aa);
    color:white;
    text-align:center;
    padding:50px 20px;
}

header h1{
    font-size:3rem;
}

header p{
    margin-top:10px;
    font-size:1.2rem;
}

nav{
    background:#00264d;
    padding:15px;
    text-align:center;
}

nav a{
    color:white;
    text-decoration:none;
    margin:0 15px;
    font-weight:bold;
}

.hero{
    background:white;
    text-align:center;
    padding:40px 20px;
}

.hero img{
    max-width:100%;
    border-radius:10px;
}

.container{
    width:90%;
    max-width:1100px;
    margin:auto;
}

.section-title{
    margin:40px 0 20px;
    color:#003366;
}

.card{
    background:white;
    padding:25px;
    border-radius:12px;
    margin-bottom:20px;
    box-shadow:0 2px 8px rgba(0,0,0,0.1);
}

.card img{
    width:100%;
    border-radius:10px;
    margin-bottom:15px;
}

.fecha{
    color:gray;
    margin:10px 0;
}

.eventos{
    background:white;
    padding:20px;
    border-radius:12px;
}

.eventos ul{
    padding-left:20px;
}

.galeria{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:15px;
}

.galeria div{
    background:white;
    padding:30px;
    border-radius:10px;
    text-align:center;
}

footer{
    background:#003366;
    color:white;
    text-align:center;
    padding:25px;
    margin-top:40px;
}
</style>

</head>

<body>

<header>
<h1>Escuela Gobernador Galíndez</h1>
<p>Provincia de Catamarca</p>
<p>Diario Escolar - Centro de Estudiantes</p>
</header>

<nav>
<a href="#noticias">Noticias</a>
<a href="#eventos">Eventos</a>
<a href="#galeria">Galería</a>
<a href="#centro">Centro de Estudiantes</a>
</nav>

<section class="hero">
<h2>Bienvenidos al Diario Escolar</h2>
<p>Información, actividades y novedades de nuestra comunidad educativa.</p>

<br>

<!-- Reemplazar por foto real -->

<img src="imagen/portada.webp" alt="Foto de la escuela">
</section>

<div class="container">

<h2 class="section-title" id="noticias">Últimas Noticias</h2>

<div class="card">
<img src="imagen/fogon.jpg" alt="fogon">

<h3>fogon de san juan </h3>

<p class="fecha">26 de junio de 2026</p>

<p>
Invitamos a todos los estudiantes a participar
en el fogon de san juan que se realizara en el establecimiento escolar.
</p>
</div>

<div class="card">
<img src="imagen/galindeana.webp" alt="Semana Galindeana">

<h3>Semana galindeana</h3>

<p class="fecha">17 al 21 de agosto de 2026</p>

<p>
se compartira mucha diversion para todos los chicos de los tres turnos.
</p>
</div>

<h2 class="section-title" id="eventos">Próximos Eventos</h2>

<div class="eventos">
<ul>
<li>17 de agosto - semana galindeana</li>
<li>26 de junio- fogon</li>

</ul>
</div>

<h2 class="section-title" id="galeria">Galería</h2>

<div class="galeria">
<div>Foto 1</div>
<div>Foto 2</div>
<div>Foto 3</div>
<div>Foto 4</div>
</div>

<h2 class="section-title" id="centro">Centro de Estudiantes</h2>

<div class="card">
<p>
El Centro de Estudiantes de la Escuela Gobernador Galíndez
trabaja para representar a los alumnos y promover actividades
educativas, deportivas, culturales y solidarias.
</p>
</div>

</div>

<footer>
Escuela Gobernador Galíndez - Provincia de Catamarca<br>
Diario Escolar Oficial
</footer>

</body>
</html>
