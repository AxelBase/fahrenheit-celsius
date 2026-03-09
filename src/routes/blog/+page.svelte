<script lang="ts">
  import { base } from '$app/paths';
  import { fly, fade } from 'svelte/transition';

  const posts = [
    { 
      href: '/blog/posts/post1', 
      title: 'Introducing the Converter', 
      tag: 'News',
      description: 'A simple, precise, client-side tool for instant bidirectional temperature conversions displayed to five decimal places.' 
    },
    { 
      href: '/blog/posts/post2', 
      title: 'How Live Conversion Works', 
      tag: 'Engineering',
      description: 'Explore the real-time update mechanism: as you type in Fahrenheit, Celsius updates instantly using precise event handling.' 
    },
    { 
      href: '/blog/posts/post3', 
      title: 'Mastering 5-Decimal Precision', 
      tag: 'Science',
      description: 'Why five decimal places matter for scientific accuracy and how our tool ensures reliable rounding without errors.' 
    },
    { 
      href: '/blog/posts/post4', 
      title: 'Core Conversion Formulas', 
      tag: 'Math',
      description: 'A clear breakdown of the mathematics behind the scenes: from freezing points to absolute zero equivalents.' 
    },
    { 
      href: '/blog/posts/post5', 
      title: 'Everyday Conversion Tips', 
      tag: 'Guides',
      description: 'Quick mental approximation tricks alongside the tool’s exact output — useful for travel, weather, or recipes.' 
    },
    { 
      href: '/blog/posts/post6', 
      title: 'Real-World Applications', 
      tag: 'Lifestyle',
      description: 'How accurate conversion helps in daily scenarios — interpreting forecasts, cooking, or calibrating lab experiments.' 
    },
    { 
      href: '/blog/posts/post7', 
      title: 'Why Precision Matters', 
      tag: 'Education',
      description: 'Examining special values like body temperature and how the tool handles negative values and boundary conditions.' 
    }
  ];
</script>

<svelte:head>
  <title>Blog | AxelBase Temperature Insights</title>
  <meta name="description" content="In-depth articles and practical guides on using our precise temperature conversion utility." />
</svelte:head>

<div class="container py-5">
  <header class="blog-header" in:fade={{ duration: 800 }}>
    <span class="badge rounded-pill mb-3">Knowledge Base</span>
    <h1 class="display-4 fw-bold">AxelBase Blog</h1>
    <p class="subtitle">
      Explore guides, tips, and explanations about accurate temperature conversion. 
      Learn how to get the most from our privacy-focused, 5-decimal precision tool.
    </p>
  </header>

  <div class="posts-grid">
    {#each posts as post, i}
      <div in:fly={{ y: 20, duration: 600, delay: i * 100 }}>
        <a href="{base}{post.href}" class="card post-card h-100">
          <div class="card-body p-4">
            <div class="d-flex justify-content-between align-items-center mb-3">
               <span class="post-tag">{post.tag}</span>
               <small class="text-muted">5 min read</small>
            </div>
            <h2 class="post-title">{post.title}</h2>
            <p class="post-description">{post.description}</p>
            <div class="read-more mt-auto">
              Read Article 
              <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="5" y1="12" x2="19" y2="12"></line><polyline points="12 5 19 12 12 19"></polyline></svg>
            </div>
          </div>
        </a>
      </div>
    {/each}
  </div>
</div>

<style>
  .blog-header {
    text-align: center;
    margin-bottom: 4rem;
  }

  .blog-header h1 {
    color: var(--brand-green);
    letter-spacing: -1.5px;
  }

  .badge {
    background: var(--brand-light-green);
    color: var(--brand-green);
    font-weight: 600;
    font-size: 0.9rem;
  }

  .subtitle {
    font-size: 1.15rem;
    color: #666;
    max-width: 650px;
    margin: 0 auto;
    line-height: 1.6;
  }

  .posts-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
    gap: 2rem;
  }

  .post-card {
    text-decoration: none;
    border: 1px solid rgba(46, 58, 35, 0.05);
    background: white;
    transition: all 0.4s cubic-bezier(0.165, 0.84, 0.44, 1);
  }

  .post-card:hover {
    transform: translateY(-8px);
    box-shadow: 0 20px 40px rgba(46, 58, 35, 0.12) !important;
    border-color: var(--brand-green);
  }

  .post-tag {
    font-size: 0.75rem;
    text-transform: uppercase;
    font-weight: 700;
    letter-spacing: 1px;
    color: var(--brand-green);
    opacity: 0.7;
  }

  .post-title {
    font-size: 1.4rem;
    font-weight: 700;
    color: #1a1a1a;
    margin-bottom: 1rem;
    line-height: 1.3;
    transition: color 0.3s ease;
  }

  .post-card:hover .post-title {
    color: var(--brand-green);
  }

  .post-description {
    color: #555;
    font-size: 0.95rem;
    line-height: 1.6;
    margin-bottom: 1.5rem;
  }

  .read-more {
    color: var(--brand-green);
    font-weight: 700;
    display: flex;
    align-items: center;
    gap: 8px;
    font-size: 0.9rem;
    transition: gap 0.3s ease;
  }

  .post-card:hover .read-more {
    gap: 15px;
  }

  @media (max-width: 768px) {
    .blog-header h1 {
      font-size: 2.2rem;
    }
    .posts-grid {
      grid-template-columns: 1fr;
    }
  }
</style>