# monkfitnessstudio.github.io
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Monk Fitness Studio – Gym & Lifestyle Fitness Centre</title>
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Raleway:wght@300;400;500;600;700&family=Playfair+Display:ital,wght@0,700;1,400&display=swap" rel="stylesheet">
<style>
  :root {
    --green: #2d6a4f;
    --green-light: #52b788;
    --green-pale: #d8f3dc;
    --green-mid: #40916c;
    --off-white: #f8faf8;
    --dark: #1a1a1a;
    --gray: #555;
    --light-gray: #e8f0e9;
    --gold: #c9a84c;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  html { scroll-behavior: smooth; }

  body {
    font-family: 'Raleway', sans-serif;
    background: var(--off-white);
    color: var(--dark);
    overflow-x: hidden;
  }

  /* ── NAV ── */
  nav {
    position: fixed; top: 0; width: 100%; z-index: 999;
    background: rgba(255,255,255,0.95);
    backdrop-filter: blur(10px);
    border-bottom: 2px solid var(--green-pale);
    display: flex; align-items: center; justify-content: space-between;
    padding: 0.8rem 4rem;
    box-shadow: 0 2px 20px rgba(45,106,79,0.08);
  }
  .nav-logo { display: flex; align-items: center; gap: 0.8rem; }
  .nav-logo img { height: 52px; width: auto; }
  .nav-links { display: flex; gap: 2rem; list-style: none; }
  .nav-links a {
    text-decoration: none; color: var(--dark);
    font-weight: 600; font-size: 0.85rem; letter-spacing: 0.1em;
    text-transform: uppercase;
    transition: color 0.3s;
  }
  .nav-links a:hover { color: var(--green); }
  .nav-cta {
    background: var(--green); color: white;
    padding: 0.6rem 1.5rem; border-radius: 30px;
    text-decoration: none; font-weight: 700;
    font-size: 0.85rem; letter-spacing: 0.08em;
    text-transform: uppercase;
    transition: background 0.3s, transform 0.2s;
  }
  .nav-cta:hover { background: var(--green-mid); transform: translateY(-1px); }

  /* ── HERO ── */
  .hero {
    min-height: 100vh;
    background: linear-gradient(135deg, #0d2818 0%, #1a3a28 40%, #2d6a4f 100%);
    display: flex; align-items: center; justify-content: center;
    text-align: center;
    position: relative; overflow: hidden;
    padding: 6rem 2rem 4rem;
  }
  .hero::before {
    content: '';
    position: absolute; inset: 0;
    background: radial-gradient(ellipse at 70% 50%, rgba(82,183,136,0.15) 0%, transparent 60%),
                radial-gradient(ellipse at 20% 80%, rgba(45,106,79,0.2) 0%, transparent 50%);
  }
  .hero-content { position: relative; z-index: 2; max-width: 800px; }
  .hero-badge {
    display: inline-block;
    background: rgba(82,183,136,0.2);
    border: 1px solid rgba(82,183,136,0.4);
    color: var(--green-light);
    padding: 0.4rem 1.2rem;
    border-radius: 30px;
    font-size: 0.8rem; letter-spacing: 0.2em; text-transform: uppercase;
    font-weight: 600; margin-bottom: 1.5rem;
    animation: fadeUp 0.8s ease both;
  }
  .hero h1 {
    font-family: 'Bebas Neue', sans-serif;
    font-size: clamp(4rem, 10vw, 8rem);
    color: white; line-height: 0.95;
    letter-spacing: 0.05em;
    animation: fadeUp 0.8s ease 0.2s both;
  }
  .hero h1 span { color: var(--green-light); }
  .hero-sub {
    font-size: 1.1rem; color: rgba(255,255,255,0.75);
    margin: 1.5rem 0 2.5rem;
    font-weight: 300; line-height: 1.7;
    animation: fadeUp 0.8s ease 0.4s both;
  }
  .hero-btns {
    display: flex; gap: 1rem; justify-content: center; flex-wrap: wrap;
    animation: fadeUp 0.8s ease 0.6s both;
  }
  .btn-primary {
    background: var(--green-light); color: white;
    padding: 0.9rem 2.5rem; border-radius: 50px;
    text-decoration: none; font-weight: 700;
    font-size: 0.95rem; letter-spacing: 0.05em;
    transition: all 0.3s;
    box-shadow: 0 4px 20px rgba(82,183,136,0.4);
  }
  .btn-primary:hover { background: #40916c; transform: translateY(-2px); box-shadow: 0 8px 30px rgba(82,183,136,0.5); }
  .btn-secondary {
    background: transparent; color: white;
    padding: 0.9rem 2.5rem; border-radius: 50px;
    text-decoration: none; font-weight: 600;
    font-size: 0.95rem; letter-spacing: 0.05em;
    border: 2px solid rgba(255,255,255,0.4);
    transition: all 0.3s;
  }
  .btn-secondary:hover { border-color: white; background: rgba(255,255,255,0.1); }

  .hero-stats {
    display: flex; gap: 3rem; justify-content: center;
    margin-top: 4rem;
    animation: fadeUp 0.8s ease 0.8s both;
  }
  .stat { text-align: center; }
  .stat-num {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 2.8rem; color: var(--green-light);
    line-height: 1;
  }
  .stat-label {
    font-size: 0.75rem; color: rgba(255,255,255,0.6);
    letter-spacing: 0.15em; text-transform: uppercase;
    margin-top: 0.2rem;
  }

  /* ── SECTIONS COMMON ── */
  section { padding: 5rem 2rem; }
  .container { max-width: 1100px; margin: 0 auto; }
  .section-label {
    font-size: 0.75rem; letter-spacing: 0.3em; text-transform: uppercase;
    color: var(--green); font-weight: 700; margin-bottom: 0.5rem;
  }
  .section-title {
    font-family: 'Bebas Neue', sans-serif;
    font-size: clamp(2.5rem, 5vw, 4rem);
    line-height: 1; margin-bottom: 1rem;
  }
  .section-title span { color: var(--green); }
  .section-desc {
    color: var(--gray); font-size: 1rem; line-height: 1.8;
    max-width: 600px; font-weight: 400;
  }

  /* ── ABOUT ── */
  .about { background: white; }
  .about-grid {
    display: grid; grid-template-columns: 1fr 1fr;
    gap: 4rem; align-items: center;
  }
  .about-img-wrap {
    position: relative;
  }
  .about-img-placeholder {
    width: 100%; aspect-ratio: 4/3;
    background: linear-gradient(135deg, var(--green) 0%, var(--green-light) 100%);
    border-radius: 16px;
    display: flex; align-items: center; justify-content: center;
    overflow: hidden;
  }
  .about-img-placeholder img {
    width: 60%; filter: brightness(0) invert(1) opacity(0.3);
  }
  .about-badge {
    position: absolute; bottom: -1.5rem; right: -1.5rem;
    background: var(--green); color: white;
    padding: 1.2rem 1.8rem; border-radius: 12px;
    text-align: center;
    box-shadow: 0 8px 30px rgba(45,106,79,0.3);
  }
  .about-badge-num {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 2.5rem; line-height: 1;
  }
  .about-badge-text { font-size: 0.75rem; letter-spacing: 0.1em; opacity: 0.85; }
  .about-features { margin-top: 2rem; display: flex; flex-direction: column; gap: 1rem; }
  .feature-item {
    display: flex; gap: 1rem; align-items: flex-start;
  }
  .feature-icon {
    width: 44px; height: 44px; flex-shrink: 0;
    background: var(--green-pale);
    border-radius: 10px;
    display: flex; align-items: center; justify-content: center;
    font-size: 1.2rem;
  }
  .feature-text h4 { font-weight: 700; font-size: 0.95rem; margin-bottom: 0.2rem; }
  .feature-text p { font-size: 0.85rem; color: var(--gray); line-height: 1.5; }

  /* ── SERVICES ── */
  .services { background: var(--off-white); }
  .services-header { text-align: center; margin-bottom: 3rem; }
  .services-header .section-desc { margin: 0 auto; }
  .services-grid {
    display: grid; grid-template-columns: repeat(3, 1fr); gap: 1.5rem;
  }
  .service-card {
    background: white; border-radius: 16px;
    padding: 2rem 1.5rem;
    border: 1px solid var(--light-gray);
    transition: all 0.3s;
    position: relative; overflow: hidden;
  }
  .service-card::before {
    content: '';
    position: absolute; bottom: 0; left: 0; right: 0; height: 3px;
    background: linear-gradient(90deg, var(--green), var(--green-light));
    transform: scaleX(0); transform-origin: left;
    transition: transform 0.3s;
  }
  .service-card:hover { transform: translateY(-5px); box-shadow: 0 15px 40px rgba(45,106,79,0.12); }
  .service-card:hover::before { transform: scaleX(1); }
  .service-icon { font-size: 2.2rem; margin-bottom: 1rem; }
  .service-card h3 { font-weight: 700; font-size: 1.05rem; margin-bottom: 0.5rem; }
  .service-card p { font-size: 0.875rem; color: var(--gray); line-height: 1.6; }

  /* ── REVIEWS ── */
  .reviews { background: linear-gradient(180deg, #0d2818 0%, #1a3a28 100%); }
  .reviews .section-label { color: var(--green-light); }
  .reviews .section-title { color: white; }
  .reviews .section-title span { color: var(--green-light); }
  .reviews-header { margin-bottom: 3rem; }
  .reviews-grid {
    display: grid; grid-template-columns: repeat(3, 1fr); gap: 1.5rem;
  }
  .review-card {
    background: rgba(255,255,255,0.06);
    border: 1px solid rgba(82,183,136,0.2);
    border-radius: 16px; padding: 1.8rem;
    transition: all 0.3s;
  }
  .review-card:hover { background: rgba(255,255,255,0.1); transform: translateY(-3px); }
  .review-stars { color: #ffd700; font-size: 0.9rem; margin-bottom: 0.8rem; letter-spacing: 0.1em; }
  .review-text {
    color: rgba(255,255,255,0.85); font-size: 0.9rem;
    line-height: 1.7; margin-bottom: 1.2rem;
    font-style: italic;
  }
  .review-author { display: flex; align-items: center; gap: 0.8rem; }
  .review-avatar {
    width: 40px; height: 40px; border-radius: 50%;
    background: linear-gradient(135deg, var(--green), var(--green-light));
    display: flex; align-items: center; justify-content: center;
    font-weight: 700; color: white; font-size: 0.9rem; flex-shrink: 0;
  }
  .review-name { color: white; font-weight: 600; font-size: 0.9rem; }
  .review-date { color: rgba(255,255,255,0.45); font-size: 0.75rem; }

  /* ── CONTACT ── */
  .contact { background: white; }
  .contact-grid {
    display: grid; grid-template-columns: 1fr 1fr; gap: 4rem; align-items: start;
  }
  .contact-info h3 {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 2rem; margin-bottom: 1.5rem;
  }
  .contact-items { display: flex; flex-direction: column; gap: 1.2rem; }
  .contact-item { display: flex; gap: 1rem; align-items: flex-start; }
  .contact-item-icon {
    width: 46px; height: 46px; flex-shrink: 0;
    background: var(--green-pale); border-radius: 12px;
    display: flex; align-items: center; justify-content: center;
    font-size: 1.2rem;
  }
  .contact-item-text { padding-top: 0.2rem; }
  .contact-item-text strong { display: block; font-size: 0.8rem; letter-spacing: 0.1em; text-transform: uppercase; color: var(--green); margin-bottom: 0.2rem; }
  .contact-item-text span { font-size: 0.95rem; color: var(--dark); line-height: 1.5; }
  .hours-grid { margin-top: 2rem; padding: 1.5rem; background: var(--off-white); border-radius: 12px; }
  .hours-grid h4 { font-weight: 700; margin-bottom: 1rem; font-size: 0.9rem; letter-spacing: 0.1em; text-transform: uppercase; color: var(--green); }
  .hours-row { display: flex; justify-content: space-between; padding: 0.4rem 0; border-bottom: 1px solid var(--light-gray); font-size: 0.9rem; }
  .hours-row:last-child { border-bottom: none; }

  /* FORM */
  .contact-form { background: var(--off-white); border-radius: 20px; padding: 2.5rem; }
  .contact-form h3 { font-family: 'Bebas Neue', sans-serif; font-size: 2rem; margin-bottom: 0.4rem; }
  .contact-form p { color: var(--gray); font-size: 0.9rem; margin-bottom: 2rem; }
  .form-group { margin-bottom: 1.2rem; }
  .form-row { display: grid; grid-template-columns: 1fr 1fr; gap: 1rem; }
  .form-group label {
    display: block; font-size: 0.8rem; font-weight: 700;
    letter-spacing: 0.08em; text-transform: uppercase;
    color: var(--dark); margin-bottom: 0.4rem;
  }
  .form-group input,
  .form-group select,
  .form-group textarea {
    width: 100%; padding: 0.85rem 1rem;
    border: 2px solid var(--light-gray);
    border-radius: 10px; font-family: 'Raleway', sans-serif;
    font-size: 0.95rem; background: white;
    transition: border-color 0.3s, box-shadow 0.3s;
    outline: none;
  }
  .form-group input:focus,
  .form-group select:focus,
  .form-group textarea:focus {
    border-color: var(--green-light);
    box-shadow: 0 0 0 4px rgba(82,183,136,0.1);
  }
  .form-group textarea { resize: vertical; min-height: 110px; }
  .form-submit {
    width: 100%; padding: 1rem;
    background: linear-gradient(135deg, var(--green), var(--green-light));
    color: white; border: none; border-radius: 10px;
    font-family: 'Raleway', sans-serif;
    font-size: 1rem; font-weight: 700; letter-spacing: 0.08em;
    text-transform: uppercase; cursor: pointer;
    transition: all 0.3s;
    box-shadow: 0 4px 20px rgba(45,106,79,0.3);
  }
  .form-submit:hover { transform: translateY(-2px); box-shadow: 0 8px 30px rgba(45,106,79,0.4); }
  .form-success {
    display: none;
    text-align: center; padding: 2rem;
    color: var(--green);
  }
  .form-success .tick { font-size: 3rem; margin-bottom: 1rem; }
  .form-success h4 { font-size: 1.3rem; font-weight: 700; margin-bottom: 0.5rem; }
  .form-success p { color: var(--gray); font-size: 0.9rem; }

  /* ── FOOTER ── */
  footer {
    background: var(--dark); color: rgba(255,255,255,0.7);
    text-align: center; padding: 2.5rem;
    font-size: 0.85rem;
  }
  footer strong { color: var(--green-light); }

  /* ── ANIMATIONS ── */
  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(24px); }
    to   { opacity: 1; transform: translateY(0); }
  }

  /* ── RESPONSIVE ── */
  @media (max-width: 768px) {
    nav { padding: 0.8rem 1.5rem; }
    .nav-links { display: none; }
    .about-grid,
    .contact-grid { grid-template-columns: 1fr; gap: 2rem; }
    .services-grid { grid-template-columns: 1fr; }
    .reviews-grid { grid-template-columns: 1fr; }
    .form-row { grid-template-columns: 1fr; }
    .hero-stats { gap: 1.5rem; }
    .about-badge { display: none; }
  }
</style>
</head>
<body>

<!-- NAV -->
<nav>
  <div class="nav-logo">
    <!-- Replace src below with your actual logo file if hosting locally -->
    <svg width="44" height="44" viewBox="0 0 44 44" fill="none">
      <circle cx="22" cy="22" r="22" fill="#2d6a4f"/>
      <text x="22" y="29" text-anchor="middle" fill="white" font-family="Bebas Neue,serif" font-size="18">MF</text>
    </svg>
    <span style="font-family:'Bebas Neue',sans-serif;font-size:1.3rem;letter-spacing:0.05em;">Monk Fitness</span>
  </div>
  <ul class="nav-links">
    <li><a href="#about">About</a></li>
    <li><a href="#services">Services</a></li>
    <li><a href="#reviews">Reviews</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
  <a href="#contact" class="nav-cta">Join Now</a>
</nav>

<!-- HERO -->
<section class="hero">
  <div class="hero-content">
    <div class="hero-badge">⭐ Best Gym in Guduvancheri</div>
    <h1>MONK<br><span>FITNESS</span><br>STUDIO</h1>
    <p class="hero-sub">Gym & Lifestyle Fitness Centre · Guduvancheri, Tamil Nadu<br>Where discipline meets transformation</p>
    <div class="hero-btns">
      <a href="#contact" class="btn-primary">Start Your Journey</a>
      <a href="#reviews" class="btn-secondary">See Transformations</a>
    </div>
    <div class="hero-stats">
      <div class="stat">
        <div class="stat-num">500+</div>
        <div class="stat-label">Members</div>
      </div>
      <div class="stat">
        <div class="stat-num">5★</div>
        <div class="stat-label">Google Rating</div>
      </div>
      <div class="stat">
        <div class="stat-num">4+</div>
        <div class="stat-label">Years Strong</div>
      </div>
    </div>
  </div>
</section>

<!-- ABOUT -->
<section class="about" id="about">
  <div class="container">
    <div class="about-grid">
      <div class="about-img-wrap">
        <div class="about-img-placeholder">
          <svg width="200" height="200" viewBox="0 0 200 200" fill="none">
            <circle cx="100" cy="70" r="35" fill="rgba(255,255,255,0.15)"/>
            <rect x="60" y="110" width="80" height="60" rx="10" fill="rgba(255,255,255,0.1)"/>
            <rect x="30" y="90" width="25" height="50" rx="6" fill="rgba(255,255,255,0.12)"/>
            <rect x="145" y="90" width="25" height="50" rx="6" fill="rgba(255,255,255,0.12)"/>
          </svg>
        </div>
        <div class="about-badge">
          <div class="about-badge-num">4+</div>
          <div class="about-badge-text">Years of Excellence</div>
        </div>
      </div>
      <div>
        <div class="section-label">About Us</div>
        <h2 class="section-title">Train With<br><span>Purpose</span></h2>
        <p class="section-desc">Monk Fitness Studio is Guduvancheri's most trusted fitness destination. We combine certified expertise with a calm, focused environment — so every member, from beginner to pro, can transform their body and lifestyle.</p>
        <div class="about-features">
          <div class="feature-item">
            <div class="feature-icon">🏆</div>
            <div class="feature-text">
              <h4>Certified & Experienced Trainers</h4>
              <p>Master Boopathy & Coach Cnu bring deep knowledge in strength, cardio, nutrition and body transformation.</p>
            </div>
          </div>
          <div class="feature-item">
            <div class="feature-icon">💪</div>
            <div class="feature-text">
              <h4>World-Class Equipment</h4>
              <p>Latest machines, wide variety for strength and cardio — all well-maintained and clean.</p>
            </div>
          </div>
          <div class="feature-item">
            <div class="feature-icon">🌿</div>
            <div class="feature-text">
              <h4>All Fitness Levels Welcome</h4>
              <p>Whether you're just starting out or a seasoned athlete, we have personalised programs for you.</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- SERVICES -->
<section class="services" id="services">
  <div class="container">
    <div class="services-header">
      <div class="section-label">What We Offer</div>
      <h2 class="section-title">Our <span>Services</span></h2>
      <p class="section-desc">Every programme is personalised to your goals — whether it's losing weight, building muscle, or transforming your lifestyle.</p>
    </div>
    <div class="services-grid">
      <div class="service-card">
        <div class="service-icon">🏋️</div>
        <h3>Personal Training</h3>
        <p>One-on-one sessions with certified trainers tailored entirely to your goals, fitness level, and schedule.</p>
      </div>
      <div class="service-card">
        <div class="service-icon">👥</div>
        <h3>Group Classes</h3>
        <p>Energetic group workouts with diverse training options, perfect for motivation and community spirit.</p>
      </div>
      <div class="service-card">
        <div class="service-icon">🥗</div>
        <h3>Nutrition Coaching</h3>
        <p>Customised diet plans and nutrition guidance that complement your workout for faster, lasting results.</p>
      </div>
      <div class="service-card">
        <div class="service-icon">⚖️</div>
        <h3>Weight Loss Programs</h3>
        <p>Proven programmes that have helped members lose 14–23kg — with real results and real transformations.</p>
      </div>
      <div class="service-card">
        <div class="service-icon">💪</div>
        <h3>Strength & Bodybuilding</h3>
        <p>From beginner strength foundations to advanced bodybuilding — we'll get you there progressively.</p>
      </div>
      <div class="service-card">
        <div class="service-icon">🧘</div>
        <h3>Lifestyle Transformation</h3>
        <p>A holistic approach to fitness — building healthy habits, mindset, and a lifestyle that lasts.</p>
      </div>
    </div>
  </div>
</section>

<!-- REVIEWS -->
<section class="reviews" id="reviews">
  <div class="container">
    <div class="reviews-header">
      <div class="section-label">Google Reviews</div>
      <h2 class="section-title">What Our <span>Members Say</span></h2>
    </div>
    <div class="reviews-grid">

      <div class="review-card">
        <div class="review-stars">★★★★★</div>
        <p class="review-text">"I lost 14kg in just 3 months — from 118kg to 104kg — with professional training and nutrition guidance. The atmosphere and equipment are awesome."</p>
        <div class="review-author">
          <div class="review-avatar">AR</div>
          <div>
            <div class="review-name">Alwar Ranjith</div>
            <div class="review-date">3 years ago</div>
          </div>
        </div>
      </div>

      <div class="review-card">
        <div class="review-stars">★★★★★</div>
        <p class="review-text">"I joined at 98kg in June 2023 — my personal trainer took care of my diet cycle for over a year, and now I'm at 75kg. He taught me so much about fitness and transformation."</p>
        <div class="review-author">
          <div class="review-avatar">SP</div>
          <div>
            <div class="review-name">Sethu Pathy</div>
            <div class="review-date">1 year ago</div>
          </div>
        </div>
      </div>

      <div class="review-card">
        <div class="review-stars">★★★★★</div>
        <p class="review-text">"I've been training here for 5 months. Coach Cnu is very supportive and knowledgeable — always pushes me to improve. I can clearly see positive changes in my fitness and confidence."</p>
        <div class="review-author">
          <div class="review-avatar">SL</div>
          <div>
            <div class="review-name">Sandhiya Logesh</div>
            <div class="review-date">1 month ago</div>
          </div>
        </div>
      </div>

      <div class="review-card">
        <div class="review-stars">★★★★★</div>
        <p class="review-text">"By far the best facility around. Trainers who really care and go beyond to help you reach your goals. I wouldn't hesitate to recommend this gym to anyone."</p>
        <div class="review-author">
          <div class="review-avatar">IN</div>
          <div>
            <div class="review-name">Iswarya Narasimman</div>
            <div class="review-date">Local Guide · 3 years ago</div>
          </div>
        </div>
      </div>

      <div class="review-card">
        <div class="review-stars">★★★★★</div>
        <p class="review-text">"Very good and sensible coach who tells me what effect each exercise has on the body and gives individual attention. The ambience is excellent and helps me build very good habits."</p>
        <div class="review-author">
          <div class="review-avatar">RG</div>
          <div>
            <div class="review-name">Roopa Gopinath</div>
            <div class="review-date">Local Guide · 3 years ago</div>
          </div>
        </div>
      </div>

      <div class="review-card">
        <div class="review-stars">★★★★★</div>
        <p class="review-text">"I've been here for 6 months. The best choice I've ever made — I lost 4kg in 3 months with proper diet. The environment is motivating and perfect for consistent workouts."</p>
        <div class="review-author">
          <div class="review-avatar">SM</div>
          <div>
            <div class="review-name">Sangavi Mohan</div>
            <div class="review-date">1 month ago</div>
          </div>
        </div>
      </div>

      <div class="review-card">
        <div class="review-stars">★★★★★</div>
        <p class="review-text">"Best gym in Guduvancherry and Nellikupam Road. All types of machines are available. Starting from a newbie to a pro, all can get trained here."</p>
        <div class="review-author">
          <div class="review-avatar">RK</div>
          <div>
            <div class="review-name">Ragul Kesavan S</div>
            <div class="review-date">3 years ago</div>
          </div>
        </div>
      </div>

      <div class="review-card">
        <div class="review-stars">★★★★★</div>
        <p class="review-text">"Top notch gym with all the required equipment and a knowledgeable trainer who guides you on your fitness journey. Really like the personalised training depending on your goals."</p>
        <div class="review-author">
          <div class="review-avatar">PR</div>
          <div>
            <div class="review-name">Prasanna Ramamoorthi</div>
            <div class="review-date">Local Guide · 2 years ago</div>
          </div>
        </div>
      </div>

      <div class="review-card">
        <div class="review-stars">★★★★★</div>
        <p class="review-text">"Excellent personal training — every day is a new session and you never get bored. Trainer really cares and goes above and beyond to help you achieve your goals."</p>
        <div class="review-author">
          <div class="review-avatar">RT</div>
          <div>
            <div class="review-name">RK Thiru</div>
            <div class="review-date">2 years ago</div>
          </div>
        </div>
      </div>

    </div>
  </div>
</section>

<!-- CONTACT -->
<section class="contact" id="contact">
  <div class="container">
    <div class="contact-grid">
      <div>
        <div class="section-label">Get In Touch</div>
        <h2 class="section-title">Visit <span>Us Today</span></h2>
        <div class="contact-items">
          <div class="contact-item">
            <div class="contact-item-icon">📍</div>
            <div class="contact-item-text">
              <strong>Address</strong>
              <span>No 704, 2nd Floor, AC Complex<br>Nellikuppam Road, Kayarambedu Rd<br>Guduvancheri, Tamil Nadu 603202</span>
            </div>
          </div>
          <div class="contact-item">
            <div class="contact-item-icon">📞</div>
            <div class="contact-item-text">
              <strong>Phone / WhatsApp</strong>
              <span><a href="tel:07299003939" style="color:var(--dark);text-decoration:none;">072990 03939</a></span>
            </div>
          </div>
          <div class="contact-item">
            <div class="contact-item-icon">♿</div>
            <div class="contact-item-text">
              <strong>Accessibility</strong>
              <span>Wheelchair-accessible car park & entrance</span>
            </div>
          </div>
          <div class="contact-item">
            <div class="contact-item-icon">💳</div>
            <div class="contact-item-text">
              <strong>Payments Accepted</strong>
              <span>Debit cards · Credit cards · Cash</span>
            </div>
          </div>
        </div>
        <div class="hours-grid">
          <h4>⏰ Opening Hours</h4>
          <div class="hours-row"><span>Morning</span><span style="font-weight:600;">5:30 AM – 11:30 AM</span></div>
          <div class="hours-row"><span>Evening</span><span style="font-weight:600;">5:00 PM – 9:00 PM</span></div>
          <div class="hours-row"><span>Days</span><span style="font-weight:600;">Monday – Saturday</span></div>
        </div>
      </div>

      <div class="contact-form">
        <h3>Join Monk Fitness</h3>
        <p>Fill in your details and we'll get back to you within 24 hours!</p>
        <div id="formWrap">
          <div class="form-row">
            <div class="form-group">
              <label>First Name</label>
              <input type="text" id="fname" placeholder="Your first name">
            </div>
            <div class="form-group">
              <label>Last Name</label>
              <input type="text" id="lname" placeholder="Your last name">
            </div>
          </div>
          <div class="form-group">
            <label>Phone Number</label>
            <input type="tel" id="phone" placeholder="+91 00000 00000">
          </div>
          <div class="form-group">
            <label>Email Address</label>
            <input type="email" id="email" placeholder="you@email.com">
          </div>
          <div class="form-group">
            <label>I'm Interested In</label>
            <select id="interest">
              <option value="">Select a programme...</option>
              <option>Personal Training</option>
              <option>Group Classes</option>
              <option>Weight Loss Programme</option>
              <option>Strength & Bodybuilding</option>
              <option>Nutrition Coaching</option>
              <option>Lifestyle Transformation</option>
            </select>
          </div>
          <div class="form-group">
            <label>Message (optional)</label>
            <textarea id="message" placeholder="Tell us about your fitness goals..."></textarea>
          </div>
          <button class="form-submit" onclick="submitForm()">Send My Enquiry →</button>
        </div>
        <div class="form-success" id="successMsg">
          <div class="tick">✅</div>
          <h4>Thank You!</h4>
          <p>We've received your enquiry. Master Boopathy or Coach Cnu will reach out to you within 24 hours.</p>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <p style="margin-bottom:0.5rem;">
    <strong>Monk Fitness Studio</strong> — Gym & Lifestyle Fitness Centre
  </p>
  <p>No 704, 2nd Floor, AC Complex, Nellikuppam Road, Guduvancheri, Tamil Nadu 603202 &nbsp;|&nbsp; 📞 072990 03939</p>
  <p style="margin-top:0.8rem;font-size:0.75rem;opacity:0.5;">© 2026 Monk Fitness Studio. All rights reserved. · Women-owned business 💚</p>
</footer>

<script>
function submitForm() {
  const fname = document.getElementById('fname').value.trim();
  const phone = document.getElementById('phone').value.trim();
  if (!fname || !phone) {
    alert('Please fill in your name and phone number.');
    return;
  }
  document.getElementById('formWrap').style.display = 'none';
  const s = document.getElementById('successMsg');
  s.style.display = 'block';
}
</script>
</body>
</html>
