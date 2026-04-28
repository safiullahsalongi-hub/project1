<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sara Showroom - Luxury Cars</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Arial', sans-serif;
            line-height: 1.6;
            color: #333;
        }

        /* NAVBAR */
        .navbar {
            background: rgba(255,255,255,0.95);
            backdrop-filter: blur(10px);
            box-shadow: 0 2px 20px rgba(0,0,0,0.1);
            position: fixed;
            top: 0;
            width: 100%;
            z-index: 1000;
            transition: all 0.3s ease;
        }

        .nav-container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            height: 80px;
        }

        .nav-logo {
            font-size: 2rem;
            font-weight: bold;
            background: linear-gradient(45deg, #ff6b6b, #4ecdc4);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            text-decoration: none;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .nav-menu {
            display: flex;
            list-style: none;
            gap: 2.5rem;
        }

        .nav-link {
            text-decoration: none;
            color: #333;
            font-weight: 600;
            padding: 10px 0;
            position: relative;
            transition: all 0.3s ease;
        }

        .nav-link:hover {
            color: #ff6b6b;
        }

        .nav-link::after {
            content: '';
            position: absolute;
            width: 0;
            height: 3px;
            bottom: 0;
            left: 50%;
            background: linear-gradient(45deg, #ff6b6b, #4ecdc4);
            transition: all 0.3s ease;
            transform: translateX(-50%);
        }

        .nav-link:hover::after {
            width: 100%;
        }

        .nav-toggle {
            display: none;
            flex-direction: column;
            cursor: pointer;
            gap: 5px;
        }

        .bar {
            width: 30px;
            height: 4px;
            background: #333;
            transition: 0.3s;
        }

        /* HERO SECTION */
        .hero {
            height: 100vh;
            background: linear-gradient(rgba(0,0,0,0.5), rgba(0,0,0,0.5)), 
                        url('https://images.unsplash.com/photo-1503376780353-7e6692767b70?ixlib=rb-4.0.3&auto=format&fit=crop&w=2070&q=80') center/cover;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            color: white;
        }

        .hero-content h1 {
            font-size: 4rem;
            margin-bottom: 1rem;
            animation: fadeInUp 1s ease;
        }

        .hero-content p {
            font-size: 1.5rem;
            margin-bottom: 2rem;
            animation: fadeInUp 1s ease 0.2s both;
        }

        .cta-button {
            display: inline-block;
            background: linear-gradient(45deg, #ff6b6b, #4ecdc4);
            color: white;
            padding: 15px 40px;
            text-decoration: none;
            border-radius: 50px;
            font-weight: bold;
            font-size: 1.2rem;
            transition: transform 0.3s ease;
            animation: fadeInUp 1s ease 0.4s both;
        }

        .cta-button:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 30px rgba(255,107,107,0.4);
        }

        /* SHOWROOM GRID SECTION */
        .showroom {
            padding: 100px 0;
            max-width: 1200px;
            margin: 0 auto;
        }

        .section-title {
            text-align: center;
            font-size: 3rem;
            margin-bottom: 4rem;
            background: linear-gradient(45deg, #ff6b6b, #4ecdc4);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .grid-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
            gap: 2rem;
            padding: 0 20px;
        }

        .car-card {
            background: white;
            border-radius: 20px;
            overflow: hidden;
            box-shadow: 0 20px 40px rgba(0,0,0,0.1);
            transition: all 0.4s ease;
            position: relative;
        }

        .car-card:hover {
            transform: translateY(-20px);
            box-shadow: 0 30px 60px rgba(0,0,0,0.2);
        }

        .car-image {
            width: 100%;
            height: 250px;
            object-fit: cover;
        }

        .car-content {
            padding: 2rem;
        }

        .car-title {
            font-size: 1.8rem;
            margin-bottom: 0.5rem;
            color: #333;
        }

        .car-price {
            font-size: 2rem;
            font-weight: bold;
            background: linear-gradient(45deg, #ff6b6b, #4ecdc4);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            margin-bottom: 1rem;
        }

        .car-features {
            list-style: none;
            margin-bottom: 1.5rem;
        }

        .car-features li {
            padding: 0.3rem 0;
            color: #666;
        }

        .car-features li i {
            color: #ff6b6b;
            margin-right: 10px;
        }

        .view-details {
            background: linear-gradient(45deg, #ff6b6b, #4ecdc4);
            color: white;
            padding: 12px 30px;
            text-decoration: none;
            border-radius: 25px;
            display: inline-block;
            font-weight: bold;
            transition: all 0.3s ease;
        }

        .view-details:hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 25px rgba(255,107,107,0.4);
        }

        /* CONTACT SECTION */
        .contact {
            background: #f8f9fa;
            padding: 80px 0;
            text-align: center;
        }

        .contact h2 {
            font-size: 2.5rem;
            margin-bottom: 1rem;
            color: #333;
        }

        /* ANIMATIONS */
        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(50px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        /* RESPONSIVE */
        @media (max-width: 768px) {
            .nav-menu {
                position: fixed;
                left: -100%;
                top: 80px;
                flex-direction: column;
                background-color: white;
                width: 100%;
                text-align: center;
                transition: 0.3s;
                box-shadow: 0 10px 27px rgba(0,0,0,0.05);
                padding: 2rem 0;
            }

            .nav-menu.active {
                left: 0;
            }

            .nav-toggle {
                display: flex;
            }

            .hero-content h1 {
                font-size: 2.5rem;
            }

            .grid-container {
                grid-template-columns: 1fr;
                gap: 1.5rem;
            }
        }

        /* SCROLL EFFECT */
        .navbar.scrolled {
            background: rgba(255,255,255,0.98);
            box-shadow: 0 5px 30px rgba(0,0,0,0.15);
        }
    </style>
</head>
<body>
    <!-- NAVBAR -->
    <nav class="navbar" id="navbar">
        <div class="nav-container">
            <a href="#" class="nav-logo">
                <i class="fas fa-car"></i>
                SAFI AUTOS Showroom
            </a>
            <ul class="nav-menu" id="nav-menu">
                <li class="nav-item"><a href="#home" class="nav-link">Home</a></li>
                <li class="nav-item"><a href="#showroom" class="nav-link">Showroom</a></li>
                <li class="nav-item"><a href="#about" class="nav-link">About</a></li>
                <li class="nav-item"><a href="#contact" class="nav-link">Contact</a></li>
            </ul>
            <div class="nav-toggle" id="mobile-menu">
                <span class="bar"></span>
                <span class="bar"></span>
                <span class="bar"></span>
            </div>
        </div>
    </nav>

    <!-- HERO SECTION -->
    <section id="home" class="hero">
        <div class="hero-content">
            <h1>Welcome to Sara Showroom</h1>
            <p>Luxury Cars at Unbeatable Prices</p>
            <a href="#showroom" class="cta-button">Explore Cars</a>
        </div>
    </section>

    <!-- SHOWROOM GRID -->
    <section id="showroom" class="showroom">
        <h2 class="section-title">Our Showroom</h2>
        <div class="grid-container">
            <div class="car-card">
                <img src="https://images.unsplash.com/photo-1544620347-c4fd4a3d5957?ixlib=rb-4.0.3&auto=format&fit=crop&w=1000&q=80" alt="Mercedes Benz" class="car-image">
                <div class="car-content">
                    <h3 class="car-title">Mercedes-Benz S-Class</h3>
                    <div class="car-price">$120,000</div>
                    <ul class="car-features">
                        <li><i class="fas fa-tachometer-alt"></i> 4.0L V8 Engine</li>
                        <li><i class="fas fa-gas-pump"></i> 429 HP</li>
                        <li><i class="fas fa-cog"></i> Automatic Transmission</li>
                        <li><i class="fas fa-snowflake"></i> Leather Interior</li>
                    </ul>
                    <a href="#" class="view-details">View Details</a>
                </div>
            </div>

            <div class="car-card">
                <img src="https://images.unsplash.com/photo-1494976388531-d1058494cdd8?ixlib=rb-4.0.3&auto=format&fit=crop&w=1000&q=80" alt="BMW M5" class="car-image">
                <div class="car-content">
                    <h3 class="car-title">BMW M5 Competition</h3>
                    <div class="car-price">$110,000</div>
                    <ul class="car-features">
                        <li><i class="fas fa-tachometer-alt"></i> 4.4L V8 Twin Turbo</li>
                        <li><i class="fas fa-gas-pump"></i> 617 HP</li>
                        <li><i class="fas fa-cog"></i> 8-Speed Automatic</li>
                        <li><i class="fas fa-snowflake"></i> Carbon Fiber Trim</li>
                    </ul>
                    <a href="#" class="view-details">View Details</a>
                </div>
            </div>

            <div class="car-card">
                <img src="https://images.unsplash.com/photo-1545156521-1a2688b4a5aa?ixlib=rb-4.0.3&auto=format&fit=crop&w=1000&q=80" alt="Audi R8" class="car-image">
                <div class="car-content">
                    <h3 class="car-title">Audi R8 V10</h3>
                    <div class="car-price">$160,000</div>
                    <ul class="car-features">
                        <li><i class="fas fa-tachometer-alt"></i> 5.2L V10</li>
                        <li><i class="fas fa-gas-pump"></i> 562 HP</li>
                        <li><i class="fas fa-cog"></i> 7-Speed Dual Clutch</li>
                        <li><i class="fas fa-snowflake"></i> Alcantara Interior</li>
                    </ul>
                    <a href="#" class="view-details">View Details</a>
                </div>
            </div>

            <div class="car-card">
                <img src="https://images.unsplash.com/photo-1603796846093-bee2d8e8faca?ixlib=rb-4.0.3&auto=format&fit=crop&w=1000&q=80" alt="Porsche 911" class="car-image">
                <div class="car-content">
                    <h3 class="car-title">Porsche 911 Turbo S</h3>
                    <div class="car-price">$200,000</div>
                    <ul class="car-features">
                        <li><i class="fas fa-tachometer-alt"></i> 3.8L Twin-Turbo Flat-6</li>
                        <li><i class="fas fa-gas-pump"></i> 640 HP</li>
                        <li><i class="fas fa-cog"></i> 8-Speed PDK</li>
                        <li><i class="fas fa-snowflake"></i> Premium Leather</li>
                    </ul>
                    <a href="#" class="view-details">View Details</a>
                </div>
            </div>

            <div class="car-card">
                <img src="https://images.unsplash.com/photo-1547803154-4ed0d5f65322?ixlib=rb-4.0.3&auto=format&fit=crop&w=1000&q=80" alt="Lamborghini" class="car-image">
                <div class="car-content">
                    <h3 class="car-title">Lamborghini Huracan</h3>
                    <div class="car-price">$250,000</div>
                    <ul class="car-features">
                        <li><i class="fas fa-tachometer-alt"></i> 5.2L V10</li>
                        <li><i class="fas fa-gas-pump"></i> 631 HP</li>
                        <li><i class="fas fa-cog"></i> 7-Speed DCT</li>
                        <li><i class="fas fa-snowflake"></i> Carbon Fiber Body</li>
                    </ul>
                    <a href="#" class="view-details">View Details</a>
                </div>
            </div>

            <div class="car-card">
                <img src="https://images.unsplash.com/photo-1544644810-ebc8aaee6c5d?ixlib=rb-4.0.3&auto=format&fit=crop&w=1000&q=80" alt="Ferrari" class="car-image">
                <div class="car-content">
                    <h3 class="car-title">Ferrari 488 Pista</h3>
                    <div class="car-price">$330,000</div>
                    <ul class="car-features">
                        <li><i class="fas fa-tachometer-alt"></i> 3.9L V8 Twin Turbo</li>
                        <li><i class="fas fa-gas-pump"></i> 710 HP</li>
                        <li><i class="fas fa-cog"></i> 7-Speed DCT</li>
                        <li><i class="fas fa-snowflake"></i> Race-Inspired Interior</li>
                    </ul>
                    <a href="#" class="view-details">View Details</a>
                </div>
            </div>
        </div>
    </section>

    <!-- CONTACT SECTION -->
    <section id="contact" class="contact">
        <div style="max-width: 600px; margin: 0 auto; padding: 0 20px;">
            <h2>Ready to Drive Your Dream Car?</h2>
            <p style="font-size: 1.2rem; margin-bottom: 2rem; color: #666;">
                Contact us today for test drives and exclusive offers!
            </p>
            <a href="tel:+1234567890" class="cta-button" style="font-size: 1.1rem;">
                <i class="fas fa-phone"></i> Call Now: +1 (234) 567-890
            </a>
        </div>
    </section>

    <script>
        // Mobile menu toggle
        const mobileMenu = document.getElementById('mobile-menu');
        const navMenu = document.getElementById('nav-menu');
        const navbar = document.getElementById('navbar');

        mobileMenu.addEventListener('click', () => {
            mobileMenu.classList.toggle('active');
            navMenu.classList.toggle('active');
        });

        // Close mobile menu on link click
        document.querySelectorAll('.nav-link').forEach(link => {
            link.addEventListener('click', () => {
                mobileMenu.classList.remove('active');
                navMenu.classList.remove('active');
            });
        });

        // Navbar scroll effect
        window.addEventListener('scroll', () => {
            if (window.scrollY > 50) {
                navbar.classList.add('scrolled');
            } else {
                navbar.classList.remove('scrolled');
            }
        });

        // Smooth scrolling
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({
                        behavior: 'smooth',
                        block: 'start'
                    });
                }
            });
        });
    </script>
</body>
</html>, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    
</body>
</html>
