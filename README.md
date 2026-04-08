
<html>
<head>
<title>Responsive Page</title>

<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">

<style>

body {
    font-family: Verdana;
    margin: 0;
    background-color: #eef5ff;
}

header {
    background-color: #2c3e50;
    color: white;
    text-align: center;
    padding: 15px;
}

nav {
    text-align: center;
    background-color: #5d6d7e;
    padding: 10px;
}

nav a {
    color: white;
    margin: 10px;
    text-decoration: none;
}

.container {
    display: flex;
    padding: 10px;
}

.box {
    background-color: white;
    border: 1px solid #ccc;
    margin: 10px;
    padding: 15px;
    flex: 1;
    text-align: center;
    transition: 0.3s;
}

.box:hover {
    transform: scale(1.05);
}

.icon {
    font-size: 30px;
    margin-bottom: 10px;
    color: #2980b9;
}

footer {
    text-align: center;
    background-color: #2c3e50;
    color: white;
    padding: 10px;
}

@media (max-width: 600px) {
    .container {
        flex-direction: column;
    }
}

</style>
</head>

<body>

<header>
<h1>Gadget Store</h1>
</header>

<nav>
<a href="#">Home</a>
<a href="#">Products</a>
<a href="#">Contact</a>
</nav>

<div class="container">

<div class="box">
<i class="fas fa-laptop icon"></i>
<h3>Laptops</h3>
<p>Latest laptops available.</p>
</div>

<div class="box">
<i class="fas fa-mobile-alt icon"></i>
<h3>Mobiles</h3>
<p>Smartphones for daily use.</p>
</div>

<div class="box">
<i class="fas fa-plug icon"></i>
<h3>Electronic Gadgets</h3>
<p>Useful electronic items.</p>
</div>

</div>

<footer>
<p>2026 Gadget Store</p>
</footer>

</body>
</html>
