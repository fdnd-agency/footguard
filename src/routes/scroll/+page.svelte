<script>
</script>

<section class="spacer">
  <h1>Scroll ↓</h1>
</section>

<div class="mountain"></div>

<div class="spacer"></div>

<style>
  .spacer {
    height: 100vh;
    display: grid;
    place-items: center;
  }

  .mountain {
    width: 100%;
    aspect-ratio: 16 / 9;
    margin: 0 auto;
    background: linear-gradient(180deg, #94a3b8 0%, #334155 100%);

    /* Fallback / start shape */
    clip-path: polygon(
      0% 100%,
      0% 70%,
      15% 55%,
      25% 62%,
      40% 25%,
      50% 10%,
      60% 30%,
      72% 50%,
      85% 40%,
      100% 65%,
      100% 100%
    );

    animation: mountain-morph linear both;
    animation-timeline: view();
    animation-range: entry 0% cover 60%;
  }

  @keyframes mountain-morph {
    from {
      /* Mountain A: one dominant peak on the left of center */
      clip-path: polygon(
        0% 100%,
        0% 70%,
        15% 55%,
        25% 62%,
        40% 25%,
        50% 10%,
        60% 30%,
        72% 50%,
        85% 40%,
        100% 65%,
        100% 100%
      );
    }
    to {
      /* Mountain B: sharper, jagged range with the peak shifted right */
      clip-path: polygon(
        0% 100%,
        0% 55%,
        15% 35%,
        25% 50%,
        40% 40%,
        50% 55%,
        60% 15%,
        72% 35%,
        85% 55%,
        100% 45%,
        100% 100%
      );
    }
  }

  @media (prefers-reduced-motion: reduce) {
    .mountain {
      animation: none;
    }
  }
</style>
