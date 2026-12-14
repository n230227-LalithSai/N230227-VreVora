<!Doctype html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width",intial-scale=1.0>
    <title>VreVora | Travel Smarter. Explore Further.</title>
    <link rel="stylesheet" href="css/style.css">
</head>
<body>
    <Header>
        <div class="logo">
        <img src="images/logo.jpg" alt="VreVora Logo">
        <h1>VreVora</h1>
        </div>
        <nav>
            <button class="menu-toggle" id="menuToggle">
                <i class="fa-solid-fa-bars"></i>
            </button>
            <ul class="nav-links" id="navLinks">
            <li><a href="#home">Home</a></li>
            <li><a href="#destinations">Destinations</a></li>
            <li><a href="#about">About</a></li>
            <li><a href="#Contact">Contact</a></li>
            </ul>
        </nav>
    </Header>
    <section class="Hero" id="home">
        <div class="hero">
            <h1>Welcome to VreVora</h1>
            <h2>Explore the World with VreVora</h2>
            <p>Discover amazing destinations and plan your next adventure with ease.</p>
            <a href="#destinations" class="btn">Explore Destinations</a>
        </div>
    </section>

    <section class="destinations" id="destinations">
        <h2>Popular Destinations</h2>
        <p>Explore the most beautiful places in the world!</p>
        <div class="desination-container">
            <div class="destination card">
                <img src="images/Italy.jpg" alt="Italy" height=300 width=300>
                <h3>Italy</h3>
                <p>Experience beautiful architecture and amazing cultures</p>
            </div>
            <div class="destination card">
                <img src="images/Japan.jpg" alt="Japan" height=300 width=300>
                <h3>Japan</h3>
                <p>Explore Modern cities and Traditional japan culture</p>
            </div>
            <div class="destination card">
                <img src="images/Switzerland.jpg" alt="Switzerlandu" height=300 width=300>
                <h3>Switzerland</h3>
                <p>Enjoy beautiful mountains and peaceful landscapes</p>
            </div>
            <div class="destination card">
                <img src="images/India.jpg" alt="india" height=300 width=300>
                <h3>India</h3>
                <p>Explore Heritage and diversity of India</p>
            </div>
        </div>
    </section>

    <section class="about" id="about">
        <h2>About VreVora</h2>
        <p>
            VreVora is a travel planning platform designed to make travelling easier and more enjoyable.
            Discover Destinations, explore new places and organize your drean trips in one place.
        </p>
    </section>

    <section class="features">
        <h2>Why Choose VreVora?</h2>
        <div class="feature-container">
            <div class="feature-card">
                <h3>Easy Planning</h3>
                <p>Plan Your Trips easily and save your valuable time.</p>
            </div>
            <div class="feature-card">
                <h3>Budget Friendly</h3>
                <p>Organize your travel expenses according to your travel budget</p>
            </div>
            <div class="feature-card">
                <h3>Best Destinations</h3>
                <p>Discover Amazing Destinations for travel among the world and for your next  Adeventure.</p>
            </div>
            <h1>There are 7 more reason for choosing vrevora</h1>
            <div class="feature">
                <ol>
                    <li>7-Step AI Trip Planner</li>
                    <li>Structured AI Itinerary Engine</li>
                    <li>Context-Aware AI Travel Assistant</li>
                    <li>Budget & Expense Management</li>
                    <li>Interactive Maps & External Integrations</li>
                    <li>Destination Discovery</li>
                    <li>Secure and Happy Travel</li>
                </ol>
            </div>
        </div>
    </section>

    <section class="Contact" id="Contact">
        <h2>Contact Us</h2>
        <p>Have Questions? Send Us a Message.</p>

        <form id="contact-form">
            <input type="text" id="name" placeholder="Enter Your Name" required>
            <input type="email" id="email" placeholder="Enter Your Email" required>
            <textarea id="message" placeholder="Enter Your Message" required></textarea>
            <button type="submit" class="btn">Send Message</button>
        </form>
    </section>

    <Footer>
        <h3>VreVoraAI.</h3>
        <p>Travel Smarter.Explore Further</p>
        <p>&copy; 2026 VreVora.All rights resered to Lalith.</p>
    </Footer>
<script src="js/script.js"></script>
</body>
</html>
