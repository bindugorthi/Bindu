<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Bindu | SEO Portfolio</title>

<!-- SEO meta tags -->
<meta name="description" content="Bindu — SEO Executive (2.3 yrs). Specializes in On-Page, Off-Page, Technical SEO for education and e-commerce. 40%+ growth, 25+ page-1 keywords." />
<meta name="keywords" content="SEO, On-page SEO, Technical SEO, Keyword Research, Ahrefs, SEMrush, Screaming Frog, Education SEO, E-commerce SEO" />
<link rel="canonical" href="https://your-portfolio.example.com/" />

<!-- Open Graph -->
<meta property="og:title" content="Bindu | SEO Portfolio" />
<meta property="og:description" content="SEO Executive with 2.3 yrs experience — VAK EducationToday Pvt. Ltd. Contact: bindugorthi2954@gmail.com" />
<meta property="og:type" content="website" />
<meta property="og:locale" content="en_IN" />

<!-- JSON-LD (Schema.org) -->
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Person",
  "name": "Bindu",
  "jobTitle": "SEO Executive",
  "worksFor": {
    "@type": "Organization",
    "name": "VAK EducationToday Pvt. Ltd"
  },
  "email": "mailto:bindugorthi2954@gmail.com",
  "telephone": "+91-7993065190",
  "address": {
    "@type": "PostalAddress",
    "addressLocality": "Bengaluru",
    "addressCountry": "IN"
  },
  "sameAs": []
}
</script>

<!-- Fonts & Icons -->
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">
<link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css" rel="stylesheet">

<style>
  :root{
    --accent:#00ff99;
    --accent-2:#00ccff;
    --bg:#050505;
    --card:#0f0f10;
    --muted:#bdbdbd;
    --glass: rgba(255,255,255,0.03);
  }
  *{box-sizing:border-box;margin:0;padding:0}
  html,body{height:100%}
  body{
    font-family:"Poppins",system-ui,-apple-system,Segoe UI,Roboto,"Helvetica Neue",Arial;
    background:linear-gradient(180deg,#060606 0%, #041010 100%);
    color:#fff; -webkit-font-smoothing:antialiased;
    scroll-behavior:smooth;
  }

  /* NAV */
  nav{
    position:fixed;left:0;right:0;top:0;height:68px;
    display:flex;align-items:center;justify-content:space-between;
    padding:12px 36px;backdrop-filter: blur(6px);
    background:linear-gradient(180deg, rgba(0,0,0,0.55), rgba(0,0,0,0.35));
    border-bottom: 1px solid rgba(255,255,255,0.02); z-index:999;
  }
  nav .brand{font-weight:700;color:var(--accent);letter-spacing:0.6px}
  nav .navlinks a{color:#d0d0d0;margin-left:20px;text-decoration:none;font-weight:500}
  nav .navlinks a:hover{color:var(--accent)}

  /* HERO */
  .hero{
    min-height: calc(100vh - 68px);
    display:grid;
    grid-template-columns: 1.2fr 420px;
    gap:40px;
    align-items:center;
    padding:100px 36px 60px;
  }
  .hero h1{
    font-size:42px;line-height:1.05;
    background: linear-gradient(90deg,var(--accent),var(--accent-2));
    -webkit-background-clip:text;-webkit-text-fill-color:transparent;
  }
  .hero p{color:var(--muted);margin-top:16px;max-width:720px}
  .hero .cta{margin-top:26px;display:flex;gap:14px;flex-wrap:wrap}
  .btn{
    border:none;border-radius:40px;padding:12px 26px;font-weight:600;cursor:pointer;
    box-shadow:0 8px 30px rgba(0,0,0,0.6);
  }
  .btn-primary{background:linear-gradient(90deg,var(--accent),var(--accent-2));color:#000}
  .btn-outline{background:transparent;border:1px solid rgba(0,255,153,0.3);color:var(--accent)}

  .profile-card{
    background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));
    border-radius:18px;padding:28px;text-align:center;box-shadow:0 20px 50px rgba(0,0,0,0.6);
    border:1px solid rgba(0,255,153,0.04);
  }
  .avatar{
    width:180px;height:180px;border-radius:50%;display:flex;align-items:center;justify-content:center;
    font-size:72px;color:var(--accent);background:#0b0b0b;margin:auto;box-shadow:0 0 40px rgba(0,255,153,0.06)
  }
  .profile-card h3{color:var(--accent);margin-top:14px;margin-bottom:2px}
  .profile-card p{color:var(--muted);font-size:14px}

  /* STATS */
  .stats{display:flex;gap:18px;margin-top:18px;flex-wrap:wrap}
  .stat{background:var(--card);padding:14px 18px;border-radius:12px;min-width:140px;text-align:center;border:1px solid rgba(255,255,255,0.02)}
  .stat h4{color:var(--accent);font-size:20px}
  .stat p{color:var(--muted);font-size:13px;margin-top:6px}

  /* SECTIONS */
  section{padding:64px 36px}
  .section-head{max-width:1100px;margin:0 auto 32px auto;text-align:center}
  .section-head h2{color:var(--accent);font-size:28px}
  .section-head p{color:var(--muted);margin-top:8px}

  .grid{
    display:grid;gap:20px;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    width:100%;max-width:1100px;margin:0 auto;
  }
  .card{
    background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));
    border-radius:14px;padding:20px;border:1px solid rgba(255,255,255,0.02);
  }
  .card i{font-size:28px;color:var(--accent);margin-bottom:12px}

  /* Skills with animated bars */
  .skill{
    display:flex;flex-direction:column;gap:8px;margin-bottom:10px
  }
  .skill .label{display:flex;justify-content:space-between;font-size:13px;color:var(--muted)}
  .skill .bar{
    background:rgba(255,255,255,0.03);height:10px;border-radius:8px;overflow:hidden;margin-top:6px;
    border:1px solid rgba(255,255,255,0.02)
  }
  .skill .bar > i{display:block;height:100%;width:0;background:linear-gradient(90deg,var(--accent),var(--accent-2));border-radius:8px}

  /* Projects */
  .project-card{display:flex;flex-direction:column;gap:12px}
  .project-card h3{color:var(--accent);margin-bottom:2px}
  .project-card ul{color:var(--muted);font-size:14px;padding-left:18px}

  /* Work reports */
  .work-img{width:100%;height:160px;object-fit:cover;border-radius:10px;border:1px solid rgba(255,255,255,0.03)}
  .work-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:18px;max-width:1100px;margin:0 auto}

  /* Contact form */
  .contact-wrap{max-width:800px;margin:0 auto;display:grid;gap:14px}
  .form-row{display:flex;gap:12px}
  .form-row .field{flex:1}
  input,textarea{
    width:100%;padding:12px;border-radius:10px;border:1px solid rgba(255,255,255,0.03);
    background:transparent;color:#fff;font-size:14px;outline:none;
  }
  textarea{min-height:120px;resize:vertical}
  .small{font-size:13px;color:var(--muted)}

  /* Footer + utilities */
  footer{padding:30px;text-align:center;color:#909090}
  .top-right-cta{position:fixed;right:20px;bottom:22px;display:flex;flex-direction:column;gap:12px;z-index:999}
  .square-cta{width:56px;height:56px;border-radius:12px;display:flex;align-items:center;justify-content:center;background:linear-gradient(90deg,var(--accent),var(--accent-2));color:#000;box-shadow:0 10px 30px rgba(0,0,0,0.5);cursor:pointer;border:none}

  /* Responsive */
  @media (max-width:980px){
    .hero{grid-template-columns:1fr; padding:120px 20px 40px}
    nav{padding:12px 18px}
  }
  @media (max-width:520px){
    .profile-card{padding:18px}
    .avatar{width:140px;height:140px;font-size:44px}
  }
</style>
</head>
<body>

<!-- NAV -->
<nav>
  <div class="brand">Bindu SEO</div>
  <div class="navlinks">
    <a href="#about">About</a>
    <a href="#skills">Skills</a>
    <a href="#tools">Tools</a>
    <a href="#projects">Projects</a>
    <a href="#work">Work</a>
    <a href="#contact">Contact</a>
  </div>
</nav>

<!-- HERO -->
<section class="hero" id="home">
  <div>
    <div style="color:var(--accent);font-weight:700;letter-spacing:1px">SEO EXECUTIVE</div>
    <h1>Turning Search Traffic into Paying Customers</h1>
    <p>I am <strong>Bindu</strong>, an SEO Executive with <strong>2.3 years</strong> of experience at <strong>VAK EducationToday Pvt. Ltd</strong>. I focus on data-driven SEO, technical improvements and content strategies that deliver measurable growth.</p>

    <div class="cta">
      <button class="btn btn-primary" id="view-work">View Work</button>
      <button class="btn btn-outline" id="download-resume">Download Resume</button>
      <button class="btn btn-outline" onclick="window.location.href='mailto:bindugorthi2954@gmail.com'">Email Me</button>
    </div>

    <div class="stats" style="margin-top:20px">
      <div class="stat"><h4>2.3+</h4><p class="small">Years Experience</p></div>
      <div class="stat"><h4>40%+</h4><p class="small">Traffic Growth</p></div>
      <div class="stat"><h4>25+</h4><p class="small">Page-1 Rankings</p></div>
    </div>

  </div>

  <aside>
    <div class="profile-card">
      <div class="avatar">B</div>
      <h3>Bindu</h3>
      <p class="small">SEO Executive — VAK EducationToday Pvt. Ltd</p>
      <p class="small">Bengaluru, India</p>
      <p style="margin-top:12px;color:var(--muted)">📧 <a href="mailto:bindugorthi2954@gmail.com" style="color:var(--accent);text-decoration:none">bindugorthi2954@gmail.com</a><br>📱 <a href="tel:+917993065190" style="color:var(--accent);text-decoration:none">+91 7993065190</a></p>
    </div>
  </aside>
</section>

<!-- ABOUT -->
<section id="about">
  <div class="section-head">
    <h2>About Me</h2>
    <p>I help education, recruitment and e-commerce brands scale organic traffic through technical SEO, content strategy and backlink outreach.</p>
  </div>
</section>

<!-- SKILLS -->
<section id="skills">
  <div class="section-head">
    <h2>Core Skills</h2>
    <p>Hands-on with on-page, off-page, technical SEO and analytics.</p>
  </div>

  <div class="grid" style="max-width:1000px;margin:0 auto 10px">
    <div class="card">
      <i class="fa-solid fa-chart-line"></i>
      <h3 style="color:var(--accent)">On-Page SEO</h3>
      <p class="small">Meta tags, headings, content optimization, internal linking & CTR improvements.</p>
      <div style="margin-top:12px">
        <div class="skill"><div class="label"><span>Content Optimization</span><span>90%</span></div><div class="bar"><i data-width="90%"></i></div></div>
        <div class="skill"><div class="label"><span>Title & Meta</span><span>85%</span></div><div class="bar"><i data-width="85%"></i></div></div>
      </div>
    </div>

    <div class="card">
      <i class="fa-solid fa-link"></i>
      <h3 style="color:var(--accent)">Off-Page SEO</h3>
      <p class="small">Outreach, link building, and partner content strategies to grow authority.</p>
      <div style="margin-top:12px">
        <div class="skill"><div class="label"><span>Outreach</span><span>78%</span></div><div class="bar"><i data-width="78%"></i></div></div>
        <div class="skill"><div class="label"><span>Link Quality</span><span>72%</span></div><div class="bar"><i data-width="72%"></i></div></div>
      </div>
    </div>

    <div class="card">
      <i class="fa-solid fa-gears"></i>
      <h3 style="color:var(--accent)">Technical SEO</h3>
      <p class="small">Site speed, mobile-first fixes, schema, crawl management & indexing.</p>
      <div style="margin-top:12px">
        <div class="skill"><div class="label"><span>Site Speed</span><span>82%</span></div><div class="bar"><i data-width="82%"></i></div></div>
        <div class="skill"><div class="label"><span>Schema</span><span>66%</span></div><div class="bar"><i data-width="66%"></i></div></div>
      </div>
    </div>

    <div class="card">
      <i class="fa-brands fa-wordpress"></i>
      <h3 style="color:var(--accent)">WordPress SEO</h3>
      <p class="small">Plugin setup, permalink structures, and CMS SEO architecture.</p>
      <div style="margin-top:12px">
        <div class="skill"><div class="label"><span>Plugin Optimization</span><span>88%</span></div><div class="bar"><i data-width="88%"></i></div></div>
      </div>
    </div>

    <div class="card">
      <i class="fa-solid fa-chart-simple"></i>
      <h3 style="color:var(--accent)">GA4 & GSC</h3>
      <p class="small">Analytics setup, event tracking, and search performance audits.</p>
      <div style="margin-top:12px">
        <div class="skill"><div class="label"><span>Analytics</span><span>90%</span></div><div class="bar"><i data-width="90%"></i></div></div>
      </div>
    </div>

    <div class="card">
      <i class="fa-solid fa-magnifying-glass"></i>
      <h3 style="color:var(--accent)">Keyword Research</h3>
      <p class="small">Intent-based keyword mapping and content gap analysis.</p>
      <div style="margin-top:12px">
        <div class="skill"><div class="label"><span>Research</span><span>92%</span></div><div class="bar"><i data-width="92%"></i></div></div>
      </div>
    </div>
  </div>
</section>

<!-- TOOLS -->
<section id="tools">
  <div class="section-head">
    <h2>Tools I Use</h2>
    <p>Essential SEO & analytics tooling I work with daily.</p>
  </div>

  <div class="grid" style="max-width:900px;margin:0 auto">
    <div class="card"><i class="fa-solid fa-chart-column"></i><h3 style="color:var(--accent)">Ahrefs</h3><p class="small">Backlink & keyword research</p></div>
    <div class="card"><i class="fa-solid fa-chart-area"></i><h3 style="color:var(--accent)">SEMrush</h3><p class="small">Competitor & site audits</p></div>
    <div class="card"><i class="fa-solid fa-spider"></i><h3 style="color:var(--accent)">Screaming Frog</h3><p class="small">Technical crawling & audit</p></div>
    <div class="card"><i class="fa-brands fa-google"></i><h3 style="color:var(--accent)">Google Analytics</h3><p class="small">User behaviour & funnels</p></div>
    <div class="card"><i class="fa-brands fa-google"></i><h3 style="color:var(--accent)">Search Console</h3><p class="small">Search performance</p></div>
    <div class="card"><i class="fa-solid fa-palette"></i><h3 style="color:var(--accent)">Canva</h3><p class="small">Visuals & report assets</p></div>
  </div>
</section>

<!-- PROJECTS -->
<section id="projects">
  <div class="section-head">
    <h2>Featured Projects</h2>
    <p>Top projects where I handled full SEO lifecycle.</p>
  </div>

  <div class="grid" style="max-width:1100px;margin:0 auto;">
    <div class="project-card card">
      <h3>EducationToday</h3>
      <ul>
        <li>40% organic traffic growth</li>
        <li>Multiple high-competition keywords on Page 1</li>
        <li>Technical + Content SEO</li>
      </ul>
    </div>

    <div class="project-card card">
      <h3>SS Fashions</h3>
      <ul>
        <li>E-commerce SEO & product schema</li>
        <li>Improved CTR and conversions</li>
        <li>Performance & Core Web Vitals</li>
      </ul>
    </div>

    <div class="project-card card">
      <h3>EDHR (Jobs Portal)</h3>
      <ul>
        <li>Landing page optimization for conversions</li>
        <li>Keyword-driven content strategy</li>
        <li>Leads via organic channels</li>
      </ul>
    </div>

    <div class="project-card card">
      <h3>My School Admission</h3>
      <ul>
        <li>Local SEO & school landing pages</li>
        <li>Parent inquiries increased</li>
      </ul>
    </div>
  </div>
</section>

<!-- WORK RESULTS -->
<section id="work">
  <div class="section-head">
    <h2>Work Results & Reports</h2>
    <p>Real report screenshots from campaigns (replace placeholders with your images named report1.jpg ... report4.jpg)</p>
  </div>

  <div class="work-grid" style="padding:0 36px 26px">
    <div class="card">
      <h4 style="color:var(--accent)">EducationToday SEO Report</h4>
      <!-- Replace report1.jpg with your screenshot -->
      <img src="report1.jpg" alt="EducationToday report" class="work-img" onerror="this.style.opacity=0.16; this.style.filter='grayscale(1)'; this.alt='Replace report1.jpg'">
      <p class="small" style="margin-top:8px">40% organic growth — technical and content fixes.</p>
    </div>

    <div class="card">
      <h4 style="color:var(--accent)">SS Fashions Report</h4>
      <img src="report2.jpg" alt="SS Fashions report" class="work-img" onerror="this.style.opacity=0.16; this.style.filter='grayscale(1)'; this.alt='Replace report2.jpg'">
      <p class="small" style="margin-top:8px">Product ranking & CTR improvements.</p>
    </div>

    <div class="card">
      <h4 style="color:var(--accent)">EDHR SEO Report</h4>
      <img src="report3.jpg" alt="EDHR report" class="work-img" onerror="this.style.opacity=0.16; this.style.filter='grayscale(1)'; this.alt='Replace report3.jpg'">
      <p class="small" style="margin-top:8px">Organic leads & landing page wins.</p>
    </div>

    <div class="card">
      <h4 style="color:var(--accent)">My School Admission Report</h4>
      <img src="report4.jpg" alt="My School Admission report" class="work-img" onerror="this.style.opacity=0.16; this.style.filter='grayscale(1)'; this.alt='Replace report4.jpg'">
      <p class="small" style="margin-top:8px">Local SEO & parent enquiries growth.</p>
    </div>
  </div>
</section>

<!-- CONTACT -->
<section id="contact">
  <div class="section-head">
    <h2>Contact</h2>
    <p>Available for freelance & full-time SEO roles. Send a message or use the quick form below.</p>
  </div>

  <div class="contact-wrap">
    <div style="display:flex;gap:12px;flex-wrap:wrap;align-items:center;justify-content:center">
      <div style="text-align:center">
        <div style="color:var(--accent);font-weight:700">Email</div>
        <div class="small"><a href="mailto:bindugorthi2954@gmail.com" style="color:var(--accent);text-decoration:none">bindugorthi2954@gmail.com</a></div>
      </div>
      <div style="text-align:center">
        <div style="color:var(--accent);font-weight:700">Phone</div>
        <div class="small"><a href="tel:+917993065190" style="color:var(--accent);text-decoration:none">+91 7993065190</a></div>
      </div>
      <div style="text-align:center">
        <div style="color:var(--accent);font-weight:700">Location</div>
        <div class="small">Bengaluru, India</div>
      </div>
    </div>

    <!-- Contact form that opens user's email client using mailto: (no server required) -->
    <form id="contactForm" onsubmit="handleContactSubmit(event)" style="margin-top:12px">
      <div class="form-row">
        <div class="field"><input required id="name" placeholder="Your name" /></div>
        <div class="field"><input required id="email" placeholder="Your email" type="email" /></div>
      </div>
      <div>
        <input id="subject" placeholder="Subject (e.g. SEO audit request)" />
      </div>
      <div>
        <textarea id="message" placeholder="Write your message..."></textarea>
      </div>
      <div style="display:flex;gap:10px;align-items:center">
        <button type="submit" class="btn btn-primary">Send Message</button>
        <div class="small" id="formNote">This will open your email app (no server). If you prefer WhatsApp, click the green button.</div>
      </div>
    </form>
  </div>
</section>

<!-- Footer -->
<footer>
  © 2025 Bindu | SEO Portfolio — VAK EducationToday Pvt. Ltd · Bengaluru
</footer>

<!-- Floating CTA's: WhatsApp & Back to top -->
<div class="top-right-cta" aria-hidden>
  <!-- WhatsApp -->
  <button class="square-cta" title="Chat on WhatsApp" id="whatsappBtn">
    <i class="fa-brands fa-whatsapp"></i>
  </button>

  <!-- Back to top -->
  <button class="square-cta" title="Back to top" onclick="window.scrollTo({top:0,behavior:'smooth'})">
    <i class="fa-solid fa-arrow-up"></i>
  </button>
</div>

<script>
/* ---------- Skill bars animation ---------- */
document.addEventListener('DOMContentLoaded', function(){
  const bars = document.querySelectorAll('.skill .bar > i');
  bars.forEach((b, idx) => {
    const w = b.getAttribute('data-width') || '60%';
    // animate
    setTimeout(()=> {
      b.style.transition = 'width 1200ms cubic-bezier(.2,.9,.2,1)';
      b.style.width = w;
    }, 200 + idx*120);
  });
});

/* ---------- View Work button: scroll to work section ---------- */
document.getElementById('view-work').addEventListener('click', function(){
  document.getElementById('work').scrollIntoView({behavior:'smooth'});
});

/* ---------- WhatsApp button ---------- */
const whatsappBtn = document.getElementById('whatsappBtn');
whatsappBtn.addEventListener('click', function(){
  // uses international format without +: 917993065190
  const phone = '917993065190';
  const text = encodeURIComponent('Hi Bindu, I found your portfolio and would like to discuss an SEO project.');
  const url = `https://wa.me/${phone}?text=${text}`;
  window.open(url, '_blank');
});

/* ---------- Contact form handler: uses mailto: ---------- */
function handleContactSubmit(e){
  e.preventDefault();
  const name = document.getElementById('name').value.trim();
  const email = document.getElementById('email').value.trim();
  const subject = document.getElementById('subject').value.trim() || 'Website inquiry';
  const message = document.getElementById('message').value.trim();
  if(!name || !email) { alert('Please enter name and email.'); return; }

  // Build email body
  const body = encodeURIComponent(
    `Name: ${name}\nEmail: ${email}\n\nMessage:\n${message}`
  );

  // open default mail client
  window.location.href = `mailto:bindugorthi2954@gmail.com?subject=${encodeURIComponent(subject)}&body=${body}`;
}

/* ---------- Resume download: generate an HTML resume file on the fly ---------- */
document.getElementById('download-resume').addEventListener('click', function(){
  const resumeHtml = `<!doctype html>
<html>
<head><meta charset="utf-8"><title>Bindu - Resume</title>
<style>body{font-family:Arial,Helvetica,sans-serif;padding:20px;color:#111} h1{color:#006b3c} .muted{color:#444}</style></head>
<body>
  <h1>Bindu</h1>
  <p class="muted">SEO Executive — VAK EducationToday Pvt. Ltd · Bengaluru</p>
  <p><strong>Email:</strong> bindugorthi2954@gmail.com<br><strong>Phone:</strong> +91 7993065190</p>
  <h2>Summary</h2>
  <p>SEO Executive with 2.3 years of experience in education & e-commerce. Skilled in On-page, Off-page, Technical SEO, keyword research and analytics. Delivered 40%+ organic growth across projects.</p>
  <h2>Skills</h2>
  <ul><li>On-page SEO</li><li>Technical SEO</li><li>Off-page & Outreach</li><li>WordPress SEO</li><li>GA4 & GSC</li></ul>
  <h2>Top Projects</h2>
  <ul><li>EducationToday</li><li>SS Fashions</li><li>EDHR Jobs Portal</li><li>My School Admission</li></ul>
  <h2>Experience</h2>
  <p>SEO Executive, VAK EducationToday Pvt. Ltd — 2.3 years (Present)</p>
</body>
</html>`;

  const blob = new Blob([resumeHtml], {type: 'text/html'});
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url;
  a.download = 'Bindu_Resume.html';
  document.body.appendChild(a);
  a.click();
  a.remove();
  URL.revokeObjectURL(url);
});

/* ---------- Accessibility: keyboard shortcuts ---------- */
document.addEventListener('keydown', (e)=>{
  if(e.key === 'w' && (e.ctrlKey || e.metaKey)){
    e.preventDefault();
    document.getElementById('work').scrollIntoView({behavior:'smooth'});
  }
});
</script>

<!-- jsPDF for client-side PDF generation -->
<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
<script>
// Use jsPDF to generate PDF resume
document.getElementById('download-resume').addEventListener('click', async function(){
  try {
    const { jsPDF } = window.jspdf;
    const doc = new jsPDF({
      unit: 'pt',
      format: 'a4'
    });

    // Header
    doc.setFontSize(22);
    doc.setTextColor(6,107,60); // dark green-ish
    doc.text('Bindu', 40, 60);

    doc.setFontSize(12);
    doc.setTextColor(40,40,40);
    doc.text('SEO Executive — VAK EducationToday Pvt. Ltd', 40, 86);
    doc.text('Bengaluru, India', 40, 102);

    // Contact
    doc.setFontSize(11);
    doc.setTextColor(80,80,80);
    doc.text('Email: bindugorthi2954@gmail.com', 40, 130);
    doc.text('Phone: +91 7993065190', 40, 146);

    // Summary
    doc.setFontSize(14);
    doc.setTextColor(0,0,0);
    doc.text('Summary', 40, 184);
    doc.setFontSize(11);
    const summary = 'SEO Executive with 2.3 years of experience in education & e-commerce. Skilled in On-page, Off-page, Technical SEO, keyword research and analytics. Delivered 40%+ organic growth across projects.';
    doc.setTextColor(60,60,60);
    doc.text(doc.splitTextToSize(summary, 520), 40, 200);

    // Skills
    doc.setFontSize(14);
    doc.setTextColor(0,0,0);
    doc.text('Skills', 40, 270);
    doc.setFontSize(11);
    const skills = ['On-page SEO', 'Technical SEO', 'Off-page & Outreach', 'WordPress SEO', 'GA4 & GSC', 'Keyword Research'];
    let y = 288;
    skills.forEach(s => { doc.text('- ' + s, 48, y); y += 16; });

    // Projects
    doc.setFontSize(14);
    doc.setTextColor(0,0,0);
    doc.text('Top Projects', 40, y + 8);
    doc.setFontSize(11);
    const projects = ['EducationToday (40% organic growth)', 'SS Fashions (E-commerce SEO)', 'EDHR Jobs Portal (Lead growth)', 'My School Admission (Local SEO)'];
    y = y + 28;
    projects.forEach(p => { doc.text('- ' + p, 48, y); y += 16; });

    // Experience
    doc.setFontSize(14);
    doc.text('Experience', 40, y + 8);
    doc.setFontSize(11);
    doc.text('SEO Executive, VAK EducationToday Pvt. Ltd — 2.3 years (Present)', 48, y + 28);

    // Footer small note
    doc.setFontSize(10);
    doc.setTextColor(120,120,120);
    doc.text('Generated from portfolio: bindugorthi2954@gmail.com', 40, 780);

    // Save file
    doc.save('Bindu_Resume.pdf');
  } catch (err) {
    console.error('PDF generation failed', err);
    alert('Resume download failed — open the console for details. As a fallback, you can save the resume HTML manually.');
  }
});
<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>

<script>
document.getElementById('download-resume').addEventListener('click', function(){
  const { jsPDF } = window.jspdf;
  const doc = new jsPDF();

  doc.setFontSize(20);
  doc.text("Bindu - SEO Executive", 20, 25);

  doc.setFontSize(12);
  doc.text("Experience: 2.3 Years", 20, 40);
  doc.text("Company: VAK EducationToday Pvt. Ltd", 20, 50);
  doc.text("Location: Bengaluru, India", 20, 60);
  doc.text("Email: bindugorthi2954@gmail.com", 20, 70);
  doc.text("Phone: 7993065190", 20, 80);

  doc.text("Skills:", 20, 100);
  doc.text("- On-page SEO", 25, 110);
  doc.text("- Technical SEO", 25, 120);
  doc.text("- Off-page SEO", 25, 130);
  doc.text("- GA4 & GSC", 25, 140);
  doc.text("- WordPress SEO", 25, 150);

  doc.text("Projects:", 20, 170);
  doc.text("- EducationToday", 25, 180);
  doc.text("- SS Fashions", 25, 190);
  doc.text("- EDHR", 25, 200);
  doc.text("- My School Admission", 25, 210);

  doc.save("Bindu_Resume.pdf");
});
</script>

</body>
</html>
