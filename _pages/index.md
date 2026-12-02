---
title: "Hello."
layout: splash
sitemap: false
header:
  overlay_image: /assets/images/Home/home_head.jpg
  actions:
    - label: Github
      url: https://github.com/AkashCherukuri
excerpt: >
  I am Akash Cherukuri, a senior undergraduate in the Computer Science and Engineering department of IIT Bombay.
permalink: /
intro1:
  - excerpt: Feel free to go through the content on my website through the tabs located at the top. You can also search for anything specific.
---

{% include feature_row id="intro1" type="center" %}

<!-- TODO: a blinking cursor somewhere would be super cool -->

<div class="container">
  <!-- Card hover effect inspired by Hyperplexed -->
  <div class="card-wrap">
    <a class="card" href="/projects/">
      <div class="card-content">
        <h3 class="card-title">My academic and professional portfolio</h3>
        <h4 class="card-subtitle"></h4>
      </div>
    </a>
  </div>
  <div class="image">
    <img src="/assets/images/me.jpeg" class="home-img" alt="Photo of Akash">
  </div>
</div>

<script>
  // Split the subtitle into words so they can slide in one after another on hover.
  (function () {
    const subtitle = document.querySelector(".card-subtitle");
    const text = "Click to be redirected, or keep scrolling to know a little more about me";

    text.split(" ").forEach((wordText, index) => {
      const word = document.createElement("span");
      word.textContent = `${wordText} `;
      word.classList.add("card-subtitle-word");
      word.style.transitionDelay = `${index * 40}ms`;
      subtitle.appendChild(word);
    });
  })();
</script>

<h1 class="section-title">Sup.</h1>

Welcome to my website, hope you enjoy your stay. <br> I work on this site whenever inspiration strikes me, so you can expect occasional updates to keep it fresh and relevant.

I am proficient in multiple programming languages including <span class="hl">C++</span> and <span class="hl">Python</span>. <br> As a passionate machine learning enthusiast, I am eager to explore the diverse range of applications this field has to offer across various industries and domains.
<br>
I have experience working with various frontend technologies including <span class="hl">ReactJS</span>, <span class="hl">Angular</span>, and <span class="hl">Django</span>, among others.

<h1 class="section-title">Hobbies and Interests.</h1>

<div class="container">
  <div class="image">
    <img src="/assets/images/dnd.jpg" class="home-img" alt="Playing Dungeons and Dragons with friends">
  </div>
  <div class="text">
    <p>
      I am interested in <span class="hl">Dungeons and Dragons</span>, and I participate in sessions with friends when we all are free.
    </p>
    <p>
      Recently, I've been exploring the world of <span class="hl">3D printing</span> and modeling as a way to create unique figurines and other captivating trinkets to enhance our gaming campaigns.
    </p>
    <p>
      There's a picture of us playing DnD together in my room!
    </p>
  </div>
</div>

<div class="container">
  <div class="text">
    <p>After a few months of self-guided learning, I've gained proficiency in both <span class="hl">Fusion360</span> and <span class="hl">Blender</span>, which has allowed me to bring my imaginative designs to life.</p>
    <p>I occasionally sketch, and am currently attempting to wrap my head around using my ipad for digital art.</p>
    <p>I enjoy listening to music with a blend of <span class="hl">synthwave</span>, <span class="hl">heavy metal</span> and <span class="hl">electronic</span>. I listen to numerous artists, but <a href="https://open.spotify.com/artist/1l2oLiukA9i5jEtIyNWIEP?si=YP0UdcQkR2GvrFpOwVdIQQ">Carpenter Brut</a>'s distinctive style has struck a particular chord with me and currently stands out as my favorite.</p>
    <p>I cherish playing video games that have <span class="hl">great storylines</span>, <span class="hl">unique gameplay mechanics</span>, or are just really <span class="hl">fun to play</span>. I'm so into them that I even made a special tab at the top! If you're interested, feel free to <a href="/reviews">check it out</a>!</p>
  </div>
  <div class="image">
    <img src="/assets/images/Home/cb.png" class="home-img" alt="Carpenter Brut - Turbo Killer cover art">
  </div>
</div>

<hr>
<div class="outro">
  That's all for now. Feel free to <a href="/feedback">contact me</a> if you wanna get in touch or just chat. <br>
  <img id="skull_anim" src="/assets/images/Home/uk_frames/frame1.png" alt="">
</div>

<script>
  // Two-frame skull animation; each frame has its own duration.
  (function () {
    const frames = [
      { src: "/assets/images/Home/uk_frames/frame1.png", ms: 800 },
      { src: "/assets/images/Home/uk_frames/frame2.png", ms: 650 },
    ];
    const skull = document.getElementById("skull_anim");
    let idx = 0;

    const next = () => {
      skull.src = frames[idx].src;
      setTimeout(next, frames[idx].ms);
      idx = (idx + 1) % frames.length;
    };
    next();
  })();
</script>
