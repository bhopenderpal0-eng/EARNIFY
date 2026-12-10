# EARNIFY
  All-in-One Social Earning Platform
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>EARNIFY - Social Earning Platform</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
}

body {
    background: #080711;
    color: white;
}

header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 22px 7%;
    border-bottom: 1px solid #252039;
}

.logo {
    font-size: 27px;
    font-weight: bold;
    color: #a855f7;
}

nav a {
    color: white;
    text-decoration: none;
    margin-left: 20px;
}

button {
    background: linear-gradient(90deg,#7c3aed,#c026d3);
    border: none;
    color: white;
    padding: 13px 23px;
    border-radius: 9px;
    cursor: pointer;
    font-weight: bold;
}

.hero {
    text-align: center;
    padding: 100px 20px 80px;
}

.hero h1 {
    font-size: clamp(38px, 7vw, 65px);
    margin-bottom: 20px;
}

.hero h1 span {
    color: #a855f7;
}

.hero p {
    color: #b8b4c8;
    font-size: 18px;
    line-height: 1.7;
    max-width: 650px;
    margin: auto auto 30px;
}

.section {
    padding: 65px 7%;
    text-align: center;
}

.section h2 {
    font-size: 34px;
    margin-bottom: 35px;
}

.cards {
    display: grid;
    grid-template-columns: repeat(auto-fit,minmax(220px,1fr));
    gap: 20px;
}

.card {
    background: #151126;
    border: 1px solid #38265b;
    border-radius: 15px;
    padding: 30px 20px;
}

.card h3 {
    color: #c084fc;
    margin-bottom: 15px;
}

.card p {
    color: #bbb5cb;
    line-height: 1.6;
}

.card .icon {
    font-size: 35px;
    margin-bottom: 15px;
}

.cta {
    background: #171027;
    margin: 40px 7%;
    padding: 55px 20px;
    text-align: center;
    border-radius: 20px;
}

footer {
    text-align: center;
    padding: 30px;
    color: #aaa;
    border-top: 1px solid #252039;
}

@media(max-width:600px) {
    header {
        padding: 18px;
    }

    nav a {
        margin-left: 8px;
        font-size: 12px;
    }

    .hero {
        padding-top: 75px;
    }
}
</style>
</head>

<body>

<header>
    <div class="logo">EARNIFY</div>

    <nav>
        <a href="#features">Features</a>
        <a href="#pricing">Plans</a>
    </nav>
</header>

<section class="hero">

    <h1>Grow Your <span>Social Media</span></h1>

    <p>
        One Platform. All Your Social Media.
        Create Content, Track Monetization
        and Grow Your Digital Income with AI.
    </p>

    <button onclick="showMessage()">
        Get Started Free
    </button>

</section>

<section class="section" id="features">

    <h2>Everything You Need</h2>

    <div class="cards">

        <div class="card">
            <div class="icon">🌐</div>
            <h3>Social Connect</h3>
            <p>Connect supported social media accounts in one place.</p>
        </div>

        <div class="card">
            <div class="icon">🤖</div>
            <h3>AI Creator</h3>
            <p>Create captions, hashtags, reels ideas and posts.</p>
        </div>

        <div class="card">
            <div class="icon">💰</div>
            <h3>Monetization</h3>
            <p>Understand eligibility and track your monetization progress.</p>
        </div>

        <div class="card">
            <div class="icon">📊</div>
            <h3>Earning Dashboard</h3>
            <p>Organize your available earnings and performance data.</p>
        </div>

    </div>

</section>

<section class="section" id="pricing">

    <h2>Choose Your Plan</h2>

    <div class="cards">

        <div class="card">
            <h3>Free</h3>
            <h2>₹0</h2>
            <p>Basic creator tools</p>
        </div>

        <div class="card">
            <h3>Creator Pro</h3>
            <h2>₹99</h2>
            <p>Advanced AI creator tools</p>
        </div>

        <div class="card">
            <h3>Business Pro</h3>
            <h2>₹299</h2>
            <p>Advanced business features</p>
        </div>

    </div>

</section>

<div class="cta">
    <h2>Start Your Creator Journey</h2>
    <br>
    <p>Build. Create. Grow. Earn.</p>
    <br>
    <button onclick="showMessage()">Join EARNIFY</button>
</div>

<footer>
    © 2026 EARNIFY. All Rights Reserved.
    <br><br>
    Social Media Growth & AI Creator Platform.
</footer>

<script>
function showMessage() {
    alert("Welcome to EARNIFY! Registration is coming soon.");
}
</script>

</body>
</html>
