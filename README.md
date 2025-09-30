# all15<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>JKS Group of Business - All Services</title>
  <style>
    /* Reset and base */
    body, html {
      margin: 0; padding: 0; font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      background: white; color: #b22222;
      -webkit-font-smoothing: antialiased; -moz-osx-font-smoothing: grayscale;
    }
    header {
      background: #b22222;
      color: white;
      padding: 18px 24px;
      font-size: 1.8rem;
      text-align: center;
      font-weight: 700;
      letter-spacing: 1.2px;
      user-select: none;
    }
    nav {
      background: #fff0f0;
      padding: 10px 0;
      box-shadow: 0 2px 6px #f4cccc99;
      text-align: center;
      position: sticky;
      top: 0;
      z-index: 10;
    }
    nav button {
      background: transparent;
      border: 2px solid #b22222;
      color: #b22222;
      font-weight: 600;
      padding: 10px 18px;
      margin: 0 8px;
      border-radius: 6px;
      cursor: pointer;
      font-size: 1em;
      transition: background 0.3s, color 0.3s;
      user-select: none;
    }
    nav button:hover,
    nav button.active {
      background: #b22222;
      color: white;
    }
    main {
      max-width: 960px;
      margin: 30px auto 60px auto;
      padding: 0 15px;
    }
    .page {
      display: none;
      animation: fadeIn 0.4s ease-in;
    }
    .page.active {
      display: block;
    }
    h2 {
      font-size: 1.6rem;
      margin-bottom: 15px;
      border-bottom: 2px solid #b22222;
      padding-bottom: 6px;
      font-weight: 700;
    }
    p {
      font-size: 1.05rem;
      line-height: 1.5;
      color: #851313;
    }
    button.action-btn {
      background: #b22222;
      color: white;
      border: none;
      padding: 12px 22px;
      font-size: 1rem;
      border-radius: 6px;
      cursor: pointer;
      margin-top: 20px;
      box-shadow: 0 4px 10px #b2222244;
      user-select: none;
      transition: background 0.3s;
    }
    button.action-btn:hover {
      background: #7f1717;
    }
    .services-grid {
      display: flex;
      flex-wrap: wrap;
      gap: 20px;
      justify-content: center;
      margin-top: 25px;
    }
    .service-box {
      flex: 1 1 180px;
      max-width: 220px;
      border: 2px solid #b22222;
      border-radius: 12px;
      background: #fff6f6;
      color: #9a1c1c;
      padding: 24px 14px;
      font-weight: 600;
      font-size: 1.1rem;
      text-align: center;
      cursor: pointer;
      box-shadow: 0 3px 8px #f2c1c1cc;
      user-select: none;
      transition: background 0.3s, color 0.3s;
    }
    .service-box:hover {
      background: #b22222;
      color: white;
    }
    form {
      max-width: 480px;
      margin: 20px auto 40px auto;
      padding: 20px;
      border: 2px solid #b22222;
      border-radius: 10px;
      background: #fff0f0;
      box-shadow: 0 4px 12px #eababacc;
    }
    form label {
      font-weight: 700;
      display: block;
      margin-top: 12px;
      color: #7f1a1a;
      font-size: 1rem;
    }
    form input, form textarea {
      width: 100%;
      padding: 10px;
      margin-top: 6px;
      border: 1.8px solid #b22222;
      border-radius: 6px;
      font-size: 1rem;
      color: #5a0d0d;
      font-weight: 500;
      box-sizing: border-box;
      resize: vertical;
    }
    form textarea {
      min-height: 60px;
    }
    form button[type="submit"] {
      margin-top: 20px;
      width: 100%;
      background: #b22222;
      color: white;
      font-weight: 700;
      font-size: 1.1rem;
      border: none;
      border-radius: 8px;
      cursor: pointer;
      padding: 14px 0;
      transition: background 0.3s;
      box-shadow: 0 3px 10px #b2222244;
      user-select: none;
    }
    form button[type="submit"]:hover {
      background: #7f1717;
    }
    .error-message {
      color: #a30000;
      font-size: 0.9rem;
      display: none;
      margin-top: 4px;
      user-select: none;
    }
    footer {
      text-align: center;
      padding: 16px 8px;
      background: #b22222;
      color: white;
      font-weight: 600;
      position: fixed;
      left: 0; bottom: 0; width: 100%;
      user-select: none;
    }
    /* Animations */
    @keyframes fadeIn {
      0% {opacity: 0;}
      100% {opacity: 1;}
    }
    /* Responsive */
    @media (max-width: 600px) {
      .services-grid {
        flex-direction: column;
        align-items: center;
      }
      nav button {
        margin: 6px 5px;
        padding: 10px 14px;
        font-size: 0.9rem;
      }
      .service-box {
        max-width: 90vw;
        font-size: 1rem;
        padding: 20px 12px;
      }
      form {
        max-width: 90vw;
      }
    }
  </style>
</head>
<body>

<header>JKS Group of Business - All Services</header>

<nav>
  <button data-target="dashboard" class="active">Dashboard</button>
  <button data-target="ecommerce">E-commerce</button>
  <button data-target="events">Events & Catering</button>
  <button data-target="courier">Courier & Ride Booking</button>
  <button data-target="tours">Tours & Travels</button>
  <button data-target="loans">Loans & Insurance</button>
  <button data-target="realestate">Real Estate & Construction</button>
  <button data-target="homeservices">Home Services</button>
  <button data-target="business">Investments & Business</button>
</nav>

<main>
  <!-- Dashboard -->
  <section id="dashboard" class="page active">
    <h2>Welcome to JKS Group of Business</h2>
    <p>Select a service below to explore and interact.</p>
    <div class="services-grid">
      <div class="service-box" data-target="ecommerce">E-commerce</div>
      <div class="service-box" data-target="events">Events & Catering</div>
      <div class="service-box" data-target="courier">Courier & Ride Booking</div>
      <div class="service-box" data-target="tours">Tours & Travels</div>
      <div class="service-box" data-target="loans">Loans & Insurance</div>
      <div class="service-box" data-target="realestate">Real Estate & Construction</div>
      <div class="service-box" data-target="homeservices">Home Services</div>
      <div class="service-box" data-target="business">Investments & Business</div>
    </div>
  </section>

  <!-- E-commerce -->
  <section id="ecommerce" class="page">
    <h2>E-commerce</h2>
    <p>Shop groceries, food, and pharmacy items online with JKS trusted delivery.</p>
    <button class="action-btn" onclick="openWhatsApp('Order from E-commerce')">Order via WhatsApp</button>
  </section>

  <!-- Events & Catering -->
  <section id="events" class="page">
    <h2>Events & Catering</h2>
    <p>Plan your events with catering, decoration, and entertainment packages.</p>
    <button class="action-btn" onclick="openWhatsApp('Inquiry for Events & Catering')">Contact via WhatsApp</button>
  </section>

  <!-- Courier & Ride Booking -->
  <section id="courier" class="page">
    <h2>Courier & Ride Booking</h2>
    <p>Fast and reliable courier services and ride booking at your doorstep.</p>
    <button class="action-btn" onclick="openWhatsApp('Request for Courier or Ride Booking')">Send Request</button>
  </section>

  <!-- Tours & Travels -->
  <section id="tours" class="page">
    <h2>Tours & Travels</h2>
    <p>Book exciting travel packages and tour plans with JKS experts.</p>
    <button class="action-btn" onclick="openWhatsApp('Booking Inquiry for Tours & Travels')">Book Now</button>
  </section>

  <!-- Loans & Insurance -->
  <section id="loans" class="page">
    <h2>Loans & Insurance</h2>
    <p>Apply for personal and business loans or insurance policies easily.</p>
    <button class="action-btn" onclick="openWhatsApp('Loan or Insurance Application Inquiry')">Apply Now</button>
  </section>

  <!-- Real Estate & Construction -->
  <section id="realestate" class="page">
    <h2>Real Estate & Construction</h2>
    <p>Buy, sell, or construct your dream home or commercial property with JKS.</p>
    <button class="action-btn" onclick="openWhatsApp('Inquiry about Real Estate & Construction')">Contact Us</button>
  </section>

  <!-- Home Services -->
  <section id="homeservices" class="page">
    <h2>Home Services</h2>
    <p>Reliable professionals for plumbing, electrical, cleaning, and other home services.</p>
    <button class="action-btn" onclick="openWhatsApp('Home Services Request')">Book Service</button>
  </section>

  <!-- Investments & Business -->
  <section id="business" class="page">
    <h2>Investments & Business</h2>
    <p>Explore diverse investment options and business solutions with JKS experts.</p>
    <button class="action-btn" onclick="openWhatsApp('Investment & Business Inquiry')">Start Now</button>
  </section>
</main>

<footer>
  Contact us: +91 89771 43043 | 
  WhatsApp: <a href="https://wa.me/918977143043" target="_blank" style="color:white; text-decoration:none;">+91 89771 43043</a>
</footer>

<script>
  const navButtons = document.querySelectorAll('nav button');
  const serviceBoxes = document.querySelectorAll('.service-box');
  const pages = document.querySelectorAll('.page');

  function setActivePage(id) {
    pages.forEach(p => {
      p.id === id ? p.classList.add('active') : p.classList.remove('active');
    });
    navButtons.forEach(btn => {
      btn.getAttribute('data-target') === id ? btn.classList.add('active') : btn.classList.remove('active');
    });
  }

  navButtons.forEach(btn =>
    btn.addEventListener('click', () => {
      const target = btn.getAttribute('data-target');
      setActivePage(target);
      window.scrollTo({top:0, behavior: 'smooth'});
    })
  );

  serviceBoxes.forEach(box =>
    box.addEventListener('click', () => {
      const target = box.getAttribute('data-target');
      setActivePage(target);
      window.scrollTo({top:0, behavior: 'smooth'});
    })
  );

  // WhatsApp open function with message
  function openWhatsApp(message) {
    const phone = '918977143043';
    const text = encodeURIComponent(`${message}\n\nPlease provide details...`);
    const url = `https://wa.me/${phone}?text=${text}`;
    window.open(url, '_blank');
  }
</script>

</body>
</html>
