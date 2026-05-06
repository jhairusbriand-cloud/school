<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Our School - Excellence in Education</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            color: #333;
        }

        /* Header and Navigation */
        header {
            background: linear-gradient(135deg, #800000 0%, #5c0000 100%);
            color: white;
            padding: 1rem 0;
            position: sticky;
            top: 0;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.2);
            z-index: 1000;
        }

        nav {
            max-width: 1200px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 0 20px;
        }

        .logo {
            font-size: 1.8rem;
            font-weight: bold;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .logo-icon {
            font-size: 2rem;
        }

        .nav-links {
            display: flex;
            list-style: none;
            gap: 2rem;
        }

        .nav-links a {
            color: white;
            text-decoration: none;
            transition: opacity 0.3s;
            font-weight: 500;
        }

        .nav-links a:hover {
            opacity: 0.8;
        }

        /* Hero Section with Background */
        .hero {
            background: linear-gradient(rgba(128, 0, 0, 0.7), rgba(92, 0, 0, 0.7)), 
                        url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 600"><rect fill="%2390ee90" width="1200" height="400"/><rect fill="%23800000" y="150" width="400" height="300"/><polygon points="200,150 0,250 400,250" fill="%238b4513"/><rect x="50" y="200" width="40" height="100" fill="%23daa520"/><rect x="120" y="200" width="40" height="100" fill="%23daa520"/><rect x="190" y="200" width="40" height="100" fill="%23daa520"/><rect x="260" y="200" width="40" height="100" fill="%23daa520"/><circle cx="600" cy="80" r="30" fill="%23ffff99"/><polygon points="850,250 750,150 950,150" fill="%238b4513"/><rect x="800" y="200" width="100" height="100" fill="%23f5deb3"/></svg>');
            background-size: cover;
            background-position: center;
            color: white;
            padding: 120px 20px;
            text-align: center;
            min-height: 650px;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
        }

        .hero h1 {
            font-size: 3.5rem;
            margin-bottom: 1rem;
            animation: fadeInDown 1s ease;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.5);
        }

        .hero p {
            font-size: 1.3rem;
            margin-bottom: 2rem;
            animation: fadeInUp 1s ease;
            text-shadow: 1px 1px 3px rgba(0, 0, 0, 0.5);
        }

        .cta-button {
            display: inline-block;
            background: #800000;
            color: white;
            padding: 14px 45px;
            border-radius: 50px;
            text-decoration: none;
            font-weight: bold;
            transition: transform 0.3s, box-shadow 0.3s, background 0.3s;
            cursor: pointer;
            border: 2px solid white;
            font-size: 1rem;
            margin: 0 10px;
        }

        .cta-button:hover {
            background: white;
            color: #800000;
            transform: translateY(-3px);
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.3);
        }

        /* Main Container */
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        /* About Section */
        .about {
            padding: 80px 20px;
            background: white;
        }

        .about h2 {
            font-size: 2.5rem;
            margin-bottom: 2rem;
            color: #800000;
            text-align: center;
        }

        .about p {
            font-size: 1.1rem;
            line-height: 1.8;
            color: #555;
            margin-bottom: 1rem;
            text-align: justify;
        }

        /* Programs Section */
        .programs {
            padding: 80px 20px;
            background: #f9f9f9;
        }

        .programs h2 {
            text-align: center;
            font-size: 2.5rem;
            margin-bottom: 3rem;
            color: #800000;
        }

        .programs-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 2rem;
        }

        .program-card {
            background: white;
            padding: 2rem;
            border-radius: 10px;
            box-shadow: 0 5px 20px rgba(0, 0, 0, 0.1);
            text-align: center;
            transition: transform 0.3s;
            border-top: 4px solid #800000;
        }

        .program-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 8px 30px rgba(128, 0, 0, 0.2);
        }

        .program-icon {
            font-size: 3rem;
            margin-bottom: 1rem;
        }

        .program-card h3 {
            color: #800000;
            margin-bottom: 1rem;
            font-size: 1.3rem;
        }

        /* Features Section */
        .features {
            padding: 80px 20px;
            background: white;
        }

        .features h2 {
            text-align: center;
            font-size: 2.5rem;
            margin-bottom: 3rem;
            color: #800000;
        }

        .features-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
        }

        .feature-card {
            background: linear-gradient(135deg, #800000 0%, #5c0000 100%);
            color: white;
            padding: 2rem;
            border-radius: 10px;
            box-shadow: 0 5px 20px rgba(0, 0, 0, 0.1);
            text-align: center;
            transition: transform 0.3s;
        }

        .feature-card:hover {
            transform: translateY(-5px);
        }

        .feature-icon {
            font-size: 3rem;
            margin-bottom: 1rem;
        }

        .feature-card h3 {
            margin-bottom: 1rem;
            font-size: 1.2rem;
        }

        /* Admissions Section */
        .admissions {
            padding: 80px 20px;
            background: #f9f9f9;
        }

        .admissions h2 {
            text-align: center;
            font-size: 2.5rem;
            margin-bottom: 3rem;
            color: #800000;
        }

        .admission-item {
            background: white;
            padding: 2rem;
            margin-bottom: 1.5rem;
            border-left: 5px solid #800000;
            border-radius: 5px;
            box-shadow: 0 3px 10px rgba(0, 0, 0, 0.1);
        }

        .admission-item h3 {
            color: #800000;
            margin-bottom: 0.5rem;
            font-size: 1.2rem;
        }

        /* News Section */
        .news {
            padding: 80px 20px;
            background: white;
        }

        .news h2 {
            text-align: center;
            font-size: 2.5rem;
            margin-bottom: 3rem;
            color: #800000;
        }

        .news-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
        }

        .news-card {
            background: white;
            border: 1px solid #ddd;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 3px 10px rgba(0, 0, 0, 0.1);
            transition: transform 0.3s;
        }

        .news-card:hover {
            transform: translateY(-5px);
        }

        .news-image {
            width: 100%;
            height: 200px;
            background: linear-gradient(135deg, #800000 0%, #5c0000 100%);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 3rem;
        }

        .news-content {
            padding: 1.5rem;
        }

        .news-date {
            color: #800000;
            font-weight: bold;
            font-size: 0.9rem;
            margin-bottom: 0.5rem;
        }

        .news-card h3 {
            color: #333;
            margin-bottom: 1rem;
            font-size: 1.2rem;
        }

        /* Contact Section */
        .contact {
            padding: 80px 20px;
            background: #f9f9f9;
        }

        .contact h2 {
            text-align: center;
            font-size: 2.5rem;
            margin-bottom: 3rem;
            color: #800000;
        }

        .contact-wrapper {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 3rem;
            align-items: start;
        }

        .contact-info {
            background: white;
            padding: 2rem;
            border-radius: 10px;
            box-shadow: 0 5px 20px rgba(0, 0, 0, 0.1);
        }

        .contact-info h3 {
            color: #800000;
            margin-bottom: 1.5rem;
            font-size: 1.3rem;
        }

        .contact-detail {
            margin-bottom: 1.5rem;
            display: flex;
            gap: 1rem;
        }

        .contact-detail-icon {
            font-size: 1.5rem;
            color: #800000;
            min-width: 30px;
        }

        .contact-form {
            background: white;
            padding: 2rem;
            border-radius: 10px;
            box-shadow: 0 5px 20px rgba(0, 0, 0, 0.1);
        }

        .form-group {
            margin-bottom: 1.5rem;
        }

        .form-group label {
            display: block;
            margin-bottom: 0.5rem;
            color: #333;
            font-weight: 600;
        }

        .form-group input,
        .form-group textarea {
            width: 100%;
            padding: 12px;
            border: 1px solid #ddd;
            border-radius: 5px;
            font-size: 1rem;
            font-family: inherit;
            transition: border-color 0.3s;
        }

        .form-group input:focus,
        .form-group textarea:focus {
            outline: none;
            border-color: #800000;
            box-shadow: 0 0 5px rgba(128, 0, 0, 0.3);
        }

        .form-group textarea {
            resize: vertical;
            min-height: 150px;
        }

        .submit-btn {
            width: 100%;
            background: linear-gradient(135deg, #800000 0%, #5c0000 100%);
            color: white;
            padding: 14px;
            border: none;
            border-radius: 5px;
            font-size: 1rem;
            font-weight: bold;
            cursor: pointer;
            transition: opacity 0.3s;
        }

        .submit-btn:hover {
            opacity: 0.9;
        }

        /* Footer */
        footer {
            background: #333;
            color: white;
            text-align: center;
            padding: 2rem;
            margin-top: 2rem;
            border-top: 4px solid #800000;
        }

        footer p {
            margin: 0.5rem 0;
        }

        /* Animations */
        @keyframes fadeInDown {
            from {
                opacity: 0;
                transform: translateY(-30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        /* Responsive */
        @media (max-width: 768px) {
            .nav-links {
                gap: 1rem;
                font-size: 0.9rem;
            }

            .hero h1 {
                font-size: 2rem;
            }

            .hero p {
                font-size: 1rem;
            }

            .about h2,
            .programs h2,
            .features h2,
            .admissions h2,
            .news h2,
            .contact h2 {
                font-size: 1.8rem;
            }

            .contact-wrapper {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <nav>
            <div class="logo">
                <span class="logo-icon"><img src="c:\Users\WINDOWS 10\Downloads\uep.jpg" alt="" width="50" height="50"></span>
                <span>UNIVERSITY OF EASTERN PANGASINAN</span>
                
            </div>
            <ul class="nav-links">
                <li><a href="#home">Home</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#programs">Programs</a></li>
                <li><a href="#admissions">Admissions</a></li>
                <li><a href="#news">News</a></li>
                <li><a href="#contact">Contact</a></li>
                <!-- Enrollment Section -->
<section class="enrollment" id="enrollment">
    <div class="container">
        <h2 style="text-align:center; color:#f3e9e9; margin-bottom:2rem;">
            Enrollment
        </h2>

        <form onsubmit="enrollNow(event)" style="max-width:500px; margin:auto;">
            
            <div class="form-group">
                <label>Full Name</label>
                <input type="text" id="studentName" required style="width:100%; padding:10px;">
            </div>

            <div class="form-group">
                <label>Select Course</label>
                <select id="course" required style="width:100%; padding:10px;">
                    <option value="">-- Choose Course --</option>
                    <option value="BSIT">BS Information Technology</option>
                    <option value="BSBA">BS Business Administration</option>
                    <option value="BSCRIM">BS Criminology</option>
                    <option value="BSED">BS Education</option>
                </select>
            </div>

            <button type="submit" class="submit-btn">
                Enroll
            </button>

        </form>

        <!-- Success Message -->
        <p id="successMsg" style="text-align:center; color:green; margin-top:20px; font-weight:bold;"></p>
    </div>
</section>
                
                
            </ul>
        </nav>
    </header>

    <!-- Hero Section -->
    <section class="hero" id="home">
         <img src="c:\Users\WINDOWS 10\Downloads\uep.jpg" alt="" width="100" height="100">
        <h1>UEP</h1>
        <p>Nurturing Young Minds for a Brighter Future</p>
        <button class="cta-button">Learn More</button>

        <button class="cta-button">Apply Now</button>
        
    </section>

    <!-- About Section -->
    <section class="about" id="about">
        <div class="container">
            <h2>About Our School</h2>
            <p>Founded in 1995, our school has been a beacon of academic excellence and character development in the community. We are committed to providing a comprehensive education that prepares students for success in higher education and beyond.</p>
            <p>Our dedicated faculty and staff work tirelessly to create a nurturing environment where every student can thrive academically, socially, and emotionally. We believe in fostering critical thinking, creativity, and leadership skills that will serve our students throughout their lives.</p>
        </div>
    </section>

    <!-- Programs Section -->
    <section class="programs" id="programs">
        <div class="container">
            <h2>Our Programs</h2>
            <div class="programs-grid">
                <div class="program-card">
                    <div class="program-icon">📚</div>
                    <h3>Academic Excellence</h3>
                    <p>Rigorous curriculum with advanced placement and honors courses designed to challenge and inspire.</p>
                </div>
                <div class="program-card">
                    <div class="program-icon">🎭</div>
                    <h3>Arts & Culture</h3>
                    <p>Comprehensive arts program including music, theater, visual arts, and cultural studies.</p>
                </div>
                <div class="program-card">
                    <div class="program-icon">⚽</div>
                    <h3>Sports & Athletics</h3>
                    <p>Competitive sports programs and recreational activities promoting health and teamwork.</p>
                </div>
                <div class="program-card">
                    <div class="program-icon">💻</div>
                    <h3>Technology & Innovation</h3>
                    <p>State-of-the-art computer labs and STEM programs preparing students for the digital age.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Features Section -->
    <section class="features" id="features">
        <div class="container">
            <h2>Why Choose Us</h2>
            <div class="features-grid">
                <div class="feature-card">
                    <div class="feature-icon">👨‍🏫</div>
                    <h3>Expert Faculty</h3>
                    <p>Highly qualified teachers dedicated to student success</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon">🏫</div>
                    <h3>Modern Facilities</h3>
                    <p>State-of-the-art campus with latest learning resources</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon">🌟</div>
                    <h3>Holistic Development</h3>
                    <p>Focus on academic, social, and personal growth</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Admissions Section -->
    <section class="admissions" id="admissions">
        <div class="container">
            <h2>Admissions Information</h2>
            <div class="admission-item">
                <h3>Admission Process</h3>
                <p>We welcome applications from students of all backgrounds. The admission process includes submission of academic records, entrance assessments, and a campus interview. Our holistic review considers academic performance, character, and potential for growth.</p>
            </div>
            <div class="admission-item">
                <h3>Financial Aid</h3>
                <p>We offer competitive tuition rates and merit-based scholarships. Financial aid packages are available for eligible students to make quality education accessible to deserving families.</p>
            </div>
            <div class="admission-item">
                <h3>Application Deadlines</h3>
                <p>Primary Round: March 31, 2026 | Secondary Round: May 31, 2026</p>
            </div>
            <div class="admission-item">
                <h3>Contact Admissions</h3>
                <p>Email: admissions@ourschool.edu | Phone: (555) 123-4567</p>
            </div>
        </div>
    </section>

    <!-- News Section -->
    <section class="news" id="news">
        <div class="container">
            <h2>Latest News & Updates</h2>
            <div class="news-grid">
                <div class="news-card">
                    <div class="news-image">📰</div>
                    <div class="news-content">
                        <div class="news-date">April 15, 2026</div>
                        <h3>Annual Science Fair Success</h3>
                        <p>Our students showcased remarkable innovation and creativity at the annual science fair with projects ranging from renewable energy to biotechnology.</p>
                    </div>
                </div>
                <div class="news-card">
                    <div class="news-image">🏆</div>
                    <div class="news-content">
                        <div class="news-date">April 10, 2026</div>
                        <h3>Sports Championship Win</h3>
                        <p>Congratulations to our basketball team for winning the regional championship! Their dedication and teamwork paid off with an impressive victory.</p>
                    </div>
                </div>
                <div class="news-card">
                    <div class="news-image">🎓</div>
                    <div class="news-content">
                        <div class="news-date">April 5, 2026</div>
                        <h3>Scholarship Announcements</h3>
                        <p>We are proud to announce that 85% of our graduates have been accepted to their first-choice universities with an average scholarship of $50,000.</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section class="contact" id="contact">
        <div class="container">
            <h2>Get In Touch</h2>
            <div class="contact-wrapper">
                <div class="contact-info">
                    <h3>Contact Information</h3>
                    <div class="contact-detail">
                        <div class="contact-detail-icon">📍</div>
                        <div>
                            <strong>Address</strong><br>
                            123 Education Lane<br>
                            Academic City, AC 12345
                        </div>
                    </div>
                    <div class="contact-detail">
                        <div class="contact-detail-icon">📞</div>
                        <div>
                            <strong>Phone</strong><br>
                            Main: (555) 123-4567<br>
                            Admissions: (555) 123-4568
                        </div>
                    </div>
                    <div class="contact-detail">
                        <div class="contact-detail-icon">📧</div>
                        <div>
                            <strong>Email</strong><br>
                            info@ourschool.edu<br>
                            admissions@ourschool.edu
                        </div>
                    </div>
                    <div class="contact-detail">
                        <div class="contact-detail-icon">🕐</div>
                        <div>
                            <strong>Hours</strong><br>
                            Monday - Friday: 8:00 AM - 4:00 PM<br>
                            Saturday & Sunday: Closed
                        </div>
                    </div>
                </div>

                <form class="contact-form" onsubmit="handleSubmit(event)">
                    <div class="form-group">
                        <label for="name">Full Name *</label>
                        <input type="text" id="name" name="name" required>
                    </div>
                    <div class="form-group">
                        <label for="email">Email Address *</label>
                        <input type="email" id="email" name="email" required>
                    </div>
                    <div class="form-group">
                        <label for="subject">Subject *</label>
                        <input type="text" id="subject" name="subject" required>
                    </div>
                    <div class="form-group">
                        <label for="message">Message *</label>
                        <textarea id="message" name="message" required></textarea>
                    </div>
                    <button type="submit" class="submit-btn">Send Message</button>
                </form>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <p>&copy; 2026 Our School. All rights reserved.</p>
        <p>Dedicated to Excellence in Education | Nurturing Future Leaders</p>
    </footer>

    <script>
        // Smooth scrolling for navigation links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({ behavior: 'smooth' });
                }
            });
        });

        // Form submission handler
        function handleSubmit(event) {
            event.preventDefault();
            const name = document.getElementById('name').value;
            alert(Thank you ${name}! Your message has been sent successfully. We will get back to you soon.);
            event.target.reset();
        }
    </script>
</body>
</html>
www.w3.org
