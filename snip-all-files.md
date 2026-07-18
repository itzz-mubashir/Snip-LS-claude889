# Snip — All Project Files

Ek hi file mein poora project — har section ek alag file hai. GitHub par **Add file → Create new file** se, path box mein wahi naam likh kar (jaise `css/style.css`) neeche wala code paste kar dena.

---


## 📄 `index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Snip — Shorten Links Instantly, Free & No Sign-Up</title>
<meta name="description" content="Snip turns long, messy links into short, shareable ones in seconds. No account, no clutter — paste a URL and get your short link instantly.">
<meta name="keywords" content="url shortener, link shortener, short url, free url shortener, shorten link">
<link rel="canonical" href="https://your-domain.example/">

<!-- Open Graph -->
<meta property="og:type" content="website">
<meta property="og:title" content="Snip — Shorten Links Instantly, Free & No Sign-Up">
<meta property="og:description" content="Paste a long URL, get a short one instantly. No account required, ever.">
<meta property="og:url" content="https://your-domain.example/">
<meta property="og:site_name" content="Snip">
<meta property="og:image" content="https://your-domain.example/og-image.png">

<!-- Twitter -->
<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:title" content="Snip — Shorten Links Instantly">
<meta name="twitter:description" content="Paste a long URL, get a short one instantly. No account required, ever.">
<meta name="twitter:image" content="https://your-domain.example/og-image.png">

<link rel="icon" type="image/svg+xml" href="data:image/svg+xml,<svg xmlns=%22http://www.w3.org/2000/svg%22 viewBox=%220 0 24 24%22><rect width=%2224%22 height=%2224%22 rx=%226%22 fill=%22%233D5BFF%22/><path d=%22M8 12h8M8 12a3 3 0 110-6h2M16 12a3 3 0 100 6h-2%22 stroke=%22white%22 stroke-width=%222%22 stroke-linecap=%22round%22 fill=%22none%22/></svg>">

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@500;600;700&family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@500;600&display=swap" rel="stylesheet">
<link rel="stylesheet" href="css/style.css">

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "WebApplication",
  "name": "Snip",
  "url": "https://your-domain.example/",
  "applicationCategory": "UtilitiesApplication",
  "operatingSystem": "Any",
  "offers": { "@type": "Offer", "price": "0", "priceCurrency": "USD" },
  "description": "Free URL shortener. Paste a long link, get a short one instantly — no sign-up required."
}
</script>
</head>
<body>

<a href="#main" class="visually-hidden">Skip to content</a>

<header class="navbar">
  <div class="container">
    <a href="/" class="brand">
      <span class="brand-mark" aria-hidden="true">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none"><path d="M8 12h8M8 12a3 3 0 110-6h2M16 12a3 3 0 100 6h-2" stroke="white" stroke-width="2" stroke-linecap="round"/></svg>
      </span>
      Snip
    </a>
    <nav class="nav-links" id="navLinks" aria-label="Primary">
      <a href="/" class="active">Home</a>
      <a href="about.html">About</a>
      <a href="privacy.html">Privacy</a>
      <a href="terms.html">Terms</a>
      <a href="contact.html">Contact</a>
    </nav>
    <button class="nav-toggle" id="navToggle" aria-label="Toggle menu" aria-expanded="false">
      <span></span><span></span><span></span>
    </button>
  </div>
</header>

<main id="main">
  <!-- HERO -->
  <section class="hero">
    <span class="hero-blob b1" aria-hidden="true"></span>
    <span class="hero-blob b2" aria-hidden="true"></span>
    <div class="container hero-inner">
      <span class="eyebrow fade-in-up d1"><span class="dot"></span>Free forever · No account needed</span>
      <h1 class="fade-in-up d2">Long link in. <span class="grad">Short link out.</span></h1>
      <p class="hero-sub fade-in-up d3">Snip compresses any URL into a clean, shareable short link in under a second — no sign-up, no clutter, no catch.</p>

      <div class="shorten-card fade-in-up d4">
        <form class="shorten-form" id="shortenForm" novalidate>
          <div class="input-wrap">
            <svg viewBox="0 0 24 24" fill="none" aria-hidden="true"><path d="M13.5 10.5l4-4a3.5 3.5 0 10-5-5l-5 5a3.5 3.5 0 000 5M10.5 13.5l-4 4a3.5 3.5 0 105 5l5-5a3.5 3.5 0 000-5" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"/></svg>
            <label for="urlInput" class="visually-hidden">Paste your long URL</label>
            <input type="text" id="urlInput" name="url" placeholder="Paste a long URL, e.g. example.com/a/very/long/path" autocomplete="off" spellcheck="false" inputmode="url" required>
          </div>
          <button type="submit" class="btn btn-primary" id="submitBtn">
            <span class="spinner" aria-hidden="true"></span>
            <span class="btn-label">Shorten URL</span>
          </button>
        </form>
        <p class="form-error" id="formError" role="alert"></p>

        <div class="result-pill" id="resultPill">
          <div style="min-width:0; flex:1;">
            <span class="result-label">Your short link</span>
            <a class="result-link" id="resultLink" href="#" target="_blank" rel="noopener"></a>
            <div class="result-ratio" id="resultRatio"></div>
          </div>
          <button class="copy-btn" id="copyBtn" type="button">
            <svg width="15" height="15" viewBox="0 0 24 24" fill="none" aria-hidden="true"><rect x="9" y="9" width="11" height="11" rx="2" stroke="currentColor" stroke-width="2"/><path d="M5 15V6a2 2 0 012-2h9" stroke="currentColor" stroke-width="2"/></svg>
            <span class="copy-label">Copy Link</span>
          </button>
        </div>
      </div>
    </div>
  </section>

  <!-- AD SLOT: below hero -->
  <div class="ad-slot slot-hero">
    <div class="ad-box" aria-label="Advertisement placeholder">Ad space — 728×90 / responsive</div>
  </div>

  <!-- FEATURES -->
  <section class="section">
    <div class="container">
      <div class="section-head reveal">
        <span class="section-eyebrow">Why Snip</span>
        <h2>Built to be the fastest way to share a link</h2>
        <p>No dashboards to learn, no forms to fill out. Just a link in, a link out.</p>
      </div>
      <div class="grid-3">
        <div class="card reveal">
          <div class="icon-badge blue">
            <svg viewBox="0 0 24 24" fill="none"><path d="M13 2L4.5 13.5H11L10 22l9-13H12.5L13 2z" stroke="currentColor" stroke-width="1.8" stroke-linejoin="round"/></svg>
          </div>
          <h3>Instant shortening</h3>
          <p>Your short link is generated the moment you hit enter — no waiting, no processing screens.</p>
        </div>
        <div class="card reveal">
          <div class="icon-badge teal">
            <svg viewBox="0 0 24 24" fill="none"><path d="M12 3l7 3v6c0 4.4-3 7.9-7 9-4-1.1-7-4.6-7-9V6l7-3z" stroke="currentColor" stroke-width="1.8" stroke-linejoin="round"/></svg>
          </div>
          <h3>No account, ever</h3>
          <p>Snip works instantly for anyone. There's nothing to sign up for and nothing to remember.</p>
        </div>
        <div class="card reveal">
          <div class="icon-badge blue">
            <svg viewBox="0 0 24 24" fill="none"><path d="M9 12l2 2 4-4M12 3l8 4v5c0 4.4-3.5 8.4-8 10-4.5-1.6-8-5.6-8-10V7l8-4z" stroke="currentColor" stroke-width="1.8" stroke-linejoin="round"/></svg>
          </div>
          <h3>Reliable redirects</h3>
          <p>Every short link is checked for uniqueness and stored safely, so it always points where it should.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- AD SLOT: above footer -->
  <div class="ad-slot slot-footer">
    <div class="ad-box" aria-label="Advertisement placeholder">Ad space — responsive banner</div>
  </div>
</main>

<footer class="footer">
  <div class="container">
    <div class="footer-top">
      <div class="footer-brand">
        <a href="/" class="brand">
          <span class="brand-mark" aria-hidden="true">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none"><path d="M8 12h8M8 12a3 3 0 110-6h2M16 12a3 3 0 100 6h-2" stroke="white" stroke-width="2" stroke-linecap="round"/></svg>
          </span>
          Snip
        </a>
        <p>A free, fast, no-nonsense URL shortener. No accounts, no tracking dashboards — just short links.</p>
      </div>
      <div class="footer-col">
        <h5>Product</h5>
        <a href="/">Shorten a link</a>
        <a href="about.html">About</a>
      </div>
      <div class="footer-col">
        <h5>Legal</h5>
        <a href="privacy.html">Privacy Policy</a>
        <a href="terms.html">Terms of Service</a>
      </div>
      <div class="footer-col">
        <h5>Support</h5>
        <a href="contact.html">Contact us</a>
      </div>
    </div>
    <div class="footer-bottom">
      <span>© <span id="year"></span> Snip. All rights reserved.</span>
      <span>Made for the open web.</span>
    </div>
  </div>
</footer>

<div class="toast" id="toast" role="status" aria-live="polite">
  <svg viewBox="0 0 24 24" fill="none"><path d="M5 13l4 4L19 7" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"/></svg>
  <span class="toast-text">Done</span>
</div>

<script>document.getElementById('year').textContent = new Date().getFullYear();</script>
<script type="module" src="js/app.js"></script>
</body>
</html>

```

---


## 📄 `about.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>About Snip — Simple, Free URL Shortening</title>
<meta name="description" content="Learn what Snip is, why it's free and account-free, and how it turns long links into short, shareable ones.">
<link rel="canonical" href="https://your-domain.example/about.html">
<meta property="og:type" content="website">
<meta property="og:title" content="About Snip">
<meta property="og:description" content="Learn what Snip is, why it's free and account-free, and how it turns long links into short, shareable ones.">
<meta property="og:url" content="https://your-domain.example/about.html">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@500;600;700&family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@500;600&display=swap" rel="stylesheet">
<link rel="stylesheet" href="css/style.css">
</head>
<body>

<a href="#main" class="visually-hidden">Skip to content</a>

<header class="navbar">
  <div class="container">
    <a href="/" class="brand">
      <span class="brand-mark" aria-hidden="true">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none"><path d="M8 12h8M8 12a3 3 0 110-6h2M16 12a3 3 0 100 6h-2" stroke="white" stroke-width="2" stroke-linecap="round"/></svg>
      </span>
      Snip
    </a>
    <nav class="nav-links" id="navLinks" aria-label="Primary">
      <a href="/">Home</a>
      <a href="about.html" class="active">About</a>
      <a href="privacy.html">Privacy</a>
      <a href="terms.html">Terms</a>
      <a href="contact.html">Contact</a>
    </nav>
    <button class="nav-toggle" id="navToggle" aria-label="Toggle menu" aria-expanded="false">
      <span></span><span></span><span></span>
    </button>
  </div>
</header>

<main id="main">
  <section class="page-hero">
    <div class="container">
      <span class="eyebrow"><span class="dot"></span>About</span>
      <h1>A shortener that stays out of your way</h1>
      <p>Snip exists to do one thing well: turn a long link into a short one, instantly, for anyone.</p>
    </div>
  </section>

  <div class="prose">
    <h2>Why we built Snip</h2>
    <p>Most link shorteners ask you to create an account before you can do the one thing you came for. Snip skips that entirely — paste a link, get a short one, and go. No dashboards, no email verification, no friction.</p>

    <h2>How it works under the hood</h2>
    <p>When you shorten a link, Snip generates a short, random code and stores a mapping between that code and your original URL in a database. When someone visits the short link, we look up the code and forward them straight to the destination.</p>

    <h2>What Snip is not</h2>
    <p>Snip isn't a marketing analytics platform or a link-in-bio builder. It's a lightweight utility for the simple, everyday task of making links shorter and easier to share — in chat, on paper, over the phone, or anywhere character count matters.</p>

    <h2>Who it's for</h2>
    <p>Anyone with a long link and nowhere convenient to put it: writers, developers, small businesses, students, or anyone sharing a link out loud. Since there's no account system, Snip works the same way for every single visitor.</p>
  </div>
</main>

<footer class="footer">
  <div class="container">
    <div class="footer-top">
      <div class="footer-brand">
        <a href="/" class="brand">
          <span class="brand-mark" aria-hidden="true">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none"><path d="M8 12h8M8 12a3 3 0 110-6h2M16 12a3 3 0 100 6h-2" stroke="white" stroke-width="2" stroke-linecap="round"/></svg>
          </span>
          Snip
        </a>
        <p>A free, fast, no-nonsense URL shortener. No accounts, no tracking dashboards — just short links.</p>
      </div>
      <div class="footer-col">
        <h5>Product</h5>
        <a href="/">Shorten a link</a>
        <a href="about.html">About</a>
      </div>
      <div class="footer-col">
        <h5>Legal</h5>
        <a href="privacy.html">Privacy Policy</a>
        <a href="terms.html">Terms of Service</a>
      </div>
      <div class="footer-col">
        <h5>Support</h5>
        <a href="contact.html">Contact us</a>
      </div>
    </div>
    <div class="footer-bottom">
      <span>© <span id="year"></span> Snip. All rights reserved.</span>
      <span>Made for the open web.</span>
    </div>
  </div>
</footer>

<script>document.getElementById('year').textContent = new Date().getFullYear();</script>
<script type="module" src="js/app.js"></script>
</body>
</html>

```

---


## 📄 `privacy.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Privacy Policy — Snip</title>
<meta name="description" content="Read Snip's privacy policy to understand what data we collect when you shorten a URL and how it's used.">
<link rel="canonical" href="https://your-domain.example/privacy.html">
<meta property="og:type" content="website">
<meta property="og:title" content="Privacy Policy — Snip">
<meta property="og:description" content="What data Snip collects when you shorten a URL and how it's used.">
<meta property="og:url" content="https://your-domain.example/privacy.html">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@500;600;700&family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@500;600&display=swap" rel="stylesheet">
<link rel="stylesheet" href="css/style.css">
</head>
<body>

<a href="#main" class="visually-hidden">Skip to content</a>

<header class="navbar">
  <div class="container">
    <a href="/" class="brand">
      <span class="brand-mark" aria-hidden="true">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none"><path d="M8 12h8M8 12a3 3 0 110-6h2M16 12a3 3 0 100 6h-2" stroke="white" stroke-width="2" stroke-linecap="round"/></svg>
      </span>
      Snip
    </a>
    <nav class="nav-links" id="navLinks" aria-label="Primary">
      <a href="/">Home</a>
      <a href="about.html">About</a>
      <a href="privacy.html" class="active">Privacy</a>
      <a href="terms.html">Terms</a>
      <a href="contact.html">Contact</a>
    </nav>
    <button class="nav-toggle" id="navToggle" aria-label="Toggle menu" aria-expanded="false">
      <span></span><span></span><span></span>
    </button>
  </div>
</header>

<main id="main">
  <section class="page-hero">
    <div class="container">
      <span class="eyebrow"><span class="dot"></span>Legal</span>
      <h1>Privacy Policy</h1>
      <p>A plain-language explanation of what we collect and why.</p>
    </div>
  </section>

  <div class="prose">
    <span class="updated">Last updated: July 17, 2026</span>

    <h2>What we collect</h2>
    <p>Snip does not require an account, so we don't collect names, email addresses, or passwords. When you shorten a link, we store the following in our database:</p>
    <ul>
      <li>The original (long) URL you submitted</li>
      <li>The generated short code</li>
      <li>The date and time the link was created</li>
      <li>A basic click count for that short link</li>
    </ul>

    <h2>What we don't collect</h2>
    <p>We don't require sign-up, so there's no account data tied to your links. We don't sell personal data, and we don't build user profiles from the links you shorten.</p>

    <h2>Cookies and advertising</h2>
    <p>This site may display third-party advertisements. Ad providers such as Google AdSense may use cookies or similar technologies to serve relevant ads and measure performance. You can control cookie preferences through your browser settings or through Google's Ads Settings.</p>

    <h2>Server and analytics data</h2>
    <p>Like most websites, our hosting provider may log standard technical information such as IP address, browser type, and request timestamps for security and performance purposes.</p>

    <h2>How long we keep data</h2>
    <p>Short link mappings are kept so that links keep working. If you'd like a link removed, contact us with the short URL and we'll review the request.</p>

    <h2>Your rights</h2>
    <p>Because we don't collect personal accounts, there's typically no personal profile to access or delete. If you believe a link you created contains personal information you'd like removed, reach out via our contact page.</p>

    <h2>Changes to this policy</h2>
    <p>We may update this policy occasionally. Continued use of Snip after changes means you accept the updated policy.</p>

    <h2>Contact us</h2>
    <p>Questions about this policy? Visit our <a href="contact.html" style="color:var(--primary); font-weight:600;">Contact page</a>.</p>
  </div>
</main>

<footer class="footer">
  <div class="container">
    <div class="footer-top">
      <div class="footer-brand">
        <a href="/" class="brand">
          <span class="brand-mark" aria-hidden="true">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none"><path d="M8 12h8M8 12a3 3 0 110-6h2M16 12a3 3 0 100 6h-2" stroke="white" stroke-width="2" stroke-linecap="round"/></svg>
          </span>
          Snip
        </a>
        <p>A free, fast, no-nonsense URL shortener. No accounts, no tracking dashboards — just short links.</p>
      </div>
      <div class="footer-col">
        <h5>Product</h5>
        <a href="/">Shorten a link</a>
        <a href="about.html">About</a>
      </div>
      <div class="footer-col">
        <h5>Legal</h5>
        <a href="privacy.html">Privacy Policy</a>
        <a href="terms.html">Terms of Service</a>
      </div>
      <div class="footer-col">
        <h5>Support</h5>
        <a href="contact.html">Contact us</a>
      </div>
    </div>
    <div class="footer-bottom">
      <span>© <span id="year"></span> Snip. All rights reserved.</span>
      <span>Made for the open web.</span>
    </div>
  </div>
</footer>

<script>document.getElementById('year').textContent = new Date().getFullYear();</script>
<script type="module" src="js/app.js"></script>
</body>
</html>

```

---


## 📄 `terms.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Terms of Service — Snip</title>
<meta name="description" content="The terms that govern your use of Snip, our free URL shortening service.">
<link rel="canonical" href="https://your-domain.example/terms.html">
<meta property="og:type" content="website">
<meta property="og:title" content="Terms of Service — Snip">
<meta property="og:description" content="The terms that govern your use of Snip, our free URL shortening service.">
<meta property="og:url" content="https://your-domain.example/terms.html">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@500;600;700&family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@500;600&display=swap" rel="stylesheet">
<link rel="stylesheet" href="css/style.css">
</head>
<body>

<a href="#main" class="visually-hidden">Skip to content</a>

<header class="navbar">
  <div class="container">
    <a href="/" class="brand">
      <span class="brand-mark" aria-hidden="true">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none"><path d="M8 12h8M8 12a3 3 0 110-6h2M16 12a3 3 0 100 6h-2" stroke="white" stroke-width="2" stroke-linecap="round"/></svg>
      </span>
      Snip
    </a>
    <nav class="nav-links" id="navLinks" aria-label="Primary">
      <a href="/">Home</a>
      <a href="about.html">About</a>
      <a href="privacy.html">Privacy</a>
      <a href="terms.html" class="active">Terms</a>
      <a href="contact.html">Contact</a>
    </nav>
    <button class="nav-toggle" id="navToggle" aria-label="Toggle menu" aria-expanded="false">
      <span></span><span></span><span></span>
    </button>
  </div>
</header>

<main id="main">
  <section class="page-hero">
    <div class="container">
      <span class="eyebrow"><span class="dot"></span>Legal</span>
      <h1>Terms of Service</h1>
      <p>The ground rules for using Snip.</p>
    </div>
  </section>

  <div class="prose">
    <span class="updated">Last updated: July 17, 2026</span>

    <h2>Acceptance of terms</h2>
    <p>By using Snip, you agree to these terms. If you don't agree, please don't use the service.</p>

    <h2>The service</h2>
    <p>Snip lets anyone generate a short link that redirects to a URL they provide. The service is offered free of charge and does not require registration.</p>

    <h2>Acceptable use</h2>
    <p>You agree not to use Snip to create links to content that is illegal, fraudulent, or intended to deceive, including but not limited to:</p>
    <ul>
      <li>Phishing pages or malware distribution</li>
      <li>Content that infringes on someone else's intellectual property</li>
      <li>Content that harasses, threatens, or exploits others</li>
      <li>Spam or unsolicited bulk messaging</li>
    </ul>
    <p>We reserve the right to disable any short link that violates these terms without prior notice.</p>

    <h2>No warranty</h2>
    <p>Snip is provided "as is," without warranties of any kind. We do not guarantee that short links will be available at all times or that the service will be error-free.</p>

    <h2>Limitation of liability</h2>
    <p>We are not responsible for the content of any destination URL created through Snip, nor for any damages arising from your use of the service or reliance on a short link.</p>

    <h2>Availability and changes</h2>
    <p>We may modify, suspend, or discontinue any part of Snip at any time. We'll try to keep existing short links working, but we can't guarantee they'll work forever.</p>

    <h2>Third-party advertising</h2>
    <p>Snip may display advertisements from third-party networks. We're not responsible for the content or practices of advertisers.</p>

    <h2>Changes to these terms</h2>
    <p>We may update these terms from time to time. Continued use of Snip after an update constitutes acceptance of the revised terms.</p>

    <h2>Contact us</h2>
    <p>Questions about these terms? Visit our <a href="contact.html" style="color:var(--primary); font-weight:600;">Contact page</a>.</p>
  </div>
</main>

<footer class="footer">
  <div class="container">
    <div class="footer-top">
      <div class="footer-brand">
        <a href="/" class="brand">
          <span class="brand-mark" aria-hidden="true">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none"><path d="M8 12h8M8 12a3 3 0 110-6h2M16 12a3 3 0 100 6h-2" stroke="white" stroke-width="2" stroke-linecap="round"/></svg>
          </span>
          Snip
        </a>
        <p>A free, fast, no-nonsense URL shortener. No accounts, no tracking dashboards — just short links.</p>
      </div>
      <div class="footer-col">
        <h5>Product</h5>
        <a href="/">Shorten a link</a>
        <a href="about.html">About</a>
      </div>
      <div class="footer-col">
        <h5>Legal</h5>
        <a href="privacy.html">Privacy Policy</a>
        <a href="terms.html">Terms of Service</a>
      </div>
      <div class="footer-col">
        <h5>Support</h5>
        <a href="contact.html">Contact us</a>
      </div>
    </div>
    <div class="footer-bottom">
      <span>© <span id="year"></span> Snip. All rights reserved.</span>
      <span>Made for the open web.</span>
    </div>
  </div>
</footer>

<script>document.getElementById('year').textContent = new Date().getFullYear();</script>
<script type="module" src="js/app.js"></script>
</body>
</html>

```

---


## 📄 `contact.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Contact — Snip</title>
<meta name="description" content="Get in touch with the Snip team — questions, feedback, or link removal requests.">
<link rel="canonical" href="https://your-domain.example/contact.html">
<meta property="og:type" content="website">
<meta property="og:title" content="Contact — Snip">
<meta property="og:description" content="Get in touch with the Snip team — questions, feedback, or link removal requests.">
<meta property="og:url" content="https://your-domain.example/contact.html">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@500;600;700&family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@500;600&display=swap" rel="stylesheet">
<link rel="stylesheet" href="css/style.css">
</head>
<body>

<a href="#main" class="visually-hidden">Skip to content</a>

<header class="navbar">
  <div class="container">
    <a href="/" class="brand">
      <span class="brand-mark" aria-hidden="true">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none"><path d="M8 12h8M8 12a3 3 0 110-6h2M16 12a3 3 0 100 6h-2" stroke="white" stroke-width="2" stroke-linecap="round"/></svg>
      </span>
      Snip
    </a>
    <nav class="nav-links" id="navLinks" aria-label="Primary">
      <a href="/">Home</a>
      <a href="about.html">About</a>
      <a href="privacy.html">Privacy</a>
      <a href="terms.html">Terms</a>
      <a href="contact.html" class="active">Contact</a>
    </nav>
    <button class="nav-toggle" id="navToggle" aria-label="Toggle menu" aria-expanded="false">
      <span></span><span></span><span></span>
    </button>
  </div>
</header>

<main id="main">
  <section class="page-hero">
    <div class="container">
      <span class="eyebrow"><span class="dot"></span>Get in touch</span>
      <h1>We'd like to hear from you</h1>
      <p>Questions, feedback, or a link you'd like reviewed — send us a note.</p>
    </div>
  </section>

  <div class="prose" style="max-width:960px;">
    <div class="contact-grid">
      <div>
        <h2 style="margin-top:0;">Send a message</h2>
        <form id="contactForm">
          <div class="field">
            <label for="cName">Name</label>
            <input type="text" id="cName" name="name" required>
          </div>
          <div class="field">
            <label for="cEmail">Email</label>
            <input type="email" id="cEmail" name="email" required>
          </div>
          <div class="field">
            <label for="cMessage">Message</label>
            <textarea id="cMessage" name="message" rows="5" required></textarea>
          </div>
          <button type="submit" class="btn btn-primary" id="contactSubmit">
            <span class="btn-label">Send message</span>
          </button>
          <p class="form-error" id="contactError" role="alert" style="color: var(--danger);"></p>
        </form>
      </div>
      <div>
        <h2 style="margin-top:0;">Other ways to reach us</h2>
        <div class="contact-info-item">
          <div class="icon-badge blue">
            <svg viewBox="0 0 24 24" fill="none"><path d="M4 6h16v12H4V6z" stroke="currentColor" stroke-width="1.8"/><path d="M4 7l8 6 8-6" stroke="currentColor" stroke-width="1.8"/></svg>
          </div>
          <div>
            <h4>Email</h4>
            <p>hello@your-domain.example</p>
          </div>
        </div>
        <div class="contact-info-item">
          <div class="icon-badge teal">
            <svg viewBox="0 0 24 24" fill="none"><path d="M12 21s-7-6.1-7-11a7 7 0 1114 0c0 4.9-7 11-7 11z" stroke="currentColor" stroke-width="1.8"/><circle cx="12" cy="10" r="2.4" stroke="currentColor" stroke-width="1.8"/></svg>
          </div>
          <div>
            <h4>Link removal requests</h4>
            <p>Include the short URL and reason — we review these within a few business days.</p>
          </div>
        </div>
        <div class="contact-info-item">
          <div class="icon-badge amber">
            <svg viewBox="0 0 24 24" fill="none"><path d="M12 8v5l3 3" stroke="currentColor" stroke-width="1.8" stroke-linecap="round"/><circle cx="12" cy="12" r="9" stroke="currentColor" stroke-width="1.8"/></svg>
          </div>
          <div>
            <h4>Response time</h4>
            <p>We typically reply within 1–2 business days.</p>
          </div>
        </div>
      </div>
    </div>
  </div>
</main>

<footer class="footer">
  <div class="container">
    <div class="footer-top">
      <div class="footer-brand">
        <a href="/" class="brand">
          <span class="brand-mark" aria-hidden="true">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none"><path d="M8 12h8M8 12a3 3 0 110-6h2M16 12a3 3 0 100 6h-2" stroke="white" stroke-width="2" stroke-linecap="round"/></svg>
          </span>
          Snip
        </a>
        <p>A free, fast, no-nonsense URL shortener. No accounts, no tracking dashboards — just short links.</p>
      </div>
      <div class="footer-col">
        <h5>Product</h5>
        <a href="/">Shorten a link</a>
        <a href="about.html">About</a>
      </div>
      <div class="footer-col">
        <h5>Legal</h5>
        <a href="privacy.html">Privacy Policy</a>
        <a href="terms.html">Terms of Service</a>
      </div>
      <div class="footer-col">
        <h5>Support</h5>
        <a href="contact.html">Contact us</a>
      </div>
    </div>
    <div class="footer-bottom">
      <span>© <span id="year"></span> Snip. All rights reserved.</span>
      <span>Made for the open web.</span>
    </div>
  </div>
</footer>

<div class="toast" id="toast" role="status" aria-live="polite">
  <svg viewBox="0 0 24 24" fill="none"><path d="M5 13l4 4L19 7" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"/></svg>
  <span class="toast-text">Done</span>
</div>

<script>document.getElementById('year').textContent = new Date().getFullYear();</script>
<script type="module" src="js/app.js"></script>
<script>
// Contact form: client-side only placeholder.
// Wire this up to Formspree, Netlify Forms, or your own endpoint to actually receive messages.
const contactForm = document.getElementById('contactForm');
if (contactForm) {
  contactForm.addEventListener('submit', (e) => {
    e.preventDefault();
    const toast = document.getElementById('toast');
    toast.querySelector('.toast-text').textContent = "Message sent — we'll get back to you soon.";
    toast.classList.add('show');
    setTimeout(() => toast.classList.remove('show'), 3200);
    contactForm.reset();
  });
}
</script>
</body>
</html>

```

---


## 📄 `redirect.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="robots" content="noindex">
<title>Redirecting… — Snip</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@600;700&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
<link rel="stylesheet" href="css/style.css">
</head>
<body>

<header class="navbar">
  <div class="container">
    <a href="/" class="brand">
      <span class="brand-mark" aria-hidden="true">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none"><path d="M8 12h8M8 12a3 3 0 110-6h2M16 12a3 3 0 100 6h-2" stroke="white" stroke-width="2" stroke-linecap="round"/></svg>
      </span>
      Snip
    </a>
    <nav class="nav-links" aria-label="Primary"></nav>
  </div>
</header>

<div class="status-page" id="redirectState">
  <div class="status-card">
    <div class="spinner-lg" id="redirectSpinner" aria-hidden="true"></div>
    <h1 id="redirectTitle">Redirecting you now</h1>
    <p id="redirectMessage">Hang tight, we're finding your destination…</p>
    <div id="redirectActions"></div>
  </div>
</div>

<script type="module" src="js/redirect.js"></script>
</body>
</html>

```

---


## 📄 `404.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="robots" content="noindex">
<title>Page not found — Snip</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@600;700&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
<link rel="stylesheet" href="css/style.css">
</head>
<body>

<header class="navbar">
  <div class="container">
    <a href="/" class="brand">
      <span class="brand-mark" aria-hidden="true">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none"><path d="M8 12h8M8 12a3 3 0 110-6h2M16 12a3 3 0 100 6h-2" stroke="white" stroke-width="2" stroke-linecap="round"/></svg>
      </span>
      Snip
    </a>
    <nav class="nav-links" aria-label="Primary"></nav>
  </div>
</header>

<div class="status-page">
  <div class="status-card">
    <h1 style="font-size:2.4rem; margin-bottom:8px;">404</h1>
    <h2 style="font-size:1.2rem; margin-bottom:10px;">This page doesn't exist</h2>
    <p>The page you're looking for may have been moved or never existed. If you followed a short link, it may no longer be valid.</p>
    <a class="btn btn-primary" href="/">Back to homepage</a>
  </div>
</div>

</body>
</html>

```

---


## 📄 `css/style.css`

```css
/* ============================================================
   Snip — URL Shortener
   Design tokens
   ============================================================ */
:root {
  /* Color — black & blue theme */
  --ink: #05070F;
  --ink-soft: #0B0F1E;
  --ink-softer: #121732;
  --bg: #070A14;
  --surface: #0F1326;
  --surface-2: #161B38;
  --primary: #3D5BFF;
  --primary-dark: #2540E0;
  --primary-light: #8CA0FF;
  --primary-tint: rgba(61, 91, 255, 0.14);
  --cyan: #38BDF8;
  --cyan-tint: rgba(56, 189, 248, 0.14);
  --danger: #FF5A6E;
  --danger-soft: rgba(255, 90, 110, 0.12);
  --text: #F3F5FF;
  --text-muted: #97A0C3;
  --text-faint: #5C6690;
  --border: rgba(255, 255, 255, 0.10);
  --border-soft: rgba(255, 255, 255, 0.06);

  /* Type */
  --font-display: 'Space Grotesk', 'Segoe UI', sans-serif;
  --font-body: 'Inter', 'Segoe UI', sans-serif;
  --font-mono: 'JetBrains Mono', 'SFMono-Regular', Consolas, monospace;

  /* Layout */
  --max-w: 1160px;
  --radius-sm: 10px;
  --radius-md: 16px;
  --radius-lg: 24px;
  --shadow-sm: 0 2px 10px rgba(0, 0, 0, 0.28);
  --shadow-md: 0 10px 28px rgba(0, 0, 0, 0.38);
  --shadow-lg: 0 22px 52px rgba(0, 0, 0, 0.5);
  --ease: cubic-bezier(0.22, 1, 0.36, 1);
}

@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}

@keyframes fadeInUp {
  from { opacity: 0; transform: translateY(22px); }
  to { opacity: 1; transform: translateY(0); }
}
.fade-in-up {
  opacity: 0;
  animation: fadeInUp 0.75s var(--ease) forwards;
}
.fade-in-up.d1 { animation-delay: 0.05s; }
.fade-in-up.d2 { animation-delay: 0.16s; }
.fade-in-up.d3 { animation-delay: 0.28s; }
.fade-in-up.d4 { animation-delay: 0.4s; }

/* ============================================================
   Reset
   ============================================================ */
*, *::before, *::after { box-sizing: border-box; }
html { scroll-behavior: smooth; }
body {
  margin: 0;
  font-family: var(--font-body);
  color: var(--text);
  background: var(--bg);
  -webkit-font-smoothing: antialiased;
  line-height: 1.55;
}
img, svg { display: block; max-width: 100%; }
a { color: inherit; text-decoration: none; }
button { font-family: inherit; cursor: pointer; }
h1, h2, h3, h4 { font-family: var(--font-display); margin: 0; line-height: 1.15; letter-spacing: -0.01em; }
p { margin: 0; }
ul { margin: 0; padding: 0; list-style: none; }

:focus-visible {
  outline: 2.5px solid var(--primary);
  outline-offset: 3px;
  border-radius: 4px;
}

.container {
  max-width: var(--max-w);
  margin: 0 auto;
  padding: 0 24px;
}

.visually-hidden {
  position: absolute; width: 1px; height: 1px; overflow: hidden;
  clip: rect(0 0 0 0); white-space: nowrap;
}

/* ============================================================
   Navbar
   ============================================================ */
.navbar {
  position: sticky;
  top: 0;
  z-index: 100;
  background: rgba(5, 7, 15, 0.78);
  backdrop-filter: blur(10px);
  -webkit-backdrop-filter: blur(10px);
  border-bottom: 1px solid var(--border-soft);
}
.navbar .container {
  display: flex;
  align-items: center;
  justify-content: space-between;
  height: 72px;
}
.brand {
  display: flex;
  align-items: center;
  gap: 8px;
  font-family: var(--font-display);
  font-weight: 700;
  font-size: 1.25rem;
  color: var(--text);
}
.brand .brand-mark {
  width: 34px; height: 34px;
  border-radius: 9px;
  background: linear-gradient(135deg, var(--primary), var(--cyan));
  display: flex; align-items: center; justify-content: center;
  color: #fff;
  flex-shrink: 0;
}
.nav-links {
  display: flex;
  align-items: center;
  gap: 32px;
}
.nav-links a {
  font-size: 0.94rem;
  font-weight: 500;
  color: var(--text-muted);
  transition: color 0.18s var(--ease);
  position: relative;
}
.nav-links a::after {
  content: '';
  position: absolute;
  left: 0; bottom: -22px;
  width: 100%;
  height: 2px;
  background: var(--primary);
  transform: scaleX(0);
  transform-origin: left;
  transition: transform 0.25s var(--ease);
}
.nav-links a:hover, .nav-links a.active { color: var(--text); }
.nav-links a:hover::after, .nav-links a.active::after { transform: scaleX(1); }
.nav-toggle {
  display: none;
  background: none;
  border: none;
  padding: 8px;
}
.nav-toggle span {
  display: block;
  width: 22px; height: 2px;
  background: var(--text);
  margin: 5px 0;
  transition: 0.25s var(--ease);
}

@media (max-width: 760px) {
  .nav-toggle { display: block; }
  .nav-links {
    position: fixed;
    top: 72px; left: 0; right: 0;
    background: var(--surface);
    flex-direction: column;
    align-items: flex-start;
    gap: 4px;
    padding: 12px 24px 20px;
    border-bottom: 1px solid var(--border);
    transform: translateY(-8px);
    opacity: 0;
    pointer-events: none;
    transition: 0.22s var(--ease);
  }
  .nav-links.open {
    transform: translateY(0);
    opacity: 1;
    pointer-events: auto;
  }
  .nav-links a { padding: 10px 0; width: 100%; }
  .nav-links a.active::after { display: none; }
}

/* ============================================================
   Hero
   ============================================================ */
.hero {
  background: radial-gradient(ellipse 900px 500px at 20% -10%, #1c2560 0%, transparent 60%),
              radial-gradient(ellipse 700px 500px at 100% 0%, #0f2e46 0%, transparent 55%),
              var(--ink);
  background-size: 140% 140%;
  animation: heroDrift 14s ease-in-out infinite alternate;
  color: #fff;
  position: relative;
  overflow: hidden;
  padding: 88px 0 96px;
}
@keyframes heroDrift {
  from { background-position: 0% 0%, 100% 0%, 0 0; }
  to { background-position: 10% 6%, 90% 4%, 0 0; }
}
.hero::before {
  content: '';
  position: absolute;
  inset: 0;
  background-image:
    linear-gradient(rgba(255,255,255,0.035) 1px, transparent 1px),
    linear-gradient(90deg, rgba(255,255,255,0.035) 1px, transparent 1px);
  background-size: 42px 42px;
  mask-image: radial-gradient(ellipse 700px 400px at 30% 20%, black, transparent 75%);
  pointer-events: none;
}
.hero-inner {
  position: relative;
  z-index: 1;
  max-width: 720px;
}
.hero-blob {
  position: absolute;
  border-radius: 50%;
  filter: blur(60px);
  opacity: 0.55;
  pointer-events: none;
  z-index: 0;
  animation: float 9s var(--ease) infinite alternate;
}
.hero-blob.b1 { width: 260px; height: 260px; background: radial-gradient(circle, #3652FF, transparent 70%); top: -60px; right: 8%; }
.hero-blob.b2 { width: 220px; height: 220px; background: radial-gradient(circle, #17C3B2, transparent 70%); bottom: -40px; right: 28%; animation-delay: 1.5s; }
@keyframes float {
  from { transform: translateY(0) translateX(0); }
  to { transform: translateY(-18px) translateX(10px); }
}
.eyebrow {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  font-size: 0.8rem;
  font-weight: 600;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  color: var(--cyan);
  background: rgba(23, 195, 178, 0.12);
  border: 1px solid rgba(23, 195, 178, 0.28);
  padding: 6px 14px;
  border-radius: 999px;
  margin-bottom: 24px;
}
.eyebrow .dot {
  width: 6px; height: 6px; border-radius: 50%;
  background: var(--cyan);
  box-shadow: 0 0 0 3px rgba(23,195,178,0.25);
}
.hero h1 {
  font-size: clamp(2.1rem, 5vw, 3.4rem);
  font-weight: 700;
  margin-bottom: 18px;
}
.hero h1 .grad {
  background: linear-gradient(100deg, #8CA0FF, var(--cyan) 90%);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
}
.hero-sub {
  font-size: 1.08rem;
  color: rgba(255,255,255,0.68);
  max-width: 540px;
  margin-bottom: 40px;
}

/* Shorten form */
.shorten-card {
  background: rgba(255,255,255,0.06);
  border: 1px solid rgba(255,255,255,0.12);
  backdrop-filter: blur(16px);
  border-radius: var(--radius-lg);
  padding: 22px;
  box-shadow: var(--shadow-lg);
}
.shorten-form {
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
}
.input-wrap {
  flex: 1 1 320px;
  position: relative;
}
.input-wrap svg {
  position: absolute;
  left: 16px; top: 50%;
  transform: translateY(-50%);
  color: rgba(255,255,255,0.4);
  width: 18px; height: 18px;
}
#urlInput {
  width: 100%;
  height: 56px;
  padding: 0 16px 0 46px;
  border-radius: var(--radius-sm);
  border: 1.5px solid rgba(255,255,255,0.14);
  background: rgba(6, 9, 22, 0.55);
  color: #fff;
  font-size: 1rem;
  font-family: var(--font-body);
  transition: border-color 0.2s var(--ease), background 0.2s var(--ease);
}
#urlInput::placeholder { color: rgba(255,255,255,0.35); }
#urlInput:focus {
  outline: none;
  border-color: var(--primary);
  background: rgba(6, 9, 22, 0.8);
}
#urlInput.invalid { border-color: var(--danger); }

.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  height: 56px;
  padding: 0 26px;
  border-radius: var(--radius-sm);
  border: none;
  font-weight: 600;
  font-size: 1rem;
  font-family: var(--font-body);
  transition: transform 0.18s var(--ease), box-shadow 0.18s var(--ease), background 0.18s var(--ease);
  white-space: nowrap;
}
.btn:active { transform: scale(0.97); }
.btn-primary {
  position: relative;
  overflow: hidden;
  background: linear-gradient(100deg, var(--primary), #5A6CFF);
  color: #fff;
  box-shadow: 0 10px 28px rgba(54, 82, 255, 0.35);
}
.btn-primary::before {
  content: '';
  position: absolute;
  top: 0; left: -60%;
  width: 40%; height: 100%;
  background: linear-gradient(100deg, transparent, rgba(255,255,255,0.35), transparent);
  transform: skewX(-20deg);
  transition: left 0.6s var(--ease);
}
.btn-primary:hover::before { left: 130%; }
.btn-primary:hover { box-shadow: 0 12px 32px rgba(54, 82, 255, 0.5); transform: translateY(-1px); }
.btn-primary:disabled { opacity: 0.65; cursor: not-allowed; transform: none; }
.btn-primary:disabled::before { display: none; }
.btn-secondary {
  background: var(--surface);
  color: var(--text);
  border: 1.5px solid var(--border);
}
.btn-secondary:hover { border-color: var(--primary); color: var(--primary); }

.btn .spinner {
  width: 18px; height: 18px;
  border-radius: 50%;
  border: 2.5px solid rgba(255,255,255,0.4);
  border-top-color: #fff;
  animation: spin 0.7s linear infinite;
  display: none;
}
.btn.loading .spinner { display: inline-block; }
.btn.loading .btn-label { opacity: 0.85; }
@keyframes spin { to { transform: rotate(360deg); } }

.form-error {
  color: #FF8B94;
  font-size: 0.88rem;
  margin-top: 10px;
  display: none;
  align-items: center;
  gap: 6px;
}
.form-error.show { display: flex; }

/* Result */
.result-pill {
  margin-top: 18px;
  background: rgba(255,255,255,0.08);
  border: 1px solid rgba(23, 195, 178, 0.4);
  border-radius: var(--radius-sm);
  padding: 18px;
  display: none;
  align-items: center;
  gap: 14px;
  flex-wrap: wrap;
  animation: reveal 0.45s var(--ease), glowPulse 1.6s var(--ease);
}
.result-pill.show { display: flex; }
@keyframes reveal {
  from { opacity: 0; transform: translateY(-8px) scale(0.98); }
  to { opacity: 1; transform: translateY(0) scale(1); }
}
@keyframes glowPulse {
  0% { box-shadow: 0 0 0 0 rgba(23, 195, 178, 0.45); }
  60% { box-shadow: 0 0 0 10px rgba(23, 195, 178, 0); }
  100% { box-shadow: 0 0 0 0 rgba(23, 195, 178, 0); }
}
.result-label {
  font-size: 0.72rem;
  font-weight: 700;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  color: var(--cyan);
  margin-bottom: 4px;
  display: block;
}
.result-link {
  flex: 1 1 auto;
  min-width: 0;
  font-family: var(--font-mono);
  font-size: 1.02rem;
  color: #fff;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.result-ratio {
  font-size: 0.78rem;
  color: var(--cyan);
  font-weight: 600;
  margin-top: 4px;
  font-family: var(--font-body);
}
.copy-btn {
  height: 48px;
  padding: 0 22px;
  border-radius: 11px;
  border: none;
  background: linear-gradient(100deg, var(--cyan), #22D9C6);
  color: var(--ink);
  font-weight: 700;
  font-size: 0.94rem;
  display: inline-flex;
  align-items: center;
  gap: 8px;
  box-shadow: 0 8px 20px rgba(23, 195, 178, 0.35);
  transition: background 0.18s var(--ease), transform 0.18s var(--ease), box-shadow 0.18s var(--ease);
}
.copy-btn svg { width: 17px; height: 17px; }
.copy-btn:hover { transform: translateY(-2px); box-shadow: 0 10px 24px rgba(23, 195, 178, 0.5); }
.copy-btn:active { transform: translateY(0) scale(0.97); }
.copy-btn.copied { background: linear-gradient(100deg, var(--cyan), #FFC85C); box-shadow: 0 8px 20px rgba(255, 176, 32, 0.4); }

.trust-row {
  margin-top: 22px;
  display: flex;
  gap: 22px;
  flex-wrap: wrap;
  font-size: 0.85rem;
  color: rgba(255,255,255,0.5);
}
.trust-row span { display: inline-flex; align-items: center; gap: 6px; }
.trust-row svg { width: 15px; height: 15px; color: var(--cyan); }

/* Toast */
.toast {
  position: fixed;
  bottom: 24px;
  left: 50%;
  transform: translateX(-50%) translateY(20px);
  background: var(--ink);
  color: #fff;
  padding: 14px 22px;
  border-radius: 12px;
  box-shadow: var(--shadow-lg);
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 0.92rem;
  font-weight: 500;
  z-index: 999;
  opacity: 0;
  pointer-events: none;
  transition: 0.3s var(--ease);
}
.toast.show { opacity: 1; transform: translateX(-50%) translateY(0); pointer-events: auto; }
.toast svg { width: 18px; height: 18px; color: var(--cyan); flex-shrink: 0; }

/* ============================================================
   Ad slots
   ============================================================ */
.ad-slot {
  max-width: var(--max-w);
  margin: 0 auto;
  padding: 0 24px;
}
.ad-slot .ad-box {
  border: 1.5px dashed var(--border);
  border-radius: var(--radius-md);
  background: var(--surface);
  min-height: 100px;
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--text-faint);
  font-size: 0.78rem;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  font-weight: 600;
}
.ad-slot.slot-hero { margin-top: -34px; margin-bottom: 60px; position: relative; z-index: 2; }
.ad-slot.slot-mid { margin: 56px auto; }
.ad-slot.slot-footer { margin: 56px auto 0; }

/* ============================================================
   Sections
   ============================================================ */
.section { padding: 64px 0; }
.section-head {
  max-width: 560px;
  margin: 0 auto 44px;
  text-align: center;
}
.section-eyebrow {
  font-size: 0.78rem;
  font-weight: 700;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--primary);
  margin-bottom: 10px;
  display: block;
}
.section-head h2 {
  font-size: clamp(1.6rem, 3vw, 2.2rem);
  margin-bottom: 12px;
}
.section-head p { color: var(--text-muted); font-size: 1.02rem; }

/* Feature grid */
.grid-3 {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 24px;
}
@media (max-width: 880px) { .grid-3 { grid-template-columns: 1fr 1fr; } }
@media (max-width: 620px) { .grid-3 { grid-template-columns: 1fr; } }

.card {
  background: var(--surface);
  border: 1px solid var(--border-soft);
  border-radius: var(--radius-md);
  padding: 28px 24px;
  box-shadow: var(--shadow-sm);
  transition: transform 0.25s var(--ease), box-shadow 0.25s var(--ease), border-color 0.25s var(--ease);
}
.card:hover { transform: translateY(-4px); box-shadow: 0 14px 34px rgba(61, 91, 255, 0.22); border-color: rgba(61, 91, 255, 0.35); }
.card .icon-badge {
  width: 46px; height: 46px;
  border-radius: 12px;
  display: flex; align-items: center; justify-content: center;
  margin-bottom: 18px;
}
.card .icon-badge svg { width: 22px; height: 22px; }
.icon-badge.blue { background: var(--primary-tint); color: var(--primary-light); }
.icon-badge.teal { background: var(--cyan-tint); color: var(--cyan); }
.icon-badge.amber { background: var(--cyan-tint); color: var(--cyan); }
.card h3 { font-size: 1.08rem; margin-bottom: 8px; }
.card p { color: var(--text-muted); font-size: 0.94rem; }

/* Steps */
.steps { display: grid; grid-template-columns: repeat(3, 1fr); gap: 32px; counter-reset: step; }
@media (max-width: 760px) { .steps { grid-template-columns: 1fr; } }
.step { position: relative; padding-left: 4px; }
.step .step-num {
  font-family: var(--font-display);
  font-size: 2.4rem;
  font-weight: 700;
  color: var(--border);
  line-height: 1;
  margin-bottom: 12px;
  -webkit-text-stroke: 1.5px var(--primary);
  color: transparent;
}
.step h3 { font-size: 1.05rem; margin-bottom: 8px; }
.step p { color: var(--text-muted); font-size: 0.93rem; }

/* Reveal on scroll */
.reveal { opacity: 0; transform: translateY(18px); transition: opacity 0.6s var(--ease), transform 0.6s var(--ease); }
.reveal.in { opacity: 1; transform: translateY(0); }

/* CTA band */
.cta-band {
  background: linear-gradient(120deg, var(--ink), #14204a);
  border-radius: var(--radius-lg);
  color: #fff;
  padding: 48px 40px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 24px;
  flex-wrap: wrap;
}
.cta-band h2 { font-size: 1.6rem; margin-bottom: 6px; }
.cta-band p { color: rgba(255,255,255,0.65); }

/* ============================================================
   Simple/content pages
   ============================================================ */
.page-hero {
  background: var(--ink);
  color: #fff;
  padding: 64px 0 48px;
}
.page-hero .eyebrow { margin-bottom: 16px; }
.page-hero h1 { font-size: clamp(1.8rem, 4vw, 2.6rem); }
.page-hero p { color: rgba(255,255,255,0.65); margin-top: 12px; max-width: 620px; }

.prose { max-width: 760px; margin: 0 auto; padding: 56px 24px; }
.prose h2 { font-size: 1.3rem; margin: 36px 0 14px; }
.prose h2:first-child { margin-top: 0; }
.prose p, .prose li { color: var(--text-muted); font-size: 0.98rem; margin-bottom: 14px; }
.prose ul { padding-left: 20px; list-style: disc; }
.prose li { margin-bottom: 8px; }
.prose strong { color: var(--text); }
.prose .updated { color: var(--text-faint); font-size: 0.85rem; margin-bottom: 32px; display: block; }

/* Contact form */
.contact-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 48px; align-items: start; }
@media (max-width: 800px) { .contact-grid { grid-template-columns: 1fr; } }
.field { margin-bottom: 18px; }
.field label { display: block; font-size: 0.86rem; font-weight: 600; margin-bottom: 7px; color: var(--text); }
.field input, .field textarea {
  width: 100%;
  padding: 13px 14px;
  border-radius: 10px;
  border: 1.5px solid var(--border);
  font-family: var(--font-body);
  font-size: 0.95rem;
  background: var(--surface);
  transition: border-color 0.18s var(--ease);
  resize: vertical;
}
.field input:focus, .field textarea:focus { outline: none; border-color: var(--primary); }
.contact-info-item { display: flex; gap: 14px; margin-bottom: 22px; }
.contact-info-item .icon-badge { flex-shrink: 0; margin-bottom: 0; }
.contact-info-item h4 { font-size: 0.98rem; margin-bottom: 4px; }
.contact-info-item p { color: var(--text-muted); font-size: 0.92rem; }

/* ============================================================
   Redirect / 404 pages
   ============================================================ */
.status-page {
  min-height: 70vh;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 40px 24px;
  text-align: center;
}
.status-card { max-width: 420px; }
.status-card .spinner-lg {
  width: 44px; height: 44px;
  border-radius: 50%;
  border: 3.5px solid var(--border);
  border-top-color: var(--primary);
  animation: spin 0.8s linear infinite;
  margin: 0 auto 24px;
}
.status-card h1 { font-size: 1.4rem; margin-bottom: 10px; }
.status-card p { color: var(--text-muted); margin-bottom: 24px; }

/* ============================================================
   Footer
   ============================================================ */
.footer {
  background: var(--ink);
  color: rgba(255,255,255,0.55);
  padding: 56px 0 28px;
  margin-top: 40px;
}
.footer-top {
  display: grid;
  grid-template-columns: 1.6fr repeat(3, 1fr);
  gap: 32px;
  padding-bottom: 40px;
  border-bottom: 1px solid rgba(255,255,255,0.1);
}
@media (max-width: 700px) { .footer-top { grid-template-columns: 1fr 1fr; } }
.footer-brand .brand { color: #fff; margin-bottom: 12px; }
.footer-brand p { font-size: 0.9rem; max-width: 280px; }
.footer-col h5 {
  color: #fff;
  font-size: 0.85rem;
  font-weight: 600;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  margin-bottom: 16px;
}
.footer-col a { display: block; font-size: 0.9rem; padding: 6px 0; transition: color 0.18s var(--ease); }
.footer-col a:hover { color: #fff; }
.footer-bottom {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 12px;
  padding-top: 24px;
  font-size: 0.84rem;
}

```

---


## 📄 `js/app.js`

```javascript
import { db, doc, setDoc, getDoc, serverTimestamp } from "./firebase-config.js";

/* ------------------------------------------------------------
   Config
------------------------------------------------------------ */
const COLLECTION = "links";
const CODE_LENGTH = 6;
const CODE_CHARS = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789";
const MAX_GEN_ATTEMPTS = 6;
const RESERVED_PATHS = ["about", "privacy", "terms", "contact", "redirect", "404", "index", "css", "js"];

/* ------------------------------------------------------------
   Elements
------------------------------------------------------------ */
const form = document.getElementById("shortenForm");
const urlInput = document.getElementById("urlInput");
const submitBtn = document.getElementById("submitBtn");
const errorEl = document.getElementById("formError");
const resultPill = document.getElementById("resultPill");
const resultLink = document.getElementById("resultLink");
const resultRatio = document.getElementById("resultRatio");
const copyBtn = document.getElementById("copyBtn");
const toast = document.getElementById("toast");

/* ------------------------------------------------------------
   Helpers
------------------------------------------------------------ */
function generateCode(len = CODE_LENGTH) {
  let code = "";
  for (let i = 0; i < len; i++) {
    code += CODE_CHARS.charAt(Math.floor(Math.random() * CODE_CHARS.length));
  }
  return code;
}

function normalizeUrl(raw) {
  let value = raw.trim();
  if (!/^https?:\/\//i.test(value)) {
    value = "https://" + value;
  }
  return value;
}

function isValidUrl(value) {
  try {
    const parsed = new URL(value);
    if (!["http:", "https:"].includes(parsed.protocol)) return false;
    // must have a real-looking hostname with a dot, or be localhost
    if (!parsed.hostname.includes(".") && parsed.hostname !== "localhost") return false;
    return true;
  } catch {
    return false;
  }
}

function showError(message) {
  errorEl.textContent = message;
  errorEl.classList.add("show");
  urlInput.classList.add("invalid");
}

function clearError() {
  errorEl.textContent = "";
  errorEl.classList.remove("show");
  urlInput.classList.remove("invalid");
}

function setLoading(isLoading) {
  submitBtn.classList.toggle("loading", isLoading);
  submitBtn.disabled = isLoading;
  submitBtn.querySelector(".btn-label").textContent = isLoading ? "Shortening…" : "Shorten URL";
}

function showToast(message) {
  toast.querySelector(".toast-text").textContent = message;
  toast.classList.add("show");
  clearTimeout(showToast._t);
  showToast._t = setTimeout(() => toast.classList.remove("show"), 3200);
}

async function codeIsAvailable(code) {
  if (RESERVED_PATHS.includes(code.toLowerCase())) return false;
  const snap = await getDoc(doc(db, COLLECTION, code));
  return !snap.exists();
}

async function createShortLink(originalUrl) {
  let code = "";
  let attempts = 0;
  let available = false;

  while (!available && attempts < MAX_GEN_ATTEMPTS) {
    code = generateCode();
    available = await codeIsAvailable(code);
    attempts++;
  }

  if (!available) {
    throw new Error("Could not generate a unique code, please try again.");
  }

  await setDoc(doc(db, COLLECTION, code), {
    originalUrl,
    createdAt: serverTimestamp(),
    clicks: 0,
  });

  return code;
}

/* ------------------------------------------------------------
   Form submit
------------------------------------------------------------ */
if (form) {
  urlInput.addEventListener("input", clearError);

  form.addEventListener("submit", async (e) => {
    e.preventDefault();
    clearError();
    resultPill.classList.remove("show");

    const raw = urlInput.value;
    if (!raw.trim()) {
      showError("Paste a URL to get started.");
      return;
    }

    const normalized = normalizeUrl(raw);
    if (!isValidUrl(normalized)) {
      showError("That doesn't look like a valid URL. Try something like example.com/page.");
      return;
    }
    if (normalized.length > 2048) {
      showError("That URL is too long — please use one under 2048 characters.");
      return;
    }
    if (new URL(normalized).hostname === window.location.hostname) {
      showError("You can't shorten a link that already points here.");
      return;
    }

    setLoading(true);
    try {
      const code = await createShortLink(normalized);
      const shortUrl = `${window.location.origin}/${code}`;

      resultLink.textContent = shortUrl.replace(/^https?:\/\//, "");
      resultLink.dataset.fullUrl = shortUrl;
      const ratio = Math.max(0, Math.round((1 - shortUrl.length / normalized.length) * 100));
      resultRatio.textContent = ratio > 0 ? `${ratio}% shorter than the original link` : "Ready to share";
      resultPill.classList.add("show");
      copyBtn.classList.remove("copied");
      copyBtn.querySelector(".copy-label").textContent = "Copy Link";
      showToast("Your short link is ready.");
      urlInput.value = "";
    } catch (err) {
      console.error(err);
      showError("Something went wrong creating your link. Please try again.");
    } finally {
      setLoading(false);
    }
  });
}

/* ------------------------------------------------------------
   Copy to clipboard
------------------------------------------------------------ */
if (copyBtn) {
  copyBtn.addEventListener("click", async () => {
    const value = resultLink.dataset.fullUrl || resultLink.textContent;
    try {
      await navigator.clipboard.writeText(value);
    } catch {
      const temp = document.createElement("textarea");
      temp.value = value;
      document.body.appendChild(temp);
      temp.select();
      document.execCommand("copy");
      document.body.removeChild(temp);
    }
    copyBtn.classList.add("copied");
    copyBtn.querySelector(".copy-label").textContent = "Copied!";
    showToast("Copied to clipboard.");
    setTimeout(() => {
      copyBtn.classList.remove("copied");
      copyBtn.querySelector(".copy-label").textContent = "Copy Link";
    }, 1800);
  });
}

/* ------------------------------------------------------------
   Mobile nav toggle
------------------------------------------------------------ */
const navToggle = document.getElementById("navToggle");
const navLinks = document.getElementById("navLinks");
if (navToggle && navLinks) {
  navToggle.addEventListener("click", () => {
    navLinks.classList.toggle("open");
    navToggle.setAttribute("aria-expanded", navLinks.classList.contains("open"));
  });
  navLinks.querySelectorAll("a").forEach((a) =>
    a.addEventListener("click", () => navLinks.classList.remove("open"))
  );
}

/* ------------------------------------------------------------
   Scroll reveal
------------------------------------------------------------ */
const revealEls = document.querySelectorAll(".reveal");
if (revealEls.length && "IntersectionObserver" in window) {
  const observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          entry.target.classList.add("in");
          observer.unobserve(entry.target);
        }
      });
    },
    { threshold: 0.15 }
  );
  revealEls.forEach((el) => observer.observe(el));
} else {
  revealEls.forEach((el) => el.classList.add("in"));
}

```

---


## 📄 `js/firebase-config.js`

```javascript
// ============================================================
// Firebase configuration
// ------------------------------------------------------------
// Replace the values below with the config object from your
// own Firebase project:
// Firebase console → Project settings → General → Your apps → SDK setup
// ============================================================
import { initializeApp } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-app.js";
import {
  getFirestore,
  doc,
  setDoc,
  getDoc,
  updateDoc,
  increment,
  serverTimestamp,
} from "https://www.gstatic.com/firebasejs/10.12.2/firebase-firestore.js";

const firebaseConfig = {
  apiKey: "AIzaSyBgxUP7qMY4mdgacaFpI7io8VkeyXegiQw",
  authDomain: "snip-ls-claude889.firebaseapp.com",
  projectId: "snip-ls-claude889",
  storageBucket: "snip-ls-claude889.firebasestorage.app",
  messagingSenderId: "204815076219",
  appId: "1:204815076219:web:fa53cff1dbaa2dbaefcbde",
};

const app = initializeApp(firebaseConfig);
const db = getFirestore(app);

export { db, doc, setDoc, getDoc, updateDoc, increment, serverTimestamp };

```

---


## 📄 `js/redirect.js`

```javascript
import { db, doc, getDoc, updateDoc, increment } from "./firebase-config.js";

const COLLECTION = "links";

const stateEl = document.getElementById("redirectState");
const titleEl = document.getElementById("redirectTitle");
const messageEl = document.getElementById("redirectMessage");
const spinnerEl = document.getElementById("redirectSpinner");
const actionsEl = document.getElementById("redirectActions");

function getCode() {
  const params = new URLSearchParams(window.location.search);
  const fromQuery = params.get("code");
  if (fromQuery) return fromQuery.replace(/\/+$/, "");
  // fallback: derive from pathname, e.g. /abc123
  const path = window.location.pathname.replace(/^\/+|\/+$/g, "");
  return path || null;
}

function showNotFound() {
  spinnerEl.style.display = "none";
  titleEl.textContent = "Link not found";
  messageEl.textContent = "This short link doesn't exist or may have been removed.";
  actionsEl.innerHTML = '<a class="btn btn-primary" href="/">Create a new short link</a>';
}

function showError() {
  spinnerEl.style.display = "none";
  titleEl.textContent = "Something went wrong";
  messageEl.textContent = "We couldn't look up this link right now. Please try again in a moment.";
  actionsEl.innerHTML = '<a class="btn btn-primary" href="/">Back to homepage</a>';
}

async function resolve() {
  const code = getCode();
  if (!code) {
    showNotFound();
    return;
  }

  try {
    const ref = doc(db, COLLECTION, code);
    const snap = await getDoc(ref);

    if (!snap.exists()) {
      showNotFound();
      return;
    }

    const { originalUrl } = snap.data();
    if (!originalUrl) {
      showNotFound();
      return;
    }

    updateDoc(ref, { clicks: increment(1) }).catch(() => {});

    messageEl.textContent = "Taking you to your destination…";
    window.location.replace(originalUrl);
  } catch (err) {
    console.error(err);
    showError();
  }
}

resolve();

```

---


## 📄 `netlify.toml`

```toml
[build]
  publish = "."

# Any request that doesn't match a real file (about.html, css/, js/, etc.)
# is treated as a short code and sent to redirect.html, which looks it up
# in Firestore and forwards the visitor. Netlify only applies this when no
# actual file matches the path, so /about.html, /css/style.css, etc. are
# served normally.
[[redirects]]
  from = "/*"
  to = "/redirect.html?code=:splat"
  status = 200

[[headers]]
  for = "/*"
  [headers.values]
    X-Frame-Options = "SAMEORIGIN"
    X-Content-Type-Options = "nosniff"
    Referrer-Policy = "strict-origin-when-cross-origin"

[[headers]]
  for = "/css/*"
  [headers.values]
    Cache-Control = "public, max-age=31536000, immutable"

[[headers]]
  for = "/js/*"
  [headers.values]
    Cache-Control = "public, max-age=31536000, immutable"

```

---


## 📄 `firestore.rules`

```text
rules_version = '2';

service cloud.firestore {
  match /databases/{database}/documents {

    match /links/{code} {
      // Anyone can look up a link (needed for redirects and the homepage).
      allow read: if true;

      // Anyone can create a link, but only with the expected shape —
      // this is what makes an account-free shortener possible.
      allow create: if request.resource.data.keys().hasOnly(['originalUrl', 'createdAt', 'clicks'])
                    && request.resource.data.originalUrl is string
                    && request.resource.data.originalUrl.size() > 0
                    && request.resource.data.originalUrl.size() < 2048
                    && request.resource.data.clicks == 0
                    && !exists(/databases/$(database)/documents/links/$(code));

      // Only allow the click counter to be incremented, nothing else.
      allow update: if request.resource.data.diff(resource.data).affectedKeys().hasOnly(['clicks'])
                    && request.resource.data.clicks == resource.data.clicks + 1;

      allow delete: if false;
    }
  }
}

```

---


## 📄 `robots.txt`

```text
User-agent: *
Allow: /
Disallow: /redirect.html

Sitemap: https://your-domain.example/sitemap.xml

```

---


## 📄 `sitemap.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://your-domain.example/</loc>
    <changefreq>weekly</changefreq>
    <priority>1.0</priority>
  </url>
  <url>
    <loc>https://your-domain.example/about.html</loc>
    <changefreq>monthly</changefreq>
    <priority>0.6</priority>
  </url>
  <url>
    <loc>https://your-domain.example/privacy.html</loc>
    <changefreq>monthly</changefreq>
    <priority>0.3</priority>
  </url>
  <url>
    <loc>https://your-domain.example/terms.html</loc>
    <changefreq>monthly</changefreq>
    <priority>0.3</priority>
  </url>
  <url>
    <loc>https://your-domain.example/contact.html</loc>
    <changefreq>monthly</changefreq>
    <priority>0.4</priority>
  </url>
</urlset>

```

---


## 📄 `README.md`

```markdown
# Snip — URL Shortener

A fast, account-free URL shortener. Static front end (HTML/CSS/vanilla JS),
Firebase Firestore as the database, ready to deploy on Netlify as-is.

## Folder structure

```
url-shortener/
├── index.html          Homepage — shorten form, features, ad slots
├── about.html
├── privacy.html
├── terms.html
├── contact.html
├── redirect.html        Resolves a short code and forwards to the original URL
├── 404.html
├── css/
│   └── style.css
├── js/
│   ├── firebase-config.js   ← put your Firebase project keys here
│   ├── app.js                Homepage logic (validation, create link, copy, toasts)
│   └── redirect.js           Redirect page logic
├── firestore.rules      Suggested Firestore security rules
├── netlify.toml         Netlify build + redirect config
├── robots.txt
└── sitemap.xml
```

## 1. Create a Firebase project

1. Go to the [Firebase console](https://console.firebase.google.com/) → **Add project**.
2. Once created, go to **Build → Firestore Database → Create database** (start in production mode).
3. Go to **Project settings → General → Your apps → Add app → Web**, register the app, and copy the `firebaseConfig` object.
4. Paste those values into `js/firebase-config.js`, replacing the placeholders:

```js
const firebaseConfig = {
  apiKey: "...",
  authDomain: "...",
  projectId: "...",
  storageBucket: "...",
  messagingSenderId: "...",
  appId: "...",
};
```

These keys are safe to expose in client-side code — Firebase access is controlled by
Firestore security rules, not by hiding the API key.

## 2. Apply the Firestore security rules

In the Firebase console, go to **Firestore Database → Rules** and paste in the
contents of `firestore.rules`, then click **Publish**. This allows anyone to
create and read short links (no login required) while still enforcing basic
shape/validation on writes, which keeps the "no sign-up" experience working
safely.

> Optional hardening: if you see abuse, add [Firebase App Check](https://firebase.google.com/docs/app-check)
> or a Netlify Function + reCAPTCHA in front of link creation to rate-limit writes.

## 3. Update your domain

Replace `https://your-domain.example` in `index.html`, `about.html`,
`privacy.html`, `terms.html`, `contact.html`, `robots.txt`, and `sitemap.xml`
with your real production domain once you know it (Netlify gives you one, or
you can attach a custom domain).

## 4. How short links work

- **Creating a link** (`js/app.js`): a random 6-character code is generated,
  checked for uniqueness in the `links` Firestore collection, then saved as
  `{ originalUrl, createdAt, clicks: 0 }` with the code as the document ID.
- **Visiting a short link** (`example.com/abc123`): `netlify.toml` rewrites
  any path that isn't a real file to `redirect.html?code=abc123`.
  `js/redirect.js` looks up that code in Firestore and forwards the browser
  to `originalUrl` with `window.location.replace()`, and increments the
  click counter.

## 5. Deploy to Netlify

**Option A — drag & drop**
1. Zip or select the project folder.
2. Go to [app.netlify.com/drop](https://app.netlify.com/drop) and drop the folder in.

**Option B — Git-based (recommended)**
1. Push this folder to a GitHub/GitLab/Bitbucket repo.
2. In Netlify: **Add new site → Import an existing project**, pick the repo.
3. Build command: leave blank. Publish directory: `.`
4. Deploy — `netlify.toml` handles the redirect rule automatically.

## 6. Ad slots

Three ad containers are already placed and styled (`.ad-slot .ad-box`) —
below the hero, mid-page, and above the footer — on every content page.
Once you have an AdSense (or other network) snippet, drop it inside the
`.ad-box` divs and remove the placeholder text; the surrounding spacing is
already responsive.

## Notes

- No authentication or user accounts anywhere — by design.
- All short link creation happens directly from the browser to Firestore,
  so there's no server to keep running.
- `redirect.html` is marked `noindex` so search engines index your real
  pages, not the redirect shell.

```

---
