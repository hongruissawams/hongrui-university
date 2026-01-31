<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Hongrui University</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />

  <!-- Google Fonts -->
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600&family=Space+Grotesk:wght@400;600&display=swap" rel="stylesheet">

  <style>
    body {
      margin: 0;
      font-family: 'Inter', sans-serif;
      background: radial-gradient(circle at top, #0b0e1a, #05070f);
      color: #ffffff;
      line-height: 1.6;
    }

    header {
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      text-align: center;
      padding: 40px;
    }

    h1 {
      font-family: 'Space Grotesk', sans-serif;
      font-size: 3.2rem;
      margin-bottom: 10px;
      letter-spacing: 1px;
    }

    h2 {
      font-family: 'Space Grotesk', sans-serif;
      font-size: 2rem;
      margin-bottom: 10px;
      color: #00f0ff;
    }

    p {
      max-width: 700px;
      margin: auto;
      opacity: 0.9;
    }

    .glow-btn {
      display: inline-block;
      margin-top: 30px;
      padding: 14px 36px;
      border-radius: 40px;
      background: linear-gradient(135deg, #00f0ff, #8a5cff);
      color: #000;
      font-weight: 600;
      text-decoration: none;
      box-shadow: 0 0 25px rgba(0,240,255,0.6);
      transition: transform 0.3s ease;
    }

    .glow-btn:hover {
      transform: scale(1.05);
    }

    section {
      padding: 80px 20px;
      text-align: center;
    }

    .cards {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 30px;
      max-width: 1000px;
      margin: 40px auto 0;
    }

    .card {
      background: rgba(255,255,255,0.05);
      border: 1px solid rgba(255,255,255,0.1);
      border-radius: 20px;
      padding: 30px;
      backdrop-filter: blur(10px);
    }

    footer {
      padding: 40px 20px;
      text-align: center;
      font-size: 0.9rem;
      opacity: 0.6;
    }
  </style>
</head>

<body>

<header>
  <div>
    <h1>Hongrui University</h1>
    <p>Education Beyond Reality — A Global Metaverse University for the Digital Future</p>
    <a class="glow-btn" href="#campus">Enter Virtual Campus</a>
  </div>
</header>

<section>
  <h2>About Hongrui University</h2>
  <p>
    Hongrui University is a next-generation metaverse institution dedicated to immersive,
    borderless education. We combine virtual reality, artificial intelligence,
    and global collaboration to redefine how knowledge is created and shared.
  </p>
</section>

<section id="campus">
  <h2>Virtual Campus</h2>
  <p>
    Our campus exists beyond physical boundaries — a digital world where students
    attend lectures, collaborate, and innovate in fully immersive environments.
  </p>

  <div class="cards">
    <div class="card">
      <h3>Immersive Classrooms</h3>
      <p>Attend lectures in 3D virtual spaces designed for focus and interaction.</p>
    </div>
    <div class="card">
      <h3>Global Community</h3>
      <p>Connect with students and faculty from around the world in real time.</p>
    </div>
    <div class="card">
      <h3>Future-Driven Research</h3>
      <p>Explore AI, metaverse systems, and digital innovation.</p>
    </div>
  </div>
</section>

<section>
  <h2>Academic Programs</h2>
  <p>
    Digital Science · Artificial Intelligence · Metaverse Engineering · Virtual Business · Global Studies
  </p>
</section>

<section>
  <h2>Admissions</h2>
  <p>
    Enrollment is fully online. Students join Hongrui University from anywhere in the world
    and begin their academic journey inside the metaverse.
  </p>
  <a class="glow-btn" href="#">Apply Now</a>
</section>

<footer>
  © 2026 Hongrui University · Metaverse Education Initiative
</footer>

</body>
</html>
