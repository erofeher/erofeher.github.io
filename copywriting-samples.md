---
layout: default
title: Copywriting Samples
---

<link rel="stylesheet" href="{{ "/assets/style.css" | relative_url }}">

<section class="hero-stage">
  <div class="subpage-shell wrapper">
    <main class="content-column">
      <span class="section-kicker">Portfolio</span>
      <h1 class="hero-section-title">Copywriting Samples</h1>
      <p class="section-text">Technical marketing and B2B copywriting samples that translate complex technology into clear business value.</p>
      <div class="subpage-stack">
        <section class="subpage-card copywriting-sample-card">
          <a href="{{ "/copywriting-samples/beyond-automation-ai-marketing/" | relative_url }}" class="copywriting-thumbnail"><img src="{{ "/copywriting-samples/beyond-automation-ai-marketing/assets/hero-image.png" | relative_url }}" alt="Connected AI marketing ecosystem illustration"></a>
          <div>
            <span class="sample-tags">Technical Marketing · AI · Enterprise Workflows</span>
            <h2>Beyond Automation: Building a Connected AI Marketing Ecosystem</h2>
            <p>An independent article exploring why connected workflows, shared context, human governance and feedback matter more than isolated AI tools.</p>
            <a class="text-link" href="{{ "/copywriting-samples/beyond-automation-ai-marketing/" | relative_url }}">Read article →</a>
          </div>
        </section>
        <section class="subpage-card copywriting-sample-card">
          <a href='{{ "/copywriting-samples/scaling-enterprise-ai-with-amazon-bedrock-and-anthropic-claude/" | relative_url }}' class="copywriting-thumbnail"><img src='{{ "/copywriting-samples/scaling-enterprise-ai-with-amazon-bedrock-and-anthropic-claude/assets/hero-image.png" | relative_url }}' alt="Conceptual enterprise AI cloud platform"></a>
          <div>
            <span class="sample-tags">Deep-Tech · Cloud Architecture · Enterprise AI</span>
            <h2>Scaling Enterprise AI with Amazon Bedrock and Anthropic Claude</h2>
            <p>A practical exploration of managed foundation model access, AI inference architecture, governance, security and scaling with Amazon Bedrock and Claude.</p>
            <a class="text-link" href='{{ "/copywriting-samples/scaling-enterprise-ai-with-amazon-bedrock-and-anthropic-claude/" | relative_url }}'>Read article →</a>
          </div>
        </section>
        <section class="subpage-card copywriting-sample-card">
          <a href='{{ "/copywriting-samples/your-startup-needs-a-product-not-a-cloud-infrastructure-team/" | relative_url }}' class="copywriting-thumbnail"><img src='{{ "/copywriting-samples/your-startup-needs-a-product-not-a-cloud-infrastructure-team/assets/linkedin-visual.png" | relative_url }}' alt="Product focus and cloud infrastructure editorial illustration"></a>
          <div><span class="sample-tags">CEO Ghostwriting · LinkedIn · Cloud Strategy</span>
            <h2>Your Startup Needs a Product, Not a Cloud Infrastructure Team</h2><p>An independent executive thought leadership sample inspired by Labyrinth Labs, with a LinkedIn post and six-page visual carousel.</p>
            <a class="text-link" href='{{ "/copywriting-samples/your-startup-needs-a-product-not-a-cloud-infrastructure-team/" | relative_url }}'>View sample →</a></div>
        </section>
        <section class="subpage-card copywriting-sample-card">
          <a href='{{ "/copywriting-samples/stop-building-cloud-infrastructure-from-scratch/" | relative_url }}' class="copywriting-thumbnail"><img src='{{ "/copywriting-samples/stop-building-cloud-infrastructure-from-scratch/assets/hero.png" | relative_url }}' alt="Modular cloud infrastructure foundation illustration"></a>
          <div>
            <span class="sample-tags">Technical Marketing · Cloud Infrastructure · DevOps</span>
            <h2>Stop Building Cloud Infrastructure from Scratch: A Smarter Approach to Scaling</h2>
            <p>An independent technical marketing article exploring reusable cloud foundations, infrastructure automation and scalable architecture, featuring Labyrinth Labs and real-world use cases.</p>
            <a class="text-link" href='{{ "/copywriting-samples/stop-building-cloud-infrastructure-from-scratch/" | relative_url }}'>Read article →</a>
          </div>
        </section>
      </div>
    </main>
  </div>
</section>

<script>
  document.addEventListener('DOMContentLoaded', function () {
    const button = document.querySelector('.theme-toggle');
    if (!button) return;
    if (localStorage.getItem('portfolio-theme') === 'dark') document.body.classList.add('dark-mode');
    button.addEventListener('click', function () {
      document.body.classList.toggle('dark-mode');
      localStorage.setItem('portfolio-theme', document.body.classList.contains('dark-mode') ? 'dark' : 'light');
    });
  });
</script>
