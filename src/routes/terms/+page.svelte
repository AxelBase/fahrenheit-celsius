<script lang="ts">
  import { base } from '$app/paths';
</script>

<svelte:head>
  <title>Terms and Conditions | Fahrenheit ↔ Celsius Converter</title>
  <meta name="description" content="Terms of use for this free, client-side Fahrenheit to Celsius temperature conversion tool. No warranties, use at your own risk." />
  <meta property="og:title" content="Terms and Conditions | Fahrenheit ↔ Celsius Converter" />
  <meta property="og:description" content="Terms of use for this free, client-side Fahrenheit to Celsius temperature conversion tool. No warranties, use at your own risk." />
  <meta property="og:url" content="{base}/terms" />
  <meta property="og:type" content="website" />
  <meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container fade-in post-layout">
  <div class="breadcrumbs">
    <a href="{base}/">Home</a>
    <span>/</span>
    <p>Terms and Conditions</p>
  </div>

  <article class="prose">
    <h1>Terms and Conditions</h1>

    <p class="post-meta">Effective Date: March 10, 2026</p>

    <h2>1. Acceptance of Terms</h2>
    <p>By accessing or using the <strong>Fahrenheit ↔ Celsius Converter</strong> (the “Service”), you agree to be bound by these Terms and Conditions (“Terms”). If you do not agree, do not use the Service. These Terms may be updated; continued use after changes constitutes acceptance.</p>

    <h2>2. Description of Service</h2>
    <p>The Service is a free, static, client-side web utility that performs real-time bidirectional conversion between Fahrenheit and Celsius temperatures with five-decimal precision. All processing occurs in your browser. <strong>No account, login, or personal information is required or collected</strong>.</p>

    <h2>3. Permitted Use</h2>
    <p>You may use the Service for personal, educational, professional, or commercial reference purposes. You agree not to:</p>
    <ul>
      <li>Attempt to reverse-engineer, decompile, or extract source logic beyond what is visible in browser dev tools</li>
      <li>Use automated systems to overload or scrape the static site</li>
      <li>Misrepresent the output as official scientific or medical advice</li>
      <li>Use the Service in any unlawful manner</li>
    </ul>

    <h2>4. Accuracy and Reliability</h2>
    <p>The conversion formulas used are the standard mathematical definitions:  
    °C = (°F − 32) × 5/9 and °F = (°C × 9/5) + 32, with results rounded to five decimal places. While we strive for correctness, <strong>we provide no warranty</strong> regarding accuracy, completeness, or fitness for any particular purpose. Temperature values should be verified against trusted sources when precision is critical (scientific, medical, industrial, safety-related applications).</p>

    <h2>5. No Warranties</h2>
    <p>The Service is provided “<strong>as is</strong>” and “as available” without warranties of any kind, express or implied, including but not limited to accuracy, reliability, availability, or non-infringement. We disclaim all liability for any errors, interruptions, or consequences arising from use of the Service.</p>

    <h2>6. Limitation of Liability</h2>
    <p>To the fullest extent permitted by law, we shall not be liable for any direct, indirect, incidental, consequential, special, or punitive damages arising from your use of or inability to use the Service, even if advised of the possibility of such damages.</p>

    <h2>7. Third-Party Resources</h2>
    <p>The Service may load Bootstrap CSS from a public CDN. We are not responsible for the availability, security practices, or content of third-party resources. Any issues with CDN assets are outside our control.</p>

    <h2>8. Intellectual Property</h2>
    <p>The design, layout, and JavaScript conversion logic are © 2026 the creator. You may not copy, redistribute, or create derivative works for commercial resale without permission. Personal bookmarking, linking, and sharing the public URL are permitted and encouraged.</p>

    <h2>9. Termination</h2>
    <p>We reserve the right to modify, suspend, or discontinue the Service at any time without notice or liability.</p>

    <h2>10. Governing Law</h2>
    <p>These Terms are governed by the laws of the jurisdiction where the site owner resides, without regard to conflict of law principles.</p>

    <p class="italic-note">Thank you for using the Fahrenheit ↔ Celsius Converter. Enjoy accurate, instant, private temperature conversions.</p>
  </article>
</div>

<style>
  /* Identical style block as the Privacy page above */
  .post-layout {
    max-width: 800px;
    padding-top: 2rem;
    padding-bottom: 4rem;
  }

  .breadcrumbs {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    margin-bottom: 1.5rem;
    font-size: 0.9rem;
    color: var(--text-secondary);
  }
  .breadcrumbs a {
    color: var(--accent-secondary);
  }
  .breadcrumbs a:hover {
    text-decoration: underline;
  }
  .breadcrumbs p {
    margin: 0;
  }

  .prose {
    line-height: 1.8;
  }

  .prose .post-meta {
    color: var(--text-secondary);
    font-size: 0.9rem;
    margin-bottom: 2rem;
    border-bottom: 1px solid var(--border-color);
    padding-bottom: 1rem;
  }

  .prose h1, .prose h2 {
    color: var(--accent-secondary);
  }

  .prose h1 {
    font-size: 2.5rem;
    margin-bottom: 0.5rem;
  }

  .prose h2 {
    margin-top: 2.5rem;
    border-bottom: 1px solid var(--secondary-bg);
    padding-bottom: 0.5rem;
  }

  .prose p {
    color: var(--text-primary);
  }

  .prose ul {
    list-style-type: '→ ';
    padding-left: 1.5rem;
    color: var(--text-primary);
  }
  .prose ul li::marker {
    color: var(--accent-primary);
  }
  .prose ul li {
    padding-left: 0.5rem;
    margin-bottom: 0.5rem;
  }

  .prose .italic-note {
    font-style: italic;
    color: var(--text-secondary);
    text-align: center;
    margin-top: 3rem;
  }
</style>