# Wiindproq
Aqui los niños y adolescentes podrán jugar juegos que desarrollen sus capacidades de maneras increíbles 
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Wiindprow</title>

<style>

body{
margin:0;
font-family:Arial,Helvetica,sans-serif;
background:linear-gradient(135deg,#4facfe,#00f2fe);
text-align:center;
}

header{
background:#ff9800;
color:white;
padding:20px;
font-size:35px;
font-weight:bold;
box-shadow:0 4px 10px rgba(0,0,0,.3);
}

h2{
color:white;
}

p{
color:white;
font-size:18px;
}

.container{
display:flex;
flex-wrap:wrap;
justify-content:center;
gap:20px;
padding:30px;
}

.card{
width:250px;
background:white;
border-radius:20px;
padding:20px;
cursor:pointer;
transition:.3s;
box-shadow:0 5px 15px rgba(0,0,0,.2);
}

.card:hover{
transform:scale(1.05);
}

.emoji{
font-size:70px;
}

button{
padding:15px 30px;
font-size:18px;
border:none;
border-radius:30px;
background:#4caf50;
color:white;
cursor:pointer;
}

#game{
display:none;
padding:20px;
}

.balloon{
font-size:80px;
cursor:pointer;
margin:20px;
}

.score{
font-size:25px;
color:white;
margin-top:20px;
}

footer{
margin-top:40px;
background:#333;
color:white;
padding:20px;
}

</style>

</head>

<body>

<header>

Wiindprow 🎮

</header>

<h2>¡Bienvenido!</h2>

<p>Juegos divertidos para aprender y entretenerse.</p>

<div class="container">

<div class="card" onclick="abrirJuego()">

<div class="emoji">🎈</div>

<h3>Revienta Globos</h3>

<p>¡Consigue la mayor puntuación!</p>

</div>

<div class="card">

<div class="emoji">🧩</div>

<h3>Rompecabezas</h3>

<p>Próximamente</p>

</div>

<div class="card">

<div class="emoji">🧠</div>

<h3>Memoria</h3>

<p>Próximamente</p>

</div>

</div>

<div id="game">

<h2>Revienta los globos</h2>

<div class="balloon" onclick="sumar()">🎈</div>

<div class="score">

Puntos:
<span id="puntos">0</span>

</div>

<br>

<button onclick="volver()">

Volver

</button>

</div>

<footer>

© 2026 Wiindprow

</footer>

<script>

let puntos=0;

function abrirJuego(){

document.querySelector(".container").style.display="none";

document.querySelector("h2").style.display="none";

document.querySelector("p").style.display="none";

document.getElementById("game").style.display="block";

}

function sumar(){

puntos++;

document.getElementById("puntos").innerHTML=puntos;

}

function volver(){

document.querySelector(".container").style.display="flex";

document.querySelector("h2").style.display="block";

document.querySelector("p").style.display="block";

document.getElementById("game").style.display="none";

}

</script>

</body>
</html>
