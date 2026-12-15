<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#153a2c">
  <meta name="description" content="Meet the trees, birds, and quiet helpers that make a forest a living community.">
  <title>Forest life — Into the Woods</title>
  <link rel="icon" href="assets/favicon.svg" type="image/svg+xml">
  <link rel="stylesheet" href="styles.css">
  <script src="script.js" defer></script>
</head>
<body>
  <header class="site-header">
    <a class="brand" href="index.html" aria-label="Into the Woods home"><span class="brand-mark" aria-hidden="true">✳</span><span>into the <strong>woods</strong></span></a>
    <button class="menu-toggle" type="button" aria-expanded="false" aria-controls="site-nav">Menu</button>
    <nav class="site-nav" id="site-nav" aria-label="Main navigation">
      <a href="index.html">Welcome</a><a href="trails.html">Find a trail</a><a href="wildlife.html" aria-current="page">Forest life</a>
    </nav>
    <a class="header-cta" href="#forest-neighbors">Look closer <span aria-hidden="true">↗</span></a>
  </header>
  <main>
    <section class="page-hero life-page-hero">
      <div class="page-heading">
        <p class="eyebrow"><span class="eyebrow-dot"></span> Chapter two · the neighborhood</p>
        <h1>A whole world<br><em>under one roof.</em></h1>
        <p>That leafy canopy is home to a bustling community. Meet a few of the neighbors who keep this place alive.</p>
      </div>
      <aside class="guide-note">
        <div class="avatar"><img src="assets/guide.svg" alt="Mara, your forest guide"></div>
        <div><span class="guide-overline">MARA SAYS</span><p class="guide-quote" data-guide-quote>“The forest isn’t a collection of trees. It’s a community.”</p><button class="guide-next" type="button" data-guide-next>Another forest fact <span aria-hidden="true">↗</span></button></div>
      </aside>
    </section>

    <section class="neighbors-section" id="forest-neighbors">
      <div class="section-heading">
        <div><span class="section-kicker">Small lives, big jobs</span><h2>Meet the neighbors</h2></div>
        <p class="heading-aside">Tap a card to learn a little more.</p>
      </div>
      <div class="neighbor-grid">
        <details class="neighbor-card neighbor-tree">
          <summary><span class="neighbor-illustration" aria-hidden="true">♧</span><span class="neighbor-type">THE QUIET GIANTS</span><strong>Old trees</strong><span class="neighbor-prompt">Open field note <b aria-hidden="true">+</b></span></summary>
          <div class="neighbor-detail"><p>Old trees store carbon, shade the soil, and offer shelter to generations of birds, insects, and mammals.</p><span>FIELD NOTE · TREE RINGS tell a story of changing seasons.</span></div>
        </details>
        <details class="neighbor-card neighbor-bird">
          <summary><span class="neighbor-illustration" aria-hidden="true">♬</span><span class="neighbor-type">THE EARLY RISERS</span><strong>Forest birds</strong><span class="neighbor-prompt">Open field note <b aria-hidden="true">+</b></span></summary>
          <div class="neighbor-detail"><p>Birds spread seeds, pollinate flowers, and help keep insect populations in balance. Their songs are a forest weather report.</p><span>FIELD NOTE · PAUSE and count how many different calls you hear.</span></div>
        </details>
        <details class="neighbor-card neighbor-fungi">
          <summary><span class="neighbor-illustration" aria-hidden="true">✿</span><span class="neighbor-type">THE HIDDEN HELPERS</span><strong>Fungi & moss</strong><span class="neighbor-prompt">Open field note <b aria-hidden="true">+</b></span></summary>
          <div class="neighbor-detail"><p>Fungi help break down fallen leaves and wood, returning nutrients to the soil. Mosses hold moisture like a tiny green sponge.</p><span>FIELD NOTE · LOOK, ADMIRE, but leave wild fungi undisturbed.</span></div>
        </details>
      </div>
    </section>

    <section class="quiz-panel" aria-labelledby="quiz-title">
      <div><span class="section-kicker">A quick forest check-in</span><h2 id="quiz-title">Who keeps the forest floor tidy?</h2><p>Choose an answer, and Mara will reveal the secret cleanup crew.</p></div>
      <div class="quiz-options" role="group" aria-label="Choose who helps clean the forest floor">
        <button type="button" class="quiz-option" data-answer="bird">The birds</button>
        <button type="button" class="quiz-option" data-answer="fungi">Fungi and tiny decomposers</button>
        <button type="button" class="quiz-option" data-answer="wind">Just the wind</button>
      </div>
      <p class="quiz-feedback" aria-live="polite">Pick one to see what Mara says.</p>
    </section>
  </main>
  <footer class="site-footer"><a class="brand footer-brand" href="index.html"><span class="brand-mark" aria-hidden="true">✳</span><span>into the <strong>woods</strong></span></a><p>Leave only footprints. Take only good memories.</p><span>Made for curious wanderers · 2025</span></footer>
</body>
</html>
