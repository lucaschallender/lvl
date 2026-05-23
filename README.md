<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>LevelLine Construction | Central Kentucky</title>
  <meta name="description" content="Professional construction services in Central Kentucky. Tile work, home remodels, and new construction.">
  <style>
    :root {
      --navy: #0A2540;
      --accent: #FF6200;
    }
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body {
      font-family: 'Segoe UI', system-ui, sans-serif;
      line-height: 1.6;
      color: #333;
    }
    header {
      background: var(--navy);
      color: white;
      padding: 1rem 5%;
      position: fixed;
      width: 100%;
      top: 0;
      z-index: 100;
    }
    nav {
      display: flex;
      justify-content: space-between;
      align-items: center;
      max-width: 1200px;
      margin: 0 auto;
    }
    .logo {
      display: flex;
      align-items: center;
      font-weight: bold;
      font-size: 1.5rem;
    }
    .hero {
      background: linear-gradient(rgba(10,37,64,0.85), rgba(10,37,64,0.85)), url('https://images.unsplash.com/photo-1581578731548-7b7f0c8f8e8f') center/cover no-repeat;
      height: 100vh;
      display: flex;
      align-items: center;
      color: white;
      text-align: center;
      padding-top: 80px;
    }
    .container {
      max-width: 1200px;
      margin: 0 auto;
      padding: 0 5%;
    }
    h1 { font-size: 3.5rem; margin-bottom: 1rem; }
    h2 { font-size: 2.5rem; margin-bottom: 1.5rem; color: var(--navy); }
    .btn {
      display: inline-block;
      background: var(--accent);
      color: white;
      padding: 14px 32px;
      border-radius: 6px;
      text-decoration: none;
      font-weight: bold;
      margin-top: 1.5rem;
    }
    section { padding: 100px 0; }
    .services { background: #f8f9fa; }
    .card {
      background: white;
      padding: 2rem;
      border-radius: 8px;
      box-shadow: 0 4px 15px rgba(0,0,0,0.1);
      margin-bottom: 2rem;
    }
    footer {
      background: var(--navy);
      color: white;
      text-align: center;
      padding: 3rem 0;
    }
  </style>
</head>
<body>

  <header>
    <nav>
      <div class="logo">
        LevelLine<br>Construction
      </div>
      <div>
        <a href="#services" style="color:white; margin:0 15px; text-decoration:none;">Services</a>
        <a href="#about" style="color:white; margin:0 15px; text-decoration:none;">About</a>
        <a href="#contact" style="color:white; margin:0 15px; text-decoration:none;">Contact</a>
      </div>
    </nav>
  </header>

  <section class="hero">
    <div class="container">
      <h1>Built with Precision</h1>
      <p style="font-size:1.4rem; max-width:700px; margin:0 auto 2rem;">Tile work • Home Remodels • New Construction</p>
      <p style="font-size:1.2rem;">Central Kentucky's trusted construction partner</p>
      <a href="#contact" class="btn">Get a Free Quote</a>
    </div>
  </section>

  <section id="services" class="services">
    <div class="container">
      <h2 style="text-align:center;">Our Services</h2>
      <div style="display:grid; grid-template-columns:repeat(auto-fit, minmax(300px,1fr)); gap:2rem;">
        <div class="card">
          <h3>Tile & Specialty Work</h3>
          <p>Expert tile installation for floors, walls, showers, and backsplashes. Precision and quality guaranteed.</p>
        </div>
        <div class="card">
          <h3>Home Remodels</h3>
          <p>Kitchens, bathrooms, basements, and full home renovations. From concept to completion.</p>
        </div>
        <div class="card">
          <h3>New Construction</h3>
          <p>Custom homes and additions built with integrity and attention to detail.</p>
        </div>
      </div>
    </div>
  </section>

  <section id="about">
    <div class="container">
      <h2 style="text-align:center;">About LevelLine Construction</h2>
      <p style="max-width:800px; margin:2rem auto; text-align:center; font-size:1.1rem;">
        Starting with expert tile installation and growing into full-service construction, 
        LevelLine Construction is committed to quality craftsmanship and customer satisfaction 
        across Central Kentucky.
      </p>
    </div>
  </section>

  <section id="contact" style="background:#0A2540; color:white;">
    <div class="container">
      <h2 style="text-align:center; color:white;">Get In Touch</h2>
      <p style="text-align:center; margin-bottom:3rem;">Ready to start your project? Contact us today.</p>
      
      <form style="max-width:600px; margin:0 auto;">
        <input type="text" placeholder="Your Name" style="width:100%; padding:12px; margin:10px 0; border-radius:6px; border:none;">
        <input type="email" placeholder="Email Address" style="width:100%; padding:12px; margin:10px 0; border-radius:6px; border:none;">
        <input type="tel" placeholder="Phone Number" style="width:100%; padding:12px; margin:10px 0; border-radius:6px; border:none;">
        <textarea placeholder="Tell us about your project..." rows="5" style="width:100%; padding:12px; margin:10px 0; border-radius:6px; border:none;"></textarea>
        <button type="submit" style="width:100%; padding:14px; background:#FF6200; color:white; border:none; border-radius:6px; font-weight:bold; cursor:pointer;">Send Message</button>
      </form>
    </div>
  </section>

  <footer>
    <div class="container">
      <p><strong>LevelLine Construction</strong> • Central Kentucky</p>
      <p>© 2026 All Rights Reserved</p>
    </div>
  </footer>

</body>
</html>