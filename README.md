<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Gestão Sustentável da Água na Agricultura</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">

<style>

*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    scroll-behavior:smooth;
    font-family:'Poppins',sans-serif;
}

body{
    background:#f4fff7;
    color:#333;
}

header{
    background:linear-gradient(135deg,#008f5d,#00c97c);
    color:white;
    min-height:100vh;
    display:flex;
    align-items:center;
    justify-content:center;
    text-align:center;
    padding:20px;
}

.hero{
    max-width:900px;
    animation:fadeIn 2s;
}

.hero h1{
    font-size:3rem;
    margin-bottom:20px;
}

.hero p{
    font-size:1.2rem;
    margin-bottom:30px;
}

.btn{
    background:white;
    color:#008f5d;
    padding:15px 30px;
    border:none;
    border-radius:30px;
    text-decoration:none;
    font-weight:bold;
    transition:.4s;
}

.btn:hover{
    transform:scale(1.08);
    background:#dfffe8;
}

nav{
    position:fixed;
    top:0;
    width:100%;
    background:rgba(0,0,0,0.8);
    z-index:1000;
}

nav ul{
    display:flex;
    justify-content:center;
    list-style:none;
}

nav ul li{
    margin:15px;
}

nav ul li a{
    color:white;
    text-decoration:none;
    transition:.3s;
}

nav ul li a:hover{
    color:#00ff99;
}

section{
    padding:80px 10%;
}

.titulo{
    text-align:center;
    margin-bottom:50px;
}

.titulo h2{
    color:#008f5d;
    font-size:2.2rem;
}

.cards{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:25px;
}

.card{
    background:white;
    padding:25px;
    border-radius:20px;
    box-shadow:0 10px 25px rgba(0,0,0,.1);
    transition:.5s;
}

.card:hover{
    transform:translateY(-10px);
}

.card h3{
    color:#008f5d;
    margin-bottom:10px;
}

.galeria{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(300px,1fr));
    gap:20px;
}

.galeria img{
    width:100%;
    height:250px;
    object-fit:cover;
    border-radius:20px;
    transition:.5s;
}

.galeria img:hover{
    transform:scale(1.05);
}

.quiz{
    background:white;
    padding:30px;
    border-radius:20px;
    max-width:700px;
    margin:auto;
    box-shadow:0 10px 20px rgba(0,0,0,.1);
}

.quiz h3{
    margin-bottom:20px;
}

.quiz button{
    width:100%;
    margin-top:10px;
    padding:12px;
    border:none;
    background:#008f5d;
    color:white;
    border-radius:10px;
    cursor:pointer;
    transition:.3s;
}

.quiz button:hover{
    background:#00b873;
}

#resultado{
    margin-top:20px;
    font-weight:bold;
    font-size:1.1rem;
}

footer{
    background:#003b2c;
    color:white;
    text-align:center;
    padding:40px;
}

.reveal{
    opacity:0;
    transform:translateY(60px);
    transition:all 1s ease;
}

.reveal.active{
    opacity:1;
    transform:translateY(0);
}

@keyframes fadeIn{
    from{
        opacity:0;
        transform:translateY(50px);
    }
    to{
        opacity:1;
        transform:translateY(0);
    }
}

</style>
</head>
<body>

<nav>
<ul>
<li><a href="#sobre">Sobre</a></li>
<li><a href="#praticas">Práticas</a></li>
<li><a href="#galeria">Galeria</a></li>
<li><a href="#quiz">Quiz</a></li>
<li><a href="#creditos">Créditos</a></li>
</ul>
</nav>

<header>
<div class="hero">
<h1>Gestão Sustentável da Água na Agricultura</h1>
<p>
A água é um recurso essencial para a produção agrícola. Utilizar técnicas sustentáveis ajuda a preservar o meio ambiente, aumentar a produtividade e garantir recursos para as futuras gerações.
</p>

<a href="#sobre" class="btn">Explorar Projeto</a>
</div>
</header>

<section id="sobre" class="reveal">
<div class="titulo">
<h2>O que é?</h2>
</div>

<p style="text-align:center;font-size:1.1rem;max-width:1000px;margin:auto;">
A gestão sustentável da água na agricultura envolve o uso eficiente dos recursos hídricos para produzir alimentos sem comprometer a disponibilidade de água para o futuro. Isso inclui tecnologias modernas, monitoramento e práticas de conservação ambiental.
</p>
</section>

<section id="praticas" class="reveal">
<div class="titulo">
<h2>Principais Práticas Sustentáveis</h2>
</div>

<div class="cards">

<div class="card">
<h3>💧 Irrigação Inteligente</h3>
<p>
Utilização de sensores para fornecer água apenas quando necessário.
</p>
</div>

<div class="card">
<h3>🌱 Conservação do Solo</h3>
<p>
Reduz a erosão e melhora a retenção de água.
</p>
</div>

<div class="card">
<h3>☔ Captação da Chuva</h3>
<p>
Armazenamento da água da chuva para uso em períodos secos.
</p>
</div>

<div class="card">
<h3>📊 Monitoramento</h3>
<p>
Controle constante do consumo de água para evitar desperdícios.
</p>
</div>

</div>
</section>

<section id="galeria" class="reveal">

<div class="titulo">
<h2>Galeria</h2>
</div>

<div class="galeria">

<img src="https://images.unsplash.com/photo-1500937386664-56d1dfef3854?w=1200" alt="Agricultura">

<img src="https://images.unsplash.com/photo-1464226184884-fa280b87c399?w=1200" alt="Plantação">

<img src="https://images.unsplash.com/photo-1472396961693-142e6e269027?w=1200" alt="Natureza">

<img src="https://images.unsplash.com/photo-1501004318641-b39e6451bec6?w=1200" alt="Campo">

</div>

</section>

<section id="quiz" class="reveal">

<div class="titulo">
<h2>Quiz Interativo</h2>
</div>

<div class="quiz">

<h3>
Qual prática ajuda diretamente a reduzir o desperdício de água na agricultura?
</h3>

<button onclick="responder(true)">
Irrigação Inteligente
</button>

<button onclick="responder(false)">
Queimada do Solo
</button>

<button onclick="responder(false)">
Desmatamento
</button>

<div id="resultado"></div>

</div>

</section>

<footer id="creditos">

<h2>Projeto Escolar</h2>

<br>

<p><strong>Tema:</strong> Gestão Sustentável da Água na Agricultura</p>

<p><strong>Aluna:</strong> Nathasha Yasmin</p>

<p><strong>Escola:</strong> Escola Estadual Cívico-Militar Monteiro Lobato</p>

<p><strong>Professor:</strong> Antonio</p>

<br>

<p>Desenvolvido em HTML, CSS e JavaScript.</p>

</footer>

<script>

function responder(correto){

const resultado = document.getElementById("resultado");

if(correto){
resultado.innerHTML =
"✅ Parabéns! A irrigação inteligente ajuda a economizar água e aumentar a eficiência agrícola.";
resultado.style.color="green";
}
else{
resultado.innerHTML =
"❌ Resposta incorreta. A irrigação inteligente é a alternativa correta.";
resultado.style.color="red";
}

}

function reveal(){

let reveals = document.querySelectorAll('.reveal');

for(let i=0;i<reveals.length;i++){

let alturaJanela = window.innerHeight;
let topo = reveals[i].getBoundingClientRect().top;
let visivel = 100;

if(topo < alturaJanela - visivel){
reveals[i].classList.add('active');
}

}

}

window.addEventListener('scroll',reveal);
reveal();

</script>

</body>
</html>
