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
