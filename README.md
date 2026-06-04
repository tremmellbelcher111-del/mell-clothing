<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MELL STREETWEAR</title>

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial, sans-serif;
}

body{
background:#0f0f0f;
color:white;
}

header{
display:flex;
justify-content:space-between;
align-items:center;
padding:20px 5%;
background:#111;
position:sticky;
top:0;
z-index:100;
}

.logo{
font-size:2rem;
font-weight:bold;
letter-spacing:2px;
}

.menu-btn{
font-size:2rem;
cursor:pointer;
}

.sidebar{
position:fixed;
top:0;
right:-300px;
width:300px;
height:100vh;
background:#1a1a1a;
padding:30px;
transition:.4s;
}

.sidebar.active{
right:0;
}

.sidebar a{
display:block;
color:white;
text-decoration:none;
margin:20px 0;
font-size:1.2rem;
}

.hero{
height:90vh;
display:flex;
justify-content:center;
align-items:center;
flex-direction:column;
text-align:center;
padding:20px;
}

.hero h1{
font-size:4rem;
margin-bottom:20px;
}

.hero p{
font-size:1.2rem;
max-width:700px;
}

.btn{
margin-top:20px;
padding:15px 40px;
background:white;
color:black;
text-decoration:none;
border-radius:50px;
font-weight:bold;
}

.products{
padding:80px 5%;
}

.products h2{
text-align:center;
margin-bottom:40px;
}

.grid{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
gap:25px;
}

.card{
background:#1c1c1c;
padding:20px;
border-radius:15px;
}

.card img{
width:100%;
border-radius:10px;
}

.card h3{
margin-top:15px;
}

.newsletter{
padding:80px 5%;
text-align:center;
}

.newsletter input{
padding:15px;
width:300px;
border:none;
border-radius:10px;
}

.newsletter button{
padding:15px 25px;
border:none;
background:white;
margin-left:10px;
border-radius:10px;
font-weight:bold;
cursor:pointer;
}

footer{
padding:40px;
text-align:center;
background:#111;
margin-top:50px;
}

</style>
</head>
<body>

<header>
<div class="logo">MELL</div>

<div class="menu-btn" onclick="toggleMenu()">
☰
</div>
</header>

<div class="sidebar" id="sidebar">
<a href="#">Home</a>
<a href="#">Shop</a>
<a href="#">Lookbook</a>
<a href="#">About</a>
<a href="#">Contact</a>
</div>

<section class="hero">
<h1>WEAR YOUR STORY</h1>
<p>
Premium streetwear built for creators, gamers,
dreamers, and trendsetters.
</p>

<a href="#" class="btn">SHOP NOW</a>
</section>

<section class="products">

<h2>Featured Collection</h2>

<div class="grid">

<div class="card">
<img src="https://via.placeholder.com/400x500">
<h3>Oversized Hoodie</h3>
<p>$59.99</p>
</div>

<div class="card">
<img src="https://via.placeholder.com/400x500">
<h3>Graphic Tee</h3>
<p>$29.99</p>
</div>

<div class="card">
<img src="https://via.placeholder.com/400x500">
<h3>Cargo Pants</h3>
<p>$49.99</p>
</div>

</div>

</section>

<section class="newsletter">

<h2>Join The Community</h2>

<p>
Get exclusive drops before anyone else.
</p>

<br>

<input type="email" placeholder="Enter Email">
<button>Subscribe</button>

</section>

<footer>
© 2026 MELL STREETWEAR
</footer>

<script>

function toggleMenu(){
document.getElementById("sidebar").classList.toggle("active");
}

</script>

</body>
</html>