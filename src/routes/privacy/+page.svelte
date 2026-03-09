<script lang="ts">
  import { base } from '$app/paths';
</script>

<svelte:head>
  <title>Privacy Policy | Fahrenheit ↔ Celsius Converter</title>
  <meta name="description" content="Our privacy policy explains why this client-side temperature converter collects no personal data and keeps everything on your device." />
  <meta property="og:title" content="Privacy Policy | Fahrenheit ↔ Celsius Converter" />
  <meta property="og:description" content="Our privacy policy explains why this client-side temperature converter collects no personal data and keeps everything on your device." />
  <meta property="og:url" content="{base}/privacy" />
  <meta property="og:type" content="website" />
  <meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container fade-in post-layout">
  <div class="breadcrumbs">
    <a href="{base}/">Home</a>
    <span>/</span>
    <p>Privacy Policy</p>
  </div>

  <article class="prose">
    <h1>Privacy Policy</h1>

    <p class="post-meta">Effective Date: March 10, 2026</p>

    <h2>1. Introduction</h2>
    <p>Welcome to the <strong>Fahrenheit ↔ Celsius Converter</strong>, a simple, static web utility for bidirectional temperature conversion. This Privacy Policy describes how we handle information when you use our tool. We are committed to <strong>maximum privacy</strong> and operate under a strict <em>no-data-collection</em> model. Because the converter runs entirely in your browser using client-side JavaScript, <strong>we do not collect, store, transmit, or process any personal information</strong> whatsoever.</p>

    <h2>2. Information We Do Not Collect</h2>
    <p>We deliberately designed the tool to leave zero footprint. We do <strong>not</strong> collect:</p>
    <ul>
      <li>Personal Identifiable Information (<strong>PII</strong>) such as names, email addresses, or any identifiers</li>
      <li>Device or network data including IP addresses, browser fingerprints, screen resolution, or location</li>
      <li>Input data – any temperature values you enter remain exclusively in your browser’s memory during your session</li>
      <li>Usage analytics, session logs, or tracking events of any kind</li>
      <li>Cookies, localStorage, sessionStorage, or IndexedDB for persistent tracking purposes</li>
    </ul>
    <p>All conversion calculations happen locally. Nothing ever leaves your device.</p>

    <h2>3. How the Tool Operates</h2>
    <p>When you visit and use the converter:</p>
    <ul>
      <li>Temperature values are processed using standard JavaScript math operations</li>
      <li>Live updates occur via <em>on:input</em> event listeners and reactive bindings</li>
      <li>No HTTP requests are made except for the initial static page load and any CDN assets (Bootstrap CSS)</li>
      <li>Browser temporary memory may hold your current input during the session, but it is discarded on refresh or navigation</li>
    </ul>
    <p>This architecture guarantees <strong>complete data isolation</strong> and makes the tool suitable even for privacy-sensitive environments.</p>

    <h2>4. Third-Party Services & CDNs</h2>
    <p>We use Bootstrap via a public CDN for styling only. The CDN provider may log standard HTTP request metadata (IP, user-agent, etc.) as part of normal web serving. We have no control over or access to this information, and it is not linked to any tool usage.</p>

    <h2>5. Cookies and Tracking Technologies</h2>
    <p>The converter <strong>does not set or read any cookies</strong>. We do not employ trackers, pixels, beacons, or fingerprinting techniques. Your visit remains <em>fully stateless</em> from our perspective.</p>

    <h2>6. Security Considerations</h2>
    <p>Although we collect nothing, we recommend:</p>
    <ul>
      <li>Using an up-to-date browser with a good security posture</li>
      <li>Avoiding public or shared devices when entering sensitive context (though no sensitive data is collected here)</li>
      <li>Clearing browser cache periodically if desired</li>
    </ul>

    <h2>7. Children’s Privacy</h2>
    <p>Our tool is not directed at children under 13. We do not knowingly collect data from anyone under 13. If you believe a child has used the service, please contact us.</p>

    <h2>8. Changes to This Policy</h2>
    <p>We may revise this Privacy Policy occasionally. The updated version will be posted here with a new effective date. Continued use constitutes acceptance of changes.</p>

    <p class="italic-note">By using the Fahrenheit ↔ Celsius Converter you acknowledge and agree to this <strong>zero-data-collection</strong> privacy commitment. Your temperatures stay yours.</p>
  </article>
</div>

<style>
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