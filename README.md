# Week 2 Project: Build the charity: water Landing Page
To get started, create a new Codespace from this repo.

In this Project, you’ll transform your Canva mockup into a fully functional landing page using HTML and CSS. This is your chance to take your creative concept — with your brand visuals, your messaging, and your imagery — and make it real. You'll build a site that not only looks great, but also educates, inspires, and drives action.

With help from AI to jumpstart your layout, you'll focus on structuring your content, applying your brand style, and creating a polished final product that reflects your vision. By the end of this Project, you’ll have a live, interactive page deployed to the web. You can share this work when you want to showcase your technical skills and your passion for digital storytelling. 

## charity: water Brand Colors & Fonts

### Primary Colors:
- Yellow:     `#FFC907`
- Blue:       `#2E9DF7`

### Secondary Colors:
- Light Blue: `#8BD1CB`
- Green:      `#4FCB53`
- Orange:     `#FF902A`
- Red:        `#F5402C`
- Dark Green: `#159A48`
- Pink:       `#F16061`

### Fonts:
- Proxima Nova
- Avenir
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Charity Water Landing Page</title>
  <style>
    /* General reset */
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: Arial, sans-serif;
      line-height: 1.6;
      color: #333;
    }

    header {
      background: url("https://via.placeholder.com/1500x700") no-repeat center center/cover;
      color: white;
      text-align: center;
      padding: 120px 20px;
    }

    header h1 {
      font-size: 2.5rem;
      margin-bottom: 20px;
    }

    header p {
      font-size: 1.2rem;
      margin-bottom: 30px;
    }

    .btn {
      background: #0077cc;
      color: white;
      padding: 15px 30px;
      text-decoration: none;
      border-radius: 5px;
      font-weight: bold;
      transition: background 0.3s ease;
    }

    .btn:hover {
      background: #005fa3;
    }

    section {
      padding: 60px 20px;
      text-align: center;
    }

    section h2 {
      font-size: 2rem;
      margin-bottom: 20px;
      color: #0077cc;
    }

    section p {
      max-width: 700px;
      margin: 0 auto;
      font-size: 1.1rem;
    }

    footer {
      background: #f4f4f4;
      text-align: center;
      padding: 20px;
      margin-top: 40px;
      font-size: 0.9rem;
    }
  </style>
</head>
<body>
  <!-- Hero Section -->
  <header>
    <h1>From gallons to glasses, clean water will reach all classes.</h1>
    <p>Every dollar helps fund real systems, not just slogans – see the change you make.</p>
    <a href="#donate" class="btn">Donate Now</a>
  </header>

  <!-- Mission Section -->
  <section id="mission">
    <h2>Our Mission</h2>
    <p>
      We are dedicated to providing sustainable access to clean and safe drinking water. 
      With your help, we can create real systems that impact lives and communities.
    </p>
  </section>

  <!-- Placeholder Image/Story Section -->
  <section>
    <h2>See the Impact</h2>
    <img src="https://via.placeholder.com/1000x400" alt="Impact image" style="width:100%; border-radius:8px;">
    <p style="margin-top:20px;">
      Your support directly contributes to wells, filtration systems, and community training. 
      Together, we turn donations into lasting solutions.
    </p>
  </section>

  <!-- Footer -->
  <footer>
    <p>&copy; 2025 Charity Water Project | All Rights Reserved</p>
  </footer>
</body>
</html>
