<html>
<head>
    <title>Healthcare Information Website</title>
    <style>
        body {
            font-family: Arial;
            margin: 0;
            background-color: #eaf7f7;
        }

        header {
            background-color: #008b8b;
            color: white;
            text-align: center;
            padding: 20px;
        }

        nav {
            background-color: #005f5f;
            padding: 12px;
            text-align: center;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin: 15px;
        }

        section {
            padding: 20px;
            text-align: center;
        }

        .box {
            background-color: white;
            padding: 15px;
            margin: 15px;
            border-radius: 10px;
            display: inline-block;
            width: 220px;
        }

        h2 {
            color: #008b8b;
        }

        footer {
            background-color: #005f5f;
            color: white;
            text-align: center;
            padding: 15px;
        }

        button {
            background-color: #008b8b;
            color: white;
            border: none;
            padding: 10px 20px;
            border-radius: 5px;
        }
    </style>
</head>

<body>

<header>
    <h1>Healthcare Information</h1>
    <p>Your Health, Our Priority</p>
</header>

<nav>
    <a href="#home">Home</a>
    <a href="#about">About</a>
    <a href="#services">Services</a>
    <a href="#contact">Contact</a>
</nav>

<section id="home">
    <h2>Welcome to Healthcare</h2>
    <p>Health is the greatest wealth. Take care of your health
    by following good habits and regular checkups.</p>
</section>

<section id="about">
    <h2>About Healthcare</h2>
    <p>Healthcare helps people stay healthy and prevent diseases.
    Eat healthy food, exercise daily and get enough sleep.</p>
</section>

<section id="services">
    <h2>Our Healthcare Services</h2>

    <div class="box">
        <h3>🩺 General Checkup</h3>
        <p>Regular health checkups for everyone.</p>
    </div>

    <div class="box">
        <h3>💊 Medicines</h3>
        <p>Information about medicines and health.</p>
    </div>

    <div class="box">
        <h3>🏥 Emergency Care</h3>
        <p>Get immediate medical assistance.</p>
    </div>

    <div class="box">
        <h3>🥗 Healthy Food</h3>
        <p>Follow a balanced and healthy diet.</p>
    </div>
</section>

<section id="contact">
    <h2>Contact Us</h2>
    <p>Email: healthcare@gmail.com</p>
    <p>Phone: 9876543210</p>
    <button onclick="alert('Thank you for contacting us!')">
        Contact Now
    </button>
</section>

<footer>
    <p>© 2026 Healthcare Information Website</p>
</footer>

</body>
</html>
