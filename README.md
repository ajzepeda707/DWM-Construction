<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>DWM Construction</title>
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <meta name="description" content="DWM Construction – schedule-focused, detail-driven construction in Northern California." />
  <style>
    :root {
      --primary: #1f3b4d;   /* deep blue */
      --accent: #c8892b;    /* warm construction gold */
      --bg: #f5f5f5;
      --text: #222;
      --muted: #666;
      --max-width: 1100px;
    }
    * {
      box-sizing: border-box;
    }
    body {
      margin: 0;
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.6;
    }
    header {
      background: var(--primary);
      color: #fff;
      padding: 1rem 1.5rem;
      position: sticky;
      top: 0;
      z-index: 10;
    }
    .nav-inner {
      max-width: var(--max-width);
      margin: 0 auto;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }
    .logo {
      display: flex;
      align-items: center;
      gap: 0.6rem;
      font-weight: 700;
      letter-spacing: 0.08em;
    }
    .logo-mark {
      width: 34px;
      height: 24px;
      border: 2px solid #fff;
      border-radius: 3px;
      position: relative;
    }
    .logo-mark::before,
    .logo-mark::after {
      content: "";
      position: absolute;
      inset: 4px;
      border-top: 2px solid #fff;
    }
    .logo-mark::after {
      inset: auto 4px 4px 4px;
      border-top: none;
      border-bottom: 2px solid #fff;
    }
    nav a {
      color: #dfe6ec;
      text-decoration: none;
      margin-left: 1rem;
      font-size: 0.9rem;
    }
    nav a:hover {
      color: #fff;
    }
    .container {
      max-width: var(--max-width);
      margin: 0 auto;
      padding: 2rem 1.5rem;
    }
    .hero {
      padding: 3rem 1.5rem 3.5rem;
      background: linear-gradient(135deg, #1f3b4d, #10202b);
      color: #fff;
    }
    .hero-inner {
      max-width: var(--max-width);
      margin: 0 auto;
      display: grid;
      grid-template-columns: minmax(0, 2fr) minmax(0, 1.4fr);
      gap: 2.5rem;
      align-items: center;
    }
    .hero h1 {
      font-size: clamp(2rem, 3vw + 1rem, 3rem);
      margin-bottom: 1rem;
    }
    .hero p {
      color: #dbe4ea;
      max-width: 30rem;
    }
    .hero-cta {
      margin-top: 1.5rem;
    }
    .btn {
      display: inline-block;
      padding: 0.8rem 1.4rem;
      border-radius: 999px;
      border: none;
      cursor: pointer;
      font-weight: 600;
      font-size: 0.95rem;
      text-decoration: none;
      transition: transform 0.1s ease, box-shadow 0.1s ease, background 0.2s ease;
    }
    .btn-primary {
      background: var(--accent);
      color: #fff;
      box-shadow: 0 8px 18px rgba(0,0,0,0.3);
    }
    .btn-primary:hover {
      background: #e19a32;
      transform: translateY(-1px);
      box-shadow: 0 12px 24px rgba(0,0,0,0.35);
    }
    .btn-outline {
      background: transparent;
      border: 1px solid #dbe4ea;
      color: #dbe4ea;
      margin-left: 0.5rem;
    }
    .btn-outline:hover {
      background: rgba(219,228,234,0.12);
    }
    .hero-stat-card {
      background: rgba(15, 28, 37, 0.85);
      border-radius: 16px;
      padding: 1.5rem;
      border: 1px solid rgba(255,255,255,0.08);
    }
    .hero-stat-card h3 {
      font-size: 0.95rem;
      text-transform: uppercase;
      letter-spacing: 0.12em;
      color: #9fb4c2;
      margin-top: 0;
    }
    .stat-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 1rem;
      margin-top: 1rem;
      font-size: 0.9rem;
    }
    .stat-item strong {
      display: block;
      font-size: 1.2rem;
      margin-bottom: 0.3rem;
      color: #fff;
    }
    section {
      padding: 3rem 0;
      border-bottom: 1px solid #e0e0e0;
      background: #fff;
    }
    section:nth-of-type(even) {
      background: #f9fafb;
    }
    section h2 {
      margin-top: 0;
      font-size: 1.6rem;
      margin-bottom: 1rem;
    }
    .section-intro {
      color: var(--muted);
      max-width: 34rem;
      margin-bottom: 2rem;
      font-size: 0.95rem;
    }
    .grid {
      display: grid;
      gap: 1.5rem;
    }
    @media (min-width: 768px) {
      .grid-2 {
        grid-template-columns: repeat(2, minmax(0, 1fr));
      }
      .grid-3 {
        grid-template-columns: repeat(3, minmax(0, 1fr));
      }
    }
    .card {
      background: #fff;
      border-radius: 14px;
      padding: 1.2rem 1.3rem;
      box-shadow: 0 6px 18px rgba(0,0,0,0.06);
      border: 1px solid #e5e7eb;
    }
    .card h3 {
      margin-top: 0;
      margin-bottom: 0.4rem;
      font-size: 1.05rem;
    }
    .pill {
      display: inline-block;
      font-size: 0.7rem;
      text-transform: uppercase;
      letter-spacing: 0.12em;
      color: var(--muted);
      margin-bottom: 0.5rem;
    }
    ul {
      padding-left: 1.1rem;
      margin: 0.4rem 0 0;
    }
    .testimonial {
      font-style: italic;
      font-size: 0.95rem;
    }
    .testimonial span {
      display: block;
      margin-top: 0.4rem;
      font-style: normal;
      color: var(--muted);
      font-size: 0.85rem;
    }
    .contact-grid {
      display: grid;
      gap: 2rem;
    }
    @media (min-width: 768px) {
      .contact-grid {
        grid-template-columns: minmax(0, 1.1fr) minmax(0, 1.2fr);
      }
      .hero-inner {
        grid-template-columns: minmax(0, 2fr) minmax(0, 1.4fr);
      }
    }
    form {
      display: grid;
      gap: 0.9rem;
    }
    label {
      font-size: 0.85rem;
      font-weight: 600;
      color: var(--muted);
    }
    input, select, textarea {
      width: 100%;
      padding: 0.6rem 0.7rem;
      border-radius: 8px;
      border: 1px solid #d1d5db;
      font: inherit;
    }
    textarea {
      min-height: 120px;
      resize: vertical;
    }
    footer {
      text-align: center;
      padding: 1.8rem 1.5rem;
      font-size: 0.8rem;
      color: var(--muted);
    }
    a[href^="#"] {
      scroll-behavior: smooth;
    }
    @media (max-width: 767px) {
      .hero-inner {
        grid-template-columns: minmax(0,1fr);
      }
      nav {
        display: none;
      }
    }
  </style>
</head>
<body>
  <header>
    <div class="nav-inner">
      <div class="logo">
        <div class="logo-mark" aria-hidden="true"></div>
        <span>DWM CONSTRUCTION</span>
      </div>
      <nav>
        <a href="#services">Services</a>
        <a href="#projects">Projects</a>
        <a href="#process">Process</a>
        <a href="#about">About</a>
        <a href="#contact">Contact</a>
      </nav>
    </div>
  </header>

  <section class="hero">
    <div class="hero-inner">
      <div>
        <h1>Building What You’ve Been Promised.</h1>
        <p>DWM Construction delivers schedule-focused, detail-driven commercial and residential projects across Northern California.</p>
        <div class="hero-cta">
          <a href="#contact" class="btn btn-primary">Request a Bid</a>
          <a href="#projects" class="btn btn-outline">View Recent Projects</a>
        </div>
      </div>
      <aside class="hero-stat-card">
        <h3>Why owners choose DWM</h3>
        <div class="stat-grid">
          <div class="stat-item">
            <strong>On-Schedule</strong>
            <span>Look-ahead planning & daily field tracking.</span>
          </div>
          <div class="stat-item">
            <strong>Transparent</strong>
            <span>Clear budget & scope communication.</span>
          </div>
          <div class="stat-item">
            <strong>Field-First</strong>
            <span>Decisions grounded in jobsite reality.</span>
          </div>
          <div class="stat-item">
            <strong>Safety & Quality</strong>
            <span>Clean sites, tight punch lists.</span>
          </div>
        </div>
      </aside>
    </div>
  </section>

  <section id="services">
    <div class="container">
      <h2>Services</h2>
      <p class="section-intro">From early budgeting through turnover, DWM Construction provides the planning, coordination, and field management to keep your project on track.</p>
      <div class="grid grid-2">
        <div class="card">
          <div class="pill">Preconstruction</div>
          <h3>Preconstruction & Estimating</h3>
          <p>Budgeting, value engineering, constructability review, and realistic schedules before you break ground.</p>
        </div>
        <div class="card">
          <div class="pill">General Contracting</div>
          <h3>General Contracting</h3>
          <p>Ground-up builds, tenant improvements, and major renovations with disciplined field management.</p>
        </div>
        <div class="card">
          <div class="pill">Multifamily & Commercial</div>
          <h3>Multifamily & Commercial</h3>
          <p>Apartments, mixed-use, offices, and light industrial projects delivered with tight coordination and clean documentation.</p>
        </div>
        <div class="card">
          <div class="pill">Owner Representation</div>
          <h3>Owner Representation</h3>
          <p>Helping owners manage design teams, permitting, and contractors to protect budgets and timelines.</p>
        </div>
      </div>
    </div>
  </section>

  <section id="projects">
    <div class="container">
      <h2>Featured Projects</h2>
      <p class="section-intro">A sample of recent work. More project details and references are available upon request.</p>
      <div class="grid grid-3">
        <div class="card">
          <div class="pill">Multifamily</div>
          <h3>Harbor View Apartments</h3>
          <p>Eureka, CA &middot; 68-unit multifamily community.</p>
          <ul>
            <li>Ground-up construction.</li>
            <li>Delivered within 2% of original budget.</li>
            <li>Zero lost-time incidents.</li>
          </ul>
        </div>
        <div class="card">
          <div class="pill">Commercial</div>
          <h3>Redwood Business Center</h3>
          <p>Arcata, CA &middot; 2-story office renovation.</p>
          <ul>
            <li>Full interior gut and rebuild, façade refresh.</li>
            <li>Phased to keep tenants operating.</li>
          </ul>
        </div>
        <div class="card">
          <div class="pill">Residential</div>
          <h3>Seaside Townhomes</h3>
          <p>Fortuna, CA &middot; 24-unit townhome community.</p>
          <ul>
            <li>Sitework, utilities, vertical construction.</li>
            <li>Early collaboration reduced RFIs and change orders.</li>
          </ul>
        </div>
      </div>
    </div>
  </section>

  <section id="process">
    <div class="container">
      <h2>How We Work</h2>
      <p class="section-intro">A straightforward, accountable process from first conversation to final handoff.</p>
      <div class="grid grid-4 grid-2">
        <div class="card">
          <div class="pill">Step 1</div>
          <h3>Discovery & Budget</h3>
          <p>We review your plans, schedule goals, and constraints, then provide a realistic budget and approach.</p>
        </div>
        <div class="card">
          <div class="pill">Step 2</div>
          <h3>Preconstruction</h3>
          <p>We coordinate with your design team, identify risks early, and plan logistics and phasing.</p>
        </div>
        <div class="card">
          <div class="pill">Step 3</div>
          <h3>Build</h3>
          <p>Dedicated project management, field supervision, and trade coordination keep work moving.</p>
        </div>
        <div class="card">
          <div class="pill">Step 4</div>
          <h3>Turnover & Support</h3>
          <p>Final inspections, punch list, close-out documents, and post-occupancy support.</p>
        </div>
      </div>
    </div>
  </section>

  <section id="about">
    <div class="container">
      <h2>About DWM Construction</h2>
      <div class="grid grid-2">
        <div>
          <p>DWM Construction is a Northern California general contractor focused on practical solutions, transparent communication, and predictable outcomes.</p>
          <p>Our team brings field experience, strong scheduling discipline, and a proactive approach to coordination with owners, architects, and trade partners.</p>
        </div>
        <div>
          <h3>Leadership</h3>
          <p>DWM Construction is led by a team with decades of combined experience managing multifamily, commercial, and complex renovation projects across the region.</p>
          <p>We believe that problems are solved long before they show up in the field—through planning, communication, and accountability.</p>
        </div>
      </div>
    </div>
  </section>

  <section id="testimonials">
    <div class="container">
      <h2>What Our Clients Say</h2>
      <div class="grid grid-2">
        <div class="card testimonial">
          “DWM kept us informed, on budget, and ahead of schedule. The site was always organized and professional.”
          <span>— Client Name, Company</span>
        </div>
        <div class="card testimonial">
          “They took ownership of the details and coordination, which made our job as owners much easier.”
          <span>— Client Name, Title</span>
        </div>
      </div>
    </div>
  </section>

  <section id="contact">
    <div class="container">
      <h2>Let’s Talk About Your Project</h2>
      <div class="contact-grid">
        <div>
          <p class="section-intro">Share your project details and we’ll follow up with realistic timelines and budget guidance.</p>
          <p><strong>Phone:</strong> (555) 555-5555<br />
          <strong>Email:</strong> info@dwmconstruction.com<br />
          <strong>Service Area:</strong> Northern California (Eureka, Arcata, Fortuna, and surrounding areas)</p>
        </div>
        <div>
          <form>
            <div>
              <label for="name">Name</label>
              <input id="name" type="text" placeholder="Your name" />
            </div>
            <div>
              <label for="company">Company (optional)</label>
              <input id="company" type="text" placeholder="Your company" />
            </div>
            <div>
              <label for="email">Email</label>
              <input id="email" type="email" placeholder="you@example.com" />
            </div>
            <div>
              <label for="phone">Phone</label>
              <input id="phone" type="tel" placeholder="(555) 555-5555" />
            </div>
            <div>
              <label for="location">Project Location</label>
              <input id="location" type="text" placeholder="City, State" />
            </div>
            <div>
              <label for="type">Project Type</label>
              <select id="type">
                <option>Multifamily</option>
                <option>Commercial</option>
                <option>Tenant Improvement</option>
                <option>Residential</option>
                <option>Other</option>
              </select>
            </div>
            <div>
              <label for="timeline">Project Timeline</label>
              <select id="timeline">
                <option>ASAP</option>
                <option>3–6 months</option>
                <option>6–12 months</option>
                <option>Just exploring</option>
              </select>
            </div>
            <div>
              <label for="message">Project Description</label>
              <textarea id="message" placeholder="Tell us about your project, scope, and goals."></textarea>
            </div>
            <button type="submit" class="btn btn-primary">Submit Project</button>
          </form>
        </div>
      </div>
    </div>
  </section>

  <footer>
    &copy; <span id="year"></span> DWM Construction. All rights reserved.
  </footer>

  <script>
    document.getElementById('year').textContent = new Date().getFullYear();
  </script>
</body>
</html>
