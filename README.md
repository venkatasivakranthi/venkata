<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Venkata Siva Kranthi | Portfolio</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            scroll-behavior: smooth;
        }

        body {
            background-color: #0f172a;
            color: #f8fafc;
            line-height: 1.6;
        }

        /* Navigation */
        header {
            background-color: #1e293b;
            padding: 1rem 5%;
            position: sticky;
            top: 0;
            z-index: 1000;
            display: flex;
            justify-content: space-between;
            align-items: center;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.3);
        }

        .logo {
            font-size: 1.4rem;
            font-weight: bold;
            color: #38bdf8;
            text-decoration: none;
        }

        nav a {
            color: #cbd5e1;
            text-decoration: none;
            margin-left: 1.5rem;
            font-weight: 500;
            transition: color 0.3s;
        }

        nav a:hover {
            color: #38bdf8;
        }

        /* Hero Section */
        .hero {
            min-height: 85vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            padding: 2rem 5%;
            background: linear-gradient(135deg, #0f172a 0%, #1e293b 100%);
        }

        .hero h1 {
            font-size: 2.8rem;
            margin-bottom: 0.5rem;
            color: #ffffff;
        }

        .hero h1 span {
            color: #38bdf8;
        }

        .hero p {
            font-size: 1.2rem;
            color: #94a3b8;
            max-width: 650px;
            margin-bottom: 1.8rem;
        }

        .btn {
            display: inline-block;
            background-color: #38bdf8;
            color: #0f172a;
            padding: 0.8rem 1.8rem;
            border-radius: 6px;
            text-decoration: none;
            font-weight: bold;
            transition: background-color 0.3s, transform 0.2s;
        }

        .btn:hover {
            background-color: #0284c7;
            color: #ffffff;
            transform: translateY(-2px);
        }

        /* Sections General */
        section {
            padding: 4rem 10%;
        }

        h2 {
            font-size: 2rem;
            margin-bottom: 1.5rem;
            text-align: center;
            color: #38bdf8;
        }

        /* About & Education */
        .card {
            background-color: #1e293b;
            padding: 2rem;
            border-radius: 10px;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
            margin-bottom: 1.5rem;
        }

        .card h3 {
            color: #ffffff;
            margin-bottom: 0.5rem;
        }

        .card .subtitle {
            color: #38bdf8;
            font-weight: 600;
            margin-bottom: 0.8rem;
            display: block;
        }

        /* Skills Grid */
        .skills-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
            gap: 1rem;
            text-align: center;
        }

        .skill-box {
            background-color: #1e293b;
            padding: 1.2rem;
            border-radius: 8px;
            border: 1px solid #334155;
            font-weight: 600;
            transition: border-color 0.3s, transform 0.2s;
        }

        .skill-box:hover {
            border-color: #38bdf8;
            transform: translateY(-3px);
        }

        /* Projects Grid */
        .projects-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 1.5rem;
        }

        .project-card {
            background-color: #1e293b;
            padding: 1.8rem;
            border-radius: 10px;
            border-top: 4px solid #38bdf8;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
        }

        .project-card h3 {
            margin-bottom: 0.6rem;
        }

        .project-card p {
            color: #94a3b8;
            font-size: 0.95rem;
            margin-bottom: 1rem;
        }

        .tag {
            display: inline-block;
            background-color: #0f172a;
            color: #38bdf8;
            padding: 0.25rem 0.6rem;
            border-radius: 4px;
            font-size: 0.8rem;
            margin-right: 0.4rem;
        }

        /* Contact */
        .contact-info {
            text-align: center;
        }

        .contact-info p {
            margin-bottom: 1rem;
            color: #cbd5e1;
        }

        /* Footer */
        footer {
            background-color: #1e293b;
            text-align: center;
            padding: 1.5rem;
            color: #94a3b8;
            font-size: 0.9rem;
            margin-top: 2rem;
        }

        @media (max-width: 768px) {
            .hero h1 {
                font-size: 2.1rem;
            }
            section {
                padding: 3rem 5%;
            }
            nav {
                display: none;
            }
        }
    </style>
</head>
<body>

    <!-- Navbar -->
    <header>
        <a href="#" class="logo">VSK.</a>
        <nav>
            <a href="#about">About</a>
            <a href="#education">Education</a>
            <a href="#skills">Skills</a>
            <a href="#projects">Projects</a>
            <a href="#contact">Contact</a>
        </nav>
    </header>

    <!-- Hero Section -->
    <section class="hero">
        <h1>Hi, I'm <span>Venkata Siva Kranthi</span></h1>
        <p>Computer Science & Design (CSD) Student at NRI University | Aspiring Software Developer & Problem Solver</p>
        <a href="#projects" class="btn">View My Work</a>
    </section>

    <!-- About Section -->
    <section id="about">
        <h2>About Me</h2>
        <div class="card">
            <p>
                Hello! I am <strong>Venkata Siva Kranthi</strong>, currently pursuing my undergraduate degree in the 
                <strong>Computer Science and Design (CSD)</strong> branch at <strong>NRI University</strong>. 
                I am passionate about programming, data structures, web development, and building user-friendly software solutions. 
                I enjoy solving coding challenges and continuously expanding my technical skill set.
            </p>
        </div>
    </section>

    <!-- Education Section -->
    <section id="education">
        <h2>Education</h2>
        <div class="card">
            <h3>B.Tech in Computer Science & Design (CSD)</h3>
            <span class="subtitle">NRI University | Pursuing</span>
            <p>Focusing on core computer science fundamentals, algorithms, UI/UX design principles, Python programming, and web technologies.</p>
        </div>
    </section>

    <!-- Skills Section -->
    <section id="skills">
        <h2>Technical Skills</h2>
        <div class="skills-grid">
            <div class="skill-box">Python</div>
            <div class="skill-box">HTML5 & CSS3</div>
            <div class="skill-box">JavaScript</div>
            <div class="skill-box">C Programming</div>
            <div class="skill-box">Data Structures</div>
            <div class="skill-box">UI/UX Design</div>
            <div class="skill-box">Problem Solving</div>
            <div class="skill-box">Git & GitHub</div>
        </div>
    </section>

    <!-- Projects Section -->
    <section id="projects">
        <h2>Projects</h2>
        <div class="projects-grid">
            <div class="project-card">
                <h3>Temperature Converter Utility</h3>
                <p>A clean Python CLI tool that converts temperatures between Celsius and Fahrenheit with exception handling and test coverage.</p>
                <span class="tag">Python</span>
                <span class="tag">CLI</span>
            </div>
            <div class="project-card">
                <h3>Personal Portfolio Website</h3>
                <p>A responsive single-page portfolio built from scratch to showcase academic background, technical skills, and software projects.</p>
                <span class="tag">HTML</span>
                <span class="tag">CSS</span>
            </div>
            <div class="project-card">
                <h3>Algorithmic Problem Solving</h3>
                <p>Collection of Python solutions covering list comprehensions, regular expressions, and data manipulation challenges.</p>
                <span class="tag">Python</span>
                <span class="tag">Regex</span>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact">
        <h2>Contact Me</h2>
        <div class="card contact-info">
            <p>Interested in collaborating or connecting? Feel free to reach out!</p>
            <p><strong>Email:</strong> venkatasivakranthi@example.com</p>
            <p><strong>Location:</strong> Andhra Pradesh, India</p>
            <a href="mailto:venkatasivakranthi@example.com" class="btn">Send Email</a>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <p>&copy; 2026 Venkata Siva Kranthi | CSD Department, NRI University. All Rights Reserved.</p>
    </footer>

</body>
</html>
