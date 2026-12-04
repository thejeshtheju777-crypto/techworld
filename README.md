
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>TechWorld - Technology Hub</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background: #f1f5f9;
    color: #172554;
}

header {
    background: #0f172a;
    color: white;
    padding: 25px;
    text-align: center;
}

nav {
    background: #1e293b;
    padding: 18px;
    text-align: center;
}

nav a {
    color: white;
    text-decoration: none;
    margin: 12px;
    font-weight: bold;
}

nav a:hover {
    color: #60a5fa;
}

.search {
    text-align: center;
    padding: 25px;
}

.search input {
    width: 80%;
    max-width: 500px;
    padding: 14px;
    border: 1px solid #ccc;
    border-radius: 25px;
    font-size: 16px;
}

.hero {
    background: linear-gradient(120deg,#1d4ed8,#06b6d4);
    color: white;
    text-align: center;
    padding: 80px 20px;
}

.hero h2 {
    font-size: 38px;
    margin-bottom: 15px;
}

.hero p {
    font-size: 18px;
}

.container {
    max-width: 1100px;
    margin: auto;
    padding: 40px 20px;
}

.cards {
    display: grid;
    grid-template-columns:
    repeat(auto-fit,minmax(230px,1fr));
    gap: 25px;
    margin-top: 25px;
}

.card {
    background: white;
    padding: 30px;
    border-radius: 15px;
    box-shadow: 0 4px 15px #0001;
    transition: 0.3s;
}

.card:hover {
    transform: translateY(-7px);
}

.card h3 {
    color: #2563eb;
    margin-bottom: 15px;
}

.card p {
    line-height: 1.6;
}

footer {
    background: #0f172a;
    color: white;
    text-align: center;
    padding: 25px;
}

@media(max-width:600px) {
    nav a {
        display: inline-block;
        margin: 8px;
    }

    .hero h2 {
        font-size: 28px;
    }
}
</style>
</head>

<body>

<header>
    <h1>🌐 TechWorld</h1>
    <p>Your Daily Technology Hub</p>
</header>

<nav>
    <a href="#home">Home</a>
    <a href="#news">News</a>
    <a href="#apps">PC Apps</a>
    <a href="#tips">Tips</a>
</nav>

<div class="search">
    <input type="text"
    id="searchBox"
    placeholder="Search technology articles..."
    onkeyup="searchCards()">
</div>

<section class="hero" id="home">
    <h2>Welcome to TechWorld!</h2>
    <p>Explore Technology. Discover Apps.
    Learn New Tricks.</p>
</section>

<section class="container" id="news">

    <h2>Explore Technology</h2>

    <div class="cards" id="cardContainer">

        <div class="card">
            <h3>💻 Technology News</h3>
            <p>Discover technology updates
            and digital innovations.</p>
        </div>

        <div class="card" id="apps">
            <h3>📱 Useful PC Apps</h3>
            <p>Discover useful Windows
            software and applications.</p>
        </div>

        <div class="card" id="tips">
            <h3>⚡ Tips & Tricks</h3>
            <p>Learn computer shortcuts
            and useful tricks.</p>
        </div>

        <div class="card">
            <h3>🤖 Artificial Intelligence</h3>
            <p>Explore AI tools and
            exciting new technology.</p>
        </div>

        <div class="card">
            <h3>🔒 Cyber Security</h3>
            <p>Learn how to protect
            your computer and data.</p>
        </div>

        <div class="card">
            <h3>🌐 Internet Tips</h3>
            <p>Discover useful websites
            and online tools.</p>
        </div>

    </div>
</section>

<footer>
    <p>© 2026 TechWorld | All Rights Reserved</p>
    <p>Made with ❤️ using HTML and CSS</p>
</footer>

<script>
function searchCards() {

    let input = document
        .getElementById("searchBox")
        .value.toLowerCase();

    let cards = document
        .getElementById("cardContainer")
        .getElementsByClassName("card");

    for (let i = 0; i < cards.length; i++) {

        let text = cards[i].innerText.toLowerCase();

        if (text.includes(input)) {
            cards[i].style.display = "";
        } else {
            cards[i].style.display = "none";
        }
    }
}
</script>

</body>
</html>
