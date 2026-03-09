<script lang="ts">
  import "../app.css";
  import { base } from '$app/paths';
  import { fly, fade } from 'svelte/transition';
  
  const currentYear = new Date().getFullYear();
  let isDropdownOpen = false;
  
  function toggleDropdown() { isDropdownOpen = !isDropdownOpen; }
  function closeDropdown() { isDropdownOpen = false; }
  
  function clickOutside(node: HTMLElement) {
    const handleClick = (event: MouseEvent) => {
      if (node && !node.contains(event.target as Node)) {
        node.dispatchEvent(new CustomEvent('click_outside'));
      }
    };
    document.addEventListener('click', handleClick, true);
    return {
      destroy() { document.removeEventListener('click', handleClick, true); }
    };
  }
</script>

<header class="custom-navbar fixed-top bg-white">
  <nav class="container d-flex justify-content-between align-items-center py-2">
    <div class="d-flex align-items-center gap-3">
      <a href="{base}/" class="d-flex align-items-center text-decoration-none">
        <img src="{base}/AxelLab-Logo.ico" alt="Logo" style="height: 38px;" class="me-2" />
        <span class="brand-text fw-bold fs-4">AxelBase</span>
      </a>

      <div class="position-relative ms-2" use:clickOutside on:click_outside={closeDropdown}>
        <button 
          class="bmac-button d-flex align-items-center gap-2 text-white border-0 px-3 py-2 rounded-pill shadow-sm"
          on:click={toggleDropdown}
        >
          <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="currentColor">
            <path d="M2,21V19H20V21H2M20,8V5H4V8H20M20,10H4V13C4,14.38 4.5,15.63 5.31,16.58L11.64,19H12.36L18.69,16.58C19.5,15.63 20,14.38 20,13V10M16,2H8V4H16V2Z" />
          </svg>
          <span class="d-none d-md-inline fw-semibold">Coffee</span>
        </button>

        {#if isDropdownOpen}
          <div class="bmac-dropdown" transition:fly={{ y: 10, duration: 300 }}>
            <div class="dropdown-header-tip">Support the Project</div>
            <a href="https://buymeacoffee.com/axelbase" target="_blank" on:click={closeDropdown}>
              <span class="amount">$3</span> <span>Small Coffee</span>
            </a>
            <a href="https://buymeacoffee.com/axelbase" target="_blank" on:click={closeDropdown}>
              <span class="amount">$5</span> <span>Medium Coffee</span>
            </a>
            <a href="https://buymeacoffee.com/axelbase" target="_blank" on:click={closeDropdown}>
              <span class="amount">$10</span> <span>Large Coffee</span>
            </a>
            <a href="https://buymeacoffee.com/axelbase" target="_blank" on:click={closeDropdown} class="custom-amount">
              Custom Amount
            </a>
            <a href="bitcoin:bc1q3p0e6vt492m4w4fpz5m2cl4zcfuqqkgaj6myc9" on:click={closeDropdown} class="crypto-link">
              Bitcoin
            </a>
          </div>
        {/if}
      </div>
    </div>

    <ul class="d-none d-lg-flex align-items-center gap-4 m-0 list-unstyled">
      <li><a class="nav-link-custom" href="{base}/">Home</a></li>
      <li><a class="nav-link-custom" href="{base}/#about">About</a></li>
      <li><a class="nav-link-custom" href="{base}/#how-to-use">How to Use</a></li>
      <li><a class="nav-link-custom" href="{base}/#faq">FAQ</a></li>
      <li><a class="nav-link-custom btn-blog" href="{base}/blog">Blog</a></li>
    </ul>
  </nav>
</header>

<main>
  <slot />
</main>

<footer class="relative border-top py-3">
  <div class="container d-flex flex-column flex-md-row justify-content-between align-items-center">
    <p class="m-0 text-muted small">
      © {currentYear} <strong>AxelBase</strong> Fahrenheit to Celsius Converter
    </p>
    <div class="d-flex gap-4 mt-2 mt-md-0">
      <a href="{base}/privacy" class="footer-link">Privacy</a>
      <a href="{base}/terms" class="footer-link">Terms</a>
    </div>
  </div>
</footer>

<style>
  .custom-navbar {
    height: 70px;
    display: flex;
    align-items: center;
    box-shadow: 0 4px 20px rgba(0,0,0,0.04);
    z-index: 1050;
  }

  .brand-text {
    color: var(--brand-green);
    letter-spacing: -0.5px;
  }

  .nav-link-custom {
    color: #555;
    font-weight: 600;
    text-decoration: none;
    transition: var(--transition-smooth);
    padding: 8px 12px;
    border-radius: 10px;
  }

  .nav-link-custom:hover {
    color: var(--brand-green);
    background: var(--brand-light-green);
  }

  .btn-blog {
    background: var(--brand-green);
    color: white !important;
    padding: 8px 20px;
    border-radius: 20px;
  }

  .btn-blog:hover {
    background: var(--brand-green-hover);
    transform: scale(1.05);
  }

  /* BMAC Styling */
  .bmac-button {
    background: var(--brand-green);
    transition: var(--transition-smooth);
  }

  .bmac-button:hover {
    transform: scale(1.05);
    background: var(--brand-green-hover);
  }

  .bmac-dropdown {
    position: absolute;
    top: 55px;
    left: 0;
    width: 240px;
    background: white;
    border-radius: 20px;
    box-shadow: 0 15px 40px rgba(0,0,0,0.15);
    border: 1px solid #eee;
    overflow: hidden;
    z-index: 2000;
  }

  .dropdown-header-tip {
    background: var(--brand-light-green);
    padding: 10px 20px;
    font-size: 0.75rem;
    font-weight: 700;
    text-transform: uppercase;
    color: var(--brand-green);
  }

  .bmac-dropdown a {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 12px 20px;
    color: #444;
    text-decoration: none;
    font-size: 0.9rem;
    border-bottom: 1px solid #f8f8f8;
    transition: var(--transition-smooth);
  }

  .bmac-dropdown a:hover {
    background: #f9fbf9;
    padding-left: 25px;
    color: var(--brand-green);
  }

  .amount {
    font-weight: 700;
    color: var(--brand-green);
    background: var(--brand-light-green);
    padding: 2px 8px;
    border-radius: 8px;
  }

  .crypto-link {
    background: #fffdf2 !important;
    font-weight: 600;
  }

  .footer-link {
    text-decoration: none;
    color: #666;
    font-size: 0.85rem;
    font-weight: 500;
  }

  .footer-link:hover {
    color: var(--brand-green);
  }
</style>