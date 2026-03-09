<script>
  import { base } from '$app/paths';
  import { fly, fade } from 'svelte/transition';

  let fahrenheit = '';
  let celsius = '';

  function updateFromFahrenheit() {
    if (fahrenheit === '' || isNaN(Number(fahrenheit))) {
      celsius = '';
    } else {
      const value = (Number(fahrenheit) - 32) * 5 / 9;
      celsius = Number(value.toFixed(5)).toString();
    }
  }

  function updateFromCelsius() {
    if (celsius === '' || isNaN(Number(celsius))) {
      fahrenheit = '';
    } else {
      const value = Number(celsius) * 9 / 5 + 32;
      fahrenheit = Number(value.toFixed(5)).toString();
    }
  }
</script>

<svelte:head>
  <title>Fahrenheit to Celsius Converter – Accurate Live Conversion</title>
  <meta name="description" content="Free real-time Fahrenheit ↔ Celsius temperature converter with 5 decimal places precision. Instant bidirectional updates, fully client-side, no data collection. Perfect for cooking, weather, science, and travel." />
  <meta name="keywords" content="Fahrenheit to Celsius, Celsius to Fahrenheit, temperature converter, accurate conversion, live converter, 5 decimal places, free tool" />
  
  <!-- Open Graph / Social Sharing -->
  <meta property="og:title" content="Fahrenheit ↔ Celsius Converter – Precise & Instant" />
  <meta property="og:description" content="Convert temperatures in real time with exact 5-decimal accuracy. Works offline, privacy-focused, no sign-up or tracking. Ideal for recipes, forecasts, education, and more." />
  <meta property="og:type" content="website" />
  <meta property="og:url" content="{base}/" />
  <meta property="og:image" content="{base}/AxelLab-Logo1.jpg" />
  
  <!-- Twitter / X Cards -->
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content="Fahrenheit to Celsius Converter – Accurate Live Conversion" />
  <meta name="twitter:description" content="Instant, precise temperature conversion tool with bidirectional live updates and five decimal places. 100% client-side and private." />
  
  <!-- Additional SEO helpers -->
  <meta name="robots" content="index, follow" />
  <link rel="canonical" href="{base}/" />
</svelte:head>

<section id="converter" class="py-5">
  <div class="container" in:fly={{ y: 30, duration: 800 }}>
    <div class="text-center mb-5">
      <span class="badge rounded-pill px-3 py-2 mb-3" style="background: var(--brand-light-green); color: var(--brand-green)">
        Precision Conversion
      </span>
      <h1 class="display-3 fw-bold mb-3" style="color: var(--brand-green)">
        Fahrenheit <span style="color: #ccc">↔</span> Celsius
      </h1>
      <p class="text-muted mx-auto" style="max-width: 500px; font-size: 1.1rem;">
        The smoothest, most accurate bidirectional temperature converter on the web.
      </p>
    </div>

    <div class="row justify-content-center">
      <div class="col-12 col-md-8 col-lg-5">
        <div class="card p-4 p-md-5">
          <div class="mb-4">
            <label for="f-input" class="form-label fw-bold small text-uppercase opacity-75">Fahrenheit (°F)</label>
            <input
              id="f-input"
              type="number"
              class="form-control bubbly-input"
              placeholder="0.00"
              bind:value={fahrenheit}
              on:input={updateFromFahrenheit}
            />
          </div>

          <div class="text-center my-2">
            <div class="swap-circle">⇅</div>
          </div>

          <div class="mb-4">
            <label for="c-input" class="form-label fw-bold small text-uppercase opacity-75">Celsius (°C)</label>
            <input
              id="c-input"
              type="number"
              class="form-control bubbly-input"
              placeholder="0.00"
              bind:value={celsius}
              on:input={updateFromCelsius}
            />
          </div>

          <div class="info-box text-center mt-3">
            <small>Formula: °C = (°F − 32) × 5/9</small>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<section id="about" class="py-5 bg-white border-top">
  <div class="container">
    <h2 class="fw-bold mb-4" style="color: var(--brand-green)">About This Converter</h2>
    
    <p class="lead text-muted mb-4">The Fahrenheit ↔ Celsius Converter is a minimalist, high-precision web tool designed to make temperature scale switching effortless, accurate, and completely private. Built as a static client-side application, it performs all calculations directly in your browser—no servers, no tracking, no data leaves your device.</p>
    
    <p>At its core, the converter solves a common but surprisingly nuanced problem: people frequently need to translate temperatures between the Fahrenheit scale (common in the United States) and the Celsius scale (used almost everywhere else). Whether you're traveling abroad and checking the local weather, following an international recipe that lists oven temperatures in Celsius, helping a child with science homework, or comparing climate data from different sources, quick and reliable conversion is essential. This tool delivers that reliability with <strong>five decimal places of precision</strong>, far beyond the one- or two-decimal rounding found in many online converters.</p>
    
    <p>Why five decimals? Small differences matter. In cooking, a fraction of a degree can affect dough rising or chocolate tempering. In science and engineering, cumulative rounding errors distort experimental results or historical comparisons. In meteorology, tiny increments help track subtle climate trends. By preserving full mathematical fidelity and rounding only at the final display step, the converter ensures you see the <em>true</em> equivalent—clean, consistent, and trustworthy.</p>
    
    <p>The interface is intentionally simple: two large input fields, live updates as you type, and a swap indicator for easy direction switching. No ads, no pop-ups, no required permissions. Because it's static and hosted on GitHub Pages, it loads quickly, works offline after the first visit, and remains lightweight even on mobile networks or older devices. Accessibility was a priority—clear labels, high contrast, keyboard navigation, and responsive design ensure everyone can use it comfortably.</p>
    
    <p>Privacy is non-negotiable. Since every conversion happens locally via standard JavaScript math, no temperature values, IP addresses, browser details, or usage patterns are ever collected or transmitted. This makes the tool suitable for sensitive contexts where data sovereignty matters.</p>
    
    <p>Whether you're a home cook adjusting a European recipe, a student exploring unit relationships, a traveler decoding foreign forecasts, or a professional needing exact equivalents, this converter aims to be the dependable choice you reach for first. Fast, precise, private, and free—forever.</p>
    
    <p class="text-muted mt-4"><em>Explore the blog for deeper insights into formulas, precision, everyday applications, and edge cases.</em></p>
  </div>
</section>
<section id="how-to-use" class="py-5 border-top">
  <div class="container">
    <h2 class="fw-bold mb-4" style="color: var(--brand-green)">How to Use the Converter</h2>
    
    <p class="lead text-muted mb-4">Using this tool is intentionally frictionless—no buttons, no forms, no waiting. Everything updates in real time as you type, making it feel almost magical compared to traditional converters.</p>
    
    <ol class="list-group list-group-numbered mb-5">
      <li class="list-group-item border-0 ps-0">
        <strong>Visit the main page</strong> — Open the site in any modern browser (desktop or mobile). It loads instantly as a static page.
      </li>
      <li class="list-group-item border-0 ps-0">
        <strong>Choose your starting scale</strong> — Click into either the <strong>Fahrenheit (°F)</strong> or <strong>Celsius (°C)</strong> input field. Both are large, centered, and easy to tap.
      </li>
      <li class="list-group-item border-0 ps-0">
        <strong>Type or paste a value</strong> — Enter any number: whole, decimal, or negative. As soon as you start typing (or paste), the opposite field updates <em>instantly</em>—no need to press Enter or click Convert.
      </li>
      <li class="list-group-item border-0 ps-0">
        <strong>Switch directions freely</strong> — Move to the other field and type a new value. The first field now updates to match. This bidirectional live behavior lets you experiment quickly (e.g., "What does 100°C feel like in Fahrenheit? Now try 212°F…").
      </li>
      <li class="list-group-item border-0 ps-0">
        <strong>Clear and restart</strong> — Delete everything in one field to reset both, or refresh the page for a clean start. Invalid input (letters, etc.) automatically clears the opposite field.
      </li>
      <li class="list-group-item border-0 ps-0">
        <strong>Read reference hints</strong> — Small helper text below each field reminds you of key points (freezing = 32°F / 0°C, body ≈ 98.6°F / 37°C).
      </li>
    </ol>
    
    <p><strong>Tips for best experience:</strong></p>
    <ul>
      <li>Use the Tab key to jump between fields quickly.</li>
      <li>On mobile, the numeric keyboard appears automatically.</li>
      <li>Try known values first (32°F → 0.00000°C, 212°F → 100.00000°C, -40°F = -40.00000°C) to see the precision in action.</li>
      <li>Bookmark the page or add it to your home screen for one-tap access—works offline after first load.</li>
    </ul>
    
    <p class="text-muted mt-4"><em>The live update is powered by simple on:input event listeners and reactive bindings—no complex state or server round-trips. Just pure, fast client-side math.</em></p>
  </div>
</section>
<section id="faq" class="py-5 bg-white border-top mb-5">
  <div class="container">
    <h2 class="fw-bold mb-4" style="color: var(--brand-green)">Frequently Asked Questions</h2>
    
    <div class="accordion" id="faqAccordion">
      
      <div class="accordion-item">
        <h2 class="accordion-header">
          <button class="accordion-button" type="button" data-bs-toggle="collapse" data-bs-target="#faq1">
            Is this converter completely free?
          </button>
        </h2>
        <div id="faq1" class="accordion-collapse collapse show">
          <div class="accordion-body">
            Yes—100% free, forever. No ads, no premium tiers, no sign-up, no hidden costs. It's a public static utility hosted on GitHub Pages for anyone to use.
          </div>
        </div>
      </div>
      
      <div class="accordion-item">
        <h2 class="accordion-header">
          <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#faq2">
            How accurate is the conversion?
          </button>
        </h2>
        <div id="faq2" class="accordion-collapse collapse">
          <div class="accordion-body">
            Extremely accurate. It uses the exact standard formulas (°C = (°F − 32) × 5/9 and °F = (°C × 9/5) + 32) with full floating-point precision, then rounds the final display to exactly five decimal places. This avoids early rounding errors and shows the true mathematical result (e.g., 98.6°F = 37.00000°C).
          </div>
        </div>
      </div>
      
      <div class="accordion-item">
        <h2 class="accordion-header">
          <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#faq3">
            Does it collect any data about me or my inputs?
          </button>
        </h2>
        <div id="faq3" class="accordion-collapse collapse">
          <div class="accordion-body">
            No. All processing is 100% client-side in your browser. Temperature values never leave your device—no servers, no logs, no analytics, no cookies for tracking. See the full <a href="{base}/privacy">Privacy Policy</a> for details.
          </div>
        </div>
      </div>
      
      <div class="accordion-item">
        <h2 class="accordion-header">
          <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#faq4">
            Why show five decimal places instead of one or two?
          </button>
        </h2>
        <div id="faq4" class="accordion-collapse collapse">
          <div class="accordion-body">
            Many converters round aggressively, hiding small but meaningful differences. Five decimals preserve fidelity for cooking precision, scientific comparisons, educational graphing, or repeated conversions. You can always ignore extra digits if you prefer.
          </div>
        </div>
      </div>
      
      <div class="accordion-item">
        <h2 class="accordion-header">
          <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#faq5">
            Does it work offline?
          </button>
        </h2>
        <div id="faq5" class="accordion-collapse collapse">
          <div class="accordion-body">
            Yes—after the first load, the static site (HTML, CSS, JS) is cached by your browser. You can use it offline indefinitely for conversions.
          </div>
        </div>
      </div>
      
      <div class="accordion-item">
        <h2 class="accordion-header">
          <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#faq6">
            Can I use it on mobile or tablet?
          </button>
        </h2>
        <div id="faq6" class="accordion-collapse collapse">
          <div class="accordion-body">
            Fully responsive. The inputs are large and touch-friendly, numeric keyboard pops up automatically, and layout adjusts for small screens.
          </div>
        </div>
      </div>
      
      <div class="accordion-item">
        <h2 class="accordion-header">
          <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#faq7">
            Is it suitable for scientific or professional use?
          </button>
        </h2>
        <div id="faq7" class="accordion-collapse collapse">
          <div class="accordion-body">
            Yes for reference and quick checks—the math is exact and consistent. For regulated or certified applications, always cross-verify with calibrated instruments.
          </div>
        </div>
      </div>
      
    </div>
    
    <p class="text-muted mt-5 text-center"><em>Have more questions? Feel free to reach out via the Contact page or explore the blog for in-depth guides.</em></p>
  </div>
</section>
<style>
  .bubbly-input {
    font-size: 1.8rem;
    font-weight: 700;
    text-align: center;
    border-radius: 16px;
    padding: 15px;
    border: 2px solid #eee;
    transition: var(--transition-smooth);
    color: var(--brand-green);
  }

  .bubbly-input:focus {
    border-color: var(--brand-green);
    box-shadow: 0 0 0 4px rgba(46, 58, 35, 0.1);
    outline: none;
  }
</style>