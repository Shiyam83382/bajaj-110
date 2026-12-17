
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Bajaj Bike Showroom</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
}

body {
    background: #101010;
    color: white;
}

header {
    background: #050505;
    padding: 20px 7%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    border-bottom: 2px solid #e60000;
}

.logo {
    font-size: 30px;
    font-weight: bold;
    color: #fff;
    letter-spacing: 3px;
}

.logo span {
    color: #e60000;
}

nav a {
    color: white;
    text-decoration: none;
    margin-left: 20px;
}

.hero {
    text-align: center;
    padding: 85px 20px;
    background: linear-gradient(120deg, #300000, #111, #350000);
}

.hero h1 {
    font-size: 45px;
    margin-bottom: 15px;
}

.hero span {
    color: #ff2525;
}

.hero p {
    color: #ddd;
    font-size: 17px;
}

.hero button {
    margin-top: 25px;
    padding: 14px 30px;
    background: #e60000;
    color: white;
    border: none;
    cursor: pointer;
    border-radius: 5px;
    font-size: 16px;
}

.heading {
    text-align: center;
    margin: 45px 0 30px;
}

.heading h2 {
    font-size: 32px;
}

.heading span {
    color: red;
}

.bike-container {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
    gap: 25px;
    padding: 20px 7% 60px;
}

.bike-card {
    background: #202020;
    border-radius: 12px;
    overflow: hidden;
    border: 1px solid #383838;
    transition: 0.3s;
}

.bike-card:hover {
    transform: translateY(-8px);
    border-color: red;
}

.bike-card img {
    width: 100%;
    height: 210px;
    object-fit: cover;
    background: #333;
}

.bike-info {
    padding: 20px;
}

.bike-info h3 {
    font-size: 22px;
    margin-bottom: 15px;
    color: #ff3030;
}

.bike-info p {
    margin: 10px 0;
    color: #ddd;
}

.price {
    font-size: 20px;
    color: #00ff9d;
    font-weight: bold;
    margin-top: 15px;
}

.buy-btn {
    width: 100%;
    padding: 13px;
    background: #e60000;
    color: white;
    border: none;
    margin-top: 18px;
    border-radius: 5px;
    cursor: pointer;
    font-size: 16px;
}

.buy-btn:hover {
    background: #ff3030;
}

footer {
    text-align: center;
    padding: 25px;
    background: #050505;
    color: #aaa;
}

/* Purchase popup */

.popup {
    display: none;
    position: fixed;
    inset: 0;
    background: rgba(0,0,0,0.9);
    justify-content: center;
    align-items: center;
    padding: 15px;
    z-index: 10;
}

.popup-content {
    background: #222;
    padding: 35px;
    text-align: center;
    border-radius: 12px;
    width: 100%;
    max-width: 420px;
    border: 2px solid red;
}

.popup-content h2 {
    color: #00ff9d;
    margin-bottom: 20px;
}

.popup-content p {
    margin: 12px;
}

.popup-content button {
    padding: 12px 30px;
    margin-top: 20px;
    background: #e60000;
    color: white;
    border: none;
    cursor: pointer;
    border-radius: 5px;
}

@media(max-width:600px) {
    header {
        flex-direction: column;
        gap: 15px;
    }

    .hero h1 {
        font-size: 30px;
    }
}
</style>
</head>

<body>

<header>
    <div class="logo">BAJAJ <span> AUTO</span></div>

    <nav>
        <a href="#home">Home</a>
        <a href="#bikes">Bikes</a>
        <a href="#contact">Contact</a>
    </nav>
</header>

<section class="hero" id="home">
    <h1>WELCOME TO <span>BAJAJ SHOWROOM</span></h1>
    <p>Discover Your Dream Indian Motorcycle</p>
    <button onclick="document.getElementById('bikes').scrollIntoView()">
        Explore Bikes
    </button>
</section>

<div class="heading" id="bikes">
    <h2>OUR <span>BIKE COLLECTION</span></h2>
    <p>Choose Your Favourite Bajaj Bike</p>
</div>

<div class="bike-container">

    <!-- PLATINA 110 -->
    <div class="bike-card">
        <img src="https://placehold.co/600x360/252525/ffffff?text=Bajaj+Platina+110"
             alt="Bajaj Platina 110">

        <div class="bike-info">
            <h3>Bajaj Platina 110</h3>
            <p>Engine: 115.45 CC</p>
            <p>Mileage: 70 KM/L (claimed/reference)</p>
            <p>Ex-Showroom: ₹75,819</p>
            <p class="price">On-Road: ₹88,000*</p>
            <button class="buy-btn"
                onclick="buyBike('Bajaj Platina 110','₹88,000')">
                BUY NOW
            </button>
        </div>
    </div>

    <!-- PULSAR 150 -->
    <div class="bike-card">
        <img src="https://placehold.co/600x360/252525/ffffff?text=Bajaj+Pulsar+150"
             alt="Bajaj Pulsar 150">

        <div class="bike-info">
            <h3>Bajaj Pulsar 150</h3>
            <p>Engine: 149.5 CC</p>
            <p>Mileage: 48 KM/L</p>
            <p>Ex-Showroom: ₹1,16,355</p>
            <p class="price">On-Road: ₹1,35,000*</p>
            <button class="buy-btn"
                onclick="buyBike('Bajaj Pulsar 150','₹1,35,000')">
                BUY NOW
            </button>
        </div>
    </div>

    <!-- NS 200 -->
    <div class="bike-card">
        <img src="https://placehold.co/600x360/252525/ffffff?text=Bajaj+Pulsar+NS200"
             alt="Bajaj Pulsar NS200">

        <div class="bike-info">
            <h3>Bajaj Pulsar NS200</h3>
            <p>Engine: 199.5 CC</p>
            <p>Mileage: 36 KM/L</p>
            <p>Ex-Showroom: ₹1,39,314</p>
            <p class="price">On-Road: ₹1,65,000*</p>
            <button class="buy-btn"
                onclick="buyBike('Bajaj Pulsar NS200','₹1,65,000')">
                BUY NOW
            </button>
        </div>
    </div>

    <!-- RS 200 -->
    <div class="bike-card">
        <img src="https://placehold.co/600x360/252525/ffffff?text=Bajaj+Pulsar+RS200"
             alt="Bajaj Pulsar RS200">

        <div class="bike-info">
            <h3>Bajaj Pulsar RS200</h3>
            <p>Engine: 199.5 CC</p>
            <p>Mileage: 35 KM/L</p>
            <p>Ex-Showroom: ₹1,83,006</p>
            <p class="price">On-Road: ₹2,15,000*</p>
            <button class="buy-btn"
                onclick="buyBike('Bajaj Pulsar RS200','₹2,15,000')">
                BUY NOW
            </button>
        </div>
    </div>

    <!-- PULSAR 220F -->
    <div class="bike-card">
        <img src="https://placehold.co/600x360/252525/ffffff?text=Bajaj+Pulsar+220F"
             alt="Bajaj Pulsar 220F">

        <div class="bike-info">
            <h3>Bajaj Pulsar 220F</h3>
            <p>Engine: 220 CC</p>
            <p>Mileage: 43 KM/L</p>
            <p>Ex-Showroom: ₹1,41,458</p>
            <p class="price">On-Road: ₹1,68,000*</p>
            <button class="buy-btn"
                onclick="buyBike('Bajaj Pulsar 220F','₹1,68,000')">
                BUY NOW
            </button>
        </div>
    </div>

</div>

<!-- SUCCESS POPUP -->

<div class="popup" id="successPopup">
    <div class="popup-content">
        <h2>✓ Buying Successful!</h2>

        <p>Congratulations!</p>

        <p id="selectedBike"></p>

        <p id="selectedPrice"></p>

        <p>Your bike selection was successful!</p>

        <button onclick="closePopup()">OK</button>
    </div>
</div>

<footer id="contact">
    <h3>BAJAJ AUTO</h3>
    <p>India's Favourite Motorcycle Collection</p>
    <p>© 2026 Bajaj Showroom Website</p>
    <p>*Prices are approximate demo estimates.</p>
</footer>

<script>

function buyBike(name, price) {

    document.getElementById("selectedBike").innerText =
        "Selected Bike: " + name;

    document.getElementById("selectedPrice").innerText =
        "On-Road Price: " + price;

    document.getElementById("successPopup").style.display = "flex";

}

function closePopup() {

    document.getElementById("successPopup").style.display = "none";

}

</script>

</body>
</html>
