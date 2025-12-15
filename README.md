# H-S-Services.github.io
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>H&S Services | Professional Graphics & Web Development</title>
    <!-- Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
    <style>
        /* === BASIC SETTINGS === */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Poppins', sans-serif;
            background-color: #f8f9fa;
            color: #333;
            line-height: 1.6;
        }
        
        .container {
            width: 90%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 15px;
        }
        
        /* === HEADER === */
        header {
            background: linear-gradient(135deg, #1a237e 0%, #283593 100%);
            color: white;
            padding: 20px 0;
            position: sticky;
            top: 0;
            z-index: 1000;
            box-shadow: 0 5px 20px rgba(0,0,0,0.1);
        }
        
        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 20px;
        }
        
        .logo {
            display: flex;
            align-items: center;
            gap: 15px;
        }
        
        .logo-icon {
            font-size: 2.5rem;
            color: #4fc3f7;
            text-shadow: 0 0 10px rgba(79, 195, 247, 0.5);
        }
        
        .logo-text h1 {
            font-size: 2rem;
            font-weight: 800;
            letter-spacing: 2px;
        }
        
        .logo-text span {
            color: #4fc3f7;
            font-weight: 800;
        }
        
        .logo-text p {
            font-size: 0.9rem;
            color: #b3e5fc;
            margin-top: 5px;
        }
        
        /* === BUTTONS === */
        .btn {
            display: inline-block;
            background: linear-gradient(to right, #4fc3f7, #2979ff);
            color: white;
            padding: 12px 30px;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 600;
            border: none;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 0 5px 15px rgba(41, 121, 255, 0.3);
        }
        
        .btn:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 25px rgba(41, 121, 255, 0.4);
        }
        
        .btn-whatsapp {
            background: linear-gradient(to right, #25D366, #128C7E);
        }
        
        .btn-email {
            background: linear-gradient(to right, #EA4335, #C62828);
        }
        
        .header-buttons {
            display: flex;
            gap: 15px;
            flex-wrap: wrap;
        }
        
        /* === HERO SECTION === */
        .hero {
            padding: 100px 0;
            background: linear-gradient(rgba(26, 35, 126, 0.9), rgba(26, 35, 126, 0.9)), url('https://images.unsplash.com/photo-1552664730-d307ca884978?ixlib=rb-4.0.3&auto=format&fit=crop&w=1170&q=80');
            background-size: cover;
            background-position: center;
            color: white;
            text-align: center;
        }
        
        .hero-content h2 {
            font-size: 3rem;
            margin-bottom: 20px;
            line-height: 1.2;
        }
        
        .hero-content h2 span {
            color: #4fc3f7;
        }
        
        .hero-content p {
            font-size: 1.2rem;
            max-width: 800px;
            margin: 0 auto 40px;
            opacity: 0.9;
        }
        
        .hero-buttons {
            display: flex;
            justify-content: center;
            gap: 20px;
            flex-wrap: wrap;
        }
        
        /* === SERVICES === */
        .services {
            padding: 80px 0;
            background: white;
        }
        
        .section-title {
            text-align: center;
            margin-bottom: 60px;
        }
        
        .section-title h2 {
            font-size: 2.5rem;
            color: #1a237e;
            margin-bottom: 15px;
        }
        
        .section-title h2 span {
            color: #4fc3f7;
        }
        
        .section-title p {
            color: #666;
            font-size: 1.1rem;
        }
        
        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
        }
        
        .service-card {
            background: #fff;
            padding: 40px 30px;
            border-radius: 15px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.08);
            transition: all 0.3s ease;
            text-align: center;
            border: 2px solid transparent;
        }
        
        .service-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 35px rgba(0,0,0,0.15);
            border-color: #4fc3f7;
        }
        
        .service-icon {
            font-size: 3rem;
            color: #4fc3f7;
            margin-bottom: 20px;
        }
        
        .service-card h3 {
            font-size: 1.5rem;
            margin-bottom: 20px;
            color: #1a237e;
        }
        
        .service-card ul {
            list-style: none;
            text-align: left;
        }
        
        .service-card li {
            padding: 8px 0;
            color: #555;
            border-bottom: 1px dashed #eee;
        }
        
        .service-card li:last-child {
            border-bottom: none;
        }
        
        /* === PORTFOLIO === */
        .portfolio {
            padding: 80px 0;
            background: #f5f7ff;
        }
        
        .portfolio-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 30px;
        }
        
        .portfolio-item {
            background: white;
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 10px 30px rgba(0,0,0,0.08);
            transition: all 0.3s ease;
        }
        
        .portfolio-item:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 35px rgba(0,0,0,0.15);
        }
        
        .portfolio-img {
            height: 200px;
            background: linear-gradient(135deg, #4fc3f7, #2979ff);
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 4rem;
        }
        
        .portfolio-info {
            padding: 25px;
        }
        
        .portfolio-info h3 {
            font-size: 1.4rem;
            color: #1a237e;
            margin-bottom: 10px;
        }
        
        .portfolio-info p {
            color: #666;
            margin-bottom: 15px;
        }
        
        /* === CONTACT === */
        .contact {
            padding: 80px 0;
            background: white;
        }
        
        .contact-info {
            text-align: center;
            max-width: 600px;
            margin: 0 auto;
        }
        
        .contact-info h2 {
            font-size: 2.5rem;
            color: #1a237e;
            margin-bottom: 20px;
        }
        
        .contact-methods {
            display: flex;
            justify-content: center;
            gap: 30px;
            margin-top: 40px;
            flex-wrap: wrap;
        }
        
        .contact-card {
            background: #f8f9fa;
            padding: 30px;
            border-radius: 15px;
            text-align: center;
            width: 250px;
            border: 2px solid transparent;
            transition: all 0.3s ease;
        }
        
        .contact-card:hover {
            border-color: #4fc3f7;
            transform: translateY(-5px);
        }
        
        .contact-card i {
            font-size: 2.5rem;
            color: #4fc3f7;
            margin-bottom: 20px;
        }
        
        .contact-card h3 {
            color: #1a237e;
            margin-bottom: 10px;
        }
        
        .contact-card p {
            color: #666;
            margin-bottom: 20px;
        }
        
        /* === FOOTER === */
        footer {
            background: #1a237e;
            color: white;
            padding: 60px 0 30px;
        }
        
        .footer-content {
            display: flex;
            justify-content: space-between;
            flex-wrap: wrap;
            gap: 40px;
            margin-bottom: 40px;
        }
        
        .footer-logo h2 {
            color: #4fc3f7;
            font-size: 1.8rem;
            margin-bottom: 15px;
        }
        
        .footer-links h3, .footer-social h3 {
            color: #4fc3f7;
            margin-bottom: 20px;
            font-size: 1.3rem;
        }
        
        .footer-links ul {
            list-style: none;
        }
        
        .footer-links li {
            margin-bottom: 10px;
        }
        
        .footer-links a {
            color: #b3e5fc;
            text-decoration: none;
            transition: color 0.3s;
        }
        
        .footer-links a:hover {
            color: white;
        }
        
        .social-icons {
            display: flex;
            gap: 15px;
        }
        
        .social-icons a {
            width: 45px;
            height: 45px;
            background: rgba(255,255,255,0.1);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 1.2rem;
            transition: all 0.3s;
        }
        
        .social-icons a:hover {
            background: #4fc3f7;
            transform: translateY(-5px);
        }
        
        .copyright {
            text-align: center;
            padding-top: 30px;
            border-top: 1px solid rgba(255,255,255,0.1);
            color: #b3e5fc;
            font-size: 0.9rem;
        }
        
        /* === RESPONSIVE === */
        @media (max-width: 768px) {
            .header-content {
                flex-direction: column;
                text-align: center;
            }
            
            .hero-content h2 {
                font-size: 2.2rem;
            }
            
            .section-title h2 {
                font-size: 2rem;
            }
            
            .portfolio-grid, .services-grid {
                grid-template-columns: 1fr;
            }
            
            .contact-methods {
                flex-direction: column;
                align-items: center;
            }
            
            .footer-content {
                flex-direction: column;
                text-align: center;
            }
        }
        
        @media (max-width: 480px) {
            .logo-text h1 {
                font-size: 1.7rem;
            }
            
            .hero-content h2 {
                font-size: 1.8rem;
            }
            
            .btn {
                padding: 10px 20px;
                font-size: 0.9rem;
            }
            
            .header-buttons {
                flex-direction: column;
                width: 100%;
            }
        }
    </style>
</head>
<body>
    <!-- === HEADER === -->
    <header>
        <div class="container">
            <div class="header-content">
                <div class="logo">
                    <div class="logo-icon">
                        <i class="fas fa-palette"></i>
                    </div>
                    <div class="logo-text">
                        <h1>H&S <span>Services</span></h1>
                        <p>Graphics Design & Web Development</p>
                    </div>
                </div>
                
                <div class="header-buttons">
                    <a href="https://wa.me/923400270369?text=Hello, I'm contacting from H&S Services website" class="btn btn-whatsapp" target="_blank">
                        <i class="fab fa-whatsapp"></i> WhatsApp
                    </a>
                    <a href="mailto:babaproduction37@gmail.com?subject=Contact from H&S Services" class="btn btn-email">
                        <i class="fas fa-envelope"></i> Email
                    </a>
                </div>
            </div>
        </div>
    </header>

    <!-- === HERO SECTION === -->
    <section class="hero">
        <div class="container">
            <div class="hero-content">
                <h2>Professional <span>Graphics Design</span> & <span>Web Development</span></h2>
                <p>We create attractive logos, websites, and marketing materials for your business. Give your brand a new identity with modern technology and creative design.</p>
                
                <div class="hero-buttons">
                    <a href="#services" class="btn">Our Services</a>
                    <a href="#portfolio" class="btn" style="background: linear-gradient(to right, #9c27b0, #673ab7);">Portfolio</a>
                    <a href="#contact" class="btn" style="background: linear-gradient(to right, #00bcd4, #0097a7);">Contact Us</a>
                </div>
            </div>
        </div>
    </section>

    <!-- === SERVICES === -->
    <section class="services" id="services">
        <div class="container">
            <div class="section-title">
                <h2>Our <span>Services</span></h2>
                <p>What We Offer</p>
            </div>
            
            <div class="services-grid">
                <div class="service-card">
                    <div class="service-icon">
                        <i class="fas fa-paint-brush"></i>
                    </div>
                    <h3>Graphics Design</h3>
                    <ul>
                        <li>Logo Design</li>
                        <li>Brochure Design</li>
                        <li>Social Media Posts</li>
                        <li>Banner Design</li>
                        <li>Business Cards</li>
                        <li>Flyer Design</li>
                    </ul>
                </div>
                
                <div class="service-card">
                    <div class="service-icon">
                        <i class="fas fa-code"></i>
                    </div>
                    <h3>Web Development</h3>
                    <ul>
                        <li>E-commerce Website</li>
                        <li>Blog Website</li>
                        <li>Business Website</li>
                        <li>Landing Page</li>
                        <li>WordPress Development</li>
                        <li>Custom Web Applications</li>
                    </ul>
                </div>
                
                <div class="service-card">
                    <div class="service-icon">
                        <i class="fas fa-mobile-alt"></i>
                    </div>
                    <h3>UI/UX Design</h3>
                    <ul>
                        <li>Mobile App Design</li>
                        <li>Web App Design</li>
                        <li>User Interface Design</li>
                        <li>Wireframing</li>
                        <li>Prototyping</li>
                        <li>User Experience</li>
                    </ul>
                </div>
            </div>
        </div>
    </section>

    <!-- === PORTFOLIO === -->
    <section class="portfolio" id="portfolio">
        <div class="container">
            <div class="section-title">
                <h2>Our <span>Portfolio</span></h2>
                <p>See Our Work</p>
            </div>
            
            <div class="portfolio-grid">
                <div class="portfolio-item">
                    <div class="portfolio-img">
                        <i class="fas fa-laptop-code"></i>
                    </div>
                    <div class="portfolio-info">
                        <h3>E-commerce Website</h3>
                        <p>Complete online store with payment integration and admin panel.</p>
                    </div>
                </div>
                
                <div class="portfolio-item">
                    <div class="portfolio-img">
                        <i class="fas fa-shopping-cart"></i>
                    </div>
                    <div class="portfolio-info">
                        <h3>Business Website</h3>
                        <p>Corporate website for a manufacturing company with 20+ pages.</p>
                    </div>
                </div>
                
                <div class="portfolio-item">
                    <div class="portfolio-img">
                        <i class="fas fa-paint-brush"></i>
                    </div>
                    <div class="portfolio-info">
                        <h3>Logo Design</h3>
                        <p>Complete brand identity package for a startup company.</p>
                    </div>
                </div>
                
                <div class="portfolio-item">
                    <div class="portfolio-img">
                        <i class="fas fa-mobile-alt"></i>
                    </div>
                    <div class="portfolio-info">
                        <h3>Mobile App UI</h3>
                        <p>User interface design for a food delivery mobile application.</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- === CONTACT === -->
    <section class="contact" id="contact">
        <div class="container">
            <div class="section-title">
                <h2>Contact <span>Us</span></h2>
                <p>Get In Touch</p>
            </div>
            
            <div class="contact-info">
                <p>Ready to start your project? Contact us today for a free consultation!</p>
                
                <div class="contact-methods">
                    <div class="contact-card">
                        <i class="fab fa-whatsapp"></i>
                        <h3>WhatsApp</h3>
                        <p>Quick response via WhatsApp</p>
                        <a href="https://wa.me/923400270369?text=Hello, I need information about your services" class="btn btn-whatsapp" target="_blank">
                            Message Now
                        </a>
                    </div>
                    
                    <div class="contact-card">
                        <i class="fas fa-envelope"></i>
                        <h3>Email</h3>
                        <p>Send detailed requirements</p>
                        <a href="mailto:babaproduction37@gmail.com?subject=Project Inquiry" class="btn btn-email">
                            Send Email
                        </a>
                    </div>
                    
                    <div class="contact-card">
                        <i class="fas fa-phone-alt"></i>
                        <h3>Call Us</h3>
                        <p>Available 10AM - 8PM</p>
                        <a href="tel:+923400270369" class="btn">Call Now</a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- === FOOTER === -->
    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="footer-logo">
                    <h2>H&S Services</h2>
                    <p>Professional Graphics Design & Web Development Services</p>
                    <p style="margin-top: 15px; color: #b3e5fc;">
                        <i class="fas fa-map-marker-alt"></i> Pakistan<br>
                        <i class="fas fa-phone"></i> +92 340 0270369<br>
                        <i class="fas fa-envelope"></i> babaproduction37@gmail.com
                    </p>
                </div>
                
                <div class="footer-links">
                    <h3>Quick Links</h3>
                    <ul>
                        <li><a href="#services">Services</a></li>
                        <li><a href="#portfolio">Portfolio</a></li>
                        <li><a href="#contact">Contact</a></li>
                        <li><a href="#">About Us</a></li>
                    </ul>
                </div>
                
                <div class="footer-social">
                    <h3>Follow Us</h3>
                    <div class="social-icons">
                        <a href="#"><i class="fab fa-facebook-f"></i></a>
                        <a href="#"><i class="fab fa-instagram"></i></a>
                        <a href="#"><i class="fab fa-linkedin-in"></i></a>
                        <a href="#"><i class="fab fa-twitter"></i></a>
                    </div>
                </div>
            </div>
            
            <div class="copyright">
                <p>© 2023 H&S Services. All rights reserved. | WhatsApp: +92 340 0270369 | Email: babaproduction37@gmail.com</p>
                <p style="margin-top: 10px;">Designed with <i class="fas fa-heart" style="color: #ff4081;"></i> by H&S Services</p>
            </div>
        </div>
    </footer>

    <script>
        // Smooth scrolling for navigation links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function(e) {
                e.preventDefault();
                
                const targetId = this.getAttribute('href');
                if(targetId === '#') return;
                
                const targetElement = document.querySelector(targetId);
                if(targetElement) {
                    window.scrollTo({
                        top: targetElement.offsetTop - 80,
                        behavior: 'smooth'
                    });
                }
            });
        });
        
        // Animation on scroll
        window.addEventListener('scroll', function() {
            const elements = document.querySelectorAll('.service-card, .portfolio-item, .contact-card');
            elements.forEach(element => {
                const position = element.getBoundingClientRect();
                if(position.top < window.innerHeight - 100) {
                    element.style.opacity = '1';
                    element.style.transform = 'translateY(0)';
                }
            });
        });
        
        // Initialize with animation
        document.addEventListener('DOMContentLoaded', function() {
            const elements = document.querySelectorAll('.service-card, .portfolio-item, .contact-card');
            elements.forEach(element => {
                element.style.opacity = '0';
                element.style.transform = 'translateY(20px)';
                element.style.transition = 'opacity 0.5s ease, transform 0.5s ease';
            });
            
            setTimeout(() => {
                window.dispatchEvent(new Event('scroll'));
            }, 100);
        });
    </script>
</body>
</html>
