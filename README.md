<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Primary Classes — Chemistry, Maths & Science | Abidek</title>
  <meta name="description" content="Online tutoring for primary students: Chemistry, Maths and Science. Friendly lessons, small groups, individual attention. Book a free trial.">
  <style>
    :root{
      --accent:#0d6efd;
      --bg:#f7fbff;
      --muted:#6b7280;
      --card:#ffffff;
      --radius:12px;
      --max-width:1000px;
      font-family:system-ui,-apple-system,"Segoe UI",Roboto,"Helvetica Neue",Arial;
    }
    *{box-sizing:border-box}
    body{
      margin:0;
      background:linear-gradient(180deg, var(--bg), #eef6ff 60%);
      color:#0f1724;
      -webkit-font-smoothing:antialiased;
      -moz-osx-font-smoothing:grayscale;
      line-height:1.5;
    }
    .container{
      max-width:var(--max-width);
      margin:32px auto;
      padding:20px;
    }

    header{
      display:flex;
      align-items:center;
      justify-content:space-between;
      gap:16px;
      margin-bottom:28px;
    }
    .brand{
      display:flex;
      gap:12px;
      align-items:center;
      text-decoration:none;
      color:inherit;
    }
    .logo{
      width:56px;
      height:56px;
      background:linear-gradient(135deg,var(--accent),#4f46e5);
      border-radius:12px;
      display:flex;
      align-items:center;
      justify-content:center;
      color:white;
      font-weight:700;
      font-size:20px;
      box-shadow:0 6px 18px rgba(13,110,253,0.18);
    }
    nav a{
      margin-left:14px;
      color:var(--muted);
      text-decoration:none;
      font-weight:600;
    }

    .hero{
      display:grid;
      grid-template-columns:1fr;
      gap:20px;
      align-items:center;
      padding:28px;
      background:linear-gradient(180deg, rgba(255,255,255,0.7), rgba(255,255,255,0.9));
      border-radius:var(--radius);
      box-shadow:0 6px 18px rgba(15,23,36,0.06);
    }
    @media(min-width:880px){
      .hero{grid-template-columns:1fr 420px}
    }
    .hero h1{
      margin:0 0 12px 0;
      font-size:28px;
      line-height:1.05;
    }
    .lead{
      color:var(--muted);
      margin-bottom:18px;
    }
    .cta-row{
      display:flex;
      gap:12px;
      flex-wrap:wrap;
      margin-bottom:4px;
    }
    .btn{
      background:var(--accent);
      color:white;
      padding:10px 14px;
      border-radius:10px;
      text-decoration:none;
      font-weight:700;
      display:inline-flex;
      gap:8px;
      align-items:center;
      box-shadow:0 6px 14px rgba(13,110,253,0.12);
    }
    .btn.secondary{
      background:transparent;
      color:var(--accent);
      border:2px solid rgba(13,110,253,0.12);
      font-weight:700;
      box-shadow:none;
    }
    .cards{
      display:grid;
      grid-template-columns:repeat(3,1fr);
      gap:12px;
      margin-top:18px;
    }
    @media(max-width:720px){ .cards{grid-template-columns:1fr; } }

    .card{
      background:var(--card);
      padding:14px;
      border-radius:12px;
      box-shadow:0 4px 12px rgba(2,6,23,0.04);
      text-align:center;
    }
    .card h3{margin:8px 0 6px}
    .card p{margin:0;color:var(--muted);font-size:14px}

    /* right column (contact / booking) */
    .contact-card{
      background:linear-gradient(180deg,#ffffff,#fbfdff);
      padding:18px;
      border-radius:12px;
      box-shadow:0 6px 18px rgba(2,6,23,0.05);
    }
    .contact-item{display:flex;gap:10px;align-items:center;margin-bottom:10px}
    .contact-item strong{min-width:86px;display:inline-block}
    .small{font-size:13px;color:var(--muted)}

    /* features */
    .features{
      display:grid;
      grid-template-columns:1fr 1fr;
      gap:18px;
      margin:22px 0;
    }
    @media(max-width:880px){ .features{grid-template-columns:1fr} }

    .feature{
      background:var(--card);
      padding:14px;border-radius:12px;
      box-shadow:0 4px 12px rgba(2,6,23,0.03);
    }
    .feature h4{margin:6px 0 6px}
    .feature p{margin:0;color:var(--muted);font-size:14px}

    footer{
      margin-top:22px;
      padding:18px;
      text-align:center;
      color:var(--muted);
    }
    /* contact form */
    form label{display:block;font-weight:700;margin-bottom:6px;font-size:13px}
    input[type="text"], input[type="email"], textarea{
      width:100%;
      padding:10px 12px;
      border-radius:10px;
      border:1px solid #e6eefc;
      background:#fbfdff;
      margin-bottom:12px;
      font-size:14px;
    }
    textarea{min-height:120px;resize:vertical}
    .muted{color:var(--muted);font-size:13px}

    .wa-btn{
      display:inline-flex;
      gap:8px;
      align-items:center;
      background:#25D366;
      color:white;padding:10px 12px;border-radius:10px;text-decoration:none;font-weight:700;
    }

    .badge{
      display:inline-block;background:#e6f0ff;color:#0446a6;padding:6px 10px;border-radius:999px;font-weight:700;font-size:13px;
    }

    .center{display:flex;align-items:center;gap:12px}
    .testimonial{background:linear-gradient(180deg,#fff,#fbfdff);padding:14px;border-radius:12px;margin-top:12px}
  </style>
</head>
<body>
  <div class="container">
    <header>
      <a class="brand" href="#" aria-label="Abidek tutoring homepage">
        <div class="logo">A</div>
        <div>
          <div style="font-weight:800">Abidek — Primary Tuition</div>
          <div style="font-size:13px;color:var(--muted)">Chemistry • Maths • Science</div>
        </div>
      </a>
      <nav aria-label="Top navigation">
        <a href="#about">About</a>
        <a href="#subjects">Subjects</a>
        <a href="#contact">Contact</a>
      </nav>
    </header>

    <main>
      <section class="hero" aria-labelledby="hero-heading">
        <div>
          <h1 id="hero-heading">Friendly online lessons for primary and secondary students — Chemistry, Physics, Maths & Science</h1>
          <p class="lead">Interactive lessons, simple explanations and practice that build confidence. Small groups or one-to-one — tailored to each child’s pace.</p>

          <div class="cta-row" role="navigation" aria-label="Primary actions">
            <a class="btn" href="#contact" id="bookTrialBtn">Book a free trial</a>
            <a class="btn secondary" href="mailto:abidek2012@gmail.com?subject=Free%20trial%20request">Email to enquire</a>
            <a class="wa-btn" href="https://wa.me/2347031133829" target="_blank" rel="noopener">Chat on WhatsApp</a>
          </div>

          <div class="cards" aria-hidden="false">
            <div class="card">
              <svg width="36" height="36" viewBox="0 0 24 24" fill="none" style="display:block;margin:0 auto">
                <circle cx="12" cy="12" r="10" stroke="#0d6efd" stroke-width="1.5" fill="rgba(13,110,253,0.06)"></circle>
                <path d="M8 12h8M8 16h4" stroke="#0d6efd" stroke-width="1.5" stroke-linecap="round"/>
              </svg>
              <h3>Clear lessons</h3>
              <p>Simple language, practical examples and fun activities that make concepts stick.</p>
            </div>
            <div class="card">
              <svg width="36" height="36" viewBox="0 0 24 24" fill="none" style="display:block;margin:0 auto">
                <rect x="3" y="4" width="18" height="16" rx="2" stroke="#4f46e5" stroke-width="1.5" fill="rgba(79,70,229,0.06)"></rect>
                <path d="M8 8h8M8 12h6" stroke="#4f46e5" stroke-width="1.5" stroke-linecap="round"/>
              </svg>
              <h3>Small groups</h3>
              <p>Group sizes keep attention high while lowering costs — 1:1 available on request.</p>
            </div>
            <div class="card">
              <svg width="36" height="36" viewBox="0 0 24 24" fill="none" style="display:block;margin:0 auto">
                <path d="M12 3v6l4 2" stroke="#10b981" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"></path>
                <circle cx="12" cy="12" r="9" stroke="#10b981" stroke-width="1.5" fill="rgba(16,185,129,0.06)"></circle>
              </svg>
              <h3>Progress tracking</h3>
              <p>Short quizzes, feedback and clear learning goals for every student.</p>
            </div>
          </div>
        </div>

        <aside class="contact-card" aria-labelledby="contact-card-heading">
          <h2 id="contact-card-heading" style="margin:0 0 8px 0">Get in touch</h2>
          <div class="contact-item"><strong>Phone</strong><div class="small">07031133829</div></div>
          <div class="contact-item"><strong>Email</strong><div class="small">abidek2012@gmail.com</div></div>
          <div class="contact-item"><strong>WhatsApp</strong><div class="small">07031133829</div></div>

          <hr style="border:none;border-top:1px solid #eef6ff;margin:12px 0">

          <div class="small muted" style="margin-bottom:8px">Available: Weekdays & weekends by arrangement</div>

          <form id="contactForm" aria-label="Contact form">
            <label for="name">Your name</label>
            <input id="name" name="name" type="text" placeholder="Parent or student name" required>

            <label for="email">Your email</label>
            <input id="email" name="email" type="email" placeholder="you@example.com">

            <label for="message">Message or enquiry</label>
            <textarea id="message" name="message" placeholder="Tell me which subject/age and preferred times..." required></textarea>

            <button type="submit" class="btn" style="width:100%">Send enquiry</button>
            <div id="formMsg" class="muted" role="status" style="margin-top:10px"></div>
          </form>

          <div style="margin-top:12px">
            <a class="wa-btn" href="https://wa.me/2347031133829" target="_blank" rel="noopener">Message on WhatsApp</a>
          </div>
        </aside>
      </section>

      <section id="about" style="margin-top:22px">
        <div style="display:flex;justify-content:space-between;align-items:center;gap:16px;flex-wrap:wrap">
          <h2 style="margin:0">How lessons work</h2>
          <div class="badge">Free first lesson</div>
        </div>

        <div class="features" aria-hidden="false">
          <div class="feature">
            <h4>Tailored to primary and secondary school learners</h4>
            <p>Lessons designed for ages 5–11: clear language, visuals and short activities to keep attention and build confidence.</p>
          </div>
          <div class="feature">
            <h4>Interactive resources</h4>
            <p>Worksheets, quick quizzes and simple experiments (home-safe) to make science and chemistry fun.</p>
          </div>
          <div class="feature">
            <h4>Flexible scheduling</h4>
            <p>Weekday and weekend slots, short blocks (30–45 minutes) for younger children, longer sessions for older primary pupils.</p>
          </div>
          <div class="feature">
            <h4>Progress reports</h4>
            <p>Regular updates and suggested home practice to reinforce what's covered in class.</p>
          </div>
        </div>

        <div style="margin-top:8px" class="testimonial" aria-live="polite">
          <strong>Parent feedback</strong>
          <p style="margin:8px 0 0" class="muted">"My child looks forward to lessons and has improved in confidence and test scores — friendly approach and clear explanations." — A satisfied parent</p>
        </div>
      </section>

      <section id="subjects" style="margin-top:22px">
        <h2 style="margin-bottom:8px">Subjects</h2>
        <p class="muted" style="margin-top:0">We teach core primary and secondary school science subjects with gentle progression and plenty of practice.</p>

        <div style="display:grid;grid-template-columns:repeat(3,1fr);gap:12px;margin-top:12px">
          <div class="card">
            <h3>Chemistry</h3>
            <p>Simple experiments, materials, states of matter, basic reactions and safety — made fun and safe for home.</p>
          </div>
          <div class="card">
            <h3>Maths</h3>
            <p>Number sense, addition & subtraction, multiplication, division, fractions, problem solving and mental maths.</p>
          </div>
          <div class="card">
            <h3>Science</h3>
            <p>Plants, animals, the human body, forces, electricity basics and working scientifically skills.</p>
          </div>
        </div>
      </section>

      <section id="contact" style="margin-top:22px">
        <h2>Contact & Booking</h2>
        <p class="muted">Phone: <a href="tel:+2347031133829">07031133829</a> • Email: <a href="mailto:abidek2012@gmail.com">abidek2012@gmail.com</a></p>

        <div style="margin-top:10px">
          <a class="btn" href="tel:+2347031133829">Call 07031133829</a>
          <a class="wa-btn" href="https://wa.me/2347031133829" target="_blank" rel="noopener" style="margin-left:8px">WhatsApp</a>
        </div>
      </section>
    </main>

    <footer>
      <div class="small muted">© <span id="year"></span> Abidek — Primary Tuition. Phone: 07031133829 • Email: abidek2012@gmail.com</div>
    </footer>
  </div>

  <script>
    // Fill current year
    document.getElementById('year').textContent = new Date().getFullYear();

    // Simple client-side form behaviour: open mailto with content (no server)
    document.getElementById('contactForm').addEventListener('submit', function(e){
      e.preventDefault();
      var name = document.getElementById('name').value.trim();
      var email = document.getElementById('email').value.trim();
      var message = document.getElementById('message').value.trim();

      if(!name || !message){
        document.getElementById('formMsg').textContent = 'Please provide your name and a short message.';
        return;
      }

      var subject = encodeURIComponent('Lesson enquiry from ' + name);
      var body = encodeURIComponent('Name: ' + name + '\\nEmail: ' + (email || 'N/A') + '\\n\\nMessage:\\n' + message);
      // open mail client
      var mailto = 'mailto:abidek2012@gmail.com?subject=' + subject + '&body=' + body;
      window.location.href = mailto;
      document.getElementById('formMsg').textContent = 'Opening your email app to send the enquiry...';
    });

    // Smooth scroll for internal links
    document.querySelectorAll('a[href^="#"]').forEach(function(a){
      a.addEventListener('click', function(ev){
        var target = document.querySelector(this.getAttribute('href'));
        if(target){ ev.preventDefault(); target.scrollIntoView({behavior:'smooth', block:'center'}); }
      });
    });
  </script>
</body>
</html>
