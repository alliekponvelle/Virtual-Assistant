<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Module 22 - Virtual Assistant Business | The Creator Plug Academy</title>
  <style>
    :root {
      --ink: #24192f;
      --muted: #6f6178;
      --panel: #ffffff;
      --gold: #d9a441;
      --gold-soft: #fff2c9;
      --rose: #f05d8a;
      --teal: #18a6a7;
      --violet: #4d2770;
      --violet-deep: #241332;
      --line: #eadfce;
      --shadow: 0 18px 40px rgba(48, 31, 61, 0.14);
    }
    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; }
    body {
      margin: 0;
      font-family: Arial, Helvetica, sans-serif;
      color: var(--ink);
      background:
        radial-gradient(circle at 14% 8%, rgba(240, 93, 138, 0.15), transparent 28%),
        radial-gradient(circle at 88% 4%, rgba(24, 166, 167, 0.16), transparent 26%),
        linear-gradient(180deg, #fffaf1 0%, #f8f1e7 45%, #f4ebdd 100%);
      line-height: 1.6;
    }
    a { color: #2c6f91; font-weight: 800; }
    .page { width: min(1120px, calc(100% - 32px)); margin: 0 auto; padding: 28px 0 56px; }
    .hero { background: linear-gradient(135deg, rgba(36, 19, 50, 0.96), rgba(77, 39, 112, 0.92)); color: #fff; border-radius: 8px; padding: 34px; box-shadow: var(--shadow); position: relative; overflow: hidden; }
    .hero:after { content: ""; position: absolute; right: -78px; top: -82px; width: 260px; height: 260px; border: 2px solid rgba(217, 164, 65, 0.36); transform: rotate(20deg); }
    .eyebrow { display: inline-flex; background: rgba(217, 164, 65, 0.18); border: 1px solid rgba(217, 164, 65, 0.45); color: #ffe3a0; border-radius: 8px; padding: 7px 11px; font-size: 13px; font-weight: 800; letter-spacing: 0.08em; text-transform: uppercase; }
    h1, h2, h3 { line-height: 1.15; margin: 0; }
    h1 { max-width: 900px; margin-top: 18px; font-size: clamp(34px, 6vw, 70px); }
    .subtitle { max-width: 880px; margin: 18px 0 0; color: #f6e9d6; font-size: 18px; }
    .quick-links { display: flex; flex-wrap: wrap; gap: 10px; margin-top: 24px; position: relative; z-index: 1; }
    .quick-links a, .button-link, .copy-button { appearance: none; border: 0; border-radius: 8px; background: var(--gold); color: #241332; cursor: pointer; display: inline-flex; align-items: center; justify-content: center; font-family: inherit; font-size: 14px; font-weight: 900; line-height: 1; min-height: 42px; padding: 12px 14px; text-decoration: none; }
    .quick-links a:hover, .button-link:hover, .copy-button:hover { background: #f1c761; }
    .button-link.secondary { background: #ffffff; border: 1px solid var(--line); color: var(--violet); }
    .hero-grid, .three-col { display: grid; grid-template-columns: repeat(3, 1fr); gap: 14px; margin-top: 26px; }
    .hero-card { background: rgba(255, 255, 255, 0.1); border: 1px solid rgba(255, 255, 255, 0.18); border-radius: 8px; padding: 18px; min-height: 126px; }
    .hero-card strong { color: #ffe1a1; display: block; font-size: 15px; text-transform: uppercase; letter-spacing: 0.08em; margin-bottom: 8px; }
    .section { margin-top: 24px; background: rgba(255, 255, 255, 0.88); border: 1px solid var(--line); border-radius: 8px; padding: 28px; box-shadow: 0 10px 24px rgba(48, 31, 61, 0.08); }
    .section h2 { color: var(--violet-deep); font-size: clamp(25px, 3vw, 38px); margin-bottom: 12px; }
    .section-intro { max-width: 900px; color: var(--muted); margin: 0 0 20px; }
    .two-col { display: grid; grid-template-columns: repeat(2, 1fr); gap: 16px; }
    .card { background: var(--panel); border: 1px solid var(--line); border-radius: 8px; padding: 20px; }
    .card h3 { color: var(--violet); font-size: 20px; margin-bottom: 8px; }
    .tag { display: inline-block; border-radius: 8px; padding: 5px 9px; margin-bottom: 12px; background: var(--gold-soft); color: #765210; font-weight: 800; font-size: 12px; text-transform: uppercase; letter-spacing: 0.06em; }
    ul, ol { margin: 10px 0 0 20px; padding: 0; }
    li { margin: 8px 0; }
    .link-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 12px; margin-bottom: 24px; }
    .lesson-link { background: #fff; border: 1px solid var(--line); border-radius: 8px; color: var(--violet-deep); display: block; font-weight: 800; padding: 14px; text-decoration: none; }
    .lesson-link:hover { border-color: var(--gold); box-shadow: 0 8px 20px rgba(48, 31, 61, 0.1); transform: translateY(-1px); }
    .lesson { display: grid; grid-template-columns: 84px 1fr; gap: 16px; border-top: 1px solid var(--line); padding: 20px 0; }
    .lesson:first-of-type { border-top: 0; padding-top: 0; }
    .lesson-number { width: 64px; height: 64px; border-radius: 8px; background: linear-gradient(135deg, var(--violet), var(--rose)); color: #fff; display: grid; place-items: center; font-size: 24px; font-weight: 900; box-shadow: 0 12px 22px rgba(77, 39, 112, 0.22); }
    .lesson-number a { color: #fff; display: grid; height: 100%; place-items: center; text-decoration: none; width: 100%; }
    .callout { border-left: 5px solid var(--gold); background: #fff7dc; padding: 16px 18px; border-radius: 8px; margin-top: 16px; }
    .warning { border-left-color: var(--rose); background: #fff0f5; }
    table { width: 100%; border-collapse: collapse; overflow: hidden; border-radius: 8px; background: #fff; border: 1px solid var(--line); }
    th, td { text-align: left; vertical-align: top; border-bottom: 1px solid var(--line); padding: 14px; }
    th { background: var(--violet-deep); color: #fff; font-size: 13px; text-transform: uppercase; letter-spacing: 0.06em; }
    tr:last-child td { border-bottom: 0; }
    .script-box { background: #241332; color: #fdf5e8; border-radius: 8px; padding: 18px; font-family: "Courier New", Courier, monospace; font-size: 14px; line-height: 1.55; white-space: pre-wrap; }
    .copy-row { align-items: center; display: flex; flex-wrap: wrap; gap: 10px; justify-content: space-between; margin-bottom: 10px; }
    .checklist { list-style: none; margin-left: 0; }
    .checklist li { padding-left: 34px; position: relative; }
    .checklist li:before { content: ""; position: absolute; left: 0; top: 5px; width: 19px; height: 19px; border-radius: 5px; border: 2px solid var(--teal); background: #efffff; }
    .footer { margin-top: 24px; text-align: center; color: var(--muted); font-size: 14px; }
    @media (max-width: 820px) {
      .hero { padding: 24px; }
      .hero-grid, .two-col, .three-col, .link-grid { grid-template-columns: 1fr; }
      .lesson { grid-template-columns: 1fr; }
      table, thead, tbody, th, td, tr { display: block; }
      th { display: none; }
      td { border-bottom: 0; padding: 12px 14px; }
      tr { border-bottom: 1px solid var(--line); padding: 8px 0; }
    }
  </style>
</head>
<body>
  <main class="page" id="top">
    <section class="hero">
      <span class="eyebrow">The Creator Plug Academy - Module 22</span>
      <h1>Virtual Assistant Business</h1>
      <p class="subtitle">
        Launch a Virtual Assistant business from scratch: choose your services, set your rates, land your first clients, manage the work, and scale into an agency.
      </p>
      <nav class="quick-links" aria-label="Module quick links">
        <a href="#overview">Overview</a>
        <a href="#lessons">Lessons</a>
        <a href="#services">Services</a>
        <a href="#scripts">Scripts</a>
        <a href="#pricing">Pricing</a>
        <a href="#clients">Clients</a>
        <a href="#challenge">Challenge</a>
        <a href="#calculator">Calculator</a>
      </nav>
      <div class="hero-grid">
        <div class="hero-card"><strong>Best For</strong>Students who want fast online income using admin, content, social media, tech, or organization skills they already have.</div>
        <div class="hero-card"><strong>Core Skill</strong>Packaging helpful remote services into a clear offer and getting paid by businesses that need support.</div>
        <div class="hero-card"><strong>Final Outcome</strong>A VA offer, service menu, rates, portfolio plan, outreach scripts, onboarding workflow, and 30-day launch plan.</div>
      </div>
    </section>

    <section class="section" id="overview">
      <h2>Module Overview</h2>
      <p class="section-intro">
        A Virtual Assistant is a self-employed professional who provides remote support to business owners, entrepreneurs, creators, coaches, executives, and teams. VA work is one of the fastest online income paths because it starts with useful skills, not a huge audience or inventory.
      </p>
      <div class="two-col">
        <div class="card">
          <span class="tag">Why VA Works</span>
          <ul>
            <li>Low startup cost: laptop, internet, and skills.</li>
            <li>Fast to income when students outreach consistently.</li>
            <li>Flexible schedule and remote work.</li>
            <li>Can start solo and grow into an agency.</li>
            <li>No degree required for most services.</li>
          </ul>
        </div>
        <div class="card">
          <span class="tag">Income Ranges</span>
          <ul>
            <li>Beginner VAs: $15-$25/hour.</li>
            <li>Experienced VAs: $30-$60/hour.</li>
            <li>Specialized VAs: $50-$100+/hour.</li>
            <li>VA agencies: $5,000-$20,000+/month in revenue.</li>
          </ul>
        </div>
      </div>
      <div class="callout warning">
        <strong>Business note:</strong> This module is educational. Students should use contracts, protect client data, track taxes, and get professional legal/tax help when needed.
      </div>
    </section>

    <section class="section" id="lessons">
      <h2>Full Lesson Plan</h2>
      <p class="section-intro">This curriculum takes students from no VA business to a client-ready offer and launch system.</p>
      <div class="link-grid">
        <a class="lesson-link" href="#lesson-1">1. What Is a Virtual Assistant?</a>
        <a class="lesson-link" href="#lesson-2">2. What Services Do VAs Offer?</a>
        <a class="lesson-link" href="#lesson-3">3. Choose Your VA Niche</a>
        <a class="lesson-link" href="#lesson-4">4. Set Up Your VA Business</a>
        <a class="lesson-link" href="#lesson-5">5. Tools Every VA Needs</a>
        <a class="lesson-link" href="#lesson-6">6. Find Your First Clients</a>
        <a class="lesson-link" href="#lesson-7">7. Client Onboarding</a>
        <a class="lesson-link" href="#lesson-8">8. Manage Clients and Workload</a>
        <a class="lesson-link" href="#lesson-9">9. Pricing and Raising Rates</a>
        <a class="lesson-link" href="#lesson-10">10. Scale to a VA Agency</a>
        <a class="lesson-link" href="#lesson-11">11. Market Yourself Long-Term</a>
        <a class="lesson-link" href="#lesson-12">12. Protect Yourself</a>
      </div>

      <div class="lesson" id="lesson-1">
        <div class="lesson-number"><a href="#lessons">1</a></div>
        <div>
          <h3>What Is a Virtual Assistant?</h3>
          <p>
            A Virtual Assistant provides remote support services to businesses. VAs help with tasks business owners do not have time for, do not want to do, or need help organizing. The simplest version is: businesses need help, you provide it remotely, they pay you.
          </p>
          <div class="callout"><strong>Core model:</strong> Choose a service -> find a business owner who needs it -> deliver reliable support -> get paid and retain the client.</div>
        </div>
      </div>

      <div class="lesson" id="lesson-2">
        <div class="lesson-number"><a href="#lessons">2</a></div>
        <div>
          <h3>What Services Do VAs Offer?</h3>
          <p>VA services fall into four main categories. Students should start with skills they can deliver reliably, then specialize over time.</p>
          <div class="three-col">
            <div class="card"><h3>Admin</h3><ul><li>email management</li><li>calendar scheduling</li><li>data entry</li><li>file organization</li><li>research</li><li>customer support</li></ul></div>
            <div class="card"><h3>Social Media</h3><ul><li>content scheduling</li><li>Canva graphics</li><li>caption writing</li><li>hashtag research</li><li>DM replies</li><li>analytics reports</li></ul></div>
            <div class="card"><h3>Content</h3><ul><li>blogs</li><li>newsletters</li><li>podcast notes</li><li>YouTube descriptions</li><li>proofreading</li><li>repurposing</li></ul></div>
            <div class="card"><h3>Tech</h3><ul><li>website updates</li><li>funnels</li><li>email platforms</li><li>CRMs</li><li>course platforms</li><li>automations</li></ul></div>
            <div class="card"><h3>Ecommerce</h3><ul><li>Shopify listings</li><li>Etsy support</li><li>customer service</li><li>inventory updates</li><li>product descriptions</li><li>order support</li></ul></div>
            <div class="card"><h3>Creative</h3><ul><li>Canva design</li><li>CapCut editing</li><li>simple graphics</li><li>short-form captions</li><li>content calendars</li><li>template setup</li></ul></div>
          </div>
        </div>
      </div>

      <div class="lesson" id="lesson-3">
        <div class="lesson-number"><a href="#lessons">3</a></div>
        <div>
          <h3>Choose Your VA Niche</h3>
          <p>Generalist VAs can get work, but specialized VAs are easier to refer, easier to position, and easier to price.</p>
          <div class="script-box">Niche formula:
I am a ___ VA for ___.
I help them with ___ so they can ___.

Example:
I am a social media VA for online coaches and course creators.
I help them schedule content and manage engagement so they can focus on serving clients.</div>
          <table>
            <thead><tr><th>Niche</th><th>Services</th><th>Rate Range</th></tr></thead>
            <tbody>
              <tr><td>Social Media VA</td><td>scheduling, graphics, engagement</td><td>$25-$50/hr</td></tr>
              <tr><td>Podcast VA</td><td>show notes, publishing, coordination</td><td>$30-$55/hr</td></tr>
              <tr><td>Course Creator VA</td><td>Skool, Kajabi, email, community</td><td>$30-$60/hr</td></tr>
              <tr><td>Real Estate VA</td><td>CRM, listings, email, scheduling</td><td>$20-$45/hr</td></tr>
              <tr><td>Ecommerce VA</td><td>Shopify, Etsy, support, listings</td><td>$20-$40/hr</td></tr>
              <tr><td>Executive VA</td><td>calendar, email, travel, research</td><td>$35-$75/hr</td></tr>
              <tr><td>Tech VA</td><td>funnels, automations, integrations</td><td>$50-$100/hr</td></tr>
              <tr><td>Launch VA</td><td>online product launch support</td><td>$40-$75/hr</td></tr>
            </tbody>
          </table>
        </div>
      </div>

      <div class="lesson" id="lesson-4">
        <div class="lesson-number"><a href="#lessons">4</a></div>
        <div>
          <h3>Set Up Your VA Business</h3>
          <p>Students do not need a fancy website to start. They need a clear offer, a way to show proof, a way to get paid, and a basic agreement.</p>
          <ul class="checklist">
            <li>Write a one-sentence offer statement.</li>
            <li>Choose hourly and package rates.</li>
            <li>Create a Google Doc, Canva portfolio, or one-page website.</li>
            <li>Create a professional email address.</li>
            <li>Set up PayPal, Stripe, Wave, or another invoicing option.</li>
            <li>Prepare a basic service agreement.</li>
            <li>Set up Toggl or another time tracker.</li>
          </ul>
        </div>
      </div>

      <div class="lesson" id="lesson-5">
        <div class="lesson-number"><a href="#lessons">5</a></div>
        <div>
          <h3>Tools Every VA Needs</h3>
          <p>Students do not need to master every tool on day one. Learn the tools your target clients already use.</p>
          <table>
            <thead><tr><th>Category</th><th>Tools</th></tr></thead>
            <tbody>
              <tr><td>Communication</td><td>Gmail, Google Workspace, Slack, Zoom, Loom</td></tr>
              <tr><td>Project Management</td><td>Asana, Trello, ClickUp, Notion, Monday.com</td></tr>
              <tr><td>Social Media</td><td>Meta Business Suite, Buffer, Later, Hootsuite, Canva</td></tr>
              <tr><td>Email Marketing</td><td>Mailchimp, ConvertKit, MailerLite, Klaviyo</td></tr>
              <tr><td>Design and Video</td><td>Canva, Adobe Express, CapCut, Descript, Loom</td></tr>
              <tr><td>Scheduling and Billing</td><td>Calendly, Acuity, Wave, HoneyBook, Dubsado, PayPal</td></tr>
            </tbody>
          </table>
        </div>
      </div>

      <div class="lesson" id="lesson-6">
        <div class="lesson-number"><a href="#lessons">6</a></div>
        <div>
          <h3>Find Your First Clients</h3>
          <p>Most new VAs need more visibility and outreach, not more planning. Start with people you know, then expand into groups, freelance platforms, social content, and direct outreach.</p>
          <div class="three-col">
            <div class="card"><h3>Existing Network</h3><p>Tell Facebook friends, Instagram followers, past coworkers, family, and business owners you know.</p></div>
            <div class="card"><h3>Facebook Groups</h3><p>Join groups for coaches, creators, entrepreneurs, Etsy sellers, and small business owners.</p></div>
            <div class="card"><h3>Freelance Platforms</h3><p>Create specific offers on Fiverr, Upwork, LinkedIn, and PeoplePerHour.</p></div>
            <div class="card"><h3>Social Media</h3><p>Post tips, day-in-the-life content, signs you need a VA, and client support examples.</p></div>
            <div class="card"><h3>Cold Outreach</h3><p>Reach out to businesses with specific observations and a clear support offer.</p></div>
            <div class="card"><h3>Referrals</h3><p>Ask happy clients and your network to introduce you to people who need support.</p></div>
          </div>
        </div>
      </div>

      <div class="lesson" id="lesson-7">
        <div class="lesson-number"><a href="#lessons">7</a></div>
        <div>
          <h3>Client Onboarding</h3>
          <p>Getting a client to say yes is step one. Proper onboarding helps keep them long-term.</p>
          <ol>
            <li>Discovery call: understand needs, workflow, budget, urgency, and support gaps.</li>
            <li>Proposal: outline scope, hours, rate, start date, and deliverables.</li>
            <li>Contract: include scope, payment terms, confidentiality, termination, and ownership.</li>
            <li>Invoice: collect payment before starting.</li>
            <li>Kickoff: gather access, agree on communication method, assign first tasks.</li>
            <li>First-week check-in: ask what can be improved early.</li>
          </ol>
        </div>
      </div>

      <div class="lesson" id="lesson-8">
        <div class="lesson-number"><a href="#lessons">8</a></div>
        <div>
          <h3>Manage Clients and Workload</h3>
          <p>Once students have more than one client, organization becomes the business. They need boundaries, time tracking, weekly updates, and scope control.</p>
          <div class="two-col">
            <div class="card"><h3>Workload Rules</h3><ul><li>time-block client work</li><li>track every hour</li><li>send weekly recap emails</li><li>never go silent</li><li>log completed tasks</li></ul></div>
            <div class="card"><h3>Communication Rules</h3><ul><li>set response windows</li><li>define where tasks are assigned</li><li>confirm deadlines</li><li>ask for access early</li><li>flag delays before they become problems</li></ul></div>
          </div>
        </div>
      </div>

      <div class="lesson" id="lesson-9">
        <div class="lesson-number"><a href="#lessons">9</a></div>
        <div>
          <h3>Pricing and Raising Rates</h3>
          <p>Rates should grow as skill, proof, demand, and specialization grow. Students should not stay stuck at beginner pricing forever.</p>
          <table>
            <thead><tr><th>Package</th><th>Includes</th><th>Example Price</th></tr></thead>
            <tbody>
              <tr><td>Starter</td><td>10 hours/month, email support, content scheduling, weekly recap</td><td>$400/month</td></tr>
              <tr><td>Growth</td><td>20 hours/month, scheduling, graphics, engagement, newsletter support</td><td>$800/month</td></tr>
              <tr><td>Full Partner</td><td>40 hours/month, email, calendar, social, content, support inbox, reports</td><td>$1,500/month</td></tr>
            </tbody>
          </table>
          <div class="callout"><strong>Raise rates when:</strong> you are fully booked, have strong testimonials, learn a specialized skill, or demand exceeds availability.</div>
        </div>
      </div>

      <div class="lesson" id="lesson-10">
        <div class="lesson-number"><a href="#lessons">10</a></div>
        <div>
          <h3>Scale to a VA Agency</h3>
          <p>Once a solo VA has consistent income, they can either stay solo or build an agency by subcontracting work and managing client relationships.</p>
          <div class="script-box">Agency math example:
Client pays: $60/hour
Subcontractor VA earns: $30/hour
Agency keeps: $30/hour for sales, management, systems, and quality control</div>
          <ol>
            <li>Reach consistent $3,000-$5,000/month as a solo VA first.</li>
            <li>Identify repeatable tasks to delegate.</li>
            <li>Build SOPs for how work should be done.</li>
            <li>Hire one subcontractor for one client first.</li>
            <li>Review quality before scaling.</li>
            <li>Add more clients and team members carefully.</li>
          </ol>
        </div>
      </div>

      <div class="lesson" id="lesson-11">
        <div class="lesson-number"><a href="#lessons">11</a></div>
        <div>
          <h3>Market Yourself Long-Term</h3>
          <p>Getting the first client is hustle. Staying booked comes from reputation, referrals, proof, content, and a clear niche.</p>
          <ul>
            <li>Ask for testimonials after successful projects or 60 days.</li>
            <li>Ask happy clients for referrals.</li>
            <li>Post helpful content for business owners.</li>
            <li>Create case studies with numbers and outcomes.</li>
            <li>Become known for one client type or service.</li>
          </ul>
        </div>
      </div>

      <div class="lesson" id="lesson-12">
        <div class="lesson-number"><a href="#lessons">12</a></div>
        <div>
          <h3>Protect Yourself as a VA</h3>
          <p>VA work can involve sensitive business access. Students need basic professional protections from the start.</p>
          <ul class="checklist">
            <li>Always use a contract or service agreement.</li>
            <li>Collect payment before starting work.</li>
            <li>Separate business finances.</li>
            <li>Track income and expenses.</li>
            <li>Set aside money for taxes.</li>
            <li>Use a password manager.</li>
            <li>Do not share client credentials carelessly.</li>
            <li>Define who owns work after payment.</li>
          </ul>
        </div>
      </div>
    </section>

    <section class="section" id="services">
      <h2>Service Menu Builder</h2>
      <p class="section-intro">Students should pick 3-5 services to start. A simple service menu is easier to sell than a giant list of everything they might do.</p>
      <div class="two-col">
        <div class="card">
          <div class="copy-row"><h3>Offer Statement</h3><button class="copy-button" type="button" data-copy-target="offer-statement">Copy Template</button></div>
          <div class="script-box" id="offer-statement">I help ___ with ___ so they can ___.

My top 3 services are:
1. ___
2. ___
3. ___

My best-fit client is:
___

My starting package is:
___</div>
        </div>
        <div class="card">
          <h3>Portfolio Options</h3>
          <ul>
            <li><strong>Google Doc:</strong> fastest and easiest.</li>
            <li><strong>Canva PDF:</strong> more visual and polished.</li>
            <li><strong>Carrd website:</strong> one-page professional site.</li>
            <li><strong>LinkedIn profile:</strong> good for professional clients.</li>
            <li><strong>Fiverr/Upwork profile:</strong> marketplace-specific proof.</li>
          </ul>
        </div>
      </div>
    </section>

    <section class="section" id="scripts">
      <h2>Copy-Ready VA Scripts</h2>
      <div class="two-col">
        <div class="card">
          <div class="copy-row"><h3>Network Announcement</h3><button class="copy-button" type="button" data-copy-target="network-announcement">Copy Script</button></div>
          <div class="script-box" id="network-announcement">Hey! I just launched my virtual assistant business and I am looking for my first 2-3 clients.

I help entrepreneurs with ___.

If you or someone you know could use support with ___, I would love to connect. Send me a message!</div>
        </div>
        <div class="card">
          <div class="copy-row"><h3>Cold DM</h3><button class="copy-button" type="button" data-copy-target="cold-dm">Copy Script</button></div>
          <div class="script-box" id="cold-dm">Hi ___! I love what you are building with ___.

I am a VA who specializes in ___ for ___.

I noticed ___ and thought support with ___ might help.

Would you be open to a quick 15-minute chat this week? No pressure at all.</div>
        </div>
        <div class="card">
          <div class="copy-row"><h3>Scope Creep Response</h3><button class="copy-button" type="button" data-copy-target="scope-creep">Copy Script</button></div>
          <div class="script-box" id="scope-creep">I am happy to help with that.

That falls outside our current agreement, so I can add it on for $___ or we can update your package to include it going forward.

What works best for you?</div>
        </div>
        <div class="card">
          <div class="copy-row"><h3>Rate Increase Notice</h3><button class="copy-button" type="button" data-copy-target="rate-increase">Copy Script</button></div>
          <div class="script-box" id="rate-increase">I have really loved working together and I want to continue supporting you long-term.

As of ___, my rate will be moving to $___.

I wanted to give you plenty of notice so you can plan accordingly. Please let me know if you have any questions.</div>
        </div>
        <div class="card">
          <div class="copy-row"><h3>First Week Check-In</h3><button class="copy-button" type="button" data-copy-target="first-week">Copy Script</button></div>
          <div class="script-box" id="first-week">Hey! Just checking in on our first week together.

Is there anything I can do differently or better?

I want to make sure you are getting the support you need and that our workflow feels clear.</div>
        </div>
        <div class="card">
          <div class="copy-row"><h3>Referral Ask</h3><button class="copy-button" type="button" data-copy-target="referral-ask">Copy Script</button></div>
          <div class="script-box" id="referral-ask">If you know any other ___ who could use support with ___, I would be so grateful for a referral.

I am always looking to serve great clients like you.</div>
        </div>
      </div>
    </section>

    <section class="section" id="pricing">
      <h2>Pricing Packages and Income Math</h2>
      <div class="two-col">
        <div class="card">
          <h3>Hourly vs. Retainer</h3>
          <ul>
            <li><strong>Hourly:</strong> best for one-off work, flexible tasks, and early experience.</li>
            <li><strong>Retainer:</strong> best for predictable monthly income and ongoing support.</li>
            <li><strong>Project:</strong> best for defined deliverables like setup, audit, or launch support.</li>
          </ul>
        </div>
        <div class="card">
          <h3>Starter Rate Guidance</h3>
          <ul>
            <li>No experience: $20-$25/hour.</li>
            <li>Some experience: $30-$40/hour.</li>
            <li>Specialized skills: $50+/hour.</li>
            <li>Raise after proof, demand, testimonials, and skill growth.</li>
          </ul>
        </div>
      </div>
    </section>

    <section class="section" id="clients">
      <h2>Client Pipeline Tracker</h2>
      <p class="section-intro">Students need to treat client hunting like a pipeline, not a random hope.</p>
      <table>
        <thead><tr><th>Stage</th><th>What It Means</th><th>Action</th></tr></thead>
        <tbody>
          <tr><td>Lead</td><td>Potential client identified.</td><td>Research and personalize outreach.</td></tr>
          <tr><td>Contacted</td><td>Message, application, or proposal sent.</td><td>Track date and follow up.</td></tr>
          <tr><td>Responded</td><td>They replied with interest or questions.</td><td>Move to conversation or discovery call.</td></tr>
          <tr><td>Discovery Call</td><td>Call booked or completed.</td><td>Ask needs, budget, workflow, timeline.</td></tr>
          <tr><td>Proposal Sent</td><td>Scope and price sent.</td><td>Follow up within 2-3 business days.</td></tr>
          <tr><td>Signed</td><td>Contract and payment complete.</td><td>Begin onboarding.</td></tr>
        </tbody>
      </table>
    </section>

    <section class="section" id="challenge">
      <h2>30-Day VA Launch Plan</h2>
      <table>
        <thead><tr><th>Day</th><th>Action</th></tr></thead>
        <tbody>
          <tr><td>1</td><td>Define your services and write your offer statement.</td></tr>
          <tr><td>2</td><td>Set your rates and at least 2 package options.</td></tr>
          <tr><td>3</td><td>Create your Google Doc or Canva portfolio.</td></tr>
          <tr><td>4</td><td>Set up PayPal, Stripe, Wave, or another payment option.</td></tr>
          <tr><td>5</td><td>Download and customize a VA contract template.</td></tr>
          <tr><td>6</td><td>Set up Toggl or time tracking spreadsheet.</td></tr>
          <tr><td>7</td><td>Post your VA announcement to your network.</td></tr>
          <tr><td>8</td><td>Join 5 entrepreneur or niche Facebook Groups.</td></tr>
          <tr><td>9</td><td>Engage in each group without pitching.</td></tr>
          <tr><td>10</td><td>Create a Fiverr gig for your primary service.</td></tr>
          <tr><td>11</td><td>Optimize your LinkedIn profile for VA work.</td></tr>
          <tr><td>12</td><td>Create a simple Carrd website if desired.</td></tr>
          <tr><td>13</td><td>Identify 10 potential clients.</td></tr>
          <tr><td>14</td><td>Send 5 personalized cold DMs or emails.</td></tr>
          <tr><td>15</td><td>Follow up on any network announcement responses.</td></tr>
          <tr><td>16</td><td>Post your first value content on Instagram, TikTok, or LinkedIn.</td></tr>
          <tr><td>17</td><td>Apply for 3 VA jobs on Upwork or job boards.</td></tr>
          <tr><td>18</td><td>Respond to 3 "VA needed" posts in groups.</td></tr>
          <tr><td>19</td><td>Send 5 more cold outreach messages.</td></tr>
          <tr><td>20</td><td>Schedule discovery calls with interested prospects.</td></tr>
          <tr><td>21</td><td>Conduct your first discovery call.</td></tr>
          <tr><td>22</td><td>Follow up with discovery call prospects.</td></tr>
          <tr><td>23</td><td>Send proposals to interested prospects.</td></tr>
          <tr><td>24</td><td>Continue posting value content and engaging in groups.</td></tr>
          <tr><td>25</td><td>Send 5 more outreach messages.</td></tr>
          <tr><td>26</td><td>Optimize Fiverr gig based on views or feedback.</td></tr>
          <tr><td>27</td><td>Ask one person for a referral or introduction.</td></tr>
          <tr><td>28</td><td>Review your pipeline and conversation stages.</td></tr>
          <tr><td>29</td><td>Follow up with everyone who has not responded.</td></tr>
          <tr><td>30</td><td>Review applications sent, calls held, proposals sent, and clients signed.</td></tr>
        </tbody>
      </table>
      <div class="callout"><strong>Goal by Day 30:</strong> At least 1 paying client and 2-3 active conversations.</div>
    </section>

    <section class="section" id="calculator">
      <h2>VA Income Calculator</h2>
      <table>
        <thead><tr><th>Target Monthly Income</th><th>Hours at $25/hr</th><th>Hours at $40/hr</th><th>Hours at $60/hr</th></tr></thead>
        <tbody>
          <tr><td>$1,000</td><td>40 hrs</td><td>25 hrs</td><td>17 hrs</td></tr>
          <tr><td>$2,000</td><td>80 hrs</td><td>50 hrs</td><td>34 hrs</td></tr>
          <tr><td>$3,000</td><td>120 hrs</td><td>75 hrs</td><td>50 hrs</td></tr>
          <tr><td>$5,000</td><td>200 hrs</td><td>125 hrs</td><td>84 hrs</td></tr>
        </tbody>
      </table>
      <div class="callout">
        <strong>Takeaway:</strong> Specialization makes the income goal more realistic because higher-value services require fewer hours to hit the same monthly target.
      </div>
    </section>

    <section class="section" id="completion">
      <h2>VA Starter Checklist</h2>
      <ul class="checklist">
        <li>Services defined.</li>
        <li>Offer statement written.</li>
        <li>Rates set with hourly and package options.</li>
        <li>Portfolio created.</li>
        <li>PayPal, Stripe, Wave, or invoicing option ready.</li>
        <li>Contract template prepared.</li>
        <li>Time tracking tool installed.</li>
        <li>Fiverr gig or service page live.</li>
        <li>LinkedIn profile optimized.</li>
        <li>Facebook Groups joined.</li>
        <li>First outreach messages sent.</li>
        <li>First discovery call booked.</li>
      </ul>
      <div class="callout">
        <strong>VA truth:</strong> The clients exist. The income is real. The skill that changes everything is consistent outreach paired with reliable delivery.
      </div>
    </section>

    <section class="section" id="sources">
      <h2>Helpful Reference Links</h2>
      <p class="section-intro">Use these references for self-employed tax basics, worker classification, and protecting accounts/passwords.</p>
      <ul>
        <li><a href="https://www.irs.gov/businesses/small-businesses-self-employed/self-employed-individuals-tax-center" target="_blank" rel="noopener">IRS: Self-Employed Individuals Tax Center</a></li>
        <li><a href="https://www.irs.gov/businesses/small-businesses-self-employed/independent-contractor-defined" target="_blank" rel="noopener">IRS: Independent Contractor Defined</a></li>
        <li><a href="https://consumer.ftc.gov/articles/how-recognize-and-avoid-phishing-scams" target="_blank" rel="noopener">FTC: How to Recognize and Avoid Phishing Scams</a></li>
        <li><a href="https://www.cisa.gov/secure-our-world/use-strong-passwords" target="_blank" rel="noopener">CISA: Use Strong Passwords</a></li>
      </ul>
    </section>

    <p class="footer">
      <a class="button-link secondary" href="#top">Back to top</a>
      <br /><br />
      The Creator Plug Academy - Virtual Assistant Business - April 2026
    </p>
  </main>
  <script>
    document.querySelectorAll("[data-copy-target]").forEach(function(button) {
      button.addEventListener("click", function() {
        var target = document.getElementById(button.getAttribute("data-copy-target"));
        if (!target) return;
        var text = target.innerText;
        var copyText = function() {
          var textArea = document.createElement("textarea");
          textArea.value = text;
          textArea.setAttribute("readonly", "");
          textArea.style.position = "fixed";
          textArea.style.left = "-9999px";
          document.body.appendChild(textArea);
          textArea.select();
          document.execCommand("copy");
          document.body.removeChild(textArea);
        };
        var copied = navigator.clipboard && window.isSecureContext
          ? navigator.clipboard.writeText(text)
          : new Promise(function(resolve) {
              copyText();
              resolve();
            });
        copied.then(function() {
          var original = button.innerText;
          button.innerText = "Copied";
          setTimeout(function() { button.innerText = original; }, 1600);
        });
      });
    });
  </script>
</body>
</html>
