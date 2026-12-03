<script>
  import { Spring } from 'svelte/motion'

  // Use a Spring for smooth, elastic movement
  const coords = new Spring(
    { x: 0, y: 0 },
    {
      stiffness: 0.15,
      damping: 0.4
    }
  )
</script>

<section class="main-container-checklist">
    <button
      bind:this={button}
      style="transform: translate({coords.current.x}px, {coords.current.y}px);"
      class="button button-primary"
    >
      Hover
    </button>
</section>

<style>
  section {
    display: flex;
    justify-content: center;
    align-content: center;
    height: 100%;
    align-items: center;
      button {
        font-size: 5rem;
        box-sizing: border-box;
        font-weight: 900;
        /* we hebben geen transition transform nodig omdat spring dat hoort te doen */
      }
    }
  }
</style>
