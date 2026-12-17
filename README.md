
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>BAJAJ SPARE PARTS</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
}

body {
    background: #f2f2f2;
}

header {
    background: #111;
    color: white;
    padding: 20px;
    text-align: center;
}

header h1 {
    color: #ffcc00;
    font-size: 32px;
}

header p {
    margin-top: 8px;
}

nav {
    background: #d90000;
    padding: 15px;
    text-align: center;
}

nav a {
    color: white;
    text-decoration: none;
    margin: 12px;
    font-weight: bold;
}

.hero {
    background: linear-gradient(90deg, #111, #444);
    color: white;
    padding: 65px 20px;
    text-align: center;
}

.hero h2 {
    font-size: 38px;
    color: #ffcc00;
}

.hero p {
    margin: 15px;
    font-size: 18px;
}

.hero button {
    background: #e00000;
    color: white;
    border: none;
    padding: 14px 28px;
    border-radius: 5px;
    cursor: pointer;
    font-size: 16px;
}

.section-title {
    text-align: center;
    margin: 35px 0 20px;
    font-size: 28px;
}

.bikes, .products {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
    gap: 20px;
    padding: 20px;
}

.card {
    background: white;
    border-radius: 10px;
    overflow: hidden;
    text-align: center;
    box-shadow: 0 3px 10px #ccc;
    padding-bottom: 20px;
}

.card img {
    width: 100%;
    height: 190px;
    object-fit: cover;
}

.card h3 {
    margin: 15px;
}

.card p {
    color: #555;
    margin: 10px;
}

.price {
    color: #d90000;
    font-weight: bold;
    font-size: 20px;
}

.card button {
    background: #d90000;
    color: white;
    border: none;
    padding: 11px 20px;
    cursor: pointer;
    border-radius: 5px;
    margin-top: 10px;
}

.card button:hover {
    background: #990000;
}

.search-box {
    text-align: center;
    margin: 25px;
}

.search-box input {
    width: 80%;
    max-width: 450px;
    padding: 14px;
    border: 1px solid #aaa;
    border-radius: 5px;
    font-size: 16px;
}

.cart {
    background: #222;
    color: white;
    margin: 20px;
    padding: 20px;
    border-radius: 8px;
}

.cart button {
    background: #ffcc00;
    padding: 10px 20px;
    border: none;
    margin-top: 12px;
    cursor: pointer;
}

footer {
    background: #111;
    color: white;
    text-align: center;
    padding: 25px;
    margin-top: 30px;
}
</style>
</head>

<body>

<header>
    <h1>🏍 BAJAJ SPARE PARTS</h1>
    <p>Genuine Quality Bike Spare Parts</p>
</header>

<nav>
    <a href="#home">Home</a>
    <a href="#bikes">Our Bikes</a>
    <a href="#products">Spare Parts</a>
    <a href="#cart">My Cart</a>
</nav>

<section class="hero" id="home">
    <h2>WELCOME TO BAJAJ SPARES</h2>
    <p>All Bajaj Bike Spare Parts Available Here!</p>
    <button onclick="document.getElementById('products').scrollIntoView()">
        Shop Now
    </button>
</section>

<h2 class="section-title" id="bikes">OUR BAJAJ BIKES</h2>

<div class="bikes">

    <div class="card">
        <img src="https://images.unsplash.com/photo-1558981806-ec527fa84c39?w=600" alt="Pulsar NS200">
        <h3>Bajaj Pulsar NS200</h3>
        <p>All NS200 Spare Parts</p>
        <button onclick="showParts('NS200')">View Parts</button>
    </div>

    <div class="card">
        <img src="https://images.unsplash.com/photo-1558981403-c5f9899a28bc?w=600" alt="Bajaj Pulsar">
        <h3>Bajaj Pulsar</h3>
        <p>All Pulsar Spare Parts</p>
        <button onclick="showParts('Pulsar')">View Parts</button>
    </div>

    <div class="card">
        <img src="https://images.unsplash.com/photo-1568772585407-9361f9bf3a87?w=600" alt="Platina 110">
        <h3>Bajaj Platina 110</h3>
        <p>All Platina Spare Parts</p>
        <button onclick="showParts('Platina')">View Parts</button>
    </div>

</div>

<h2 class="section-title" id="products">BIKE SPARE PARTS</h2>

<div class="search-box">
    <input type="text" id="search"
    placeholder="Search Spare Parts..."
    onkeyup="searchProducts()">
</div>

<div class="products" id="productList">

    <div class="card" data-name="Engine Oil">
        <img src="https://images.unsplash.com/photo-1635773054018-9a8c2b5a2e6d?w=600" alt="Engine Oil">
        <h3>Engine Oil</h3>
        <p>All Bajaj Models</p>
        <p class="price">₹450</p>
        <button onclick="addCart('Engine Oil',450)">Add To Cart</button>
    </div>

    <div class="card" data-name="Brake Pad">
        <img src="https://images.unsplash.com/photo-1486262715619-67b85e0b08d3?w=600" alt="Brake Pad">
        <h3>Brake Pad</h3>
        <p>NS200 / Pulsar</p>
        <p class="price">₹350</p>
        <button onclick="addCart('Brake Pad',350)">Add To Cart</button>
    </div>

    <div class="card" data-name="Chain Sprocket">
        <img src="https://images.unsplash.com/photo-1558981806-ec527fa84c39?w=600" alt="Chain Sprocket">
        <h3>Chain Sprocket</h3>
        <p>Bike Chain Kit</p>
        <p class="price">₹950</p>
        <button onclick="addCart('Chain Sprocket',950)">Add To Cart</button>
    </div>

    <div class="card" data-name="Headlight">
        <img src="https://images.unsplash.com/photo-1558981403-c5f9899a28bc?w=600" alt="Headlight">
        <h3>Headlight</h3>
        <p>All Bajaj Models</p>
        <p class="price">₹750</p>
        <button onclick="addCart('Headlight',750)">Add To Cart</button>
    </div>

    <div class="card" data-name="Clutch Plate">
        <img src="https://images.unsplash.com/photo-1486262715619-67b85e0b08d3?w=600" alt="Clutch Plate">
        <h3>Clutch Plate</h3>
        <p>NS200 / Pulsar</p>
        <p class="price">₹650</p>
        <button onclick="addCart('Clutch Plate',650)">Add To Cart</button>
    </div>

    <div class="card" data-name="Side Mirror">
        <img src="https://images.unsplash.com/photo-1568772585407-9361f9bf3a87?w=600" alt="Side Mirror">
        <h3>Side Mirror</h3>
        <p>All Bajaj Models</p>
        <p class="price">₹250</p>
        <button onclick="addCart('Side Mirror',250)">Add To Cart</button>
    </div>

</div>

<div class="cart" id="cart">
    <h2>🛒 MY SHOPPING CART</h2>
    <div id="cartItems">Your cart is empty.</div>
    <h3 id="total">Total: ₹0</h3>
    <button onclick="checkout()">BUY NOW</button>
</div>

<footer>
    <h2>BAJAJ SPARE PARTS</h2>
    <p>Thank You For Shopping With Us!</p>
    <p>© 2026 BAJAJ SPARES</p>
    <p>Independent spare parts store. Not an official Bajaj website.</p>
</footer>

<script>

let cart = [];

function addCart(name, price) {
    cart.push({name, price});
    updateCart();
    alert(name + " Added To Cart!");
}

function updateCart() {
    let items = document.getElementById("cartItems");
    let total = 0;

    items.innerHTML = "";

    cart.forEach((item, index) => {
        total += item.price;

        items.innerHTML += `
        <p>${item.name} - ₹${item.price}
        <button onclick="removeItem(${index})">Remove</button>
        </p>`;
    });

    if(cart.length === 0) {
        items.innerHTML = "Your cart is empty.";
    }

    document.getElementById("total").innerText =
        "Total: ₹" + total;
}

function removeItem(index) {
    cart.splice(index, 1);
    updateCart();
}

function searchProducts() {
    let input = document.getElementById("search").value.toLowerCase();
    let cards = document.querySelectorAll("#productList .card");

    cards.forEach(card => {
        let name = card.dataset.name.toLowerCase();
        card.style.display = name.includes(input) ? "" : "none";
    });
}

function showParts(bike) {
    document.getElementById("search").value = "";
    searchProducts();
    document.getElementById("products").scrollIntoView();

    alert("Showing available spare parts for " + bike);
}

function checkout() {
    if(cart.length === 0) {
        alert("Please Add Products First!");
        return;
    }

    let message = "Hello, I want to order:\n\n";

    cart.forEach(item => {
        message += item.name + " - ₹" + item.price + "\n";
    });

    message += document.getElementById("total").innerText;

    alert(message + "\n\nConnect a payment or WhatsApp service to complete your order.");
}

</script>

</body>
</html>
