<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Bihar Public School - Quality Education</title>
    <style>
        /* ===== RESET AND BASE STYLES ===== */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            color: #333;
            background-color: #f8f9fa;
        }

        /* ===== HEADER AND NAVIGATION ===== */
        header {
            background: linear-gradient(135deg, #1e3c72 0%, #2a5298 50%, #7e22ce 100%);
            color: white;
            padding: 1rem 0;
            position: sticky;
            top: 0;
            z-index: 1000;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
        }

        .header-container {
            max-width: 1200px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 0 2rem;
            flex-wrap: wrap;
        }

        .school-name {
            font-size: 1.8rem;
            font-weight: bold;
            letter-spacing: 1px;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
        }

        /* Navigation Menu */
        nav ul {
            list-style: none;
            display: flex;
            gap: 2rem;
            flex-wrap: wrap;
        }

        nav a {
            color: white;
            text-decoration: none;
            font-weight: 500;
            padding: 0.5rem 1rem;
            border-radius: 4px;
            transition: all 0.3s ease;
        }

        nav a:hover {
            background-color: #ffb703;
            color: #1e3c72;
            transform: translateY(-2px);
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
        }

        /* Mobile Menu Toggle */
        .menu-toggle {
            display: none;
            background: none;
            border: none;
            color: white;
            font-size: 1.5rem;
            cursor: pointer;
        }

        /* ===== SECTIONS ===== */
        section {
            display: none;
        }

        section.active {
            display: block;
            animation: fadeIn 0.5s ease-in;
        }

        @keyframes fadeIn {
            from {
                opacity: 0;
                transform: translateY(10px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        /* ===== HOME SECTION ===== */
        #home {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            text-align: center;
            padding: 6rem 2rem;
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
        }

        .banner {
            background-image: linear-gradient(rgba(102, 126, 234, 0.7), rgba(118, 75, 162, 0.7)), 
                              url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 600"><defs><pattern id="pattern" x="0" y="0" width="40" height="40" patternUnits="userSpaceOnUse"><circle cx="20" cy="20" r="3" fill="%23ffffff" opacity="0.1"/></pattern></defs><rect width="1200" height="600" fill="%23667eea"/><rect width="1200" height="600" fill="url(%23pattern)"/></svg>');
            background-size: cover;
            background-position: center;
            padding: 4rem 2rem;
            border-radius: 10px;
            margin-bottom: 2rem;
        }

        .welcome-title {
            font-size: 3.5rem;
            font-weight: bold;
            margin-bottom: 1rem;
            text-shadow: 2px 2px 8px rgba(0, 0, 0, 0.3);
        }

        .welcome-subtitle {
            font-size: 1.3rem;
            margin-bottom: 2rem;
            opacity: 0.95;
        }

        .welcome-btn {
            background: linear-gradient(135deg, #ffb703 0%, #ff9e1b 100%);
            color: #1e3c72;
            border: none;
            padding: 1rem 2.5rem;
            font-size: 1.1rem;
            font-weight: bold;
            border-radius: 50px;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(255, 183, 3, 0.4);
            margin: 1rem;
        }

        .welcome-btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 6px 20px rgba(255, 183, 3, 0.6);
            background: linear-gradient(135deg, #ff9e1b 0%, #ffb703 100%);
        }

        .welcome-message {
            background: white;
            color: #1e3c72;
            padding: 2rem;
            border-radius: 10px;
            margin-top: 2rem;
            font-size: 1.2rem;
            font-weight: 500;
            box-shadow: 0 6px 15px rgba(0, 0, 0, 0.2);
            display: none;
        }

        .welcome-message.show {
            display: block;
            animation: slideUp 0.5s ease;
        }

        @keyframes slideUp {
            from {
                opacity: 0;
                transform: translateY(20px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        /* ===== ABOUT SECTION ===== */
        #about {
            padding: 4rem 2rem;
            min-height: 100vh;
            background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
        }

        .section-container {
            max-width: 1000px;
            margin: 0 auto;
        }

        .section-title {
            font-size: 2.5rem;
            color: #1e3c72;
            text-align: center;
            margin-bottom: 3rem;
            font-weight: bold;
            text-shadow: 1px 1px 2px rgba(0, 0, 0, 0.1);
        }

        .about-content {
            background: white;
            padding: 3rem;
            border-radius: 10px;
            box-shadow: 0 6px 15px rgba(0, 0, 0, 0.1);
            border-left: 5px solid #667eea;
        }

        .about-content p {
            margin: 1.5rem 0;
            font-size: 1.1rem;
            line-height: 1.8;
            color: #555;
        }

        .highlight {
            color: #7e22ce;
            font-weight: bold;
        }

        /* ===== COURSES SECTION ===== */
        #courses {
            padding: 4rem 2rem;
            min-height: 100vh;
            background: linear-gradient(135deg, #ffeaa7 0%, #fab1a0 50%, #ff7675 100%);
        }

        .courses-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
            max-width: 1200px;
            margin: 0 auto;
        }

        .course-card {
            background: white;
            padding: 2rem;
            border-radius: 10px;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
            transition: all 0.3s ease;
            border-top: 4px solid #667eea;
            position: relative;
            overflow: hidden;
        }

        .course-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.3), transparent);
            transition: left 0.5s;
        }

        .course-card:hover::before {
            left: 100%;
        }

        .course-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 8px 20px rgba(0, 0, 0, 0.15);
        }

        .course-icon {
            font-size: 3rem;
            margin-bottom: 1rem;
        }

        .course-title {
            font-size: 1.5rem;
            color: #1e3c72;
            margin-bottom: 1rem;
            font-weight: bold;
        }

        .course-description {
            color: #666;
            line-height: 1.6;
            margin-bottom: 1rem;
        }

        .course-duration {
            color: #7e22ce;
            font-weight: bold;
            font-size: 0.95rem;
        }

        /* ===== CONTACT SECTION ===== */
        #contact {
            padding: 4rem 2rem;
            min-height: 100vh;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        }

        .contact-container {
            max-width: 600px;
            margin: 0 auto;
            background: white;
            padding: 3rem;
            border-radius: 10px;
            box-shadow: 0 8px 25px rgba(0, 0, 0, 0.2);
        }

        .contact-title {
            font-size: 2.5rem;
            color: #1e3c72;
            text-align: center;
            margin-bottom: 2rem;
            font-weight: bold;
        }

        .form-group {
            margin-bottom: 1.5rem;
        }

        .form-group label {
            display: block;
            margin-bottom: 0.5rem;
            color: #1e3c72;
            font-weight: 600;
        }

        .form-group input,
        .form-group textarea {
            width: 100%;
            padding: 0.75rem;
            border: 2px solid #ddd;
            border-radius: 5px;
            font-family: inherit;
            font-size: 1rem;
            transition: all 0.3s ease;
        }

        .form-group input:focus,
        .form-group textarea:focus {
            outline: none;
            border-color: #667eea;
            box-shadow: 0 0 10px rgba(102, 126, 234, 0.3);
        }

        .form-group textarea {
            resize: vertical;
            min-height: 120px;
        }

        .submit-btn {
            width: 100%;
            padding: 1rem;
            background: linear-gradient(135deg, #ffb703 0%, #ff9e1b 100%);
            color: #1e3c72;
            border: none;
            font-size: 1.1rem;
            font-weight: bold;
            border-radius: 5px;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(255, 183, 3, 0.4);
        }

        .submit-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(255, 183, 3, 0.6);
        }

        .submit-btn:active {
            transform: translateY(0);
        }

        .error-message {
            color: #e74c3c;
            font-size: 0.9rem;
            margin-top: 0.3rem;
            display: none;
        }

        .error-message.show {
            display: block;
        }

        .form-group.has-error input,
        .form-group.has-error textarea {
            border-color: #e74c3c;
            background-color: #fadbd8;
        }

        /* ===== FOOTER ===== */
        footer {
            background: #1e3c72;
            color: white;
            text-align: center;
            padding: 2rem;
            margin-top: 3rem;
        }

        /* ===== RESPONSIVE DESIGN FOR MOBILE ===== */
        @media (max-width: 768px) {
            /* Header adjustments */
            .header-container {
                padding: 1rem;
            }

            .school-name {
                font-size: 1.3rem;
                flex: 1;
            }

            nav {
                width: 100%;
                margin-top: 1rem;
            }

            nav ul {
                display: none;
                gap: 0;
                flex-direction: column;
            }

            nav ul.active {
                display: flex;
            }

            nav a {
                display: block;
                padding: 0.8rem 1rem;
                border-radius: 0;
                margin: 0.5rem 0;
            }

            .menu-toggle {
                display: block;
            }

            /* Welcome title size */
            .welcome-title {
                font-size: 2rem;
            }

            .welcome-subtitle {
                font-size: 1rem;
            }

            /* Section title size */
            .section-title {
                font-size: 1.8rem;
            }

            /* About content */
            .about-content {
                padding: 1.5rem;
            }

            .about-content p {
                font-size: 1rem;
            }

            /* Courses grid */
            .courses-grid {
                grid-template-columns: 1fr;
                gap: 1.5rem;
            }

            /* Contact form */
            .contact-container {
                padding: 1.5rem;
            }

            .contact-title {
                font-size: 1.8rem;
            }

            /* Sections padding */
            #home,
            #about,
            #courses,
            #contact {
                padding: 2rem 1rem;
            }
        }

        @media (max-width: 480px) {
            .welcome-title {
                font-size: 1.5rem;
            }

            .welcome-btn {
                padding: 0.8rem 1.5rem;
                font-size: 1rem;
            }

            .section-title {
                font-size: 1.5rem;
                margin-bottom: 2rem;
            }

            .course-card {
                padding: 1.5rem;
            }

            nav a {
                font-size: 0.95rem;
            }
        }
    </style>
</head>
<body>

<!-- ===== HEADER AND NAVIGATION ===== -->
<header>
    <div class="header-container">
        <div class="school-name">🎓 Bihar Public School</div>
        <button class="menu-toggle" id="menuToggle">☰</button>
        <nav id="navbar">
            <ul id="navMenu">
                <li><a href="#" data-section="home">Home</a></li>
                <li><a href="#" data-section="about">About</a></li>
                <li><a href="#" data-section="courses">Courses</a></li>
                <li><a href="#" data-section="contact">Contact</a></li>
            </ul>
        </nav>
    </div>
</header>

<!-- ===== HOME SECTION ===== -->
<section id="home" class="active">
    <div class="banner">
        <h1 class="welcome-title">Welcome to Bihar Public School</h1>
        <p class="welcome-subtitle">Building Bright Futures, One Student at a Time</p>
        <button class="welcome-btn" id="welcomeBtn">Discover Our School</button>
    </div>
    <div class="welcome-message" id="welcomeMessage">
        🌟 Welcome to Bihar Public School! We are committed to providing quality education and developing well-rounded individuals. Join us in our journey towards excellence! 🌟
    </div>
</section>

<!-- ===== ABOUT SECTION ===== -->
<section id="about">
    <div class="section-container">
        <h2 class="section-title">About Bihar Public School</h2>
        <div class="about-content">
            <p>
                <span class="highlight">Bihar Public School</span> is a premier educational institution dedicated to nurturing young minds and fostering academic excellence. Since its establishment, we have been committed to providing world-class education with a focus on holistic development.
            </p>
            <p>
                Our experienced faculty members use modern teaching methodologies to engage students and encourage critical thinking. We believe in creating an inclusive, supportive environment where every student can thrive and reach their full potential.
            </p>
            <p>
                With state-of-the-art facilities including well-equipped classrooms, computer labs, science laboratories, and sports grounds, we ensure that our students have access to the best learning resources. Our curriculum is designed to blend traditional values with contemporary education approaches.
            </p>
            <p>
                We emphasize not only academic achievement but also the development of character, leadership qualities, and social responsibility. Our goal is to prepare students to become responsible citizens and successful professionals in an ever-changing world.
            </p>
        </div>
    </div>
</section>

<!-- ===== COURSES SECTION ===== -->
<section id="courses">
    <div class="section-container">
        <h2 class="section-title">Our Courses & Programs</h2>
        <div class="courses-grid">
            <!-- Course 1 -->
            <div class="course-card">
                <div class="course-icon">📚</div>
                <h3 class="course-title">Science & Technology</h3>
                <p class="course-description">
                    Explore the wonders of science through hands-on experiments, interactive lessons, and modern laboratory facilities. Our science curriculum covers Physics, Chemistry, and Biology.
                </p>
                <p class="course-duration">Duration: 2-4 Years</p>
            </div>

            <!-- Course 2 -->
            <div class="course-card">
                <div class="course-icon">✏️</div>
                <h3 class="course-title">Mathematics & Logic</h3>
                <p class="course-description">
                    Master the fundamentals of mathematics with problem-solving and logical reasoning. Our expert teachers help students excel in all mathematical concepts from basic to advanced.
                </p>
                <p class="course-duration">Duration: 2-4 Years</p>
            </div>

            <!-- Course 3 -->
            <div class="course-card">
                <div class="course-icon">🌍</div>
                <h3 class="course-title">Languages & Social Studies</h3>
                <p class="course-description">
                    Learn multiple languages including English, Hindi, and Sanskrit. Develop a deep understanding of history, geography, civics, and cultural heritage of India and the world.
                </p>
                <p class="course-duration">Duration: 2-4 Years</p>
            </div>

            <!-- Course 4 -->
            <div class="course-card">
                <div class="course-icon">🎨</div>
                <h3 class="course-title">Arts & Extracurriculars</h3>
                <p class="course-description">
                    Develop creative skills through painting, music, dance, drama, and sports. Our extracurricular programs help students discover their talents and build confidence.
                </p>
                <p class="course-duration">Duration: Ongoing</p>
            </div>

            <!-- Course 5 -->
            <div class="course-card">
                <div class="course-icon">💻</div>
                <h3 class="course-title">Computer Science</h3>
                <p class="course-description">
                    Master programming languages, web development, and digital literacy. Our computer labs are equipped with the latest technology to prepare students for the digital age.
                </p>
                <p class="course-duration">Duration: 2-4 Years</p>
            </div>

            <!-- Course 6 -->
            <div class="course-card">
                <div class="course-icon">⚽</div>
                <h3 class="course-title">Sports & Physical Education</h3>
                <p class="course-description">
                    Promote physical fitness and teamwork through various sports activities including cricket, football, volleyball, badminton, and athletics competitions.
                </p>
                <p class="course-duration">Duration: Ongoing</p>
            </div>
        </div>
    </div>
</section>

<!-- ===== CONTACT SECTION ===== -->
<section id="contact">
    <div class="contact-container">
        <h2 class="contact-title">Get In Touch</h2>
        <form id="contactForm">
            <!-- Name Input -->
            <div class="form-group">
                <label for="name">Full Name *</label>
                <input type="text" id="name" name="name" placeholder="Enter your full name" required>
                <span class="error-message" id="nameError"></span>
            </div>

            <!-- Email Input -->
            <div class="form-group">
                <label for="email">Email Address *</label>
                <input type="email" id="email" name="email" placeholder="Enter your email address" required>
                <span class="error-message" id="emailError"></span>
            </div>

            <!-- Message Input -->
            <div class="form-group">
                <label for="message">Message *</label>
                <textarea id="message" name="message" placeholder="Write your message here..." required></textarea>
                <span class="error-message" id="messageError"></span>
            </div>

            <!-- Submit Button -->
            <button type="submit" class="submit-btn">Send Message</button>
        </form>
    </div>
</section>

<!-- ===== FOOTER ===== -->
<footer>
    <p>&copy; 2026 Bihar Public School. All Rights Reserved. | Building Tomorrow's Leaders Today</p>
</footer>

<!-- ===== JAVASCRIPT ===== -->
<script>
    // ===== SECTION NAVIGATION =====
    // Get all navigation links
    const navLinks = document.querySelectorAll('nav a');
    const sections = document.querySelectorAll('section');
    const navMenu = document.getElementById('navMenu');
    const menuToggle = document.getElementById('menuToggle');

    // Add click event to navigation links
    navLinks.forEach(link => {
        link.addEventListener('click', (e) => {
            e.preventDefault();
            
            // Get the section ID from data attribute
            const sectionId = link.getAttribute('data-section');
            
            // Remove active class from all sections
            sections.forEach(section => {
                section.classList.remove('active');
            });
            
            // Add active class to clicked section
            document.getElementById(sectionId).classList.add('active');
            
            // Close mobile menu after clicking
            navMenu.classList.remove('active');
            menuToggle.textContent = '☰';
            
            // Scroll to top
            window.scrollTo(0, 0);
        });
    });

    // ===== MOBILE MENU TOGGLE =====
    menuToggle.addEventListener('click', () => {
        navMenu.classList.toggle('active');
        menuToggle.textContent = navMenu.classList.contains('active') ? '✕' : '☰';
    });

    // ===== WELCOME BUTTON FUNCTIONALITY =====
    const welcomeBtn = document.getElementById('welcomeBtn');
    const welcomeMessage = document.getElementById('welcomeMessage');

    welcomeBtn.addEventListener('click', () => {
        // Toggle the welcome message display
        welcomeMessage.classList.toggle('show');
        
        // Scroll to message
        if (welcomeMessage.classList.contains('show')) {
            setTimeout(() => {
                welcomeMessage.scrollIntoView({ behavior: 'smooth', block: 'nearest' });
            }, 100);
        }
    });

    // ===== FORM VALIDATION AND SUBMISSION =====
    const contactForm = document.getElementById('contactForm');
    const nameInput = document.getElementById('name');
    const emailInput = document.getElementById('email');
    const messageInput = document.getElementById('message');
    
    const nameError = document.getElementById('nameError');
    const emailError = document.getElementById('emailError');
    const messageError = document.getElementById('messageError');

    // Function to validate email format
    function isValidEmail(email) {
        const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
        return emailRegex.test(email);
    }

    // Function to clear error message
    function clearError(input, errorElement) {
        input.parentElement.classList.remove('has-error');
        errorElement.classList.remove('show');
        errorElement.textContent = '';
    }

    // Function to show error message
    function showError(input, errorElement, message) {
        input.parentElement.classList.add('has-error');
        errorElement.classList.add('show');
        errorElement.textContent = message;
    }

    // Clear errors on input focus
    nameInput.addEventListener('focus', () => clearError(nameInput, nameError));
    emailInput.addEventListener('focus', () => clearError(emailInput, emailError));
    messageInput.addEventListener('focus', () => clearError(messageInput, messageError));

    // Form submission
    contactForm.addEventListener('submit', (e) => {
        e.preventDefault();
        
        let isValid = true;

        // Validate name field
        if (nameInput.value.trim() === '') {
            showError(nameInput, nameError, 'Please enter your name');
            isValid = false;
        } else {
            clearError(nameInput, nameError);
        }

        // Validate email field
        if (emailInput.value.trim() === '') {
            showError(emailInput, emailError, 'Please enter your email address');
            isValid = false;
        } else if (!isValidEmail(emailInput.value.trim())) {
            showError(emailInput, emailError, 'Please enter a valid email address');
            isValid = false;
        } else {
            clearError(emailInput, emailError);
        }

        // Validate message field
        if (messageInput.value.trim() === '') {
            showError(messageInput, messageError, 'Please enter your message');
            isValid = false;
        } else if (messageInput.value.trim().length < 10) {
            showError(messageInput, messageError, 'Message should be at least 10 characters long');
            isValid = false;
        } else {
            clearError(messageInput, messageError);
        }

        // If all fields are valid, show success message
        if (isValid) {
            // Show success alert
            alert(`Thank you for contacting us, ${nameInput.value}! 🎉\n\nWe have received your message and will get back to you soon.\n\nEmail: ${emailInput.value}\nMessage: ${messageInput.value.substring(0, 50)}...`);
            
            // Reset form
            contactForm.reset();
            
            // Remove any error styling
            clearError(nameInput, nameError);
            clearError(emailInput, emailError);
            clearError(messageInput, messageError);
        }
    });

    // ===== INTERACTIVE FEATURES =====
    // Add some smooth scroll behavior
    document.querySelectorAll('a[data-section]').forEach(anchor => {
        anchor.addEventListener('click', function (e) {
            e.preventDefault();
            const target = document.querySelector(this.getAttribute('href'));
            if (target) {
                target.scrollIntoView({ behavior: 'smooth' });
            }
        });
    });

    // Log helpful message in console for developers
    console.log('Welcome to Bihar Public School Website! 🎓');
    console.log('This is a beginner-friendly, responsive school website.');
    console.log('Features: Navigation, Form Validation, Interactive Elements, Mobile Responsive');
</script>

</body>
</html>
