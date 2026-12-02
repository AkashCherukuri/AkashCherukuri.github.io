---
title: "Video Game Reviews"
layout: splash
sitemap: false
header:
  overlay_image: /assets/images/Reviews/voli.jpg
  actions:
    - label: Guide
      url: /reviews/about/
permalink: /reviews/
excerpt: >
  I plan on mentioning a few games I enjoy here.
---

<div class="text-center">
  <a class="image-button" href="/reviews/KatanaZero"
     style="background-image: url(/assets/images/KatanaZero/kz_but_disp.jpg);">
    <span class="button-text">Katana Zero <br> Review</span>
  </a>
</div>

---
<div class="gameSumm">
  <div class="buttonBox">
    <a class="image-button" href="https://store.steampowered.com/app/753640/Outer_Wilds/"
       style="background-image: url(/assets/images/Reviews/outerWilds/outer_wilds.jpg);">
      <span class="button-text">Outer Wilds <br> Steam</span>
    </a>
  </div>
  <div class="summ" style="color: #ff7d25;">
    Interstellar archeology, timeloop nihilism, and inevitability of death. <br>
    You explore a solar system trying to uncover its mysteries while fighting against the flow of time. <br>
    It is an experience like none other, and I often wish I could play it again for the first time.
  </div>
</div>
---

<script>
  // Desktop only: on hover, slide the button aside and fade the summary in once
  // the width transition (0.3s, see _reviews.scss) has finished. On touch or
  // narrow screens the CSS shows the summary below the button instead.
  (function () {
    const hoverQuery = window.matchMedia("(hover: hover) and (min-width: 769px)");

    document.querySelectorAll(".gameSumm").forEach(function (gameSumm) {
      let fadeTimer;

      gameSumm.addEventListener("mouseenter", function () {
        if (!hoverQuery.matches) return;
        gameSumm.classList.add("is-open");
        fadeTimer = setTimeout(() => gameSumm.classList.add("is-shown"), 300);
      });

      gameSumm.addEventListener("mouseleave", function () {
        clearTimeout(fadeTimer);
        gameSumm.classList.remove("is-open", "is-shown");
      });
    });
  })();
</script>
