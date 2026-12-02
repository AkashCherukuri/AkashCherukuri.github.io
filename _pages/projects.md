---
title: "Projects"
permalink: /projects/
layout: splash
---

<!-- Split header: the "quick" layer is clipped to the pointer position over the "right" layer. -->
<div id="slider" class="slider">
  <div id="right" class="side">
    <div class="title">
      Getting things done
      <span class="fancy">right.</span>
    </div>
  </div>
  <div id="left" class="side">
    <div class="title">
      Getting things done
      <span class="fancy">quick.</span>
    </div>
  </div>
</div>

<script>
  (function () {
    const slider = document.getElementById("slider");
    const left = document.getElementById("left");

    const onMove = e => {
      const rect = slider.getBoundingClientRect();
      const perc = Math.min(Math.max((e.clientX - rect.left) / rect.width * 100, 0), 100);
      left.style.width = `${perc}%`;
    };

    document.addEventListener("pointermove", onMove, { passive: true });
    document.addEventListener("touchmove", e => onMove(e.touches[0]), { passive: true });
  })();
</script>

<div id="pcard-body">
  <div class="pcard">
    <div class="pcard-content">Offered a Pre-Placement Offer at Samsung Korea for exceptional performance!</div>
  </div>
  <div class="pcard">
    <div class="pcard-content">Test 2</div>
  </div>
  <div class="pcard">
    <div class="pcard-content">Test 3</div>
  </div>
  <div class="pcard">
    <div class="pcard-content">Test 4</div>
  </div>
</div>

<script>
  // Card border/glow follows the pointer (consumed by --mouse-x/--mouse-y in _projects.scss).
  document.getElementById("main").addEventListener("pointermove", e => {
    for (const card of document.querySelectorAll(".pcard")) {
      const rect = card.getBoundingClientRect();
      card.style.setProperty("--mouse-x", `${e.clientX - rect.left}px`);
      card.style.setProperty("--mouse-y", `${e.clientY - rect.top}px`);
    }
  }, { passive: true });
</script>

Page under construction, check back later.

Look at the cool donut while you're here I guess, weee!

<pre id="donut"></pre>

<script>
  // Spinning ASCII torus: sample points on the surface, rotate about the x axis,
  // keep the nearest point per cell and shade it by how much it faces the light.
  (function () {
    const STEP = 0.08;          // sampling step for both surface angles
    const R_TORUS = 5;          // distance from torus centre to tube centre
    const R_TUBE = 2.5;         // tube radius
    const SIZE = 18;            // grid is SIZE x SIZE cells
    const SHADES = ".,-~:;=*$@";
    const LIGHT = [-1, -1, 1].map(c => c / Math.sqrt(3));
    const elem = document.getElementById("donut");

    function draw(angle) {
      const screen = Array.from({ length: SIZE }, () => Array(SIZE).fill(" "));
      const depth = Array.from({ length: SIZE }, () => Array(SIZE).fill(-Infinity));
      const cosA = Math.cos(angle), sinA = Math.sin(angle);

      for (let theta = 0; theta < 2 * Math.PI; theta += STEP) {
        const cosT = Math.cos(theta), sinT = Math.sin(theta);
        for (let phi = 0; phi < 2 * Math.PI; phi += STEP) {
          const cosP = Math.cos(phi), sinP = Math.sin(phi);

          // Point on the torus, then rotated about the x axis.
          const r = R_TORUS - R_TUBE * cosP;
          const x = r * cosT;
          const py = r * sinT, pz = R_TUBE * sinP;
          const y = cosA * py - sinA * pz;
          const z = sinA * py + cosA * pz;

          const row = Math.floor(x + SIZE / 2);
          const col = Math.floor(y + SIZE / 2);
          if (z <= depth[row][col]) continue;
          depth[row][col] = z;

          // Surface normal, rotated the same way, dotted with the light direction.
          const nx = -cosT * cosP, ny0 = -sinT * cosP, nz0 = sinP;
          const ny = cosA * ny0 - sinA * nz0;
          const nz = sinA * ny0 + cosA * nz0;
          const illum = nx * LIGHT[0] + ny * LIGHT[1] + nz * LIGHT[2];

          const shade = Math.min(Math.max(Math.floor(illum * 10), 0), SHADES.length - 1);
          screen[row][col] = SHADES[shade];
        }
      }

      // Double each character so the cells come out roughly square.
      elem.textContent = screen.map(row => row.map(c => c + c).join("")).join("\n");
    }

    let angle = 0;
    const frame = () => {
      draw(angle);
      angle = (angle - 0.04) % (2 * Math.PI);
      requestAnimationFrame(frame);
    };
    requestAnimationFrame(frame);
  })();
</script>
